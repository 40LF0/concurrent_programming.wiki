## Observation 
I wanted to see how well bw-tree can withstand about huge amount of modifying element on a narrow range of keys.
   
To see that, I experimented with the following constraints.  
Accessible keys must be contiguous in the tree.  
This is for represent a narrow range of key.
  
Here's the way I've been experimenting:  
First, create bw-tree with 1024*1024 elements.  
Second, each of 20 threads makes 1024 * 1024 attempts to access the narrow range of keys it can access.  
(To have an effect similar to modifying an element, each thread repeats "First, delete an element with a specific key, then insert an element with a specific key".)   
We will measure total time consumption of accessing part, and sucess ratio of access operations with different range of accessible keys.    
Key values accessed by each thread have a uniform distribution of a specific key range.  
  
The table below shows the results of the experiment.  
  

![image](uploads/39db3f6c1163ccd48a28e6d44f2fe64e/image.png)

## Analysis  
#### Information we should know before proceeding.    
Each leaf node of the bw-tree with 1024*1024 elements we observed has 64 elements.     

Inserting or deleting element in leaf node consists of following processes.    
a-1. traverse tree structure wheather the key do exits or not. `Traverse()`     
a-2. if the number of delta exceeds 8, apply delta information to leaf node.`TryConsolidateNode()`    
b. append delta to leaf node      
    

#### correlation between success ratio and performance.  
As you see, when the number of available keys is 2 to 64, there is positive correlation between time consumption and success ratio. So, we can conclude that as the congestion degree(cpu usage portion for successfully modifing the node) of the node is increase, overhead for modifing increase almost linearly.

When the number of available keys is 64 to 1024*1024, success ratio of modifing the node is similar.
Only difference is number of nodes we are try to modify. 
There is tendency that each node's congestion degree decrease, performance increase.(Until congestion degree is almost less than 0.7%.(x=8196))



## Solution for improved performance when congestions occur in certain nodes    
1. Hashing key value  
if we redistribute keys, we can solve congestion problem.
By using hash table, we can redistribute keys.  
But, this method has lots of disadvantages.  
a. space overhead for hash table.  
b. bottleneck problem for using hash table.  
c. This method can remove the characteristics of the dataset.(For instance, young people is tend to go school.)   


2. Seperate `TryConsolidateNode()` function from Traverse() function.   
I will introduce subthreads which are specialized in `TryConsolidateNode()`.  
So, each main threads will do check wheather key is valid and append delta to nodes.
And, at the background, subthreads try to consolidate delta to leaf node.  
This method can be helpful because congestion node will use more cpu resources.  
However, if cogestion node occupy large portion of cpu resources already, this method can be useless.  


3. Adjust `leaf_delta_chain_length_threshold_` according to congestion degree.  
By increasing overhead for traversing, we can delay overhead for consolidating.   
Of course, performance can be improved by finding the optimal value of thresholds, but there is no change in the fact that large overhead occurs when congestion occurs.  


4. Split the congestion node when portion of cpu usage for updating the node exceeded stated thresholds.
By spliting congestion nodes, overhead for modifing can be reduced.(Because congestion is released.)
Overhead for spliting and remerging(remerging will be occur when congestion period is gone.) is worth paying for congestion release. So, i will implement this method.  
           
          
        
---------------------------------------------------------------------------------------------------------      
---------------------------------------------------------------------------------------------------------    
---------------------------------------------------------------------------------------------------------    
2022.11.19  
## Additional observation
  
To check performance difference with congestion severity, here is the way I've been experimenting:  
First, create bw-tree with 1024*1024 elements.  
Second, each of 20 threads makes 1024 * 1024 attempts to access the narrow range of keys it can access. 
In second part, some number of threads will access in the target node(which will be the congestion node.).  
And other thread will access rest of the nodes.
  
  
The table below shows the results of the experiment.  
![image](https://user-images.githubusercontent.com/96645965/216049477-b7a18648-7569-4ff4-8a50-4737c5de146b.png)
  

## Analysis for additional observation.

#### My guess before additional observation.  
I thought that default cost for consolidating delta to leaf node is main reason for performance drop.   
So to minimize consolidating action, i choose splitting node in order to increase the cycle of integration work.   
(Like doing consolidating action once for every 8 modification actions to doing consolidating action once for every 16 modification actions)   
Suppose we are using 20 cpus.  
* If cpu usage for the congestion node is 100%, on average, one consolidation occurs during 160 modifications.
* If cpu usage for the congestion node is 1600%, on average, 16 consolidations occur during 160 modifications
If my guess is right, as cpu usage for congestion node increase, time cost for total executions also increase linearly.

#### After additional observation. 
I realized that I might have misunderstood the cause of performance drop.
As you see, from 0% to 400% cpu usage, time cost increases slowly.
But, from 1700% to 2000% cpu usage, time cost increases rapidly.   
This result shows that default cost for consolidating delta to leaf node is not main reason for performance drop.   

#### New guess After additional observation.   
Currently, I'm guessing that the main cause is the cost that multiple threads are trying to consolidate at the same time.
1. The appending delta to leaf node has a constant time cost even in the multi-threaded environment. Appending delta action consists of making delta and appending to leaf. Making detla does not create conflict. Also appending to leaf node also does not create conflict thanks to TAS operation.
2. But as you see the table, it seems like conflict occur as many thread try to modify the congestion node.
So, i guess that consolidate action create conflict in the multi-threaded environment.
   
## Solution for the conflcit caused by consolidate action
Previously, during tree traverse, if the length of the delta chain is greater than the threadhold, the thread performs consolidation on the node.  
The problem in this case is that all threads that detect that the length of the delta chain is long will attempt consolidation.  (Winner is decided through CAS operation for mapping table update.)  This cause performance drop.
    
This is new design for consolidating leafnode:       
a. By implementing flag, only one thread will perform consolidation for one leaf node.   
b. After consolidation, attach new node to oldest delta which is not reflected in consolidation.  
This make others thread which wish to append delta can do their jobs even during consolidation.

To do that i have to solve these problem:    
Q1 how to access oldest delta which is not reflected in consolidation?  
To make easy to implement, i will not reflect newest delta(A delta) in snapshot. Then we can access oldest delta(A delta) which is not applied.

Q2 how to attach new node to oldest delta which is not reflected in consolidation?     
I will change member `child_node_p` of class DeltaNode to atomic.  
So, we can change oldest delta's child_node_p to new node by CAS operation.     
If my logic correct, there is no reason about failing CAS operation.        
But if fail, there is another thread that success consolidation, so delete new node.     
   
Q3 how to implement flag and how to get depth information about the leaf node?   
Like mapping table, i will make new table for represent flag for all leaf node.     
Information about depth is used in two situation.  
1. Indicators for checking wheather delta chain length exceeds thredhold or not.
2. When collecting information in consolidation, the number of delta_nodes is needed.   
To reflect the change about depth, i will make new table for base depth about the leaf node.   
So, the leaf_delta_node's depth will be calculated by this. `delta_node.GetDepth() - base_depth[node_id]`   
In first situation, flag will used as first indicator. And then if pass, we will check depth.
In second situation, we will used newly calculated depth.
   
* We should update base_depth first, and then update flag.

