# Infinite Lists

An infinite list represents a sequence whose elements can be generated as needed rather than materialised all at once.

## Mapping
Mapping applies a function to each element and produces a transformed sequence. With lazy evaluation, elements are transformed when they are demanded.

## Filtering
Filtering retains elements that satisfy a predicate. Filtering an infinite sequence may need to examine an unbounded number of elements before finding the next match, so some operations may not terminate if no suitable element exists.

## Evaluation
Lazy list implementations commonly separate the description of a sequence from the computation of its next element. This allows a programme to work with conceptually infinite data while consuming only a finite portion.
