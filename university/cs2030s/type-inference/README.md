# Type Inference

Java can infer type arguments from the context in which an expression appears.

## Diamond operator
The diamond operator (`<>`) allows the compiler to infer generic type arguments when constructing an object:

```java
List<String> names = new ArrayList<>();
```

## Method type inference
For generic methods, the compiler can infer type arguments from method arguments and the expected result type.

## Target typing
The expected type of an expression can contribute to type inference. The compiler considers the surrounding context, method parameters, and return type when determining suitable type arguments.

Inference has rules and limits. If the context does not provide enough information, an explicit type argument may be needed.
