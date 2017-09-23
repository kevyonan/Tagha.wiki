# Intro
Thank you for choosing Tagha as your C scripting engine! Tagha has a wide range of API functions to help you get as much control as possible to data to and from C scripts. Let's get started!

# Baby Steps
Let's first learn how to embed Tagha with this small, minimal example of a host application:
```c
// file: 'myapp.c'
#include <stdio.h>
#include <stdlib.h>
#include "tagha.h"

int main(int argc, char **argv)
{
	// create our virtual machine instance!
	TaghaVM_t vm;

	// initialize our script engine to default data.
	Tagha_init(&vm);

	// load a single script by app's arguments
	Tagha_load_script(&vm, argv[1]);

	// start script execution!
	Tagha_exec(&vm);

	// script finished running, clean up everything!
	Tagha_free(&vm);
}
```
As you can see, all you do is instantiate, initialize, load, execute, then free! If you need to know what API is wholly available to use, check out the [API Reference](https://github.com/assyrianic/Tagha-Virtual-Machine/wiki/Tagha-API-Reference).

## Compiling
For now, you will be required to compile and link Tagha with your host application. Tagha has no dependencies other than `hashmap.c` + `vector.c` and requires building under C11 standards, thus you need a C compiler that is C11 compliant. I advise either Clang or GCC.

This is compile script I use, it in the file `compile.sh`. You could simply edit the build script if you need to for your application although you're likely using MAKE.
```sh
#!/bin/bash
cd "$(dirname "$0")"
clang-3.5 -std=c11 hashmap.c taghaapi.c tagha.c myapp.c -o MyScriptedApplication
gcc -std=c11 hashmap.c taghaapi.c tagha.c myapp.c -o MyScriptedApp
```

## Running
After you've compiled the example code above, your app can load a script as an argument to the app.
`./MyScriptedApplication "myscript.tbc"`
will have your application run with an example script named "myscript". Scripts cannot yet be compiled ad-hoc (placing any ".c" source file and simply loading it) but it is a planned feature.

# Exporting Functionality to Scripts
What good is embedding if your scripts cannot use your host application's code? A staple feature of any scripting language is "hooking" a function from the host to the script. In Tagha, similar to Java and Pawn, hook functions are called **Natives**. Natives must follow a specific function prototype to properly use. Here is that prototype:
```c
void my_native(Script_t *restrict script, const uint argc, const uint bytes);
```
A little hard to work with at first but here's some explanation: `argc` is the amount of arguments given to the function when it's called, and `bytes` is the total amount of bytes tallied up from all the arguments.

You're probably wondering how would the function return data? Returning data back to the script is as simple as pushing the data back to the script. Here's an example:
```c
/* float give_hundred(void); */
static void native_give_hundred(Script_t *restrict script, const uint argc, const uint bytes)
{
	if( !script )
		return;
	printf("native_give_hundred: returning %f\n", 100.f);
	TaghaScript_push_float32(script, 100.f);
}
```
As you can see, the script-side of the function takes no arguments but returns a float, returning the float pushes a 4-byte floating point value of "100.0" to the top of stack; thus popping 4 bytes from the stack will yield the "100.0".

## How to Register Natives
Of course, how could a script use your natives if the tagha system doesn't even know they exist? Another staple of scripting languages is registering your hook functions. Here's how to register natives for tagha using both the minimal embedding example AND the native example!
```c
// file: 'myapp.c'
#include <stdio.h>
#include <stdlib.h>
#include "tagha.h"

/* float give_hundred(void); */
static void native_give_hundred(Script_t *restrict script, const uint argc, const uint bytes)
{
	if( !script )
		return;

	printf("native_give_hundred: returning %f\n", 100.f);
	TaghaScript_push_float32(script, 100.f);
}

int main(int argc, char **argv)
{
	// create our virtual machine instance!
	TaghaVM_t vm;

	// initialize our script engine to default data.
	Tagha_init(&vm);

	// load a single script by app's arguments
	Tagha_load_script(&vm, argv[1]);

	// before execution, register our natives!
	NativeInfo_t myapp_natives[] = {
		{"give_hundred", native_give_hundred},
		{NULL,NULL}
	};
	Tagha_register_natives(&vm, myapp_natives);

	// start script execution!
	Tagha_exec(&vm);

	// script finished running, clean up everything!
	Tagha_free(&vm);
}
```

As you can see in the example, to properly register your host application's natives, you bind them to a string literal as its script-side name and wrap it to an array, so "`give_hundred`" will be the function name scripts must to call "`native_give_hundred`" on the script side. the end of the registration array must always be `NULL` so the registrar function can know when to stop iterating through the array. Registered natives will be GLOBALLY visible to all scripts but scripts will only be able to use natives that are compiled to their header data, thus natives are utilized on an as-needed basis for scripts.

## Script-Natives Communication
As you noticed in the last segment, we had a single native return a 4-byte float value of '100.f' but realistic natives from a host application wouldn't always be that simple. Many natives would probably return larger values or return pointers, some will even take arguments whether copy by value or by reference.

### Passing Structs by Reference
Let's create a native that returns nothing but takes a specific struct pointer. Assume the function prototype `void f(struct player *);` Recall that Tagha's memory addresses are 4-byte integers. Obviously, the pointer to be passed from the virtual machine is a (virtual) stack address. Luckily, the API provides you a function that returns a physical pointer from using the virtual address. Let's look at an example.
```c
struct Player {
	float	speed;
	uint	health;
	uint	ammo;
};
/* void f(struct player *p); */
static void native_test_ptr(Script_t *restrict script, const uint argc, const uint bytes)
{
	if( !script )
		return;
	
	struct Player *player=NULL;

	// get first arg which is the virtual address to our data.
	Word_t addr = TaghaScript_pop_int32(script);
	
	uchar *stkptr = TaghaScript_addr2ptr(script, addr);
	if( !stkptr )
		return;
	player = (struct Player *)stkptr;
	
	printf("native_test_ptr :: ammo: %u\n", player->ammo);
	printf("native_test_ptr :: health: %u\n", player->health);
	printf("native_test_ptr :: speed: %f\n", player->speed);
}
```
Using a kind of video game-like data as example. Notice the struct `struct Player` is 12-byte aligned. A compiler or assembler would push the struct data by each individual 4 bytes. The virtual address is used to locate the physical pointer. The returned pointer is of type `unsigned char*` and you can freely cast it as needed; as you can see, the returned pointer is casted to `struct Player` as soon as it's returned. As is the case that we're using a pointer, all data changes reflect back to the virtual machine!

It should be noted here that the VM relies on the ordering of the members when executing.


### Returning Pointers.
Returning pointers is a bit tricky but possible. Returning pointers would more or less be simply returning a 4-byte integer. Realistically, the only use for returning pointers would be to return dynamically allocated objects OR retrieving struct object member pointers; assuming we're doing the latter, let's reuse our example from above but we'll modify the prototype to not only take in a struct Player pointer but to return a pointer to the float `speed` struct member.

Why are we returning the pointer of a host-side struct? Because though the struct is defined in the host, it has to be equally defined in the script side as well. As stated a billion times, the structure has an aligned size of 12. A valid compiler or assembler would push the float value LAST, thus the valid stack address for the struct field `speed` is the stack address we started with!
```c
struct Player {
	float	speed;
	uint	health;
	uint	ammo;
};
/* float *fp(struct player *p); */
static void native_fp(Script_t *restrict script, const uint argc, const uint bytes)
{
	if( !script )
		return;
	
	struct Player *player=NULL;
	// get first arg which is the virtual address to our data.
	Word_t addr = TaghaScript_pop_int32(script);
	
	uchar *stkptr = TaghaScript_addr2ptr(script, addr);
	if( !stkptr )
		return;
	player = (struct Player *)stkptr;
	
	printf("native_test_ptr :: ammo: %u\n", player->ammo);
	printf("native_test_ptr :: health: %u\n", player->health);
	printf("native_test_ptr :: speed: %f\n", player->speed);
	// return the stack address of the float member value.
	TaghaScript_push_int32(script, addr);
}
```
This example may seem like a cop out because we're pushing the address of the float member which is pretty much the same as pushing the struct itself, so let's change it up! How about we return the `health` field's pointer instead? It may be useful to include `stddef.h` and use the `offsetof` function for this. Here's the updated example:

```c
struct Player {
	float	speed;
	uint	health;
	uint	ammo;
};
/* int *ip(struct player *p); */
static void native_ip(Script_t *restrict script, const uint argc, const uint bytes)
{
	if( !script )
		return;
	
	struct Player *player=NULL;
	// get first arg which is the virtual address to our data.
	Word_t addr = TaghaScript_pop_int32(script);
	
	uchar *stkptr = TaghaScript_addr2ptr(script, addr);
	if( !stkptr )
		return;
	player = (struct Player *)stkptr;
	
	printf("native_test_ptr :: ammo: %u\n", player->ammo);
	printf("native_test_ptr :: health: %u\n", player->health);
	printf("native_test_ptr :: speed: %f\n", player->speed);

	// return the stack address of the 4-byte int member "health" value.
	TaghaScript_push_int32(script, addr + offsetof(struct Player, health));
}
```
This may seem very odd just to push an internal VM pointer but what truly matters is whether it works and works efficiently! Like in C, the address of a struct should be the address of its first member which is demonstrated here.

### Returning Memory Allocated pointers!
Now for some **advanced** pointer action! You're probably thinking, what if the pointer I need comes from the host side and I need to store it to the script side? Tricky and easy to mess up but still simple nonetheless! I'll demonstrate this by making `free` and `malloc` into native versions for the script to use!

By using `malloc` and making a native around it, I can demonstrate to you how to return a pointer from a Host C application to script code.
```c
/* void *malloc(size_t size); */
static void native_malloc(Script_t *restrict script, const uint argc, const uint bytes)
{
	if( !script )
		return;
	
	const Word_t ptrsize = TaghaScript_pop_int32(script);
	const unsigned size = sizeof(uintptr_t);
	
	printf("native_malloc:: allocating size: %u\n", ptrsize);
	void *p = malloc(ptrsize);
	if( p ) {
		printf("native_malloc:: pointer is VALID.\n");
		uint32_t addr = TaghaScript_store_hostdata(script, p);
		TaghaScript_push_int32(script, addr);
	}
	else {
		printf("native_malloc:: returned \'p\' is NULL\n");
		TaghaScript_push_int32(script, 0);
	}
}
```
Unfortunately, we have to push the pointer as an integer rather than anything else. Luckily we can convert the pointer's address value directly to an integer. We push the pointer to be stored in the script's individual host data table so we can retrieve it any time. The 4 byte integer `addr` we just pushed as our return value is a handle integer to our pointer data! This allows the virtual machine to still run as a 32-bit system while taking 64-bit data into account.

Now we have our allocated pointer on the top of the stack. What if we wanted to use it?

Unfortunately, script's cannot use it directly because the pointer was allocated from C's runtime, not the VMs. Java and Lua also have a similar flaw. Fixing this flaw would require 32-bit and 64-bit versions of this VM; The best (and safest) way to use a memory allocated data is through natives that manipulate the allocated pointers themselves. We can use the fact that we've pushed the pointer data to the stack.

In the event the returned malloc pointer is null, we just push 0 to denote that the returned stack address is invalid. I'll explain more on the next example.

A good and last example would be `free` implemented as a native which takes a pointer to de-allocate:
```c
/* void free(void *ptr); */
static void native_free(Script_t *restrict script, const uint argc, const uint bytes)
{
	if( !script )
		return;
	
	uint32_t addr = TaghaScript_pop_int32(script);
	if( addr == 0xFFFFFFFF ) {
		puts("native_free reported :: **** param 'ptr' is NULL ****\n");
		return;
	}
	
	void *ptr = TaghaScript_get_hostdata(script, addr);
	if( ptr ) {
		printf("native_free :: ptr is VALID, freeing...\n");
		free(ptr), ptr=NULL;
		TaghaScript_del_hostdata(script, addr);
	}
}
```
As you can see, We get the integer handle and then the physical pointer. We first check if the address for the physical pointer is a valid one and then free it. This saves the VM extra work by putting the pointer addressing effort on C's runtime instead of Tagha's runtime.

The upside of this is that we can have the tagha compiler just pass the virtual address of the actual pointer address rather than having to calculate where the real pointer address is in the stack.

### Function Pointers and Natives
What about the case of function pointers as function arguments? This one gets complicated and requires using Tagha's API to fully get done. Let's start off with a very simple example with a function that returns nothing and takes a single function pointer, to a function that returns and takes nothing, as an argument:

```c
/* void callfunc( void (*f)(void) ); */
static void native_callfunc(Script_t *restrict script, const uint argc, const uint bytes)
{
	if( !script )
		return;
	
	// addr is the function address.
	Word_t addr = TaghaScript_pop_int32(script);
	
	// call our function which should push any return value back for us to pop.
	TaghaScript_call_func_by_addr(script, addr);
}
```

### Calling Functions and Retrieving Global vars by Name
Sometimes we don't want to call a function by address but what about by name?
Calling a function by name uses a simple API method, let's jump to the example:
```c
/* void callfuncname( const char *func ); */
static void native_callfuncname(Script_t *restrict script, const uint32_t argc, const uint32_t bytes)
{
	if( !script )
		return;
	
	// addr is the function address.
	Word_t addr = TaghaScript_pop_int32(script);
	printf("native_callfuncname :: func ptr addr: %u\n", addr);
	uint8_t *stkptr = TaghaScript_addr2ptr(script, addr);
	if( !stkptr ) {
		puts("native_callfuncname reported an ERROR :: **** param 'func' is NULL ****\n");
		return;
	}
	TaghaScript_call_func_by_name(script, (const char *)stkptr);
	printf("native_callfuncname :: finished calling script : \'%s\'\n", (const char *)stkptr);
}
```
As you can see, the action is performed by `TaghaScript_call_func_by_name`. I should say that calling a function by name is a relatively cheap process **BUT, you (the programmer) are responsible for making sure you pushed the correct data to it** as ALL functions assume their parameters are on the stack.


For retrieving a global script variable, we obviously require one more API function:
```c
/* void printglobal(void); */
static void native_printglobal(Script_t *restrict script, const uint32_t argc, const uint32_t bytes)
{
	if( !script )
		return;
	
	void *p = TaghaScript_get_global_by_name(script, "i");
	if( !p )
		return;
	printf("native_printglobal :: i == %i\n", *(int *)p);
}
```
In this example, we get the data of a global variable that is assumed to named `i`. `i` is supposed to be compiled in the global data table as a 4 byte integer. `TaghaScript_get_global_by_name` always returns a `void*` so you should cast it regularly as well as null-check in the event the script doesn't actually have the global name.

Just like any global, you can directly modify `i` from its pointer to whatever value you wish.