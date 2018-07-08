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
* [nop](https://github.com/assyrianic/Tagha-Virtual-Machine/wiki/Tagha's-Instruction-Set-Opcodes#nop)

## Halt
Info: Takes no arguments; marks the end of the instruction stream, and stops all execution of a script.
* halt - see Info.
### Notes:
Realistically, every script should have `halt`.

## Push
Pushes a specific value to the TOS which increments the stack by 8 bytes.

Opcode: 0x01

### Possible Usages:
```asm
push imm    ; example: 'push 5' would push an immediate value of 5 as uint64_t
push reg    ; example: 'push alaf' would push whatever value was in register Alaf
push [size reg + offset]    ; example: 'push [word ralaf + 8]' would push whatever value was in register Alaf, adds 8 to it, and dereferences it as an 8 byte integer.
```
Example TASM code:
```asm
%main: {
    push ralaf ;save value of ralaf
    push 0xff ;pushes 255
    push [word rbp-90] ;pushes the value of *(uint64_t *)(rbp - 90)
}
```

The rest of the article is still under construction!