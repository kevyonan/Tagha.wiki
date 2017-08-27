# Intro
Thank you for choosing Tagha as your C scripting engine! Tagha has a wide range of API functions to help you get as much control as possible to data to and from C scripts. Let's get started!

# Baby Steps
Let's first learn how to embed Tagha with this small, minimal example of a host application:
```c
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
As you can see, all you do is instantiate, initialize, load, execute, then free! If you need to know what API is wholly available to use, check out the [API Reference](https://github.com/assyrianic/Tagha-Virtual-Machine/wiki/Tagha-API-Reference)