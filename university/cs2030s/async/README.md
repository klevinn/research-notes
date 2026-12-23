# Threads and Asynchronous Programming

## Synchronous programming
In synchronous execution, a caller typically waits for an operation to complete before continuing. This model is straightforward but can limit responsiveness when operations take a long time.

## Threads
A thread is an independent path of execution within a process. Multiple threads can make progress concurrently, but shared mutable state introduces coordination concerns such as race conditions.

## Limitations
Creating and managing threads directly introduces complexity. Thread creation, synchronisation, error propagation, and lifecycle management all need consideration.

## CompletableFuture
`CompletableFuture` represents a result that may become available later. It supports composing asynchronous computations and handling their outcomes without manually coordinating every step.

Exception-handling operations can be attached to the asynchronous pipeline so failures are handled or propagated as part of the computation.
