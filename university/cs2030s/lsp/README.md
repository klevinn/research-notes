# Liskov Substitution Principle and Abstraction

## Liskov Substitution Principle
A subtype should be usable wherever its supertype is expected without causing the programme's expected behaviour to break. In practical terms, a subclass should honour the promises made by the superclass.

A class hierarchy that compiles is not necessarily a sound behavioural hierarchy. Overriding a method in a way that violates the superclass's expectations can make substitution unsafe.

## Preventing extension
Java provides mechanisms such as `final` to prevent a class from being extended or a method from being overridden. These restrictions can protect assumptions that a design depends on.

## Abstract classes and methods
An abstract class represents an incomplete abstraction that is not instantiated directly. An abstract method declares behaviour that concrete subclasses must implement. Abstract classes can combine shared implementation with operations that subclasses provide.
