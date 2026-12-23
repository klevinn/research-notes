# Side-Effect-Free Programming

## Pure functions
A pure function produces the same result for the same inputs and does not modify external state. Its behaviour can be understood from its parameters and return value.

Side effects include changing fields, modifying shared data, performing input/output, or changing other state outside the function.

## Functions as values
Java supports functional programming through functional interfaces, which provide a target type for lambda expressions and method references.

```java
x -> x * 2
```

A lambda expression provides an implementation of the functional interface's abstract method. A method reference provides a concise reference to an existing method.

## Higher-order and curried functions
A higher-order function accepts a function as an argument or returns a function. Currying transforms a function that takes multiple arguments into a sequence of functions that each take one argument.

## Closures
A lambda can capture values from its enclosing scope. Captured local variables must be final or effectively final. This allows the function value to retain access to the required context.
