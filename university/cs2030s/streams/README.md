# Streams in Java

A Java stream describes a sequence of elements and a pipeline of operations over them. Streams support declarative processing of collections and other data sources.

## Intermediate operations
Intermediate operations return another stream and are generally lazy. Examples include `map` and `filter`.

## Terminal operations
A terminal operation triggers evaluation of the pipeline and produces a result or side effect. Examples include `forEach`, `count`, and reduction operations.

## Stateful and bounded operations
Some operations need to retain information about previously seen elements or may require the entire input. Such operations can affect memory use and whether a pipeline can process an infinite source.

## Cautions
Streams are generally intended for one-time use. Avoid relying on side effects inside stream operations, and consider encounter order and termination when choosing operations.
