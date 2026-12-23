# Box, Maybe, and Laziness

## Box
A `Box` abstraction wraps a value and can provide operations that transform or inspect the wrapped value without exposing its representation directly. It is used to explore functional-style composition.

## Maybe
A `Maybe` abstraction represents a value that may be absent. It provides a structured alternative to passing `null` through computations. Operations can be composed while accounting for the possibility that no value is present.

## Lazy evaluation
A lazy computation delays work until its result is needed. Delaying evaluation can avoid unnecessary computation and support structures such as infinite lists, but it also changes when computation and possible errors occur.
