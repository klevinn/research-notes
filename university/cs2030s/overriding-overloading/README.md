# Overriding and Overloading

## Overriding
A subclass can provide its own implementation of an inherited instance method. The method signature must match the method being overridden. The `@Override` annotation asks the compiler to verify that the declaration really overrides an inherited method.

The `Object` class provides methods such as `toString` and `equals`. Classes can override these methods to define useful representations and equality semantics.

## Signatures and descriptors
A method signature is used to distinguish methods at the source-language level. Java bytecode also uses descriptors that include parameter and return-type information.

## Overloading
Overloading allows multiple methods or constructors to share a name while having different parameter lists. The compiler selects an overload based on the compile-time types and the arguments supplied. Overloading is distinct from overriding, which concerns a subclass implementation of an inherited method.
