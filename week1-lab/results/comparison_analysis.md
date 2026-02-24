### 5.1 Event Loop Behavior

The single-threaded event loop achieved very high throughput (~353k req/sec) with stable average latency (~8.6 ms).
Because all work is processed on a single thread without locks, there is no contention overhead. The system remains predictable under steady load.
However, this model cannot utilize multiple CPU cores and may become a bottleneck under heavy blocking workloads.

### 5.2 Lock Contention

Throughput increases from 1 to 4 threads, reaching approximately 4.96e8 ops/sec.
However, performance plateaus at 8 and 16 threads. Adding more threads does not increase throughput.
This occurs because all threads compete for the same lock protecting the shared counter. The critical section serializes access, creating contention.
Beyond a certain point, additional threads only increase scheduling and synchronization overhead, preventing further scaling.
Threads | Throughput (ops/sec)
1       | 7.49e7
2       | 2.18e8
4       | 4.96e8
8       | 4.86e8
16      | 4.89e8

### 5.3 Little’s Law and Queue Growth

When the arrival rate was low, all requests were processed and the queue remained empty.
After increasing the arrival rate, the number of remaining requests in the queue increased. This shows that when the arrival rate (λ) approaches or exceeds the service rate (μ), the system becomes unstable and the queue grows.
This demonstrates Little’s Law: L = λW. As arrival rate increases, waiting time and queue length increase significantly.

Lecture 5 slide 32: 
1- Why is Redis single-threaded for request processing?

Redis uses a single-threaded event loop to eliminate synchronization overhead and avoid lock contention. Since most Redis operations are in-memory and execute in constant or near-constant time, a single core can sustain very high throughput. This design simplifies concurrency control and ensures predictable latency. Parallelism is achieved through I/O multiplexing and background threads for auxiliary tasks rather than request execution.

2- When does a single-threaded event loop fail?

A single-threaded event loop fails when workloads become CPU-intensive or blocking. Because all requests are processed sequentially, any long-running or blocking operation delays all subsequent requests. Under high load, queueing delay increases rapidly, leading to large tail latencies. Additionally, it cannot exploit multi-core CPUs for parallel computation.

3- Why did throughput plateau in the lock-based counter?

Throughput plateaued because all threads contended for the same shared lock protecting the critical section. While adding threads initially increased parallel execution, contention eventually dominated performance. The lock serialized access to the shared counter, preventing further scalability. Beyond a certain point, additional threads only introduced context-switching and synchronization overhead.

4- Use Little’s Law: if W doubles and λ stays constant, what happens to L?

According to Little’s Law, L = λW, where L is the average number of items in the system, λ is the arrival rate, and W is the average waiting time. If λ remains constant and W doubles, then L also doubles. This indicates that increases in latency directly increase system occupancy and queue length.

5- Why does SQLite serialize writes?

SQLite serializes write operations to guarantee consistency and durability of the database. Writes require exclusive access to shared structures and the underlying file, making concurrent writes unsafe without complex coordination. By enforcing serialized writes, SQLite simplifies concurrency control and ensures correctness, though at the cost of limited write scalability.