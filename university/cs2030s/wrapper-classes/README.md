# Wrapper Classes, Runtime Classes, and Variance

## Wrapper classes
Java provides reference-type wrappers for primitive values, such as `Integer` for `int` and `Double` for `double`. Autoboxing converts a primitive to its wrapper representation; unboxing extracts the primitive value.

Wrapper objects have performance and memory costs compared with primitive values. Unboxing a `null` reference causes a `NullPointerException`.

## Equality
Use `==` to compare primitive values. For references, `==` tests whether two references identify the same object. Use `equals` when value-based equality is intended and the class defines it appropriately.

## Runtime class mismatch and casts
A reference's compile-time type may be broader than the runtime class of its object. A cast can narrow the reference type, but the runtime object must be compatible with the target type.

## Variance
Generic types do not follow the same subtype relationships as their type arguments. For example, `List<Dog>` is not a subtype of `List<Animal>`. Java wildcards provide controlled ways to express covariance and contravariance; see the generics and wildcard notes.
