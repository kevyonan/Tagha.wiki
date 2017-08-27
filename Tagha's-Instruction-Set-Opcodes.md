# Introduction
###### This page explains how each opcode functions, what arguments they take, and how many arguments. Some opcodes take 1 arguments, 2, more, or none at all. In this page, I'll be explaining each and every single opcode by specific category. Within each category, I will give further detail into the opcodes under that category.

**Note that this article is specifically written for compiler developers OR compiler backend developers.**

P.S.: *(**TOS**) is '_top of stack_'*


Article 'Jump' Table ;)
* [push](https://github.com/assyrianic/Tagha-Virtual-Machine/wiki/Tagha's-Instruction-Set-Opcodes#push)
* [pop](https://github.com/assyrianic/Tagha-Virtual-Machine/wiki/Tagha's-Instruction-Set-Opcodes#pop)
* [wrt](https://github.com/assyrianic/Tagha-Virtual-Machine/wiki/Tagha's-Instruction-Set-Opcodes#wrt)
* [store](https://github.com/assyrianic/Tagha-Virtual-Machine/wiki/Tagha's-Instruction-Set-Opcodes#store)
* [store*a](https://github.com/assyrianic/Tagha-Virtual-Machine/wiki/Tagha's-Instruction-Set-Opcodes#storea)
* [storesp](https://github.com/assyrianic/Tagha-Virtual-Machine/wiki/Tagha's-Instruction-Set-Opcodes#storesp)
* [load](https://github.com/assyrianic/Tagha-Virtual-Machine/wiki/Tagha's-Instruction-Set-Opcodes#load)
* [load*a](https://github.com/assyrianic/Tagha-Virtual-Machine/wiki/Tagha's-Instruction-Set-Opcodes#loada)
* [loadsp](https://github.com/assyrianic/Tagha-Virtual-Machine/wiki/Tagha's-Instruction-Set-Opcodes#loadsp)
* [copy](https://github.com/assyrianic/Tagha-Virtual-Machine/wiki/Tagha's-Instruction-Set-Opcodes#copy)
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
* [gt, geq](https://github.com/assyrianic/Tagha-Virtual-Machine/wiki/Tagha's-Instruction-Set-Opcodes#gt--geq)
* [lt, leq](https://github.com/assyrianic/Tagha-Virtual-Machine/wiki/Tagha's-Instruction-Set-Opcodes#lt--leq)
* [neq](https://github.com/assyrianic/Tagha-Virtual-Machine/wiki/Tagha's-Instruction-Set-Opcodes#neq)
* [jump codes](https://github.com/assyrianic/Tagha-Virtual-Machine/wiki/Tagha's-Instruction-Set-Opcodes#jumps)
* [call](https://github.com/assyrianic/Tagha-Virtual-Machine/wiki/Tagha's-Instruction-Set-Opcodes#call)
* [ret](https://github.com/assyrianic/Tagha-Virtual-Machine/wiki/Tagha's-Instruction-Set-Opcodes#ret)
* [reset](https://github.com/assyrianic/Tagha-Virtual-Machine/wiki/Tagha's-Instruction-Set-Opcodes#reset)
* [mmx](https://github.com/assyrianic/Tagha-Virtual-Machine/wiki/Tagha's-Instruction-Set-Opcodes#mmxsimd-opcodes)
* [nop](https://github.com/assyrianic/Tagha-Virtual-Machine/wiki/Tagha's-Instruction-Set-Opcodes#nop)

## Halt
Info: Takes no arguments; marks the end of the instruction stream, and stops all execution of a script.
* halt - see Info.
### Notes:
Realistically, every script should have `halt`.

## Push
Info: Pushes an immediate or certain value to the TOS.
### push opcodes
* pushq - pushes an 8-byte immediate value to TOS.
* pushl - pushes a 4-byte immediate value to TOS.
* pushs - pushes a 2-byte immediate value to TOS.
* pushb - pushes a single byte immediate value to TOS.
* pushsp - pushes the current stack pointer value, as a 4-byte value, to TOS.
* puship - pushes the current instruction pointer value, as a 4-byte value, to TOS.
* pushbp - pushes the current frame/base pointer value, as a 4-byte value, to TOS.
* pushspadd - pops a 4-byte int, adds it with the value of the stack pointer, and pushes result to TOS.
* pushspsub - pops a 4-byte int, subtracts it with the value of the stack pointer, and pushes result to TOS.
* pushbpadd - pops a 4-byte int, adds it with the value of the base pointer, and pushes result to TOS.
* pushbpsub - pops a 4-byte int, subtracts it with the value of the base pointer, and pushes result to TOS.
* pushnataddr - gets a 4-byte immediate value as a native table index then pushes the function pointer of the native to the stack as an 8-byte value.

### Notes:
Immediate push values are a staple in any stack-based virtual machine instruction set. pushsp* and pushbp* are both useful for retrieving deep stack values. pushbpadd and pushbpsub are invaluable for retrieving function argument values. `pushnataddr` will raise an exception if the native table index is out of bounds OR if the function pointer to the native is NULL (native wasn't registered).

## Pop
Info: Reduces the stack pointer by a certain number of bytes or pops a value to one of the VM pointers/indices.
### pop opcodes
* popq - reduces stack pointer by 8 bytes.
* popl - reduces stack pointer by 4 bytes.
* pops - reduces stack pointer by 2 bytes.
* popb - reduces stack pointer by 1 byte.
* popsp - pops 4-byte value from the stack and sets the stack pointer to that value.
* popip - pops 4-byte value from the stack and sets the instruction pointer to that value, this WILL cause a jump.
* popbp - pops 4-byte value from the stack and sets the base pointer to that value.

## Wrt
Info: Writes an immediate value to a specific memory address
### wrt opcodes
* wrtq - gets a 4-byte immediate value as a memory address and writes another 8-byte immediate value into the address.
* wrtl - gets a 4-byte immediate value as a memory address and writes another 4-byte immediate value into the address.
* wrts - gets a 4-byte immediate value as a memory address and writes another 2-byte immediate value into the address.
* wrtb - gets a 4-byte immediate value as a memory address and writes another immediate byte value into the address.
* wrtnataddr - gets a 4-byte immediate value as a native table index, gets another 4-byte immediate value as a memory address and writes the native function pointer as an 8-byte value to that memory address.
### Notes:
Remember to put the values as little endian.
Example usage: `wrtl,   0,0,0,4,    0,0,0,5,` - directly rights the value of '5' as a 4-byte integer in address 0x4.`wrtnataddr` will raise an exception if the native table index is out of bounds OR if the function pointer to the native is NULL (native wasn't registered).


## Store
Info: Pops a specific value from TOS to global memory.
### store opcodes
* storeq - gets a 4-byte immediate value as memory address and pops 8 bytes off the TOS into the memory address.
* storel - gets a 4-byte immediate value as memory address and pops 4 bytes off the TOS into the memory address.
* stores - gets a 4-byte immediate value as memory address and pops 2 bytes off the TOS into the memory address.
* storeb - gets a 4-byte immediate value as memory address and pops a byte off the TOS into the memory address.

## Store*a
Info: Similar to Store but pops a 4-byte int as a memory address instead of using a 4-byte immediate value.
### store*a opcodes
* storeqa - pops a 4-byte immediate value as memory address from TOS and pops 8 bytes off the TOS into the memory address.
* storela - pops a 4-byte immediate value as memory address from TOS and pops 4 bytes off the TOS into the memory address.
* storesa - pops a 4-byte immediate value as memory address from TOS and pops 2 bytes off the TOS into the memory address.
* storeba - pops a 4-byte immediate value as memory address from TOS and pops a byte off the TOS into the memory address.
### Notes:
These opcodes are **required** to create C's pointer construct for global variables.

## Storesp
Info: Also similar to Store, instead of popping values into a global memory address, Storesp opcodes pop specific values into a part of the stack, acting like memory!
### storesp opcodes
* storespq - pops a 4-byte integer from TOS as a stack address and pops another 8-bytes from TOS into the stack address.
* storespl - pops a 4-byte integer from TOS as a stack address and pops another 4-bytes from TOS into the stack address.
* storesps - pops a 4-byte integer from TOS as a stack address and pops another 2-bytes from TOS into the stack address.
* storespb - pops a 4-byte integer from TOS as a stack address and pops another byte from TOS into the stack address.
### Notes:
These opcodes are **required** to create C's pointer construct for local variables.

## Load
Info: Retrieves data from global memory and pushes it to the stack.
### load opcodes
* loadq - gets a 4-byte immediate value as a memory address and pushes 8-bytes of data from that address to the stack.
* loadl - gets a 4-byte immediate value as a memory address and pushes 4-bytes of data from that address to the stack.
* loads - gets a 4-byte immediate value as a memory address and pushes 2-bytes of data from that address to the stack.
* loadb - gets a 4-byte immediate value as a memory address and pushes a byte of data from that address to the stack.

## Load*a
Info: like Load but uses a popped 4-byte value as an address instead of an immediate value.
### load*a opcodes
* loadqa - pops a 4-byte value from TOS as a memory address and pushes 8-bytes of data from that address to the stack.
* loadla - gets a 4-byte value from TOS as a memory address and pushes 4-bytes of data from that address to the stack.
* loadsa - gets a 4-byte value from TOS as a memory address and pushes 2-bytes of data from that address to the stack.
* loadba - gets a 4-byte value from TOS as a memory address and pushes a byte of data from that address to the stack.
### Notes:
These opcodes are **required** to create C's pointer construct for global variables. Namely to support the dereferencing operation.

## Loadsp
Info: Also similar to load but retrieves a value from the stack and pushes that to TOS.
### loadsp opcodes
* loadspq - pops a 4-byte value from TOS as a memory address and copies 8-bytes of data from that stack address to the TOS.
* loadspl - pops a 4-byte value from TOS as a memory address and copies 4-bytes of data from that stack address to the TOS.
* loadspb - pops a 4-byte value from TOS as a memory address and copies 2-bytes of data from that stack address to the TOS.
* loadsps - pops a 4-byte value from TOS as a memory address and copies a byte of data from that stack address to the TOS.
### Notes:
These opcodes are helpful for loading function arguments/parameters after creating a new stack frame.

## Copy
Info: makes a copy of a certain size of the TOS.
### copy opcodes
* copyq - peeks at 8-bytes of TOS, copies that data, and pushes that as new TOS.
* copyl - peeks at 4-bytes of TOS, copies that data, and pushes that as new TOS.
* copyq - peeks at 2-bytes of TOS, copies that data, and pushes that as new TOS.
* copyq - peeks at a byte of TOS, copies that data, and pushes that as new TOS.

## Add
Info: arithmetic op that pops two values and pushes the addition result back to the stack.
### add opcodes
* addq - pops two values as signed 8-byte ints, adds them, then pushes addition results to TOS.
* uaddq - pops two values as unsigned 8-byte ints, adds them, then pushes addition results to TOS.
* addl - pops two values as signed 4-byte ints, adds them, then pushes addition results to TOS.
* uaddl - pops two values as unsigned 4-byte ints, adds them, then pushes addition results to TOS.
* addf - pops two values as 4-byte floating point, adds them, then pushes addition results to TOS.
* addf64 - pops two values as 8-byte floating point, adds them, then pushes addition results to TOS.

## Sub
Info: arithmetic op that pops two values and pushes the subtraction result back to the stack.
### sub opcodes
* subq - pops two values as signed 8-byte ints, subtracts them, then pushes addition results to TOS.
* usubq - pops two values as unsigned 8-byte ints, subtracts them, then pushes addition results to TOS.
* subl - pops two values as signed 4-byte ints, subtracts them, then pushes addition results to TOS.
* usubl - pops two values as unsigned 4-byte ints, subtracts them, then pushes addition results to TOS.
* subf - pops two values as 4-byte floating point, subtracts them, then pushes addition results to TOS.
* subf64 - pops two values as 8-byte floating point, subtracts them, then pushes addition results to TOS.

## Mul
Info: arithmetic op that pops two values and pushes the multiplication result back to the stack.
### mul opcodes
* mulq - pops two values as signed 8-byte ints, mults them, then pushes addition results to TOS.
* umulq - pops two values as unsigned 8-byte ints, mults them, then pushes addition results to TOS.
* mull - pops two values as signed 4-byte ints, mults them, then pushes addition results to TOS.
* umull - pops two values as unsigned 4-byte ints, mults them, then pushes addition results to TOS.
* mulf - pops two values as 4-byte floating point, mults them, then pushes addition results to TOS.
* mulf64 - pops two values as 8-byte floating point, mults them, then pushes addition results to TOS.

## Div
Info: arithmetic op that pops two values and pushes the division result back to the stack.
### div opcodes
* divq - pops two values as signed 8-byte ints, divides them, then pushes addition results to TOS.
* udivq - pops two values as unsigned 8-byte ints, divides them, then pushes addition results to TOS.
* divl - pops two values as signed 4-byte ints, divides them, then pushes addition results to TOS.
* udivl - pops two values as unsigned 4-byte ints, divides them, then pushes addition results to TOS.
* divf - pops two values as 4-byte floating point, divides them, then pushes addition results to TOS.
* divf64 - pops two values as 8-byte floating point, divides them, then pushes addition results to TOS.
### Notes:
divide by 0 errors will be handled and stops execution of the script (for now at least).

## Mod
Info: arithmetic op that pops two values and pushes the modulo result back to the stack.
### mod opcodes
* modq - pops two values as signed 8-byte ints, modulos them, then pushes addition results to TOS.
* umodq - pops two values as unsigned 8-byte ints, modulos them, then pushes addition results to TOS.
* modl - pops two values as signed 4-byte ints, modulos them, then pushes addition results to TOS.
* umodl - pops two values as unsigned 4-byte ints, modulos them, then pushes addition results to TOS.
### Notes:
modulo by 0 errors will be handled and stops execution of the script (for now at least).

## Inc
Info: arithmetic op that pops a single value and pushes the increment result back to the stack.
### inc opcodes
* incq - pops a value as an unsigned 8-byte int, increments by 1, then pushes result to TOS.
* incl - pops a value as an unsigned 4-byte int, increments by 1, then pushes result to TOS.
* incf - pops a value as a 4-byte floating point, increments by 1, then pushes result to TOS.
* incf64 - pops a value as an 8-byte floating point, increments by 1, then pushes result to TOS.

## Dec
Info: arithmetic op that pops a single value and pushes the decrement result back to the stack.
### dec opcodes
* decq - pops a value as an unsigned 8-byte int, decrements by 1, then pushes result to TOS.
* decl - pops a value as an unsigned 4-byte int, decrements by 1, then pushes result to TOS.
* decf - pops a value as a 4-byte floating point, decrements by 1, then pushes result to TOS.
* decf64 - pops a value as an 8-byte floating point, decrements by 1, then pushes result to TOS.

## Neg
Info: arithmetic op that pops a single value and pushes the negated result back to the stack.
### neg opcodes
* negq - pops a value as a signed 8-byte int, is negated, then pushes result to TOS.
* negl - pops a value as a signed 4-byte int, is negated, then pushes result to TOS.
* negf - pops a value as a 4-byte floating point, is negated, then pushes result to TOS.
* negf64 - pops a value as an 8-byte floating point, is negated, then pushes result to TOS.

## And
Info: arithmetic op that pops two values and pushes the bitwise AND result back to the stack.
### and opcodes
* andq - pops two values as unsigned 8-byte ints, performs bitwise-AND on them, then pushes results to TOS.
* andl - pops two values as unsigned 4-byte ints, performs bitwise-AND on them, then pushes results to TOS.

## Or
Info: arithmetic op that pops two values and pushes the bitwise OR result back to the stack.
### or opcodes
* orq - pops two values as unsigned 8-byte ints, performs bitwise-OR on them, then pushes results to TOS.
* orl - pops two values as unsigned 4-byte ints, performs bitwise-OR on them, then pushes results to TOS.

## Xor
Info: arithmetic op that pops two values and pushes the bitwise XOR result back to the stack.
### xor opcodes
* xorq - pops two values as unsigned 8-byte ints, performs bitwise-XOR on them, then pushes results to TOS.
* xorl - pops two values as unsigned 4-byte ints, performs bitwise-XOR on them, then pushes results to TOS.

## Shl
Info: arithmetic op that pops two values and pushes the Leftward Bit Shift result back to the stack.
### shl opcodes
* shlq - pops two values as unsigned 8-byte ints, Bit Shifts them to the left, then pushes results to TOS.
* shll - pops two values as unsigned 4-byte ints, Bit Shifts them to the left, then pushes results to TOS.

## Shr
Info: arithmetic op that pops two values and pushes the Rightward Bit Shift result back to the stack.
### shr opcodes
* shrq - pops two values as unsigned 8-byte ints, Bit Shifts them to the right, then pushes results to TOS.
* shrl - pops two values as unsigned 4-byte ints, Bit Shifts them to the right, then pushes results to TOS.

## Not
Info: arithmetic op that pops a value and pushes the bitwise-NOT result back to the stack.
### not opcodes
* notq - pops a value as an unsigned 8-byte int, performs bitwise-NOT, then pushes results to TOS.
* notl - pops a value as an unsigned 4-byte int, performs bitwise-NOT, then pushes results to TOS.

## Gt + Geq
Info: comparison op that pops two values and pushes the result of a greater (equal) than as a 4-byte int to TOS.
### gt opcodes
* gtq - pops two values as signed 8-byte ints, compares greater than, then pushes results to TOS.
* ugtq - pops two values as unsigned 8-byte ints, compares greater than, then pushes results to TOS.
* gtl - pops two values as signed 4-byte ints, compares greater than, then pushes results to TOS.
* ugtl - pops two values as unsigned 4-byte ints, compares greater than, then pushes results to TOS.
* gtf - pops two values as 4-byte floating point, compares greater than, then pushes results to TOS.
* gtf64 - pops two values as 8-byte floating point, compares greater than, then pushes results to TOS.
### geq opcodes
* geqq - pops two values as signed 8-byte ints, compares greater equal than, then pushes results to TOS.
* ugeqq - pops two values as unsigned 8-byte ints, compares greater equal than, then pushes results to TOS.
* geql - pops two values as signed 4-byte ints, compares greater equal than, then pushes results to TOS.
* ugeql - pops two values as unsigned 4-byte ints, compares greater equal than, then pushes results to TOS.
* geqf - pops two values as 4-byte floating point, compares greater equal than, then pushes results to TOS.
* geqf64 - pops two values as 8-byte floating point, compares greater equal than, then pushes results to TOS.

## Lt + Leq
Info: comparison op that pops two values and pushes the result of a Less (equal) than as a 4-byte int to TOS.
### lt opcodes
* ltq - pops two values as signed 8-byte ints, compares less than, then pushes results to TOS.
* ultq - pops two values as unsigned 8-byte ints, compares less than, then pushes results to TOS.
* ltl - pops two values as signed 4-byte ints, compares less than, then pushes results to TOS.
* ultl - pops two values as unsigned 4-byte ints, compares less than, then pushes results to TOS.
* ltf - pops two values as 4-byte floating point, compares less than, then pushes results to TOS.
* ltf64 - pops two values as 8-byte floating point, compares less than, then pushes results to TOS.
### leq opcodes
* leqq - pops two values as signed 8-byte ints, compares less equal than, then pushes results to TOS.
* uleqq - pops two values as unsigned 8-byte ints, compares less equal than, then pushes results to TOS.
* leql - pops two values as signed 4-byte ints, compares less equal than, then pushes results to TOS.
* uleql - pops two values as unsigned 4-byte ints, compares less equal than, then pushes results to TOS.
* leqf - pops two values as 4-byte floating point, compares less equal than, then pushes results to TOS.
* leqf64 - pops two values as 8-byte floating point, compares less equal than, then pushes results to TOS.

## Neq
Info: comparison op that pops two values and pushes the result of a Not Equal op as a 4-byte int to TOS.
### neq opcodes
* neqq - pops two values as signed 8-byte ints, compares not equal, then pushes results to TOS.
* uneqq - pops two values as unsigned 8-byte ints, compares not equal, then pushes results to TOS.
* neql - pops two values as signed 4-byte ints, compares not equal, then pushes results to TOS.
* uneql - pops two values as unsigned 4-byte ints, compares not equal, then pushes results to TOS.
* neqf - pops two values as 4-byte floating point, compares not equal, then pushes results to TOS.
* neqf64 - pops two values as 8-byte floating point, compares not equal, then pushes results to TOS.

## Jumps
Info: conditional and unconditional jump ops that help control program flow.
### j opcodes
* jmp - gets an immediate 4-byte value as a jump address and sets the instruction pointer to that jump address.
* jzq - gets an immediate 4-byte value as a jump address, peeks at the first 8-bytes of the TOS, jumps to the jump address if the peeked 8-byte data is 0.
* jnzq - gets an immediate 4-byte value as a jump address, peeks at the first 8-bytes of the TOS, jumps to the jump address if the peeked 8-byte data is not 0.
* jzl - gets an immediate 4-byte value as a jump address, peeks at the first 4-bytes of the TOS, jumps to the jump address if the peeked 4-byte data is 0.
* jnzl - gets an immediate 4-byte value as a jump address, peeks at the first 4-bytes of the TOS, jumps to the jump address if the peeked 4-byte data is not 0.
### Notes:
obviously, these jump opcodes are a requirement for control flow constructs like if-statements, switches, and loops.

## Call
Info: to support subroutines, saves the instruction pointer and the value of the base pointer, then jumps to a code address. To stay in line with C, call opcodes assume all function arguments are on the stack (called cdecl convention).
### call opcodes
* call - gets an immediate 4-byte value as a jump address, pushes the value of the instruction pointer+1 AND the value of the base pointer to the stack, sets the base pointer to the current value of the stack pointer, then does a jump to the code address.
* calls - same as `call` but instead of getting an immediate 4-byte value, we pop 4-bytes from the stack as a jump address, otherwise the same.
* calla - same as `calls` but gets an immediate 4-byte value as a memory address and retrieves the jump address from global memory.
* callnat - calls a C function from the host application. gets an immediate 4-byte value to search the native map for the specific function pointer to execute, gets another 4-byte immediate as the number of bytes of the total function arguments, then another 4-bytes as the amount of arguments given.
* callnats - same as `callnat` but pops (see [pushnataddr](https://github.com/assyrianic/Tagha-Virtual-Machine/wiki/Tagha's-Instruction-Set-Opcodes#push-opcodes)) a native's function pointer address as an 8-byte value from the stack instead of using a 4-byte immediate.
* callnata - same as `callnats` but gets an immediate 4-byte value as a memory address to retrieve the native function pointer address. To use this, you first need to write a native's func pointer to memory (see [wrtnataddr](https://github.com/assyrianic/Tagha-Virtual-Machine/wiki/Tagha's-Instruction-Set-Opcodes#wrt-opcodes))
### Notes:
These opcodes are **REQUIRED** to implement, not just functions, but function pointers as well!

## Ret
Info: the antithesis to a call opcode, ret returns back to the original instruction address and cleans up the stack frame, restoring the stack and base pointer.
* ret - sets the stack pointer to the value of the base pointer (`mov esp, ebp`), pops a 4-byte value to the base pointer (`pop ebp`), then pops the return instruction address to the instruction pointer.
* retx - same as `ret` but gets an immediate 4-byte value as the number of bytes to pop from the stack before cleaning stack frame; once the stack frame has been cleaned up, the popped data is then pushed back.
### Notes:
`retx` is necessary to support returning data for functions. Since the immediate value that `retx` uses is 4 bytes, you can theoretically make a function return 4GB of data lol.

## Reset
Info: zeroes out the global memory, stack, stack pointer, and base pointer. Useful in the event your script has a problem. Takes no arguments, just use as `reset` and you're set!

## MMX/SIMD OpCodes
Info: to aid in processing math and data in a faster way than pushing and popping constantly, I thought idea of SIMD opcodes would help in speeding up certain operations and reducing the amount of code. The SIMD opcodes uses 8-byte sizes for the operations, this ensures that the data needs to be a larger size. If you're confused on how these opcodes work, you can check out the mmx opcode code or google about SIMD operations.

### mmx add opcodes
* mmxaddl - pops two 8-byte values and adds them as four signed 4-byte ints.
* mmxuaddl - pops two 8-byte values and adds them as four unsigned 4-byte ints.
* mmxaddf - pops two 8-byte values and adds them as four 4-byte floating points.
* mmxadds - pops two 8-byte values and adds them as eight signed 2-byte ints.
* mmxuadds - pops two 8-byte values and adds them as eight unsigned 2-byte ints.
* mmxaddb - pops two 8-byte values and adds them as sixteen signed bytes.
* mmxuaddb - pops two 8-byte values and adds them as sixteen unsigned bytes.

### mmx sub opcodes
* mmxsubl - pops two 8-byte values and subtracts them as four signed 4-byte ints.
* mmxusubl - pops two 8-byte values and subtracts them as four unsigned 4-byte ints.
* mmxsubf - pops two 8-byte values and subtracts them as four 4-byte floating points.
* mmxsubs - pops two 8-byte values and subtracts them as eight signed 2-byte ints.
* mmxusubs - pops two 8-byte values and subtracts them as eight unsigned 2-byte ints.
* mmxsubb - pops two 8-byte values and subtracts them as sixteen signed bytes.
* mmxusubb - pops two 8-byte values and subtracts them as sixteen unsigned bytes.

### mmx mul opcodes
* mmxmull - pops two 8-byte values and multiplies them as four signed 4-byte ints.
* mmxumull - pops two 8-byte values and multiplies them as four unsigned 4-byte ints.
* mmxmulf - pops two 8-byte values and multiplies them as four 4-byte floating points.
* mmxmuls - pops two 8-byte values and multiplies them as eight signed 2-byte ints.
* mmxumuls - pops two 8-byte values and multiplies them as eight unsigned 2-byte ints.
* mmxmulb - pops two 8-byte values and multiplies them as sixteen signed bytes.
* mmxumulb - pops two 8-byte values and multiplies them as sixteen unsigned bytes.

### mmx div opcodes
* mmxdivl - pops two 8-byte values and divides them as four signed 4-byte ints.
* mmxudivl - pops two 8-byte values and divides them as four unsigned 4-byte ints.
* mmxdivf - pops two 8-byte values and divides them as four 4-byte floating points.
* mmxdivs - pops two 8-byte values and divides them as eight signed 2-byte ints.
* mmxudivs - pops two 8-byte values and divides them as eight unsigned 2-byte ints.
* mmxdivb - pops two 8-byte values and divides them as sixteen signed bytes.
* mmxudivb - pops two 8-byte values and divides them as sixteen unsigned bytes.
### Notes:
If even ONE value is divided as 0, the whole operation will be handled and halts execution of the script, see the "div opcodes" or "mod opcodes".

### mmx mod opcodes
* mmxmodl - pops two 8-byte values and modulos them as four signed 4-byte ints.
* mmxumodl - pops two 8-byte values and modulos them as four unsigned 4-byte ints.
* mmxmods - pops two 8-byte values and modulos them as eight signed 2-byte ints.
* mmxumods - pops two 8-byte values and modulos them as eight unsigned 2-byte ints.
* mmxmodb - pops two 8-byte values and modulos them as sixteen signed bytes.
* mmxumodb - pops two 8-byte values and modulos them as sixteen unsigned bytes.
### Notes:
If even ONE value is divided as 0, the whole operation will be handled and halts execution of the script, see the [div](https://github.com/assyrianic/Tagha-Virtual-Machine/wiki/Tagha's-Instruction-Set-Opcodes#div-opcodes) or [mod](https://github.com/assyrianic/Tagha-Virtual-Machine/wiki/Tagha's-Instruction-Set-Opcodes#mod-opcodes) opcodes.

### mmx and, or, and xor opcodes
* mmxandl - pops two 8-byte values and performs bitwise-AND on them as four unsigned 4-byte ints.
* mmxands - pops two 8-byte values and performs bitwise-AND on them as eight unsigned 2-byte ints.
* mmxandb - pops two 8-byte values and performs bitwise-AND on them as sixteen unsigned bytes.
* mmxorl - pops two 8-byte values and performs bitwise-OR on them as four unsigned 4-byte ints.
* mmxors - pops two 8-byte values and performs bitwise-OR on them as eight unsigned 2-byte ints.
* mmxorb - pops two 8-byte values and performs bitwise-OR on them as sixteen unsigned bytes.
* mmxxorl - pops two 8-byte values and performs bitwise-XOR on them as four unsigned 4-byte ints.
* mmxxors - pops two 8-byte values and performs bitwise-XOR on them as eight unsigned 2-byte ints.
* mmxxorb - pops two 8-byte values and performs bitwise-XOR on them as sixteen unsigned bytes.

### mmx shr and shl opcodes
* mmxshll - pops two 8-byte values and performs Left Bit Shift on them as four unsigned 4-byte ints.
* mmxshls - pops two 8-byte values and performs Left Bit Shift on them as eight unsigned 2-byte ints.
* mmxshlb - pops two 8-byte values and performs Left Bit Shift on them as sixteen unsigned bytes.
* mmxshrl - pops two 8-byte values and performs Right Bit Shift on them as four unsigned 4-byte ints.
* mmxshrs - pops two 8-byte values and performs Right Bit Shift on them as eight unsigned 2-byte ints.
* mmxshrb - pops two 8-byte values and performs Right Bit ShiftR on them as sixteen unsigned bytes.

### mmx unary opcodes
* mmxnotl - pops an 8-byte value and performs bitwise-NOT on it as two unsigned 4-byte ints.
* mmxnots - pops an 8-byte value and performs bitwise-NOT on it as four unsigned 2-byte ints.
* mmxnotb - pops an 8-byte value and performs bitwise-NOT on it as eight unsigned bytes.
* mmxincl - pops an 8-byte value and individually increments it as two unsigned 4-byte ints.
* mmxincf - pops an 8-byte value and individually increments it as two 4-byte floating points.
* mmxincs - pops an 8-byte value and individually increments it as four unsigned 2-byte ints.
* mmxincb - pops an 8-byte value and individually increments it as eight unsigned bytes.
* mmxdecl - pops an 8-byte value and individually decrements it as two unsigned 4-byte ints.
* mmxdecf - pops an 8-byte value and individually decrements it as two 4-byte floating points.
* mmxdecs - pops an 8-byte value and individually decrements it as four unsigned 2-byte ints.
* mmxdecb - pops an 8-byte value and individually decrements it as eight unsigned bytes.
* mmxnegl - pops an 8-byte value and negates it as two unsigned 4-byte ints.
* mmxnegf - pops an 8-byte value and negates it as two 4-byte floating points.
* mmxnegs - pops an 8-byte value and negates it as four unsigned 2-byte ints.
* mmxnegb - pops an 8-byte value and negates it as eight unsigned bytes.

## Nop
Info: self explanatory, does absolutely nothing and just increments the instruction pointer
* nop - see Info.