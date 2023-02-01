## 1 : Build the project2
1. move into the project directory (project2)
2. Execute the cmake command `cmake -S . -B build`
3. Execute the cmake command `cmake --build build`
4. Execute the shell command `./run.sh`

## 2 : Execute the project2
1. move into the project directory (project2) 
2. Execute the shell command `./run N` (N is number of workers threads)             
// in build/bin dir, there is additional execution file which name is atomic_snap_shot.

## 3 : Implement atomic_snapshot
1. Describe StampedSnap class
```
// StampedSnap class is for snapshot with stamp value.
// StampedSnap has these members :: time value:stamp,T value :value, and snap.
template<typename T>
class StampedSnap{
	public:
	long stamp;
	T value;
	T **snap;
	int len; // len is array length of snap;
	StampedSnap(T val,int leng);
	StampedSnap(long label,T val,T** snp,int leng);
	StampedSnap();
	~StampedSnap();
};
```
* There are three number of StampedSnap class constructure. `StampedSnap(T val,int leng)` and `StampedSnap(long label,T val,T** snp,int leng)` allocate new snap. But, `StampedSnap()` dose not. We should care about initalization,allocation, and delete about StampedSnap class object.
2. Describe  WFSnapshot class
```

// Class WFSnapshot is main class which perform waitfree-atomicsnapshot!
template<typename T>
class WFSnapshot {
	private:
	StampedSnap<T>** a_table;
	int len;  // len is capacity of class. len number of thread can enter this class object!
	void collect(int thread_id,int index);	

	StampedSnap<T>**** buffercopy;
	StampedSnap<T>*** buffercopy1;
	StampedSnap<T>*** buffercopy2;
	StampedSnap<T>*** buffercopy3;
	T*** arr_buf;


	public:
	WFSnapshot(int capacity, T init);
	~WFSnapshot();
	void update(T value,int thread_id);
	T** scan(int thread_id);

};
```
* once WFSnapshot class is created, a_table is allocated. And there is no changing a_table's pointer utill class object is destoryed.
* StampedSnap<T>**** buffercopy is member which acts as dummy for scan operation and collect operation. Each thread has it's own three a_table dummy. If thread i want to access 2nd a_table dummy, buffercopy2[i] is correct answer. Notice that access a_table dummy as buffercopy[1][i] is not allowed. Buffercopy is just enty array for buffercopy1,buffercopy2,buffercopy3.

3. execution logic of atomic snapshot
 - 1. if one thread try to update atomic snapshot register, thread call `void update(T value,int thread_id);`
 - 2. update function do scan operation which return snapshot.
 - 2-1. scan operation: first do collect operation 2 times. if their stamp value is same, it means their snap is clean. If there is differet stamp value in index i, it means between two collect operation, there is success about update operation in i thread. So, do collect operation one more time. If modification occur too, check that modification occur in index i, if not (it turns out index j!), collect one more time... until two continueous collect result's stamp are all same or, modification is occur twice in same index in scan operation.
Collection operation's execution time in one scan operation 's complexity is O(n) (worst case is n+1 times)
 - 2-2. collection operation : copy a_table info to dummy which is used for scan function. This is same effect as copying a_table(of course not atomic execution!).
Execution complexity is O(n^2);
 - 3. if scan operation is successfully executed, then update function modify value,snap and stamp of a_table. Then, the update operation work finish.


## 4 : Performance difference with different number of threads with single core. 
| Number of worker threads | total updates that all threads made in 1sec |
| ------ | ------ |
| 1 | 253,834,573 |
| 2 | 175,034,709 | 
| 4 | 118,587,356 |
| 8 | 48,889,975 | 
| 16 | 14,328,181 |
| 32 | 3,678,325 |           
            
(5 samples in each case,and then average values)              
(HW spec:             
`model name : Intel(R) Core(TM) i5-8265U CPU @ 1.60GHz`             
`cpu cores : 1`             
`cache size : 6144 KB`             
`cpuid level : 22`
`clflush size : 64`             
`cache_alignment : 64`             
`address sizes : 39 bits physical, 48 bits virtual`)             
                          
### Analysis for performance difference with sigle core.
Most important factor of performance difference is execution time of update operation. Update operation complexity is O(n^3).
#### Compare N=1 and N=2
Performance difference between two is about 1.45 times.    

We can analysis this difference with two factor.    
One factor is context switching cost.    
The other factor is average number of collect operation to success scan operation.    
In case of N = 1, number of collect operation to success scan operation is 2.      
In case of N = 2, there is possibility that when one thread try to update, the other thread was updating. If we assume whether or not other thread is updating is 50-50 chance, average number of collect operation to success scan operation is 2.5(2 + (0.5 * 0)+ (0.5 * 1) ).     
So, average execution time of total collecting operations differs by (2^2)*(2.5/2)=5 times. But, since thread do not yield everytime update success, possibility of collecting three time is not high as we expect. If we consider context switching cost, difference of execution time about  update opreation on 1thread enviroment and 2thread enviroment is not big as i thought.(In this case, maybe collecting operation and getting snap process are not big overhead for threads.)

#### Compare N=2 and N=4
Performance difference between two is about 1.45 times.
#### Compare N=4 and N=8
Performance difference between two is about 2.42 times.
#### Compare N=8 and N=16
Performance difference between two is about 3.41 times.
#### Compare N=16 and N=32
Performance difference between two is about 3.89 times.                  

Throughput decrease as number of thread increase. As thread numberN is bigger, performance ratio between N thread and 2N thread is higher. This is because Update operation complexity is O(n^3).

        




