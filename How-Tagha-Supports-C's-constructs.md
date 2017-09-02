# Introduction
Tagha's many features are designed with supporting C's structures in mind. C has many structures that exist from many different models. C's memory model is split into high to low addresses. the highest address holds the first portion of the stack down to the heap. After these areas of dynamic memory, we have the section of .data, then .bss, then .text or .code. Tagha works somewhat similar but with a few changes to such a model.

# Basic Data support
Tagha supports C's data model by having global memory, which can be loaded into the top of the stack at any time, and the stack itself for most operations which is what makes Tagha a stack-based virtual machine.

### global and local static variables
For global OR local static variables, their values will be recorded to global memory.
```c
int myglobal;
int main()
{
    static int mystatic;
}
```
the value of `myglobal` and `mystatic` would be compiled to a specific memory address for global memory.

string literals will also be stored in global memory, as is C's current data model where string literals are stored in ro (read only) data section of memory.

### Local variables
for local data, the stack is the primary container.
```c
int main()
{
    int mylocal=1;
}
```
the variable `mylocal` would be pushed to the top of stack with a 4-byte value of 1 until the data is popped such as when the function's stack frame ends.

### Pointers
pointer support is tricky but it works! As with the C model, using pointers has an indirection overhead. Tagha has special load/store memory-stack opcodes that specifically use addresses, whether memory or stack, to access data. There are 3 kinds of pointers: local, global, and function.

local or function parameter pointers are backed with the `loadsp*` and `storesp*` opcodes. The `loadsp*` retrieves a value from a popped stack address and pushes the value to the top of the stack while `storesp*` writes a value to a stack address.
```c
int main()
{
    int mylocal=1; // (pushl 1) stack address of 0x4
    int *p = &mylocal; // (pushl 4, pushbpadd) p holds the stack address of 'mylocal'
    *p=5; // (pushl 5, pushl 0x4, storespl) mylocal is now 5
}
```
If you noticed how the pointer operation went, the tagha assembler code went from right to left of the operation!

Now let's see how use a global pointer! For global data, we have to use the stack-memory manipulation opcodes of `load*a` and `store*a`.
```c
int
    myglobal, // wrtl 0x1, 0 - address of 0x1 with value of 0
    *globalp // wrtl 0x5, 0 - pointer has an address of 0x5 with value of 0
;
int main()
{
    globalp = &myglobal; // (wrtl 0x5, 0x1)
    *globalp = 5; // (pushl 5, pushl 0x5, storela) - myglobal's value is now 5 as a 4-byte int
}
```
I know what you're thinking, what about a local pointer pointing to a global variable?
```c
int myglobal; // wrtl 0x1, 0 - address of 0x1 with value of 0
int main()
{
    int *p = &myglobal; // (pushl 0x1) stack address of 0x4
    *p = 8; // (pushl 5, pushl 0x4, pushbpadd, storela) - myglobal's value is now 8 as a 4-byte int
}
```
As you can see, there's many different ways to access pointers. (in retrospect, there would be less memory addressing opcodes if the stack and global memory are all under one big amount of memory which is still a possible option in a future rewrite of Tagha!).

By extension, function pointers work the same way BUT to invoke them requires using a different opcode!
```c
void myglobal(); // jump (instruction) address of 55
int main()
{
    void (*p)() = &myglobal; // (pushl 55) stack address of 0x4
    (*p)(); // (calls "call from stack") called the code at the instruction address of 55
}
```
As you can see, calling a function pointer is ALOT simpler than invoking other pointer types, all that's necessary is pushing the instruction address of the pointer, then use the opcode `calls`.

### Strings (and Arrays by extension)
String literals are always written to global memory as stated in the beginning of this section.
```c
int main()
{
    char *c = "hello"; // each individual char is written as a byte to memory thus.
    /*
    wrtb 0x1, 'h'
    wrtb 0x2, 'e'
    wrtb 0x3, 'l'
    wrtb 0x4, 'l'
    wrtb 0x5, 'o'
    wrtb 0x6, 0
    */
    char l = c[1];   // *(c+1) => pushl 0x1, pushl 1, add, loadba
}
```
It's very worth noting that memory addresses in Tagha are 4-byte integers.

Arrays work very similarly but it depends whether the array is allocated in global memory OR in the stack.

#### Structs and Unions
Structs and Unions are usually handled by compilers as structs and unions work very similar to arrays. As usual C rules of structs, structs must be memory aligned by their largest member while unions take on the size of their largest member. Per these rules, structs are usually padded and thus treated similarly to arrays with the difference of having differently sized data members.

### Control Flow
Ifs, Whiles, and Switches are all backed by the `jz*`, `jnz*` opcodes and the `jmp` opcode. For loops are just syntactic sugar for While loops. Goto statements are obviously backed by the `jmp` opcode alone.