# Functions and Methods

A method packages a computation behind a name, parameter list, and return type. The caller supplies arguments and receives the declared result, without needing to know the internal steps.

## Why use methods?
- **Decomposition:** split a larger task into smaller computations.
- **Reuse:** avoid repeating the same logic.
- **Encapsulation:** keep implementation details local to the method.
- **Generalisation:** use parameters to express a common computation for different inputs.

A Java method that does not return a value uses `void`. A method returns one value; related results can instead be represented by an object or another suitable data structure.

## Abstraction barrier
The method signature and its behaviour form a boundary between caller and implementer. The caller depends on the method's contract, while the implementer can change internal code as long as that contract remains valid.
