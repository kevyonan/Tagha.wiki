# Introduction
###### This page explains how each opcode functions, what arguments they take, and how many arguments. Some opcodes take 1 arguments, 2, more, or none at all. In this page, I'll be explaining each and every single opcode by specific category. Within each category, I will give further detail into the opcodes under that category.

**Note that this article is specifically written for compiler developers OR compiler backend developers.**

P.S.: *(**TOS**) is '_top of stack_'*

## Addressing Modes
Tagha has a small number of addressing modes. Addressing modes are very useful for expanding the usage of a single opcode across multiple iterations of data. The available addressing modes are:
* Immediate - uses the data as an immediate, constant value.
* Register - uses the data as a register ID and that the data to use is in the register.
* RegIndirect - uses the data as a register ID and obtains a 4-byte int as an offset, the register id is added with the offset and dereferenced as a pointer to retrieve the data.
* Direct - uses the data as a memory address and dereferences it.


Article 'Jump' Table ;)
* [push](https://github.com/assyrianic/Tagha-Virtual-Machine/wiki/Tagha's-Instruction-Set-Opcodes#push)
* [pop](https://github.com/assyrianic/Tagha-Virtual-Machine/wiki/Tagha's-Instruction-Set-Opcodes#pop)
* [mov](https://github.com/assyrianic/Tagha-Virtual-Machine/wiki/Tagha's-Instruction-Set-Opcodes#mov)
* [lea](https://github.com/assyrianic/Tagha-Virtual-Machine/wiki/Tagha's-Instruction-Set-Opcodes#lea)
* [add](https://github.com/assyrianic/Tagha-Virtual-Machine/wiki/Tagha's-Instruction-Set-Opcodes#add)
* [sub](https://github.com/assyrianic/Tagha-Virtual-Machine/wiki/Tagha's-Instruction-Set-Opcodes#sub)
* [mul](https://github.com/assyrianic/Tagha-Virtual-Machine/wiki/Tagha's-Instruction-Set-Opcodes#mul)
* [div](https://github.com/assyrianic/Tagha-Virtual-Machine/wiki/Tagha's-Instruction-Set-Opcodes#div)
* [mod](https://github.com/assyrianic/Tagha-Virtual-Machine/wiki/Tagha's-Instruction-Set-Opcodes#mod)
* [inc](https://github.com/assyrianic/Tagha-Virtual-Machine/wiki/Tagha's-Instruction-Set-Opcodes#inc)
* [dec](https://github.com/assyrianic/Tagha-Virtual-Machine/wiki/Tagha's-Instruction-Set-Opcodes#dec)
* [neg](https://github.com/assyrianic/Tagha-Virtual-Machine/wiki/Tagha's-Instruction-Set-Opcodes#neg)
* [and](https://github.com/assyrianic/Tagha-Virtual-Machine/wiki/Tagha's-Instruction-Set-Opcodes#and)
* [or](https://github.com/assyrianic/Tagha-Virtual-Machine/wiki/Tagha's-Instruction-Set-Opcodes#or)
* [xor](https://github.com/assyrianic/Tagha-Virtual-Machine/wiki/Tagha's-Instruction-Set-Opcodes#xor)
* [shl](https://github.com/assyrianic/Tagha-Virtual-Machine/wiki/Tagha's-Instruction-Set-Opcodes#shl)
* [shr](https://github.com/assyrianic/Tagha-Virtual-Machine/wiki/Tagha's-Instruction-Set-Opcodes#shr)
* [not](https://github.com/assyrianic/Tagha-Virtual-Machine/wiki/Tagha's-Instruction-Set-Opcodes#not)
* [gt](https://github.com/assyrianic/Tagha-Virtual-Machine/wiki/Tagha's-Instruction-Set-Opcodes#gt)
* [lt](https://github.com/assyrianic/Tagha-Virtual-Machine/wiki/Tagha's-Instruction-Set-Opcodes#lt)
* [neq](https://github.com/assyrianic/Tagha-Virtual-Machine/wiki/Tagha's-Instruction-Set-Opcodes#neq)
* [cmp](https://github.com/assyrianic/Tagha-Virtual-Machine/wiki/Tagha's-Instruction-Set-Opcodes#cmp)
* [jump codes](https://github.com/assyrianic/Tagha-Virtual-Machine/wiki/Tagha's-Instruction-Set-Opcodes#jumps)
* [call](https://github.com/assyrianic/Tagha-Virtual-Machine/wiki/Tagha's-Instruction-Set-Opcodes#call)
* [ret](https://github.com/assyrianic/Tagha-Virtual-Machine/wiki/Tagha's-Instruction-Set-Opcodes#ret)
* [reset](https://github.com/assyrianic/Tagha-Virtual-Machine/wiki/Tagha's-Instruction-Set-Opcodes#reset)
* [nop](https://github.com/assyrianic/Tagha-Virtual-Machine/wiki/Tagha's-Instruction-Set-Opcodes#nop)

## Halt
Info: Takes no arguments; marks the end of the instruction stream, and stops all execution of a script.
* halt - see Info.
### Notes:
Realistically, every script should have `halt`.

## Push
Info: Pushes a specific value to the TOS and increments the stack by 8 bytes.
Usable Addressing modes:
* Immediate - pushes an immediate value as 8 bytes.
* Register - pushes an 8-byte value from a register.
* RegIndirect - dereferences a register as a pointer to an 8-byte integer.
* Direct - dereferences an immediate value as a pointer to an 8-byte integer.


## Pop
Info: Retrieves an 8 byte value to a specific VM location and reduces the stack pointer by 8 bytes
Usable Addressing modes:
* Register - pops the 8-byte value to a register ID.
* RegIndirect - pops the 8-byte value to a register that's dereferenced as a pointer
* Direct - pops the 8-byte value to a dereferenced immediate value as a pointer to an 8-byte integer.

## Mov
Info: Storesp opcodes pop specific values into a part of the stack, acting like memory!

## Lea
Info: Storesp opcodes pop specific values into a part of the stack, acting like memory!


## Add
Info: arithmetic op that pops two values and pushes the addition result back to the stack.

## Sub
Info: arithmetic op that pops two values and pushes the subtraction result back to the stack.

## Mul
Info: arithmetic op that pops two values and pushes the multiplication result back to the stack.

## Div
Info: arithmetic op that pops two values and pushes the division result back to the stack.
### Notes:
divide by 0 errors are handled by changing the denominator value to 1 (1.0 for floating point).

## Mod
Info: arithmetic op that pops two values and pushes the modulo result back to the stack.
### Notes:
modulo by 0 errors are handled by changing the denominator value to 1 (1.0 for floating point).

## Inc
Info: arithmetic op that pops a single value and pushes the increment result back to the stack.

## Dec
Info: arithmetic op that pops a single value and pushes the decrement result back to the stack.

## Neg
Info: arithmetic op that pops a single value and pushes the negated result back to the stack.

## And
Info: arithmetic op that pops two values and pushes the bitwise AND result back to the stack.

## Or
Info: arithmetic op that pops two values and pushes the bitwise OR result back to the stack.

## Xor
Info: arithmetic op that pops two values and pushes the bitwise XOR result back to the stack.

## Shl
Info: arithmetic op that pops two values and pushes the Leftward Bit Shift result back to the stack.

## Shr
Info: arithmetic op that pops two values and pushes the Rightward Bit Shift result back to the stack.

## Not
Info: arithmetic op that pops a value and pushes the bitwise-NOT result back to the stack.

## Gt
Info: comparison op that pops two values and pushes the result of a greater (equal) than as a 4-byte int to TOS.

## Lt
Info: comparison op that pops two values and pushes the result of a Less (equal) than as a 4-byte int to TOS.

## Neq
Info: comparison op that pops two values and pushes the result of a Not Equal op as a 4-byte int to TOS.

## Cmp
Info: comparison op that pops two values and pushes the result of a Not Equal op as a 4-byte int to TOS.

## Jumps
Info: conditional and unconditional jump ops that help control program flow.
### Notes:
obviously, these jump opcodes are a requirement for control flow constructs like if-statements, switches, and loops.

## Call
Info: to support subroutines, saves the instruction pointer (IP) and the value of the base pointer, then jumps to an instruction address. To stay in line with C standards, call opcodes assume all function arguments are on the stack (cdecl convention).
### Notes:
These opcodes are needed to implement functions.

## Ret
Info: the antithesis to a call opcode, ret returns back to the original instruction address and cleans up the stack frame, restoring the stack and base pointer.

## Reset
Info: zeroes out the stack memory, stack pointer, and base pointer. Useful in the event your script has a problem. Takes no arguments, just use as `reset` and you're set!

## Nop
Info: self explanatory, does absolutely nothing and just increments the instruction pointer.
* nop - see Info.