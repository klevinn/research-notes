# Exceptions

Exceptions represent conditions that interrupt the normal flow of a method.

## Handling and throwing
A method can handle an exception with `try` and `catch`, or declare that it may pass an exception to its caller using `throws`. The `throw` statement explicitly raises an exception.

## Checked and unchecked exceptions
Checked exceptions are subject to compile-time handling or declaration requirements. Unchecked exceptions include subclasses of `RuntimeException` and are not subject to the same requirement.

## Propagation
If a method does not handle an exception, it propagates to its caller. The runtime searches up the call stack for a matching handler. If no handler is found, the thread terminates with an uncaught exception.

## Custom exceptions and good practice
A programme can define its own exception classes to represent domain-specific failure conditions. Choose exception types that communicate the problem, handle only conditions that can be meaningfully handled, and avoid using exceptions as ordinary control flow.

`Error` represents serious problems that applications generally should not attempt to recover from.
