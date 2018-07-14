# Introduction
###### This page explains how each opcode functions, what arguments they take, and how many arguments. Some opcodes take 1 arguments, 2, more, or none at all. In this page, I'll be explaining each and every single opcode by specific category. Within each category, I will give further detail into the opcodes under that category.

**Note that this article is specifically written for compiler developers OR compiler backend developers.**

P.S.: *(**TOS**) is '_top of stack_'*

## Addressing Modes
Tagha has a small number of addressing modes. Addressing modes are very useful for expanding the usage of a single opcode across multiple iterations of data. The available addressing modes are:
* Immediate - interprets the data as an immediate, constant value.
* Register - interprets the data as a register ID and that the data to use is in the register.
* RegIndirect - interprets the data as a register ID and obtains a 4-byte signed integer as an offset, the register id is added with the offset and dereferenced as a pointer to retrieve the data.
* Reserved - used only in two-operand opcodes, asserts whether the first operand is a register or register memory.
* Byte - data is interpreted as a `char` aka `int8_t`
* TwoBytes - data is interpreted as a `short` aka `int16_t`
* FourBytes - data is interpreted as a `int` aka `int32_t`
* EightBytes - data is interpreted as a `long long` aka `int64_t`


## halt
Takes no arguments; marks the end of the instruction stream, and stops all execution of a script.
Realistically, every script should have `halt`.
* Opcode: 0x0

## push
Pushes a specific value to the TOS which increments the stack by 8 bytes.
* Opcode: 0x01

## pop
Pops a value from the stack into a register or memory address. If the addressing mode is Immediate, the popped value is lost.
* Opcode: 0x02

## lea
Depending on the addressing mode, will either load a global variable's address, a function's offset, or load a register-memory address without dereferencing.
* Opcode: 0x03

## mov
Copies the value of the 2nd operand to the 1st operand which is either a Register or Register-Memory.
* Opcode: 0x04

## add
Adds the integer values of two operands.
* Opcode: 0x05
* Float Opcode: 0x21

## sub
Subtracts the integer values of two operands.
* Opcode: 0x06
* Float Opcode: 0x22

## mul
Multiplies the integer values of two operands.
* Opcode: 0x07
* Float Opcode: 0x23

## divi
Divides the integer values of two operands.
* Opcode: 0x08
* Float Opcode: 0x24

## mod
Modulos the integer values of two operands.
* Opcode: 0x09

## andb
Performs bitwise AND to the integer values of two operands.
* Opcode: 0xA

## orb
Performs bitwise OR to the integer values of two operands.
* Opcode: 0xB

## xorb
Performs bitwise XOR to the integer values of two operands.
* Opcode: 0xC

## notb
Performs bitwise NOT to an integer value of an operand.
* Opcode: 0xD

## shl
Performs Left bit shift to the integer values of two operands.
* Opcode: 0xE

## shr
Performs Right bit shift to the integer values of two operands.
* Opcode: 0xF

## inc
Increments the integer value of an operand.
* Opcode: 0x10
* Float Opcode: 0x25

## dec
Decrements the integer value of an operand.
* Opcode: 0x11
* Float Opcode: 0x26

## neg
Negates the integer value of an operand.
* Opcode: 0x12
* Float Opcode: 0x27

## lt
Comparison of whether the 1st operand is less than the 2nd operand.
* Opcode: 0x13
* Float Opcode: 0x28

## gt
Comparison of whether the 1st operand is greater than the 2nd operand.
* Opcode: 0x14
* Float Opcode: 0x29

## cmp
Comparison of whether the 1st operand is equal to the 2nd operand.
* Opcode: 0x15
* Float Opcode: 0x2A

## neq
Comparison of whether the 1st operand is not equal to the 2nd operand.
* Opcode: 0x16
* Float Opcode: 0x2B

## jmp
Jumps the instruction pointer to a different instruction using a signed 64-bit integer as an offset.
* Opcode: 0x17

## jz
Jumps the instruction pointer to a different instruction using a signed 64-bit integer as an offset IF the condition flag is False.
* Opcode: 0x18

## jnz
Jumps the instruction pointer to a different instruction using a signed 64-bit integer as an offset IF the condition flag is True.
* Opcode: 0x19

## call
Calls a function in the script's function table using a single operand as a special index. Pushes the instruction pointer value to the stack, pushes the base pointer to the stack, copies the stack pointer to the base pointer, then jumps to the function.
* Opcode: 0x1A

## syscall
Calls a native C or C++ function in the script's function table using a single operand as a special index. Takes a secondary operand as the number of arguments to push to the function.
* Opcode: 0x1B

## ret
Returns from a function call frame, copies the base pointer to the stack pointer, pops data to the base pointer, then pops the return address to the instruction pointer.
* Opcode: 0x1C

## flt2dbl
converts a register or register-memory's float (32-bit) value to double (float 64-bit).
* Opcode: 0x1D

## dbl2flt
converts a register or register-memory's double (float 64-bit) to float (32-bit) value.
* Opcode: 0x1E

## int2flt
converts a register or register-memory's 64-bit integer value to float (32-bit) value.
* Opcode: 0x1F

## int2dbl
converts a register or register-memory's 64-bit integer value to double (float 64-bit).
* Opcode: 0x20

## nop
* if floating point opcodes are NOT enabled: Opcode: 0x1D
* if floating point opcodes are enabled: Opcode: 0x2C

![Tagha Opcode Encoding](https://img00.deviantart.net/8040/i/2018/195/5/c/taghavm_opcode_encodings_by_assyrianic-dch8gfu.png)