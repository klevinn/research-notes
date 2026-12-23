# Programmes and Compilation

## Compiled and interpreted execution
A compiler translates source code before execution, commonly producing bytecode or an executable representation. An interpreter executes instructions through a runtime environment, often evaluating statements incrementally. Java commonly uses `javac` to compile source files and the `java` launcher to run the resulting class.

```sh
javac Hello.java
java Hello
```

Pass the class name to `java`, not the filename `Hello.class`.

`jshell` provides an interactive read-eval-print loop for experimenting with Java statements and expressions.

## Compiler diagnostics
Compilation can detect problems such as syntax errors and type mismatches before a programme runs. Runtime failures occur during execution and cannot generally be ruled out by compilation alone. A compiler may also issue warnings when code is accepted but potentially problematic.

A compiler's type checking is based on compile-time information. A statement can therefore be rejected even if a particular execution path would never reach it.
