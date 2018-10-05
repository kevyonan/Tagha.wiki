# Introduction
###### This page explains how each opcode functions, what arguments they take, and how many arguments. Some opcodes take 1 arguments, 2, more, or none at all. In this page, I'll be explaining each and every single opcode by specific category. Within each category, I will give further detail into the opcodes under that category.

**Note that this article is specifically written for compiler developers OR compiler backend developers.**

P.S.: *(**TOS**) is '_top of stack_'*

## Addressing Modes
Tagha has a small number of addressing modes. Addressing modes are very useful for expanding the usage of a single opcode across multiple iterations of data. The available addressing modes are:
* Immediate - interprets the data as an immediate, constant value.
* Register - interprets the data as a register ID and that the data to use is in the register.
* RegIndirect - interprets the data as a register ID and obtains a 4-byte signed integer as an offset, the register id is added with the offset and dereferenced as a pointer to retrieve the data.
* UseReg - used only in two-operand opcodes, asserts whether the first operand is a register or register memory.
* Byte - data is interpreted as a `char` aka `int8_t`
* TwoBytes - data is interpreted as a `short` aka `int16_t`
* FourBytes - data is interpreted as a `int` aka `int32_t`
* EightBytes - data is interpreted as a `long long` aka `int64_t`


## halt
Takes no arguments; marks the end of the instruction stream, and stops all execution of a script.
Realistically, every script should have `halt`.
* Opcode: 0x0

## push
Pushes an operand to the TOS which increments the stack by 8 bytes.
* Opcode: 0x01

Possible formats:
* `push register`
* `push immvalue`
* `push [size register + offset]`

## pop
Pops a value from the stack into a register or memory address. If the addressing mode is Immediate, the popped value is lost.
* Opcode: 0x02

Possible formats:
* `pop register`
* `pop [size register + offset]`

## lea
Depending on the addressing mode, will either load a global variable's address, a function's offset, or load a register-memory address without dereferencing.
* Opcode: 0x03

Possible formats:
* `lea register, globalvariable`
* `lea register, %funclabel`
* `lea register, [ (size) register + offset]`
register-memory size is **OPTIONAL** for LEA opcode.

## mov
Copies the value of the 2nd operand to the 1st operand which is either a Register or Register-Memory.
* Opcode: 0x04

Possible formats:
* `mov register, immvalue`
* `mov register, register`
* `mov register, [size register + offset]`
* `mov [size register + offset], immvalue`
* `mov [size register + offset], register`

## add
Adds the integer values of two operands.
* Opcode: 0x05
* Float Opcode: 0x23

Possible formats:
* `add(f) (size) register, immvalue` - size is only needed for floating-point version of opcode (addf)
* `add(f) (size) register, register` - size is only needed for floating-point version of opcode (addf)
* `add(f) register, [size register + offset]`
* `add(f) [size register + offset], immvalue`
* `add(f) [size register + offset], register`

## sub
Subtracts the integer values of two operands.
* Opcode: 0x06
* Float Opcode: 0x24

Possible formats:
* `sub(f) (size) register, immvalue` - size is only needed for floating-point version of opcode (subf)
* `sub(f) (size) register, register` - size is only needed for floating-point version of opcode (subf)
* `sub(f) register, [size register + offset]`
* `sub(f) [size register + offset], immvalue`
* `sub(f) [size register + offset], register`

## mul
Multiplies the integer values of two operands.
* Opcode: 0x07
* Float Opcode: 0x25

Possible formats:
* `mul(f) (size) register, immvalue` - size is only needed for floating-point version of opcode (mulf)
* `mul(f) (size) register, register` - size is only needed for floating-point version of opcode (mulf)
* `mul(f) register, [size register + offset]`
* `mul(f) [size register + offset], immvalue`
* `mul(f) [size register + offset], register`

## divi
Divides the integer values of two operands.
* Opcode: 0x08
* Float Opcode: 0x26

Possible formats:
* `div(i|f) (size) register, immvalue` - size is only needed for floating-point version of opcode (divf)
* `div(i|f) (size) register, register` - size is only needed for floating-point version of opcode (divf)
* `div(i|f) register, [size register + offset]`
* `div(i|f) [size register + offset], immvalue`
* `div(i|f) [size register + offset], register`

## mod
Modulos the integer values of two operands.
* Opcode: 0x09

Possible formats:
* `mod register, immvalue`
* `mod register, register`
* `mod register, [size register + offset]`
* `mod [size register + offset], immvalue`
* `mod [size register + offset], register`

## andb
Performs bitwise AND to the integer values of two operands.
* Opcode: 0xA

Possible formats:
* `andb register, immvalue`
* `andb register, register`
* `andb register, [size register + offset]`
* `andb [size register + offset], immvalue`
* `andb [size register + offset], register`

## orb
Performs bitwise OR to the integer values of two operands.
* Opcode: 0xB

Possible formats:
* `orb register, immvalue`
* `orb register, register`
* `orb register, [size register + offset]`
* `orb [size register + offset], immvalue`
* `orb [size register + offset], register`

## xorb
Performs bitwise XOR to the integer values of two operands.
* Opcode: 0xC

Possible formats:
* `xorb register, immvalue`
* `xorb register, register`
* `xorb register, [size register + offset]`
* `xorb [size register + offset], immvalue`
* `xorb [size register + offset], register`

## notb
Performs bitwise NOT to an integer value of an operand.
* Opcode: 0xD

Possible formats:
* `notb register`
* `notb [size register + offset]`

## shl
Performs Left bit shift to the integer values of two operands.
* Opcode: 0xE

Possible formats:
* `shl register, immvalue`
* `shl register, register`
* `shl register, [size register + offset]`
* `shl [size register + offset], immvalue`
* `shl [size register + offset], register`

## shr
Performs Right bit shift to the integer values of two operands.
* Opcode: 0xF

Possible formats:
* `shr register, immvalue`
* `shr register, register`
* `shr register, [size register + offset]`
* `shr [size register + offset], immvalue`
* `shr [size register + offset], register`

## inc
Increments the integer value of an operand.
* Opcode: 0x10
* Float Opcode: 0x27

Possible formats:
* `inc(f) (size) register` - size is only needed for floating-point version of opcode (incf)
* `inc(f) [size register + offset]`

## dec
Decrements the integer value of an operand.
* Opcode: 0x11
* Float Opcode: 0x28

Possible formats:
* `dec(f) (size) register` - size is only needed for floating-point version of opcode (decf)
* `dec(f) [size register + offset]`

## neg
Negates the integer value of an operand.
* Opcode: 0x12
* Float Opcode: 0x29

Possible formats:
* `neg(f) (size) register` - size is only needed for floating-point version of opcode (negf)
* `neg(f) [size register + offset]`

## (i/u)lt
Comparison of whether the 1st operand is less than the 2nd operand. Sets the condition flag to true or false accordingly.
* Signed Opcode: 0x13
* Unsigned Opcode: 0x14
* Float Opcode: 0x2A

Possible formats:
* `(i/u)lt(f) (size) register, immvalue` - size is only needed for floating-point version of opcode (ltf)
* `(i/u)lt(f) (size) register, register` - size is only needed for floating-point version of opcode (ltf)
* `(i/u)lt(f) register, [size register + offset]`
* `(i/u)lt(f) [size register + offset], immvalue`
* `(i/u)lt(f) [size register + offset], register`

## gt
Comparison of whether the 1st operand is greater than the 2nd operand. Sets the condition flag to true or false accordingly.
* Signed Opcode: 0x15
* Unsigned Opcode: 0x16
* Float Opcode: 0x2B

Possible formats:
* `(i/u)gt(f) (size) register, immvalue` - size is only needed for floating-point version of opcode (gtf)
* `(i/u)gt(f) (size) register, register` - size is only needed for floating-point version of opcode (gtf)
* `(i/u)gt(f) register, [size register + offset]`
* `(i/u)gt(f) [size register + offset], immvalue`
* `(i/u)gt(f) [size register + offset], register`

## cmp
Comparison of whether the 1st operand is equal to the 2nd operand. Sets the condition flag to true or false accordingly.
* Opcode: 0x17
* Float Opcode: 0x2C

Possible formats:
* `cmp(f) (size) register, immvalue` - size is only needed for floating-point version of opcode (cmpf)
* `cmp(f) (size) register, register` - size is only needed for floating-point version of opcode (cmpf)
* `cmp(f) register, [size register + offset]`
* `cmp(f) [size register + offset], immvalue`
* `cmp(f) [size register + offset], register`

## neq
Comparison of whether the 1st operand is not equal to the 2nd operand. Sets the condition flag to true or false accordingly.
* Opcode: 0x18
* Float Opcode: 0x2D

Possible formats:
* `neq(f) (size) register, immvalue` - size is only needed for floating-point version of opcode (cmpf)
* `neq(f) (size) register, register` - size is only needed for floating-point version of opcode (cmpf)
* `neq(f) register, [size register + offset]`
* `neq(f) [size register + offset], immvalue`
* `neq(f) [size register + offset], register`

## jmp
Jumps the instruction pointer to a different instruction using a signed 64-bit integer as an offset.
* Opcode: 0x19

Possible formats:
* `jmp .jmplabel`
* `jmp register`
* `jmp [size register + offset]`

## jz
Jumps the instruction pointer to a different instruction using a signed 64-bit integer as an offset IF the condition flag is False.
* Opcode: 0x1A

Possible formats:
* `jz .jmplabel`
* `jz register`
* `jz [size register + offset]`

## jnz
Jumps the instruction pointer to a different instruction using a signed 64-bit integer as an offset IF the condition flag is True.
* Opcode: 0x1B

Possible formats:
* `jnz .jmplabel`
* `jnz register`
* `jnz [size register + offset]`

## call
Calls a function in the script's function table using a single operand as a special index. Pushes the instruction pointer value to the stack, pushes the base pointer to the stack, copies the stack pointer to the base pointer, then jumps to the function.
* Opcode: 0x1C

Possible formats:
* `call %funclabel`
* `call register`
* `call [word register + offset]` - must be of size word as we're calling an address and tagha is 64-bit.

## syscall
Calls a native C or C++ function in the script's function table using a single operand as a special index. Takes a secondary operand as the number of arguments to push to the function.
* Opcode: 0x1D

Possible formats:
* `call %funclabel, numberofarguments` - label must be defined in a `$native` directive, see [the native directive tasm reference to do this](https://github.com/assyrianic/Tagha-Virtual-Machine/wiki/TASM-Assembly-Reference#native)
* `call register, numberofarguments`
* `call [word register + offset], numberofarguments` - must be of size word as we're calling an address and tagha is 64-bit.

## ret
Returns from a function call frame, copies the base pointer to the stack pointer, pops data to the base pointer, then pops the return address to the instruction pointer.
* Opcode: 0x1E

Possible formats:
* `ret`

## flt2dbl
converts a register's float (32-bit) value to double (float 64-bit).
* Opcode: 0x1F

Possible formats:
* `flt2dbl register`

## dbl2flt
converts a register's double (float 64-bit) to float (32-bit) value.
* Opcode: 0x20

Possible formats:
* `dbl2flt register`

## int2flt
converts a register or register-memory's 64-bit integer value to float (32-bit) value.
* Opcode: 0x22

Possible formats:
* `int2flt register`

## int2dbl
converts a register or register-memory's 64-bit integer value to double (float 64-bit).
* Opcode: 0x21

Possible formats:
* `int2dbl register`

## nop
* if floating point opcodes are NOT enabled: Opcode: 0x1F
* if floating point opcodes are enabled: Opcode: 0x2E

Possible formats:
* `nop`

![Tagha Opcode Encoding](https://pre00.deviantart.net/5bb5/th/pre/f/2018/278/a/e/taghavm_opcode_encodings_by_assyrianic-dch8gfu.png)