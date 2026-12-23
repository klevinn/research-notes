# Interfaces

## Modelling behaviour
An interface describes a set of operations that implementing classes promise to provide. It focuses on what an object can do rather than the details of how it stores its state.

## Interface as a supertype
A class can implement an interface and then be used through a reference of that interface type. This supports polymorphism across classes that may not share a useful class hierarchy.

Interfaces allow client code to depend on a behavioural contract rather than a particular implementation.

## Interface design
An interface should describe a coherent capability. An interface that combines unrelated responsibilities can force implementers to provide operations that do not make sense for them. The supplied notes refer to this design concern as an impure interface.
