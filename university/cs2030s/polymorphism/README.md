# Polymorphism and Dynamic Dispatch

Polymorphism allows a reference of a supertype to refer to an object of a subtype. The compile-time type controls which members can be accessed, while the runtime class determines which overridden instance method implementation is invoked.

This runtime selection is known as **dynamic dispatch**.

```java
Animal animal = new Dog();
animal.speak(); // invokes Dog's implementation if speak is overridden
```

Polymorphism lets client code work with a common abstraction while different implementations provide specialised behaviour. It is useful only when the subtypes preserve the expectations associated with the supertype.
