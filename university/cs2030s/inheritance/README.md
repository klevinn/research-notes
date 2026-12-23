# Inheritance

Inheritance defines a subclass in terms of an existing superclass. In Java, `extends` declares this relationship. A subclass inherits accessible members and can add specialised state or behaviour.

## Subtyping
A subclass is also a subtype of its superclass. Code that expects the superclass can therefore accept an instance of the subclass, subject to the language's type rules.

## Runtime type checks and casts
The compile-time type determines which members are available to the compiler. The actual object has a runtime class. A narrowing reference conversion may require an explicit cast; if the object is not compatible with the target type, the cast fails at runtime with `ClassCastException`.

Use inheritance only when the subtype relationship represents a valid behavioural relationship, not merely to reuse code.
