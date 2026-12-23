# Loggable, Functors, and Monads

## Generalising Loggable
The Loggable abstraction combines a value with an associated log. Operations can transform the value while preserving or extending the log, allowing computation and diagnostic information to travel together.

## Functor
A functor supports mapping a function over a wrapped value while preserving the surrounding structure. The mapping operation should follow the expected functor laws.

## Monad
A monad provides a way to sequence computations that produce wrapped values. It typically supplies:
- A way to place a value into the context.
- A composition operation that chains a function returning a wrapped result.

The monad abstraction helps generalise patterns found in structures such as `Maybe` and `Loggable`. The course notes also examine why `Maybe` is only partially well-behaved in a particular construction.
