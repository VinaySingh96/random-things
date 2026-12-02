# Java Concurrency and JVM

## Thread vs process
- Process has its own address space; threads share process memory.
- Threads are cheaper than processes but shared state introduces race conditions.

## `synchronized` vs `Lock`
- `synchronized`: intrinsic monitor, automatic release, supports reentrancy.
- `ReentrantLock`: explicit lock/unlock, `tryLock`, interruptible acquisition, optional fairness and conditions.
- Always unlock in `finally`; do not add locks without a demonstrated contention need.

## `volatile`
- Guarantees visibility and ordering constraints for reads/writes of a variable.
- Does **not** make compound operations such as `count++` atomic.
- Use atomics or locks for read-modify-write.

## Atomic classes
- `AtomicInteger` and related classes provide lock-free atomic operations using CAS where supported.
- CAS can suffer contention; use `LongAdder` for highly contended statistical counters when exact instantaneous reads are not required.

## ExecutorService
- Reuse bounded thread pools instead of creating a thread per task.
- Choose pool size based on workload: CPU-bound near available cores; I/O-bound can be larger, but measure.
- Bound queues and define rejection behavior to prevent unbounded memory growth.

## Deadlock
Necessary conditions: mutual exclusion, hold-and-wait, no preemption, circular wait.
Prevention: consistent lock ordering, reduce nested locks, timeouts, avoid calling unknown code while holding locks.

## JVM memory
- Heap: objects; managed by garbage collector.
- Stack: per-thread frames/local variables/references.
- Metaspace: class metadata.
- Young/old generations are common generational-GC concepts; exact behavior depends on collector.

## Garbage collection
- GC reclaims unreachable objects; it does not fix memory leaks caused by retaining references.
- Throughput vs pause-time trade-off; choose collector based on latency/throughput goals and workload.
- Diagnose with heap dumps, GC logs, allocation profiling and metrics.

## JVM troubleshooting checklist
CPU: thread dump + profiler. Memory: heap dump + GC logs. Threads: thread dump. Latency: traces, GC pauses, downstream timings. Reproduce with realistic load.
