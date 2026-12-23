# Parallel Streams

## Concurrency and parallelism
Concurrency concerns multiple tasks making progress during overlapping periods. Parallelism involves tasks executing at the same time, typically on multiple processing resources.

## Parallel streams
A stream can be processed in parallel using `parallel()` or by creating a parallel stream from a source. The runtime divides work into tasks and combines results.

## Performance
Parallel execution is not automatically faster. Task splitting, coordination, combining results, and data size all affect performance. Small workloads or operations with substantial shared-state coordination may perform worse in parallel.

## Ordering
Some stream operations preserve encounter order, while unordered processing can allow more flexibility. Choose ordering guarantees based on the required result rather than assuming parallel execution preserves every sequential behaviour.
