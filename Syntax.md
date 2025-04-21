## Instructions
A CYMS program consists of multiple instructions. Each instruction has an opcode, and some operands if necessary.
An example instruction is as follows:
```
CPY 5 2
```
The `CPY` opcode requires two operands: the first is the value to be copied, and the second is the address of where the value should be copied to.

## Comments
Lines may have comments, these are denoted by `//` before the comment
```
// Copies a value.
CPY 5 2 // Copies the value 5 to address 2.
```
Comments may be on a blank line, or after the code of another line.

## Constants
Constants are defined by a line with `.const` at the start, followed by the constant name, and its substitution.