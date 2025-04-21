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

## Addressing Modes
Operands can be optionally prefixed by a `#` sign, one or more `$` signs, or a combination of both.

The `#` sign is always applied before the `$` sign.

### \#
If a `#` sign is present, the value of the index register is added to the value.

For example, `#2` resolves to `2` plus the value of the index register.

### $
Next, for each `$` sign present, a level of redirection is applied. The value is replaced with the value held at its corresponding address.

For example, `$1` resolves to the value held in address `1`. `$$2` resolves to the value at the address corresponding to the contents of address `2`.

## Constants
Constants are defined by a line with `.const` at the start, followed by the constant name, and its substitution.
```
.const MAX_VALUE 10
.const X_CONTENTS $0
```
Each occurrence of `MAX_VALUE` will be substituted with `10` when the program is run.

## Registers
Registers are specialised memory locations. They are treated as constants resolving to a memory address out of bounds.
### index
`index` represents the index register. It can be treated like a normal memory address. When the `#` operator is used, the value held in the `index` register is added to the number.
### time
`time` represents the time register. Each clock cycle, the value of the `time` register is incremented. It can be used to calculate how long a program has been running. Since it is mutable, you can override the value held inside the `time` register to reset it if necessary.

## Labels
Labels are used by branch instructions and the `JSR` instruction to control where program execution jumps to.
A label is denoted by the `@` sign, followed by the name of the label
```
@loop
OUT 1 // Outputs the number 1 infinitely.
JMP @loop
```
Execution jumps to the instruction after the label, resulting here in an infinite loop.

## Blank Lines
Blank lines are removed during program parsing, and have no effect on the execution of the program.
```
ADD 1 2 0 // Add together 1 and 2, storing the result in address 0.

OUT $0 // Output the value of address 0.
```