# Introduction
this page explains how each opcode functions, what arguments they take, and how many arguments. Some opcodes take 1 arguments, 2, more, or none at all. In this page, I'll be giving the name and the hexadecimal opcode. *(**TOS**) is '_top of stack_'*

## Halt
**0x0**: Takes no arguments; marks the end of the instruction stream, and stops all execution of a script.
### Notes:
Realistically, every script should have `halt`.

## Push
**0x1 - 0xb**: Pushes an immediate or certain value to the TOS.
### push opcodes
* pushq - **0x1** - pushes an 8-byte immediate value to TOS.
* pushl - **0x2** - pushes a 4-byte immediate value to TOS.
* pushs - **0x3** - pushes a 2-byte immediate value to TOS.
* pushb - **0x4** - pushes a single byte immediate value to TOS.
* pushsp - **0x5** - pushes the current stack pointer value, as a 4-byte value, to TOS.
* puship - **0x6** - pushes the current instruction pointer value, as a 4-byte value, to TOS.
* pushbp - **0x7** - pushes the current frame/base pointer value, as a 4-byte value, to TOS.
* pushspadd - **0x8** - pops a 4-byte int, adds it with the value of the stack pointer, and pushes result to TOS.
* pushspsub - **0x9** - pops a 4-byte int, subtracts it with the value of the stack pointer, and pushes result to TOS.
* pushbpadd - **0xa** - pops a 4-byte int, adds it with the value of the base pointer, and pushes result to TOS.
* pushbpsub - **0xb** - pops a 4-byte int, subtracts it with the value of the base pointer, and pushes result to TOS.

### Notes:
Immediate push values are a staple in any stack-based virtual machine instruction set. pushsp* and pushbp* are both useful for retrieving deep stack values. pushbpadd and pushbpsub are invaluable for retrieving function argument values.

## Pop
**0xc - 0x12**: Reduces the stack pointer by a certain number of bytes or pops a value to one of the VM pointers/indices.
### pop opcodes
* popq - **0xc** - reduces stack pointer by 8 bytes.
* popl - **0xd** - reduces stack pointer by 4 bytes.
* pops - **0xe** - reduces stack pointer by 2 bytes.
* popb - **0xf** - reduces stack pointer by 1 byte.
* popsp - **0x10** - pops 4-byte value from the stack and sets the stack pointer to that value.
* popip - **0x11** - pops 4-byte value from the stack and sets the instruction pointer to that value.
* popbp - **0x12** - pops 4-byte value from the stack and sets the base pointer to that value.

## Wrt
**0x13 - 0x16**: Writes an immediate value to a specific memory address
### wrt opcodes
* wrtq - **0x13** - gets a 4-byte immediate value as a memory address and writes another 8-byte immediate value into the address.
* wrtl - **0x14** - gets a 4-byte immediate value as a memory address and writes another 4-byte immediate value into the address.
* wrts - **0x15** - gets a 4-byte immediate value as a memory address and writes another 2-byte immediate value into the address.
* wrtb - **0x16** - gets a 4-byte immediate value as a memory address and writes another immediate byte value into the address.
### Notes:
Remember to put the values as little endian.
Example usage: `wrtl,   0,0,0,4,    0,0,0,5,` - directly rights the value of '5' as a 4-byte integer in address 0x4.