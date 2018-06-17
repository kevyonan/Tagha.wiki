# Introduction
###### This page explains how each opcode functions, what arguments they take, and how many arguments. Some opcodes take 1 arguments, 2, more, or none at all. In this page, I'll be explaining each and every single opcode by specific category. Within each category, I will give further detail into the opcodes under that category.

**Note that this article is specifically written for compiler developers OR compiler backend developers.**

P.S.: *(**TOS**) is '_top of stack_'*

## Addressing Modes
Tagha has a small number of addressing modes. Addressing modes are very useful for expanding the usage of a single opcode across multiple iterations of data. The available addressing modes are:
* Immediate - interprets the data as an immediate, constant value.
* Register - interprets the data as a register ID and that the data to use is in the register.
* RegIndirect - interprets the data as a register ID and obtains a 4-byte signed integer as an offset, the register id is added with the offset and dereferenced as a pointer to retrieve the data.
* Byte - data is interpreted as a `char`
* TwoBytes - data is interpreted as a `short`
* FourBytes - data is interpreted as a `int`
* EightBytes - data is interpreted as a `long long`


Article 'Jump' Table ;)
* [push](https://github.com/assyrianic/Tagha-Virtual-Machine/wiki/Tagha's-Instruction-Set-Opcodes#push)
* [pop](https://github.com/assyrianic/Tagha-Virtual-Machine/wiki/Tagha's-Instruction-Set-Opcodes#pop)
* [mov](https://github.com/assyrianic/Tagha-Virtual-Machine/wiki/Tagha's-Instruction-Set-Opcodes#mov)
* [lea](https://github.com/assyrianic/Tagha-Virtual-Machine/wiki/Tagha's-Instruction-Set-Opcodes#lea)
* [add](https://github.com/assyrianic/Tagha-Virtual-Machine/wiki/Tagha's-Instruction-Set-Opcodes#add)
* [sub](https://github.com/assyrianic/Tagha-Virtual-Machine/wiki/Tagha's-Instruction-Set-Opcodes#sub)
* [mul](https://github.com/assyrianic/Tagha-Virtual-Machine/wiki/Tagha's-Instruction-Set-Opcodes#mul)
* [divi](https://github.com/assyrianic/Tagha-Virtual-Machine/wiki/Tagha's-Instruction-Set-Opcodes#divi)
* [mod](https://github.com/assyrianic/Tagha-Virtual-Machine/wiki/Tagha's-Instruction-Set-Opcodes#mod)
* [inc](https://github.com/assyrianic/Tagha-Virtual-Machine/wiki/Tagha's-Instruction-Set-Opcodes#inc)
* [dec](https://github.com/assyrianic/Tagha-Virtual-Machine/wiki/Tagha's-Instruction-Set-Opcodes#dec)
* [neg](https://github.com/assyrianic/Tagha-Virtual-Machine/wiki/Tagha's-Instruction-Set-Opcodes#neg)
* [andb](https://github.com/assyrianic/Tagha-Virtual-Machine/wiki/Tagha's-Instruction-Set-Opcodes#andb)
* [orb](https://github.com/assyrianic/Tagha-Virtual-Machine/wiki/Tagha's-Instruction-Set-Opcodes#orb)
* [xorb](https://github.com/assyrianic/Tagha-Virtual-Machine/wiki/Tagha's-Instruction-Set-Opcodes#xorb)
* [shl](https://github.com/assyrianic/Tagha-Virtual-Machine/wiki/Tagha's-Instruction-Set-Opcodes#shl)
* [shr](https://github.com/assyrianic/Tagha-Virtual-Machine/wiki/Tagha's-Instruction-Set-Opcodes#shr)
* [notb](https://github.com/assyrianic/Tagha-Virtual-Machine/wiki/Tagha's-Instruction-Set-Opcodes#notb)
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
Info: Pushes a specific value to the TOS which increments the stack by 8 bytes.
### Possible Usages:
```asm
push imm    ; example: 'push 5' would push an immediate value of 5 as uint64_t
push reg    ; example: 'push alaf' would push whatever value was in register Alaf
push [reg + offset]    ; example: 'push alaf' would push whatever value was in register Alaf
```

## Pop
Info: Retrieves an 8 byte value to a specific VM location and reduces the stack pointer by 8 bytes.
### Notes: You can only pop values into a register or memory address.

## Mov
Info: copies data from src operand to dest operand

## Lea
Info: similar to `mov` but does not dereference addresses, thus allowing register dest operands to copy memory addresses.

## Add
Info: arithmetic op that adds the src operand with the dest operand (dest += src)
Variants:
* addf

## Sub
Info: arithmetic op that subtracts the src operand with the dest operand (dest -= src)
Variants:
* subf

## Mul
Info: arithmetic op that multiplies the src operand with the dest operand (dest *= src)
Variants:
* mulf

## Divi
Info: arithmetic op that divides the src operand with the dest operand (dest /= src)
Variants:
* divf

## Mod
Info: arithmetic op that modulo's the src operand with the dest operand (dest %= src)

## Inc
Info: arithmetic op that increases the dest operand value by 1 (dest += 1)
Variants:
* incf

## Dec
Info: arithmetic op that decreases the dest operand value by 1 (dest -= 1)
Variants:
* decf

## Neg
Info: arithmetic op that negates the dest operand (dest = -dest)
Variants:
* negf

## Andb
Info: arithmetic op that performs bitwise AND to the src operand with the dest operand (dest &= src)

## Orb
Info: arithmetic op that performs bitwise OR to the src operand with the dest operand (dest |= src)

## Xorb
Info: arithmetic op that performs bitwise XOR to the src operand with the dest operand (dest ^= src)

## Shl
Info: arithmetic op that performs a Leftward Bit Shift to the src operand with the dest operand (dest <<= src)

## Shr
Info: arithmetic op that performs a Rightward Bit Shift to the src operand with the dest operand (dest >>= src)

## Notb
Info: arithmetic op that sets the complement of the dest operand (dest = ~dest)

## Gt
Info: comparison op that the dest operand is greater than the src operand (dest > src).
Variants:
* gtf

## Lt
Info: comparison op that the dest operand is less than the src operand (dest < src).
Variants:
* ltf

## Neq
Info: comparison op that the dest operand is less than the src operand (dest != src).
Variants:
* neqf

## Cmp
Info: comparison op that the dest operand is less than the src operand (dest == src).
Variants:
* cmpf

## Jumps
Info: conditional and unconditional jump ops that help control program flow.
### Notes:
obviously, these jump opcodes are a requirement for control flow constructs like if-statements, switches, and loops.
Variants:
* jmp - unconditional jump, all operands are used as instruction offsets rather than direct addressing to an instruction.
* jz - jumps to instruction offset if the cond flag is 0.
* jnz - jumps to instruction offset if the cond flag is 1.

## Call
Info: to support subroutines, saves the instruction pointer (IP) and the value of the base pointer, then jumps to an instruction address.
Variants:
* call - jumps to an instruction offset, pushes rbp, and sets rbp to rsp.
* syscall - system call, calls a C/C++ native function that's available from the host application. operand is resolved by addressing mode of datum. All native return values end up in `Alaf` register.
### Notes:
These opcodes are needed to implement functions.

## Ret
Info: the antithesis to a call opcode, ret returns back to the original instruction address and cleans up the stack frame, restoring the stack and base pointer.

## Nop
Info: self explanatory, does absolutely nothing and just increments the instruction pointer.
* nop - see Info.