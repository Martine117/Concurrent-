## Lecture 1
| Test | concurrentClients | avg latency (ms) | Total time (ms) | CPU % | note |
| 1    | 50                | 2621.56          | 5122            | high  | Severe queuing delay (single-thread bottleneck) |
| 2    | 5                 | 324.2            | 532             | medium| Latency increases as requests queue |
| 2    | 1                 | 139              | 142             | low   | Baseline latency |

### Analysis
As concurrentClients increases, average latency grows dramatically while CPU usage remains moderate. This indicates the system is not CPU-bound but limited by a single-thread bottleneck. Requests are processed sequentially, so additional clients wait in a queue, causing large latency increases.



## Lecture 2 – Thread Pool Sweep (MultiThreadedServer)

| Pool size | p50 latency (ms) | p95 latency (ms) | throughput (req/s) | notes |
| 5         | 1092             | 1110             | 45.47              | Limited by small worker pool |
| 10        | 544              | 568              | 90.27              | Nearly 2× throughput improvement |
| 50        | 110              | 143              | 403.17             | Near full parallel utilization |

### Analysis

Increasing the thread pool size dramatically improved both throughput and latency.

With pool size 5:
- Throughput: 45 req/s
- p95 latency: 1110 ms

With pool size 10:
- Throughput roughly doubled (90 req/s)
- Latency nearly halved

With pool size 50:
- Throughput increased to 403 req/s
- p95 latency dropped to 143 ms

This demonstrates that the single-thread bottleneck has been removed. Performance improves as more worker threads allow concurrent request handling. The system scales until hardware or scheduling limits become dominant.

## Lecture 4 – Load Intensity Study (ImprovedMultiThreadedServer)

| Load   | Clients | Requests/client | p50 (ms) | p95 (ms) | Throughput (req/s) | 
| Light  | 10      |        10       | 105      | 111      | 90.80              | 
| Medium | 50      |        20       | 222      | 303      | 193.60             |  
| Heavy  | 200     |        20       | 672      | 762      | 290.22             |  
 
### Analysis

Light load: p50 and p95 are close, indicating little queueing and stable response times.

Medium load: throughput increases, and p95 rises more than p50, indicating growing queues and increasing tail latency.

Heavy load: throughput begins to plateau while p95 grows sharply, showing saturation. Under saturation, tail latency dominates user experience even if throughput remains high.