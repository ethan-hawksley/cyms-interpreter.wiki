## NOP

No Operation

Operands: N/A

Does nothing.

## CPY

Copy

Operands: `value`, `address`

Copies `value` to the address specified by `address`.

## SWP

Swap

Operands: `address1`, `address2`

Swaps the contents of `address1` and `address2`.

## ADD

Add

Operands: `value1`, `value2`, `address`

Adds `value1` and `value2` and stores the result in the address specified by `address`.

## SUB

Subtract

Operands: `value1`, `value2`, `address`

Subtracts `value2` from `value1` and stores the result in the address specified by `address`.

## INC

Increment

Operands: `address`

Increments the value at the address specified by `address` by 1.

## DEC

Decrement

Operands: `address`

Decrements the value at the address specified by `address` by 1.

## MUL

Multiply

Operands: `value1`, `value2`, `address`

Multiplies `value1` and `value2` and stores the result in the address specified by `address`.

## DIV

Divide

Operands: `value1`, `value2`, `address`

Divides `value1` by `value2` and stores the result in the address specified by `address`.

If `value2` is zero, zero is stored in the address specified by `address`.

## MOD

Modulo

Operands: `value1`, `value2`, `address`

Calculates the remainder of `value1` divided by `value2` and stores the result in the address specified by `address`.

If `value2` is zero, zero is stored in the address specified by `address`.

## AND

Logical AND

Operands: `value1`, `value2`, `address`

Performs a logical AND operation on `value1` and `value2` and stores the result in the address specified by `address`.

Values greater than zero are considered true, and values equal or less than zero are considered false.

## ORR

Logical OR

Operands: `value1`, `value2`, `address`

Performs a logical OR operation on `value1` and `value2` and stores the result in the address specified by `address`.

Values greater than zero are considered true, and values equal or less than zero are considered false.

## XOR

Logical XOR

Operands: `value1`, `value2`, `address`

Performs a logical XOR operation on `value1` and `value2` and stores the result in the address specified by `address`.

Values greater than zero are considered true, and values equal or less than zero are considered false.

## NOT

Logical NOT

Operands: `value`, `address`

Performs a logical NOT operation on `value` and stores the result in the address specified by `address`.

Values greater than zero are considered true, and values equal or less than zero are considered false.

## JMP

Jump

Operands: `label`

Sets the program counter to the address specified by `label`.

## BRG

Branch Greater

Operands: `value1`, `value2`, `label`

If `value1` is greater than `value2`, the program counter is set to the address specified by `label`.

## BNG

Branch Not Greater

Operands: `value1`, `value2`, `label`

If `value1` is not greater than `value2`, the program counter is set to the address specified by `label`.

## BRE

Branch Equal

Operands: `value1`, `value2`, `label`

If `value1` is equal to `value2`, the program counter is set to the address specified by `label`.

## BNE

Branch Not Equal

Operands: `value1`, `value2`, `label`

If `value1` is not equal to `value2`, the program counter is set to the address specified by `label`.

## BRL

Branch Less

Operands: `value1`, `value2`, `label`

If `value1` is less than `value2`, the program counter is set to the address specified by `label`.

## BNL

Branch Not Less

Operands: `value1`, `value2`, `label`

If `value1` is not less than `value2`, the program counter is set to the address specified by `label`.

## JSR

Jump Subroutine

Operands: `label`

Saves the current program counter to the call stack before jumping to the address specified by `label`.

## RTS

Return from Subroutine

Operands: N/A

Restores the program counter from the call stack and continues execution.

## PSH

Push

Operands: `value`

Pushes `value` onto the stack.

## POP

Pop

Operands: `address`

Pops a value from the stack and stores it in the memory location specified by `address`.

If the stack is empty, 0 is stored in the memory location specified by `address`.

## RNG

Random Number

Operands: `min`, `max`, `address`

Generates a random number between `min` and `max` (inclusive) and stores it in the memory location specified by `address`.

## INP

Input

Operands: `address`

Reads the first value from the input queue and stores it in the memory location specified by `address`.

If the input queue is empty, 0 is stored in the memory location specified by `address`.

Whenever a key is pressed, the ASCII value of the key is queued to the input queue. These values are processed by the program whenever the `INP` instruction is executed.

## OUT

Output

Operands: `value`

Outputs `value` to the terminal.

## DRW

Draw

Operands: `x`, `y`, `width`, `height`, `colour`

Draws a rectangle with the top-left corner at (`x`, `y`) and dimensions `width` x `height` with the specified `colour`.

|Code|Colour|
|---|---|
|0|White|
|1|Light Gray|
|2|Gray|
|3|Black|
|4|Brown|
|5|Red|
|6|Orange|
|7|Yellow|
|8|Lime|
|9|Green|
|10|Cyan|
|11|Light Blue|
|12|Blue|
|13|Purple|
|14|Magenta|
|15|Pink|

## SFX

Sound Effect

Operands: `frequency`

Plays a tone for 500ms at `frequency`Hz.

## HLT

Halt

Operands: N/A

Stops the program.
### 