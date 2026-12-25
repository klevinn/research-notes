# Secure Programming

## Program memory and control flow

In a conventional von Neumann architecture, instructions and data share a memory system. The program counter identifies the next instruction to execute. Memory-safety errors can therefore affect data, control-flow information, or both.

## Common vulnerabilities

### Buffer overflow

A buffer overflow occurs when a program writes beyond the bounds of an allocated buffer. Depending on the program and environment, this can corrupt adjacent data or control information.

### Format-string vulnerability

Unsafe use of formatted output functions can cause user-controlled input to be interpreted as a format string. This may disclose memory, crash a program, or in some circumstances modify memory.

Use fixed format strings and pass untrusted data as arguments rather than as the format string itself.

### Integer and representation errors

Different components may interpret data representations differently. For example, null-terminated strings and length-delimited strings can disagree about where a string ends. Inconsistent parsing can lead to validation bypasses.

### Time-of-check to time-of-use (TOCTTOU)

A TOCTTOU race condition occurs when a resource changes between a security check and the later operation that relies on that check. The check and use should be designed so that an attacker cannot alter the resource between them.

## Defensive techniques

- Validate inputs using clear expected formats and bounds.
- Prefer safe library functions and memory-safe languages where practical.
- Perform bounds checking.
- Use type-safe interfaces.
- Apply least privilege.
- Separate data from executable code.
- Use stack canaries and memory protections as defence in depth.
- Use Address Space Layout Randomisation (ASLR) to make memory locations less predictable.
- Mark memory regions non-executable where appropriate.
- Test security with white-box, black-box, or grey-box methods.

No single mitigation eliminates every memory-safety vulnerability. Defence in depth and secure design are important.
