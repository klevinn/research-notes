# Generics

Generics allow classes and methods to operate on types supplied as parameters while retaining compile-time type checking.

## Bounded type parameters
A bound constrains which types can be used as a type argument. For example, `T extends Number` restricts `T` to `Number` or its subtypes.

## Type erasure
Java implements generics using type erasure. Generic type information is largely removed during compilation, with casts and compiler-generated bridge methods used where necessary to preserve the source-level behaviour.

## Overloading and arrays
Type erasure can cause two generic method declarations to have the same erased signature, preventing them from being overloaded as if their generic parameterisations were distinct. Generic arrays are restricted because arrays retain runtime component-type information while generic type arguments are erased.

## Factory methods
Static factory methods can use generic method type parameters and type inference to construct objects without requiring callers to spell out every type argument.
