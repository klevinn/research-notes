# Immutability

An immutable object cannot have its observable state changed after construction.

## Benefits
Immutability can make objects easier to reason about, reduce accidental state changes, and simplify sharing between parts of a programme. It is particularly useful when values are passed between methods or used concurrently.

## Designing immutable classes
Common techniques include:
- Make fields `private` and `final`.
- Initialise all state in the constructor.
- Do not provide mutators.
- Avoid exposing mutable internal objects directly.
- Make defensive copies where necessary.

`final` alone does not make an object immutable. A final reference cannot be reassigned, but the object it refers to may still be mutable.

## Trade-offs and extension
Creating new objects for every change can introduce allocation costs. A class may also need to control subclassing to preserve its immutability guarantees. Java records provide a concise way to define data-oriented classes, but a record is not automatically deeply immutable if its components refer to mutable objects.
