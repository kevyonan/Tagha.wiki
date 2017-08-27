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
For now, you will be required to compile and link Tagha with your host application. Tagha has no dependencies other than `hashmap.c` and requires building under C11 standards, thus you need a C compiler that is C11 compliant. I advise either Clang or GCC.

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
void my_native(Script_t *restrict script, const uint argc, const uint bytes, uchar *arrParams);
```
A little hard to work with at first but here's some explanation: `argc` is the amount of arguments given to the function when it's called, `bytes` is the total amount of bytes tallied up from all the arguments, `arrParams` is the actual data given to the native function as arguments.

You're probably wondering how would the function return data? Returning data back to the script is as simple as pushing (or writing for memory) the data back to the script. Here's an example:
```c
/* float give_hundred(void); */
static void native_give_hundred(Script_t *restrict script, const uint argc, const uint bytes, uchar *arrParams)
{
	if( !script )
		return;

	printf("native_give_hundred: returning %f\n", 100.f);
	TaghaScript_push_float32(script, 100.f);
}
```
As you can see, the script-side of the function takes no arguments but returns a float, returning the float pushes a 4-byte floating point value of "100.0" to the top of stack; thus popping 4-bytes from the stack will yield the "100.0".

## How to Register Natives
Of course, how could a script use your natives if the tagha system doesn't even know they exist? As another staple of scripting languages is registering your hook functions. Here's how to register natives for tagha using both the minimal embedding example AND the native example!
```c
// file: 'myapp.c'
#include <stdio.h>
#include <stdlib.h>
#include "tagha.h"

/* float give_hundred(void); */
static void native_give_hundred(Script_t *restrict script, const uint argc, const uint bytes, uchar *arrParams)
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