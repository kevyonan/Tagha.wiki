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
* Byte - dereferencing a memory address as a `char*`
* TwoBytes - dereferencing a memory address as a `short*`
* FourBytes - dereferencing a memory address as a `int*`
* EightBytes - dereferencing a memory address as a `long long*`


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
### Notes: This opcode requires the values be 8 bytes.

## Pop
Info: Retrieves an 8 byte value to a specific VM location and reduces the stack pointer by 8 bytes.
### Notes: You can only pop values into a register or memory address.

## Mov
Info: copies data from src operand to dest operand
Variants:
* movr - first operand is a register
* movm - first operand is a memory address

## Lea
Info: similar to `movr`/`movm` but does not dereference addresses, thus allowing register dest operands to copy memory addresses.

## Add
Info: arithmetic op that adds the src operand with the dest operand (dest += src)
Variants:
* addr - first operand is a register (signed addition)
* addm - first operand is a memory address (signed addition)
* uaddr - first operand is a register (unsigned addition)
* uaddm - first operand is a memory address (unsigned addition)
* faddr - first operand is a register (float64 addition)
* faddm - first operand is a memory address (float64 addition)

## Sub
Info: arithmetic op that subtracts the src operand with the dest operand (dest -= src)
Variants:
* subr - first operand is a register (signed subtraction)
* subm - first operand is a memory address (signed subtraction)
* usubr - first operand is a register (unsigned subtraction)
* usubm - first operand is a memory address (unsigned subtraction)
* fsubr - first operand is a register (float64 subtraction)
* fsubm - first operand is a memory address (float64 subtraction)

## Mul
Info: arithmetic op that multiplies the src operand with the dest operand (dest *= src)
Variants:
* mulr - first operand is a register (signed multiplication)
* mulm - first operand is a memory address (signed multiplication)
* umulr - first operand is a register (unsigned multiplication)
* umulm - first operand is a memory address (unsigned multiplication)
* fmulr - first operand is a register (float64 multiplication)
* fmulm - first operand is a memory address (float64 multiplication)

## Div
Info: arithmetic op that divides the src operand with the dest operand (dest /= src)
Variants:
* divr - first operand is a register (signed division)
* divm - first operand is a memory address (signed division)
* udivr - first operand is a register (unsigned division)
* udivm - first operand is a memory address (unsigned division)
* fdivr - first operand is a register (float64 division)
* fdivm - first operand is a memory address (float64 division)
### Notes:
divide by 0 errors are handled by changing the denominator value to 1 (1.0 for floating point).

## Mod
Info: arithmetic op that modulo's the src operand with the dest operand (dest %= src)
Variants:
* modr - first operand is a register (signed modulo)
* modm - first operand is a memory address (signed modulo)
* umodr - first operand is a register (unsigned modulo)
* umodm - first operand is a memory address (unsigned modulo)
### Notes:
modulo by 0 errors are handled by changing the denominator value to 1 (1.0 for floating point).

## Inc
Info: arithmetic op that increases the dest operand value by 1 (dest += 1)

## Dec
Info: arithmetic op that decreases the dest operand value by 1 (dest -= 1)

## Neg
Info: arithmetic op that negates the dest operand (dest = -dest)
Variants:
* neg
* fneg

## And
Info: arithmetic op that performs bitwise AND to the src operand with the dest operand (dest &= src)
Variants:
* andr - first operand is a register
* andm - first operand is a memory address

## Or
Info: arithmetic op that performs bitwise OR to the src operand with the dest operand (dest |= src)
Variants:
* orr - first operand is a register
* orm - first operand is a memory address

## Xor
Info: arithmetic op that performs bitwise XOR to the src operand with the dest operand (dest ^= src)
Variants:
* xorr - first operand is a register
* xorm - first operand is a memory address

## Shl
Info: arithmetic op that performs a Leftward Bit Shift to the src operand with the dest operand (dest <<= src)
Variants:
* shlr - first operand is a register
* shlm - first operand is a memory address

## Shr
Info: arithmetic op that performs a Rightward Bit Shift to the src operand with the dest operand (dest >>= src)
Variants:
* shrr - first operand is a register
* shrm - first operand is a memory address

## Not
Info: arithmetic op that sets the complement of the dest operand (dest = ~dest)

## Gt
Info: comparison op that the dest operand is greater than the src operand (dest > src) and sets the zero flag to 1 if 0 and 0 if 1.
Variants:
* gtr - first operand is a register
* gtm - first operand is a memory address
* fgtr - first operand is a register (floats)
* fgtm - first operand is a memory address (floats)

## Lt
Info: comparison op that the dest operand is less than the src operand (dest < src) and sets the zero flag to 1 if 0 and 0 if 1.
Variants:
* ltr - first operand is a register
* ltm - first operand is a memory address
* fltr - first operand is a register (floats)
* fltm - first operand is a memory address (floats)

## Neq
Info: comparison op that the dest operand is less than the src operand (dest != src) and sets the zero flag to 1 if 0 and 0 if 1.
Variants:
* neqr - first operand is a register
* neqm - first operand is a memory address
* fneqr - first operand is a register (floats)
* fneqm - first operand is a memory address (floats)

## Cmp
Info: comparison op that the dest operand is less than the src operand (dest == src) and sets the zero flag to 1 if 0 and 0 if 1.
Variants:
* cmpr - first operand is a register
* cmpm - first operand is a memory address
* fcmpr - first operand is a register (floats)
* fcmpm - first operand is a memory address (floats)

## Jumps
Info: conditional and unconditional jump ops that help control program flow.
### Notes:
obviously, these jump opcodes are a requirement for control flow constructs like if-statements, switches, and loops.
Variants:
* jmp - unconditional jump, all operands are used as instruction offsets rather than direct addressing to an instruction.
* jz - jumps to instruction offset if the zero flag is 1.
* jnz - jumps to instruction offset if the zero flag is 0.

## Call
Info: to support subroutines, saves the instruction pointer (IP) and the value of the base pointer, then jumps to an instruction address. To stay in line with C standards, call opcodes assume all function arguments are on the stack (cdecl convention).
Variants:
* call - jumps to an instruction offset, pushes rbp, and sets rbp to rsp.
* callnat - system call, calls a C/C++ native function that's available from the host application. operand is resolved as a number to the native string table. All natives return values end up in `ras` register.
### Notes:
These opcodes are needed to implement functions.

## Ret
Info: the antithesis to a call opcode, ret returns back to the original instruction address and cleans up the stack frame, restoring the stack and base pointer.

## Reset
Info: zeroes out the stack memory, stack pointer, and base pointer. Useful in the event your script has a problem. Takes no arguments, just use as `reset` and you're set!

## Nop
Info: self explanatory, does absolutely nothing and just increments the instruction pointer.
* nop - see Info.