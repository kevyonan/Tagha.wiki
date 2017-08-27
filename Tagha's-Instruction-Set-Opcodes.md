# Introduction
###### This page explains how each opcode functions, what arguments they take, and how many arguments. Some opcodes take 1 arguments, 2, more, or none at all. In this page, I'll be giving the name and the hexadecimal opcode. *(**TOS**) is '_top of stack_'*

## Halt
**0x0**: Takes no arguments; marks the end of the instruction stream, and stops all execution of a script.
### Notes:
Realistically, every script should have `halt`.

## Push
Info: Pushes an immediate or certain value to the TOS.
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
Info: Reduces the stack pointer by a certain number of bytes or pops a value to one of the VM pointers/indices.
### pop opcodes
* popq - **0xc** - reduces stack pointer by 8 bytes.
* popl - **0xd** - reduces stack pointer by 4 bytes.
* pops - **0xe** - reduces stack pointer by 2 bytes.
* popb - **0xf** - reduces stack pointer by 1 byte.
* popsp - **0x10** - pops 4-byte value from the stack and sets the stack pointer to that value.
* popip - **0x11** - pops 4-byte value from the stack and sets the instruction pointer to that value.
* popbp - **0x12** - pops 4-byte value from the stack and sets the base pointer to that value.

## Wrt
Info: Writes an immediate value to a specific memory address
### wrt opcodes
* wrtq - **0x13** - gets a 4-byte immediate value as a memory address and writes another 8-byte immediate value into the address.
* wrtl - **0x14** - gets a 4-byte immediate value as a memory address and writes another 4-byte immediate value into the address.
* wrts - **0x15** - gets a 4-byte immediate value as a memory address and writes another 2-byte immediate value into the address.
* wrtb - **0x16** - gets a 4-byte immediate value as a memory address and writes another immediate byte value into the address.
### Notes:
Remember to put the values as little endian.
Example usage: `wrtl,   0,0,0,4,    0,0,0,5,` - directly rights the value of '5' as a 4-byte integer in address 0x4.

## Store
Info: Pops a specific value from TOS to global memory.
### store opcodes
* storeq - **0x17** - gets a 4-byte immediate value as memory address and pops 8 bytes off the TOS into the memory address.
* storel - **0x18** - gets a 4-byte immediate value as memory address and pops 4 bytes off the TOS into the memory address.
* stores - **0x19** - gets a 4-byte immediate value as memory address and pops 2 bytes off the TOS into the memory address.
* storeb - **0x1a** - gets a 4-byte immediate value as memory address and pops a byte off the TOS into the memory address.

## Store*a
Info: Similar to Store but pops a 4-byte int as a memory address instead of using a 4-byte immediate value.
### store*a opcodes
* storeqa - **0x1b** - pops a 4-byte immediate value as memory address from TOS and pops 8 bytes off the TOS into the memory address.
* storela - **0x1c** - pops a 4-byte immediate value as memory address from TOS and pops 4 bytes off the TOS into the memory address.
* storesa - **0x1d** - pops a 4-byte immediate value as memory address from TOS and pops 2 bytes off the TOS into the memory address.
* storeba - **0x1e** - pops a 4-byte immediate value as memory address from TOS and pops a byte off the TOS into the memory address.
### Notes:
These opcodes are **required** to create C's pointer construct for global variables.

## Storesp
Info: Also similar to Store, instead of popping values into a global memory address, Storesp opcodes pop specific values into a part of the stack, acting like memory!
### storesp opcodes
* storespq - **0x1f** - pops a 4-byte integer from TOS as a stack address and pops another 8-bytes from TOS into the stack address.
* storespl - **0x20** - pops a 4-byte integer from TOS as a stack address and pops another 4-bytes from TOS into the stack address.
* storesps - **0x21** - pops a 4-byte integer from TOS as a stack address and pops another 2-bytes from TOS into the stack address.
* storespb - **0x22** - pops a 4-byte integer from TOS as a stack address and pops another byte from TOS into the stack address.
### Notes:
These opcodes are **required** to create C's pointer construct for local variables.

## Load
Info: Retrieves data from global memory and pushes it to the stack.
### load opcodes
* loadq - **0x23** - gets a 4-byte immediate value as a memory address and pushes 8-bytes of data from that address to the stack.
* loadl - **0x24** - gets a 4-byte immediate value as a memory address and pushes 4-bytes of data from that address to the stack.
* loads - **0x25** - gets a 4-byte immediate value as a memory address and pushes 2-bytes of data from that address to the stack.
* loadb - **0x26** - gets a 4-byte immediate value as a memory address and pushes a byte of data from that address to the stack.

## Load*a
Info: like Load but uses a popped 4-byte value as an address instead of an immediate value.
### load*a opcodes
* loadqa - **0x27** - pops a 4-byte value from TOS as a memory address and pushes 8-bytes of data from that address to the stack.
* loadla - **0x28** - gets a 4-byte value from TOS as a memory address and pushes 4-bytes of data from that address to the stack.
* loadsa - **0x29** - gets a 4-byte value from TOS as a memory address and pushes 2-bytes of data from that address to the stack.
* loadba - **0x2a** - gets a 4-byte value from TOS as a memory address and pushes a byte of data from that address to the stack.
### Notes:
These opcodes are **required** to create C's pointer construct for global variables. Namely to support the dereferencing operation.

## Loadsp
Info: Also similar to load but retrieves a value from the stack and pushes that to TOS.
### loadsp opcodes
* loadspq - **0x2b** - pops a 4-byte value from TOS as a memory address and copies 8-bytes of data from that stack address to the TOS.
* loadspl - **0x2c** - pops a 4-byte value from TOS as a memory address and copies 4-bytes of data from that stack address to the TOS.
* loadspb - **0x2d** - pops a 4-byte value from TOS as a memory address and copies 2-bytes of data from that stack address to the TOS.
* loadsps - **0x2e** - pops a 4-byte value from TOS as a memory address and copies a byte of data from that stack address to the TOS.
### Notes:
These opcodes are helpful for loading function arguments/parameters after creating a new stack frame.

## Copy
Info: makes a copy of a certain size of the TOS.
### copy opcodes
* copyq - **0x2f** - peeks at 8-bytes of TOS, copies that data, and pushes that as new TOS.
* copyl - **0x30** - peeks at 4-bytes of TOS, copies that data, and pushes that as new TOS.
* copyq - **0x31** - peeks at 2-bytes of TOS, copies that data, and pushes that as new TOS.
* copyq - **0x32** - peeks at a byte of TOS, copies that data, and pushes that as new TOS.

## Add
Info: arithmetic op that pops two values and pushes the addition result back to the stack.
### add opcodes
* addq - **0x33** - pops two values as signed 8-byte ints, adds them, then pushes addition results to TOS.
* uaddq - **0x34** - pops two values as unsigned 8-byte ints, adds them, then pushes addition results to TOS.
* addl - **0x35** - pops two values as signed 4-byte ints, adds them, then pushes addition results to TOS.
* uaddl - **0x36** - pops two values as unsigned 4-byte ints, adds them, then pushes addition results to TOS.
* addf - **0x37** - pops two values as 4-byte floating point, adds them, then pushes addition results to TOS.
* addf64 - **0x38** - pops two values as 8-byte floating point, adds them, then pushes addition results to TOS.

## Sub
Info: arithmetic op that pops two values and pushes the subtraction result back to the stack.
### sub opcodes
* subq - **0x39** - pops two values as signed 8-byte ints, subtracts them, then pushes addition results to TOS.
* usubq - **0x3a** - pops two values as unsigned 8-byte ints, subtracts them, then pushes addition results to TOS.
* subl - **0x3b** - pops two values as signed 4-byte ints, subtracts them, then pushes addition results to TOS.
* usubl - **0x3c** - pops two values as unsigned 4-byte ints, subtracts them, then pushes addition results to TOS.
* subf - **0x3d** - pops two values as 4-byte floating point, subtracts them, then pushes addition results to TOS.
* subf64 - **0x3e** - pops two values as 8-byte floating point, subtracts them, then pushes addition results to TOS.

## Mul
Info: arithmetic op that pops two values and pushes the multiplication result back to the stack.
### mul opcodes
* mulq - **0x3f** - pops two values as signed 8-byte ints, mults them, then pushes addition results to TOS.
* umulq - **0x40** - pops two values as unsigned 8-byte ints, mults them, then pushes addition results to TOS.
* mull - **0x41** - pops two values as signed 4-byte ints, mults them, then pushes addition results to TOS.
* umull - **0x42** - pops two values as unsigned 4-byte ints, mults them, then pushes addition results to TOS.
* mulf - **0x43** - pops two values as 4-byte floating point, mults them, then pushes addition results to TOS.
* mulf64 - **0x44** - pops two values as 8-byte floating point, mults them, then pushes addition results to TOS.