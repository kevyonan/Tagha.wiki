# Contents:
* [Baby Steps](https://github.com/assyrianic/Tagha-Virtual-Machine/wiki/Embedding-Tagha-to-your-Application!#baby-steps)
* [Exporting Host Functionality](https://github.com/assyrianic/Tagha-Virtual-Machine/wiki/Embedding-Tagha-to-your-Application!#exporting-host-functionality-to-scripts)
* [Script - Native Communication](https://github.com/assyrianic/Tagha-Virtual-Machine/wiki/Embedding-Tagha-to-your-Application!#script--native-communication)
* [Script - Host Sharing](https://github.com/assyrianic/Tagha-Virtual-Machine/wiki/Embedding-Tagha-to-your-Application!#script--host-sharing)

# Intro
Thank you for choosing Tagha as your C scripting engine! Tagha has a wide range of API functions to help you get as much control as possible to data to and from C scripts. Let's get started!

# Baby Steps
Let's first learn how to embed Tagha with this small, minimal as possible example of a host application:
```c
// file: 'myapp.c'
#include <stdio.h>
#include <stdlib.h>
#include "tagha.h"

int main(int argc, char **argv)
{
	// we first create our virtual machine instance
	struct Tagha vm;

	// initialize Tagha's script systems.
	Tagha_Init(&vm);

	// load a single script by the host app's arguments
	Tagha_LoadScriptByName(&vm, argv[1]);

	// Execute our script!
	Tagha_RunScript(&vm);

	// script finished running, clean up everything!
	Tagha_Free(&vm);
}
```
As you can see, all you do is instantiate, initialize, load, execute, then free! If you need to know what API is wholly available to use, check out the [API Reference](https://github.com/assyrianic/Tagha-Virtual-Machine/wiki/Tagha-API-Reference).

## Running
After you've compiled the example code above, your app can load a script as an argument to the app.
`./MyApplication "myscript.tbc"`
will have your application run with an example script named "myscript". Scripts cannot yet be compiled ad-hoc (placing any ".c" source file and simply loading it) but that is a planned feature.

# Exporting Host Functionality to Scripts
What good is embedding a scripting system if your scripts cannot use your host application's code? A staple feature of any scripting language is "hooking/binding" a function from the host to scripts. In Tagha, similar to Java and Pawn, hook functions are called **Natives**. Natives must follow a specific function prototype to properly use. Here is that prototype:
```c
void native_funcname(struct Tagha *pSys, union CValue params[], union CValue *restrict pRetval, const uint32_t argc);
```
A little hard to work with at first but here's some explanation: `pSys` is a pointer to the VM environment that's calling the native function, `params` is an n-sized array that contains each argument, the first argument starts at 0, `pRetval` is a pointer for returning data back to the script, and `argc` is the amount of arguments given to the native function when it's called.

If you're wondering how would `pRetval` return data, returning only requires you to pick the data type you want to return, here's an example:
```c
/* float give_hundred(void); */
static void native_give_hundred
(struct Tagha *pSys, union CValue params[], union CValue *restrict pRetval, const uint32_t argc)
{
	puts("give_hundred: returning 100.f\n");
	pRetval->Float = 100.f;
}
```
As you can see in the example above, the script-side prototype of the function takes no arguments but returns a float. To return a float, dereferencing `pRetval` and setting the `Float` member to our data returns a floating point value of "100.f" to our script's accumulator register (`ras`). One thing needs to be said: if your native takes no parameters and you try to use the `params` argument, **this is undefined behavior**, so don't do that unless you know absolutely what you're doing...

## How to Register Natives
Of course, how could any script use your natives if Tagha's runtime system doesn't know they exist? Another staple of scripting languages is the process of registering your hook functions. Here's how to register natives for Tagha using both the minimal embedding example AND the native example!
```c
// file: 'myapp.c'
#include <stdio.h>
#include <stdlib.h>
#include "tagha.h"

/* float give_hundred(void); */
static void native_give_hundred
(struct Tagha *pSys, union CValue params[], union CValue *restrict pRetval, const uint32_t argc)
{
	puts("native_give_hundred: returning 100.0\n");
	pRetval->Float = 100.f;
}

int main(int argc, char **argv)
{
	// we first create our virtual machine instance
	struct Tagha vm;

	// initialize Tagha's script systems.
	Tagha_Init(&vm);

	// before execution, register our natives!
	struct NativeInfo myapp_natives[] = {
		{"give_hundred", native_give_hundred},
		{NULL,NULL}
	};
	Tagha_RegisterNatives(&vm, myapp_natives);

	// load a single script by the host app's arguments
	Tagha_LoadScriptByName(&vm, argv[1]);

	// Execute our script!
	Tagha_RunScript(&vm);

	// script finished running, clean up everything!
	Tagha_Free(&vm);
}
```
As you can see in the example, to properly register your host application's natives, you bind them to a string literal which will be used as its script-side name and wrap it to an array, so "`give_hundred`" will be the function name that scripts must use to invoke "`native_give_hundred`" itself. the end of the registration array must **always** be `NULL` so the registrar function can know when to stop iterating through the array.

## Script <==> Native Communication
In the last segment, we had a single native return a 4-byte float value of '100.f' but realistic natives from a host application wouldn't always be that simple. Many natives would probably return different values or pointers, some will even take arguments whether copy by value or by reference.

### Passing Structs by Reference
Let's create a native that returns nothing but takes a specific struct pointer! For example, assume the function prototype `void f(struct Player *);`
```c
struct Player {
	float	speed;
	uint32_t health;
	uint32_t ammo;
};
/* void f(struct player *p); */
static void native_f
(struct Tagha *pSys, union CValue params[], union CValue *restrict pRetval, const uint32_t argc)
{
	// get first arg which is the address to our data.
	// cast the void* to a struct Player*, done implicitly in C.
	struct Player *player = params[0].Ptr;
	if( !player )
		return;
	
	printf("native_f :: ammo: %" PRIu32 " | health: %" PRIu32 " | speed: %f\n", player->ammo, player->health, player->speed);
}
```
In the example above, we use a kind of video game-like data as an example and print out its data. It should be noted that the VM relies on the ordering of the members when executing as the VM is little endian and only works on little endian systems.


### Returning Pointers.
There are some cases where you will need to return pointers that are used by your host application such as dynamically allocated objects OR retrieving struct object pointers; assuming we're doing the latter, let's reuse our example from above but we'll modify the prototype to not only take in a struct Player pointer but to return a pointer to the unsigned int `health` struct member.

Why are we returning the pointer of a host-side struct member? Because though the struct is defined in the host, it has to be equally defined in the script side as well. The structure has an aligned size of 12 as structs are aligned to their largest member. A valid compiler would push the float member LAST.
```c
struct Player {
	float	speed;
	uint32_t health;
	uint32_t ammo;
};
/* int *ip(struct player *p); */
static void native_ip
(struct Tagha *pSys, union CValue params[], union CValue *restrict pRetval, const uint32_t argc)
{
	struct Player *player = params[0].Ptr;
	if( !player )
		return;

	// return the stack address of the 4-byte int member "health" value.
	pRetval->Ptr = &player->health;
}
```

### Returning Memory Allocated pointers!
Now for some **advanced** pointer action! You're probably thinking, what if the pointer I need comes from the host side and I need to store it to the script side? Easy to mess up but still simple!

By using `malloc` and making a native around it, I can demonstrate to you how to return a pointer from a Host C application to script code.
```c
/* void *malloc(size_t size); */
static void native_malloc
(struct Tagha *pSys, union CValue params[], union CValue *restrict pRetval, const uint32_t argc)
{
	// size_t is 8 bytes on 64-bit systems
	pRetval->Ptr = malloc(params[0].UInt64);
}
```
All we have to do is set the `Ptr` member of `pRetval` and voila! If `malloc` returns a NULL pointer, the result will be NULL as well. Now we have our allocated pointer in our system. What if we wanted to use it?

Unfortunately, script's cannot use it directly in a clean way because the pointer was allocated from C's runtime, unless the pointer's data is defined on the script side such in the case of structs and unions but many times you'll likely return an allocated object to internal data used by the host app. The best (and safest) way to use a memory allocated data is through natives that manipulate the allocated pointers themselves.

A good and last example would be `free` implemented as a native which takes a pointer to de-allocate:
```c
/* void free(void *ptr); */
static void native_free
(struct Tagha *pSys, union CValue params[], union CValue *restrict pRetval, const uint32_t argc)
{
	void *ptr = params[0].Ptr;
	free(ptr), ptr=NULL;
}
```
As you can see, we first check if the address for the pointer is a valid one and then free it. This saves Tagha extra work by putting the pointer addressing effort on C's runtime instead of Tagha's runtime.


## Script <==> Host Sharing

### Calling Functions and Retrieving Global vars by Name
Sometimes, there are cases when your host application needs to call a script defined function instead of a C/C++ function. There's only one way to call a function and it's by name.

Calling a function by name uses a simple API method, here's the example:
```c
void CallScriptEvent(struct Tagha *pSys)
{
	Tagha_CallFunc(pSys, "MyFunction");
}
```
In the example above, "MyFunction" is assumed to take no arguments.

Here's an example showing WITH passing arguments AND retrieving a return value. First thing required is that we push the values we want to pass to the function. Always push the last argument first and the first argument last:
```c
uint32_t factorialOfTen(struct Tagha *pSys)
{
	// factorial takes a single, unsigned 4-byte int.
	// push a single argument (hence first arg is 1).
	// union CValue argument must be an array but a pointer can be used as array.
	Tagha_PushValues(pSys, 1, &(union CValue){.UInt32=10});
	Tagha_CallFunc(pSys, "factorial");
	return Tagha_PopValue(pSys).UInt32;
}
```
From the example above, we call a recursive function called "factorial" and pass a single argument to it. In order to be able to push ANY type of data, we have to pass our data as an array of `union CValue`.

After passing data and running the code, our result is in the accumulator register, ready to be popped which is always returned as `union CValue` so we can retrieve any type of data from it, in our example, it's an unsigned 32-bit int. If you need to know what types `union CValue` let's you type-pun, please look at Tagha's API reference.

Calling a script function is a relatively cheap process **BUT, you (the programmer) are responsible for making sure you pushed the correct data in the correct order**.

### Retrieving a Script-side Global Variable
There are certain cases where we have data that needs to be tracked globally, especially data that is tracked globally in our tagha scripts. For retrieving a script-sode global variable, we require one more API method:
```c
void ResetScriptGlobals(struct Tagha *pSys)
{
	int *iWindowsOpen = Tagha_GetGlobalByName(pSys, "g_iWindowsOpen");
	if( !iWindowsOpen )
		return;
	*iWindowsOpen = 0;

	int *iWindowColors = Tagha_GetGlobalByName(pSys, "g_iWindowColors");
	iWindowColors[0] = 0; iWindowColors[1] = 0; iWindowColors[2] = 0; iWindowColors[3] = 0;
}
```
In this example, we get the data of a global variable that is assumed to named `g_iWindowsOpen`. `g_iWindowsOpen` is supposed to be compiled in the global data table as a 4 byte integer. `Tagha_GetGlobalByName` always returns a `void*` to the script's area of memory that the global's data resides in, so it's necessary to cast and null-check the returned pointer in the event the script doesn't actually have the global var. Just like any global, you can directly modify `g_iWindowsOpen` from its pointer to whatever value you wish.

### Exporting Host Global Variables to Scripts
Sometimes, there are cases when you need the scripts to have direct access to any global variables you have defined in your host application. Tagha can achieve this but there's a few caveats: You can only export host globals as pointers and the host must bind to those pointers by name. Consider the following example. Suppose you have a `struct Player` and a global var instance of the struct. You want to export the global instance!

Script code
```c
struct Player; // incomplete struct
struct Player *g_player; // pointers to incomplete structs are allowed.

int main()
{
    // code.
}
```

Host code:
```c
#include <stdio.h>
#include <stdlib.h>
#include "tagha.h"

struct Player {
	float		speed;
	uint32_t	health;
	uint32_t	ammo;
};

int main(int argc, char **argv)
{
	// we first create our virtual machine instance
	struct Tagha vm;

	// initialize Tagha's script systems.
	Tagha_Init(&vm);

	// load a single script by the host app's arguments
	Tagha_LoadScriptByName(&vm, argv[1]);
	
	struct Player player;
	// bind 'player' to a global script variable also called 'g_player'.
	Tagha_BindGlobalPtr(&vm, "g_player", &player);

	// Execute our script!
	Tagha_RunScript(&vm);

	// script finished running, clean up everything!
	Tagha_Free(&vm);
}
```
In the example above, we can export our global variables by pointer and cover it by name. One issue is that the script MUST have `g_player` AS A POINTER itself so that it can be usable, thus the global in the script MUST BE THE SAME NAME AS BINDED TO; if you were to change the script-side global's name to "g_players", you have to adjust for it from the binding function. It's wise to keep all the names consistent.

AS A POINTER itself so that it can be usable, thus the global in the script MUST BE THE SAME NAME AS BINDED TO; if you were to change the script-side global's name to "g_players", you have to adjust for it from the binding function. It's wise to keep all the names consistent.

Another caveat is that the global pointer CANNOT be used directly UNLESS the data is completely defined script side but this is also the same caveat as with returning pointers that are allocated through C's and C++'s runtime. If you were to bind a script-side global pointer and then attempted to use `GetGlobalByName` and retrieve that global pointer, the returned pointer from `GetGlobalByName` will not be the direct pointer value you binded earlier. `GetGlobalByName` only returns a pointer to the script's memory location, not your system's.

### Sending command arguments to Scripts
Tagha cannot bear the standard of being a C runtime without one important feature: Command-line arguments.
Tagha internally manages a vector of command line argument strings which is automatically set up when you initialize Tagha through `Tagha_Init`.

Scripts themselves can directly use `argc` and `argv` but arguments MUST be set up for each script prior to execution. Doing this is easy through an API Tagha function called `Tagha_SetCmdArgs`. Here is an example:

```c
int main()
{
	// we first create our virtual machine instance
	struct Tagha vm;

	// load a single script by the host app's arguments
	Tagha_LoadScriptByName(&vm, argv[1]);
	
	char *args[] = {
		argv[1],  // set string as our script name + dir.
		"--force", // pass custom argument.
		NULL // end the array with a NULL ptr.
	};
	Tagha_SetCmdArgs(&vm, args);

	// Execute our script!
	Tagha_RunScript(&vm)

	// script finished running, clean up everything!
	Tagha_Free(&vm);
}
```
As you see in the example, we create an array of strings which will be passed to the `Tagha_SetCmdArgs` function. `Tagha_SetCmdArgs` will copy the contents of the strings and resize the `argv` vector as necessary. Note that you MUST end the array with `NULL` just like with registering natives. This is *required* as part of the C standards.

After setting up the arguments, your script can now utilize `argv` and `argc`:
```c
int main(int argc, char *argv[])
{
	// prints '--force'.
	puts(argv[1]);
}
```