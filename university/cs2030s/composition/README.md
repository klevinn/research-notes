# Composition and Aliasing

## Composition
Composition models a class in terms of objects of other classes. It expresses a has-a relationship: one object stores references to or uses other objects to provide its behaviour.

Composition can be used to build larger abstractions from smaller ones without relying on inheritance.

## Shared references and aliasing
When two variables refer to the same object, they are aliases. Updating the object through one reference affects what is observed through the other. This is important when designing constructors, methods, and mutable objects because a class may unintentionally expose internal state through a shared reference.
