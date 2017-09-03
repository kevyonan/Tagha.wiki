# Introduction
Tagha's many features are designed with supporting C's structures in mind. C has many structures that exist from many different models. C's memory model is split into high to low addresses. the highest address holds the first portion of the stack down to the heap. After these areas of dynamic memory, we have the section of .data, then .bss, then .text or .code. Tagha works somewhat similar but with a few changes to such a model.

# Basic Data support
Tagha supports C's data model by having one big mass of memory allocated to each script. The memory itself pretty much functions 100% as an array of bytes used as a stack for most operations which is what makes Tagha a stack-based virtual machine.

### global and local static variables
For global OR local static variables, their values will be pushed to the stack but, for the sake of organization, a proper assembler, coder, or compiler should push these values **before** calling main.
```c
int myglobal;
int main()
{
    static int mystatic;
}
```
the value of `myglobal` and `mystatic` would be compiled to an initial, specific memory address in the stack.

string literals will also be stored globally (before calling main), as is C's current data model where string literals are stored in ro (read only) data section of memory.

### Local variables
for local data, these are stored during main()'s call stack frame.
```c
int main()
{
    int mylocal=1;
}
```
the variable `mylocal` would be pushed to the top of stack with a 4-byte value of 1 until the data is popped such as when the function's stack frame ends. What separates the global+static var data from the local data is the stack frame data (return address and base pointer) when main is called.

### Pointers
pointer support is tricky but it works! As with the C model, using pointers has an indirection overhead. Tagha has special load/store opcodes that specifically use addresses to access data. There are 2 kinds of pointers in the eyes of Tagha: regular and function.

pointer operations are backed with the `loadsp*` and `storesp*` opcodes. The `loadsp*` retrieves a value from a popped stack address and pushes the value to the top of the stack while `storesp*` writes a value to a stack address.
```c
int main()
{
    int mylocal=1; // (pushl 1) stack address of 0xc
    int *p = &mylocal; // (pushl 0xc) p holds the stack address of 'mylocal'
    *p=5; // (pushl 5, pushl 0xc, storespl) 'mylocal' is now 5
}
```
If you noticed how the pointer operation went, the tagha assembler code went from right to left of the operation!

Now let's see how use a global pointer! **NOTICE** how the stack addresses are at the higher part of their address, because that's where their stack pointer points to.
```c
int
    myglobal, // pushl 0 - stack address of 0x4 with value of 0
    *globalp // pushl 0 - pointer is stored at address of 0x8 with a value of 0
;
int main() // call main
{
    globalp = &myglobal; // (pushl 0x4, pushl 0x8, storespl)
    *globalp = 5; // (pushl 5, pushl 0x8, loadspl, storespl) - myglobal's value is now 5 as a 4-byte int
}
```
I know what you're thinking, what about a local pointer pointing to a global variable? Same thing!
```c
int myglobal; // pushl 0 - address of 0x4 with value of 0
int main()
{
    int *p = &myglobal; // (pushl 0x4) stack address of 0xC
    *p = 8; // (pushl 8, pushl 0x4, storespl) - myglobal's value is now 8 as a 4-byte int
}
```.

By extension, function pointers work the same way BUT to invoke them requires using a different opcode!
```c
void myglobal(); // jump (instruction) address of 55 or 0x32
int main()
{
    void (*p)() = &myglobal;
    (*p)(); // (pushl 55, calls) called the code at the instruction address of 55
}
```
As you can see, calling a function pointer is ALOT simpler than invoking other pointer types, all that's necessary is pushing the instruction address of the pointer, then use the opcode `calls`.

### Strings (and Arrays by extension)
String literals should always be stored in the initial global space prior to main as stated in the beginning of this section.
```c
int main()
{
    char *c = "hello"; // each individual char is written as a byte to memory thus.
    /*
    pushb, 'h' // 0x1
    pushb, 'e'
    pushb, 'l'
    pushb, 'l'
    pushb, 'o'
    pushb, 0 // 0x6
    */
    char l = c[1];   // *(c+1) => pushl 0x1, pushl 1, add, loadspl
}
```
It's clearly obvious that memory addresses in Tagha are 4-byte integers.

#### Structs and Unions
Structs and Unions are usually handled by compilers as structs and unions work very similar to arrays. As usual C rules of structs, structs must be memory aligned by their largest member while unions take on the size of their largest member. Per these rules, structs are usually padded and thus treated similarly to arrays with the difference of having differently sized data members.

### Control Flow
Ifs, Whiles, and Switches are all backed by the `jz*`, `jnz*` opcodes and the `jmp` opcode. For loops are just syntactic sugar for While loops. Goto statements are obviously backed by the `jmp` opcode alone.

# Advanced (Visual Opcodes Examples)
**Note:** These examples are from the bytecode but simplified!

### functions / subroutines.
```asm
	pushl 500	; push b
	pushl 2		; push a
	call func_add	; func(500, 2);
	popl
	popl	; clean up args a and b from stack
	halt
func_add:
	pushl 12 ; memory address of b, pushing to stack starts the data at 0x1, not 0x0 which is NULL.
	pushbpsub
	loadspl	; load b to TOS
	pushl 8 ; memory address of a
	pushbpsub
	loadspl	; load a to TOS
	addl ; a+b;
	ret
```

### recursion using factorials
Technically, `i` is a "global" since there's no `main()`.
```asm
	pushl 7	; push i
	call fact	; factorial(7);
	halt
fact:
	pushl 8 ; memory address of i
	pushbpsub ; subtract bp (12) with 8 to get i's stack address.
	loadspl ; load i to TOS
	pushl 1
	uleql
	jzl over ; if i<=1 return 1
	pushl 1
	retx 4 ; return 1 as 4-bytes
over:
	pushl 8
	pushbpsub
	loadspl
	pushl 1
	usubl ; i-1
	call fact ; factorial(i-1);
	pushl 8
	pushbpsub
	loadspl
	umull ; i * factorial(i-1);
	retx 4 ; return i * factorial(i-1);
```