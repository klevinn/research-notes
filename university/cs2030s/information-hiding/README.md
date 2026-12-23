# Information Hiding

## Access control
A class can keep implementation details private and expose only the operations clients need. A `private` member is accessible within its declaring class; a `public` member is accessible to code that can access the class.

Making fields private protects an object's representation from arbitrary external modification.

## Constructors
A constructor runs when an object is created. It has the same name as the class and has no return type. Constructors commonly initialise fields and establish the object's initial state. If no constructor is declared, Java provides a default no-argument constructor.

Use `this` to refer to the current object, including when a parameter has the same name as a field:

```java
class Circle {
  private double radius;

  Circle(double radius) {
    this.radius = radius;
  }
}
```

## Accessors and mutators
Accessors (getters) expose selected information; mutators (setters) change state under controlled conditions. They are not automatically required for every field. Expose operations that support the abstraction rather than mechanically providing access to all internal data.

## Tell, Don't Ask
Prefer asking an object to perform an operation on its own state over retrieving its fields and performing the operation elsewhere. This keeps behaviour close to the data it uses.
