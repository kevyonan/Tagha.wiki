# Introduction
###### This page explains how each opcode functions, what arguments they take, and how many arguments. Some opcodes take 1 arguments, 2, more, or none at all. In this page, I'll be explaining each and every single opcode by specific category. Within each category, I will give further detail into the opcodes under that category.

**Note that this article is specifically written for compiler developers OR compiler backend developers.**

P.S.: *(**TOS**) is '_top of stack_'*


Article 'Jump' Table ;)
* [push](https://github.com/assyrianic/Tagha-Virtual-Machine/wiki/Tagha's-Instruction-Set-Opcodes#push)
* [pop](https://github.com/assyrianic/Tagha-Virtual-Machine/wiki/Tagha's-Instruction-Set-Opcodes#pop)
* [storesp](https://github.com/assyrianic/Tagha-Virtual-Machine/wiki/Tagha's-Instruction-Set-Opcodes#storesp)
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
* pushsp - pushes the current stack pointer value, as a 8-byte value, to TOS.
* puship - pushes the current instruction pointer value, as a 8-byte value, to TOS.
* pushbp - pushes the current frame/base pointer value, as a 8-byte value, to TOS.
* pushspadd - pops an 8-byte int, adds it with the value of the stack pointer, and pushes result to TOS.
* pushspsub - pops an 8-byte int, subtracts it with the value of the stack pointer, and pushes result to TOS.
* pushbpadd - pops an 8-byte int, adds it with the value of the base pointer, and pushes result to TOS.
* pushbpsub - pops an 8-byte int, subtracts it with the value of the base pointer, and pushes result to TOS.
* pushipadd - pops an 8-byte int, adds it with the value of the instruction pointer and pushes result to TOS.
* pushipsub - pops an 8-byte int, subtracts it with the value of the instruction pointer and pushes result to TOS.
* pushaddr - pops an 8-byte int as a stack index and pushes the address of the stack index to the TOS.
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
* popsp - pops 8-byte value from the stack and sets the stack pointer to that value.
* popip - pops 8-byte value from the stack and sets the instruction pointer to that value, this WILL cause a jump.
* popbp - pops 8-byte value from the stack and sets the base pointer to that value.

## Storesp
Info: Storesp opcodes pop specific values into a part of the stack, acting like memory!
### storesp opcodes
* storespq - pops an 8-byte integer from TOS as an address and pops another 8-bytes from TOS into the dereferenced address.
* storespl - pops an 8-byte integer from TOS as an address and pops another 4-bytes from TOS into the dereferenced address.
* storesps - pops an 8-byte integer from TOS as an address and pops another 2-bytes from TOS into the dereferenced address.
* storespb - pops an 8-byte integer from TOS as an address and pops another byte from TOS into the dereferenced address.
### Notes:
These opcodes are **required** to create C's pointer construct

## Loadsp
Info: Retrieves a value from any arbitrary area of the stack and pushes that value to TOS.
### loadsp opcodes
* loadspq - pops an 8-byte value from TOS as a memory address and copies 8-bytes of data from the dereferenced address to the TOS.
* loadspl - pops an 8-byte value from TOS as a memory address and copies 4-bytes of data from that dereferenced address to the TOS.
* loadsps - pops an 8-byte value from TOS as a memory address and copies 2-bytes of data from that dereferenced address to the TOS.
* loadspb - pops an 8-byte value from TOS as a memory address and copies a byte of data from that dereferenced address to the TOS.
### Notes:
These opcodes are helpful for loading function arguments/parameters after creating a new stack frame. required to use for C's pointer construct.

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
* jmp - gets an immediate 8-byte value as a jump address and sets the instruction pointer or **ip** to that jump address.
* jzq - gets an immediate 8-byte value as a jump address, peeks at the first 8-bytes of the TOS, sets **ip** to the jump address if the peeked 8-byte data is 0.
* jnzq - gets an immediate 8-byte value as a jump address, peeks at the first 8-bytes of the TOS, sets **ip** to the jump address if the peeked 8-byte data is not 0.
* jzl - gets an immediate 8-byte value as a jump address, peeks at the first 4-bytes of the TOS, sets **ip** to the jump address if the peeked 4-byte data is 0.
* jnzl - gets an immediate 8-byte value as a jump address, peeks at the first 4-bytes of the TOS, sets **ip** to the jump address if the peeked 4-byte data is not 0.
### Notes:
obviously, these jump opcodes are a requirement for control flow constructs like if-statements, switches, and loops.

## Call
Info: to support subroutines, saves the instruction pointer (IP) and the value of the base pointer, then jumps to an instruction address. To stay in line with C standards, call opcodes assume all function arguments are on the stack (cdecl convention).
### call opcodes
* call - gets an immediate 8-byte value as a jump address, pushes the value of the instruction pointer+1 AND the base pointer to the stack, sets the base pointer to the current value of the stack pointer, then sets IP to the instruction address.
* calls - same as `call` but instead of getting an immediate 8-byte value, we pop 8 bytes from the stack as the jump address, otherwise functions the same.
* callnat - calls a C or C++ function from the host application. gets an immediate 4-byte value to search the native map for the specific func pointer to execute, gets another 4-byte immediate as the number of bytes of the total function arguments, then another 4-bytes as the amount of arguments given.
* callnats - same as `callnat` but pops (see [pushnataddr](https://github.com/assyrianic/Tagha-Virtual-Machine/wiki/Tagha's-Instruction-Set-Opcodes#push-opcodes)) a native's function pointer address as an 8-byte value from the stack instead of using a 4-byte immediate value.
### Notes:
These opcodes are needed to implement functions obviously, `calls` and `callnats` are needed for function pointers.

## Ret
Info: the antithesis to a call opcode, ret returns back to the original instruction address and cleans up the stack frame, restoring the stack and base pointer.
* ret - sets the stack pointer to the value of the base pointer (`mov esp, ebp`), pops an 8-byte value to the base pointer (`pop ebp`), then pops the return address to the instruction pointer.
* retx - same as `ret` but gets an immediate 4-byte value as the number of bytes to pop from the stack before cleaning the stack frame; once the stack frame has been cleaned, the popped data is then pushed back.
### Notes:
`retx` is necessary to support returning data for functions. Since the immediate value that `retx` uses is 4 bytes, you can, in theory, make a function return 4GB worth of data.

## Reset
Info: zeroes out the stack memory, stack pointer, and base pointer. Useful in the event your script has a problem. Takes no arguments, just use as `reset` and you're set!

## Nop
Info: self explanatory, does absolutely nothing and just increments the instruction pointer.
* nop - see Info.