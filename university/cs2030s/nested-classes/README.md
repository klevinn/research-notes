# Nested Classes

A nested class is declared within another class. Nesting can group helper types with the class that uses them and control their visibility.

## Kinds of nested classes
- **Static nested class:** associated with the enclosing class rather than a particular instance.
- **Inner class:** associated with an instance of the enclosing class.
- **Local class:** declared within a method or block.
- **Anonymous class:** declared and instantiated in one expression, often to provide a one-off implementation.

## Variable capture
Local and anonymous classes can refer to variables from an enclosing scope when those variables are final or effectively final. An effectively final variable is assigned once and is not subsequently changed.

Nested classes can improve organisation, but excessive nesting can make code harder to follow.
