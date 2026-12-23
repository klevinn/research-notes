# Unchecked Warnings and Wildcards

## Unchecked warnings and raw types
A raw type is a generic type used without its type argument, such as `List` rather than `List<String>`. Raw types bypass some generic checks and can lead to heap pollution or runtime type errors. The compiler may issue unchecked warnings when type safety cannot be verified.

Prefer parameterised types and address warnings rather than suppressing them without understanding their cause.

## Wildcards
A wildcard represents an unknown type argument. Java supports bounded wildcards:

- `? extends T` accepts a type that is `T` or a subtype of `T`.
- `? super T` accepts a type that is `T` or a supertype of `T`.
- `?` represents an unrestricted unknown type.

## PECS
The PECS guideline means **Producer Extends, Consumer Super**. Use `? extends T` when a structure supplies values to the caller; use `? super T` when the caller inserts values into it. This is a guideline for reasoning about variance, not a replacement for understanding the method's actual operations.
