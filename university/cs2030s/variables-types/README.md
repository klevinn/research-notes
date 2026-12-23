# Variables and Types

## Static and dynamic typing
In a statically typed language such as Java, a variable declaration establishes the type used by the compiler. Assignments and operations must be compatible with that type. A dynamically typed language can allow a variable to refer to values of different types at different points in execution.

Java distinguishes the compile-time type of an expression or variable from the runtime class of the object it refers to.

## Type safety
A type system restricts which operations can be applied to values. Java performs compile-time checks to reject many incompatible operations. A cast does not make an invalid conversion safe; it only requests a conversion or a runtime check where applicable.

## Primitive types
Java primitive types include `boolean`, `char`, integral types (`byte`, `short`, `int`, `long`) and floating-point types (`float`, `double`). Local variables must be definitely assigned before use. Fields receive default values when an object or class is initialised.

Primitive assignment copies the value. This differs from assigning a reference variable, which copies a reference to an object.

## Subtyping and numeric conversions
A type `T` is a subtype of `S` when values of `T` can be used wherever `S` is expected without breaking the expected behaviour. Java permits certain widening primitive conversions, such as assigning an `int` to a `long` or `double`. Narrowing conversions may lose information and generally require an explicit cast.

The course notes describe the primitive widening relationships, including `byte`, `short`, `int`, `long`, `float`, and `double`, as well as `char` widening to `int`.
