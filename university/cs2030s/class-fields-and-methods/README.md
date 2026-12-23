# Class Fields and Methods

## Instance and class members
An instance field belongs to each object, so separate instances can hold different values. A class field is declared with `static` and is shared by the class rather than duplicated for each instance.

Instance methods operate in the context of an object and can access its instance state. Static methods belong to the class and cannot directly use instance members without an object reference.

## The main method
A Java application commonly starts from a `main` method with the signature:

```java
public static void main(String[] args)
```

The method is static because the runtime can invoke it without first creating an instance of the class.
