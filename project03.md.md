After finish milestone 1, i try to implement new policy(1) for consolidation to prevent the conflcit caused by consolidate action.    
But i choose to implement spliting leaf node option(2) which can be used by user who thinks that following workload will cause lots of conflict.
Because, estimated working hours for outdoor structural changes exceed deadline. 
I know that implementing spliting leaf node option is not fundamentally good solution. But, ㅑt is meaningful to directly implement the solution and compare its performance.

## Problem Definition
#### Problem situation
Some services may have to endure intensive modification of information of a specific key.    
For example, in the case of concert ticketing, thousands of users try to access a specific seat.  
Faster response times are important for a better user experience.   
Problem situation is as you see below [Table-1], the response time can delay by many times when congestion occurs(64).  
![image](https://user-images.githubusercontent.com/96645965/216049878-15744ca6-9f01-40a6-a94e-8281c5cc9879.png)
 [Table-1]
#### [Table-1] analysis
[Table-1] is experiment result to see how well bw-tree can withstand about huge amount of modifying element on a narrow range of keys.

Here's the way I've been experimenting:  
First, create bw-tree with 1024*1024 elements.  
Second, each of 20 threads makes 1024 * 1024 attempts to access the narrow range of keys it can access.  
(To have an effect similar to modifying an element, each thread repeats "First, delete an element with a specific key, then insert an element with a specific key".)   
We will measure total time consumption of accessing part, and sucess ratio of access operations with different range of accessible keys.    
Key values accessed by each thread have a uniform distribution of a specific key range.  
  
###### Information we should know before proceeding.    
Each leaf node of the bw-tree with 1024*1024 elements we observed has 64 elements.     

Inserting or deleting element in leaf node consists of following processes.    
a-1. traverse tree structure wheather the key do exits or not. `Traverse()`     
a-2. if the number of delta exceeds 8, apply delta information to leaf node.`TryConsolidateNode()`    
b. append delta to leaf node  

###### correlation between success ratio and performance.  
As you see, when the number of available keys is 2 to 64, there is positive correlation between time consumption and success ratio. So, we can conclude that as the congestion degree(cpu usage portion for successfully modifing the node) of the node is increase, overhead for modifing increase almost linearly.

When the number of available keys is 64 to 1024*1024, success ratio of modifing the node is similar.
Only difference is number of nodes we are try to modify. 
There is tendency that each node's congestion degree decrease, performance increase.(Until congestion degree is almost less than 0.7%.(x=8196))  

congestion degree = accessable key_range / entire key_range  

#### So, problem is delayed response time when congestion degree is higher than  0.7%.(x=8196).  
  
## Overall design of the new version.    
Concept of my new design : If traffic congestion occurs, adding new road to reduce the congestion level.    
We can use this concept my split the congestion node.    
Suppose multi number of threads are accessing some leaf_node.      
If we split that leaf_node, then we can reduce the congestion level by adding new path to same key range.    
Then, overall response time for that congestion node will increase.     

In this design, we suppose that user can predict future workload's congestion level.    
Then, by giving option to user, user can get better response time of modification command.    
    
Add member to class tree : bool congestion_control = false;    
If user want option, by using `tree->congestion_control = true`, user can use new policy.   
And by using `tree->congestion_control = false`, user can turn off new policy.   

## Details on design rationale for preserving correctness.  
#### Since the split and merge time is pulled or delayed, correctness is not affected by my design.

To implement new splitting policy, we need criteria to identify congestion level.

#### criteria to identify congestion level
Like mapping table, i will make new tables which is success_count,op_count,op_base,and node_flag.
```
  std::atomic<const BaseNode *> *mapping_table;
  std::atomic<uint64_t> *success_count;
  std::atomic<uint64_t> *op_count;
  std::atomic<uint64_t> *op_base;
  std::atomic<bool> *node_flag;
```
These new tables are init with mapping table and deleted with mapping table.  

For each leaf node, we count opreation counts and sucess operation counts.    
For example, in insert() function, every time function try Leaf Insert delta CAS, we increase op_count for that leaf node.    
And, if Leaf Insert delta CAS succeed, we increase success_count for that leaf node.    
This policy is also apply to `ConditionalInsert()` and `Delete()`.  

By using op_count and success_count, we can guess congestion level of the leaf node.    
To see effect of splitting policy i choose 90% as threshold : if sucess ratio is below 90%, we regard target leaf node as congestion node.  

Also, to check congestion level periodically, for every 10000 `tree::insert_op_count`+`tree::delete_op_count`, we check sucess ratio.   

Every time we call `AdjustNodeSize()`, we can notice period by using `op_base`.   
`op_base` has information about period.   
For example, if `tree::insert_op_count`+`tree::delete_op_count` is 100,846 and our target leaf node id is 879.
It turn out that op_base[879] is 9. This means that we have to check sucess ratio.  
We try CAS opreation to change op_base[879] value to 10(100,846/10000).
If success, we decide wheather target node is congestion node or not by using success ratio.
And depending on success ratio we turn on or off node_flag and split or not split that target node.
Node_flag is signal. If node_flag is on, this means that do not merge this node to others.

Also, when we split congestion node, we update new splited node information.
we update op_base to op_base[targetnode id]+1.(We delay Evaluation period 10000 opeations later).
And turn on node_flag.(This prevent inefficient split and merge operation cycles.)

## Custom test cases.
`bwtree_test_desity` is my test case file.

`class BwtreeTest_db_init` is to measure time to make bwtree structure with 1M keys.   
`class BwtreeTest_density_with_exist_db` is to measure time about modification in given key range.  
entire key range is 2^20 and if give number is k, accessable key range is 0~(2^k-1).   
`BwtreeTest_density_with_exist_db_with_split_logic` is same with `class BwtreeTest_density_with_exist_db` but apply split logic.   



## Performance analysis of the new version.
[Table2] shows that performance difference between old version and applied version.  
![image](https://user-images.githubusercontent.com/96645965/216049921-7d82db04-03f3-40b3-8ca7-34f1c4d63e6c.png)
[Table2]   