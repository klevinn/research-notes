# Encapsulation, Classes, and Objects

## Composite data
A composite data type groups related pieces of data under one abstraction. In Java, a class can combine fields with methods that operate on those fields.

## Classes and objects
A class describes the state and behaviour that its instances provide. An object is an instance created from a class, typically using `new`. Methods are invoked on objects to perform operations associated with them.

## Reference types
A reference variable holds a reference to an object rather than containing the object's fields directly. Assigning one reference variable to another copies the reference, so both variables may refer to the same object. A mutation through either reference is then visible through the other.

`null` is the special reference value that indicates a variable does not currently refer to an object. Accessing an instance member through `null` causes a `NullPointerException`.

Local variables must be initialised before use. Instance fields receive default values, including `null` for reference fields.
