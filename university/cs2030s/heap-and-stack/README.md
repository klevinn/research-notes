# Heap and Stack

The stack and heap are commonly used to explain Java memory behaviour.

- **Stack frames** are associated with method calls and hold information such as local variables and execution state.
- **Heap memory** stores objects created at runtime. Reference variables can point to objects on the heap.

When a method is called, a new stack frame is created; when it returns, that frame is removed. Objects can outlive the method that created them if references to those objects remain accessible.

A reference variable and the object it refers to are distinct. Copying a reference does not copy the object.
