# Contents
* [Defines](https://github.com/assyrianic/Tagha-Virtual-Machine/wiki/Tagha-API-Reference#defines)
* [Typedefs](https://github.com/assyrianic/Tagha-Virtual-Machine/wiki/Tagha-API-Reference#typedefs)
* [Structs](https://github.com/assyrianic/Tagha-Virtual-Machine/wiki/Tagha-API-Reference#structs)
* [Unions](https://github.com/assyrianic/Tagha-Virtual-Machine/wiki/Tagha-API-Reference#unions)
* [Functions](https://github.com/assyrianic/Tagha-Virtual-Machine/wiki/Tagha-API-Reference#functions)
* [Functions: TaghaVM Oriented API](https://github.com/assyrianic/Tagha-Virtual-Machine/wiki/Tagha-API-Reference#taghavm-oriented-functions)
* [Functions: Script Oriented API](https://github.com/assyrianic/Tagha-Virtual-Machine/wiki/Tagha-API-Reference#tagha-script-oriented-functions)
* [Functions: Script Stack Manipulation API](https://github.com/assyrianic/Tagha-Virtual-Machine/wiki/Tagha-API-Reference#script-stack-manipulation)

# Defines
```c
#define TAGHA_VERSION_STR		"0.0.11a"
#define		PRIWord				PRIu64
```

# Typedefs
```c
typedef struct TaghaScript		Script_t;
typedef struct TaghaVM			TaghaVM_t;
typedef struct DataTable		DataTable_t;
typedef struct FuncTable		FuncTable_t;
typedef struct NativeInfo		NativeInfo_t;
typedef	void (*fnNative_t)(struct TaghaScript *script, const uint32_t argc, const uint32_t bytes);
```

# Structs
```c
struct FuncTable {
	uint32_t	uiParams;
	uint32_t	uiEntry;
};

struct DataTable {
	uint32_t	uiBytes;
	uint32_t	uiAddress;
};

struct NativeInfo {
	const char	*strName;	// use as string literals
	fnNative_t	pFunc;
};

struct TaghaScript {
	uint8_t		*pbMemory, *pInstrStream;
	char		**pstrNatives;
	Map_t		*pmapFuncs;
	Map_t		*pmapGlobals;
	//Vec_t		*pvecHostData;
	uint64_t	ip, sp, bp;
	uint8_t		*SP, *BP;
	uint32_t
		uiMemsize,
		uiInstrSize,
		uiMaxInstrs,
		uiNatives,
		uiFuncs,
		uiGlobals
	;
	bool	bSafeMode : 1;
	bool	bDebugMode : 1;
};

struct TaghaVM {
	Vec_t	*pvecScripts;
	Map_t	*pmapNatives;
};
```

# Unions
```c
// converter union. for convenient type punning.
union conv_union {
	uint32_t	ui;
	int32_t		i;
	float		f;
	uint16_t	us;
	int16_t		s;
	uint64_t	ull;
	int64_t		ll;
	double		dbl;
	uint8_t		c[8];
};

union mmx_data {
	uint64_t	mmx_ull[2];
	int64_t		mmx_ll[2];
	uint32_t	mmx_ui[4];
	int32_t		mmx_i[4];
	float		mmx_f[4];
	uint16_t	mmx_us[8];
	int16_t		mmx_s[8];
	int8_t		mmx_c[16];
	uint8_t		mmx_uc[16];
};
```
# Functions
## TaghaVM oriented Functions
```c
void Tagha_init(struct TaghaVM *vm);
```
- intializes and allocates `pmapNatives` hashmap and `pvecScripts` vector. Prints a console message if `pmapNatives` or `pvecScripts` could not be allocated.
```c
void Tagha_load_script(struct TaghaVM *vm, char *filename);
```
- opens a file, allocates a script, and allocates memory for it, once verified and header is valid, the script is then pushed to `pvecScripts`. if any of the loading process fails except for natives table, the script is promptly freed.
```c
void Tagha_free(struct TaghaVM *vm);
```
- frees all scripts and their data in `pvecScripts`, frees `pvecScripts` and sets whatever is needed to NULL, then frees `pmapNatives`.
```c
void Tagha_exec(struct TaghaVM *vm);
```
- executes the instructions of a loaded script until the script halts or an error occurs.

```c
bool Tagha_register_natives(struct TaghaVM *vm, struct NativeInfo *arrNatives);
```
- registers an array of natives to Tagha's native map. returns 1 on success, 0 on failure. 0 can occur if `vm`, `arrNatives`, or `vm->pmapNatives` are NULL.
```c
void Tagha_load_libc_natives(struct TaghaVM *vm);
```
- registers Tagha's implementation of libc for the scripts to use. Certain functions or whatever can be stripped in order to reduce Tagha's size for embedded systems if necessary.
```c
void Tagha_load_self_natives(struct TaghaVM *vm);
```
- registers Tagha's API as natives for scripts to self-modify themselves. Use with caution...

## Tagha Script oriented Functions
```c
void TaghaScript_debug_print_ptrs(const struct TaghaScript *script);
```
- prints the scripts the values of the instruction, stack, and base pointers.
```c
void TaghaScript_debug_print_memory(const struct TaghaScript *script);
```
- prints every byte of a script's memory for debugging.
```c
void TaghaScript_debug_print_instrs(const struct TaghaScript *script);
```
- prints every byte of the script's instruction stream.
```c
void TaghaScript_reset(struct TaghaScript *script);
```
- zeroes out the script's stack and memory, then resets the scripts stack and base pointer to 0.
```c
void TaghaScript_free(struct TaghaScript *script);
```
- frees all the allocated data of a single script.
```c
uint32_t TaghaScript_stacksize(const struct TaghaScript *script);
```
- returns the stack/memory size the script has allocated.
```c
uint32_t TaghaScript_instrsize(const struct TaghaScript *script);
```
- returns the size of the instruction stream of the script.
```c
uint32_t TaghaScript_maxinstrs(const struct TaghaScript *script);
```
- returns the max instructions remaining for the script.
```c
uint32_t TaghaScript_nativecount(const struct TaghaScript *script);
```
- returns the amount of natives used by the script.
```c
uint32_t TaghaScript_funcs(const struct TaghaScript *script);
```
- returns the amount of functions compiled in the script.
```c
uint32_t TaghaScript_globals(const struct TaghaScript *script);
```
- returns the amount of global variables in the script.
```c
bool TaghaScript_safemode_active(const struct TaghaScript *script);
```
- returns true or false if safe mode is enabled for the script.
```c
bool TaghaScript_debug_active(const struct TaghaScript *script);
```
- returns true or false if debug mode is enabled for the script.
```c
void TaghaScript_call_func_by_name(struct TaghaScript *script, const char *strFunc);
```
- matches `strFunc` in the `pmapFuncs` hashmap to retrieve a function address and invokes the function at said address.
```c
void TaghaScript_call_func_by_addr(struct TaghaScript *script, const uint64_t func_addr);
```
- executes the script-based function at `func_addr` which is assumed to be an instruction address.
```c
void *TaghaScript_get_global_by_name(struct TaghaScript *script, const char *strGlobalName);
```
- matches `strGlobalName` in the `pmapGlobals` hashmap to retrieve the address of the global variable and returns it as a `void *` pointer.

## Script Stack Manipulation
```c
void TaghaScript_push_longfloat(struct TaghaScript *script, const long double val);
```
- pushes a long double value to a script's stack.
```c
long double TaghaScript_pop_longfloat(struct TaghaScript *script);
```
- pops 12 or 16 bytes (depends on your compiler and architecture) from a script's stack and return it as a long double value.
```c
void TaghaScript_push_int64(struct TaghaScript *script, const uint64_t val);
```
- pushes an 8-byte int value to script's stack.
```c
uint64_t TaghaScript_pop_int64(struct TaghaScript *script);
```
- pops 8 bytes from a script's stack and returns it as an 8-byte int value.
```c
void TaghaScript_push_float64(struct TaghaScript *script, const double val);
```
- pushes an 8-byte floating point value to script's stack.
```c
double TaghaScript_pop_float64(struct TaghaScript *script);
```
- pops 8 bytes from a script's stack and returns it as an 8-byte floating point value.
```c
void TaghaScript_push_int32(struct TaghaScript *script, const uint32_t val);
```
- pushes a 4-byte int value to script's stack.
```c
uint32_t TaghaScript_pop_int32(struct TaghaScript *script);
```
- pops 4 bytes from a script's stack and returns it as a 4-byte int value.
```c
void TaghaScript_push_float32(struct TaghaScript *script, const float val);
```
- pushes a 4-byte floating point value to script's stack.
```c
float TaghaScript_pop_float32(struct TaghaScript *script);
```
- pops 4 bytes from a script's stack and returns it as a 4-byte floating point value.
```c
void TaghaScript_push_short(struct TaghaScript *script, const uint16_t val);
```
- pushes a 2-byte int value to script's stack.
```c
uint16_t TaghaScript_pop_short(struct TaghaScript *script);
```
- pops 2 bytes from a script's stack and returns it as a 2-byte int value.
```c
void TaghaScript_push_byte(struct TaghaScript *script, const uint8_t val);
```
- pushes a single byte value to script's stack.
```c
uint8_t TaghaScript_pop_byte(struct TaghaScript *script);
```
- pops 1 byte from a script's stack and returns it.
```c
void TaghaScript_push_nbytes(struct TaghaScript *script, void *pItem, const uint32_t bytesize);
```
- pushes a buffer of size n-bytes to the stack. Careful using with pointers as `pItem` **is dereferenced** and used as an array of bytes to copy to the stack.
```c
void TaghaScript_pop_nbytes(struct TaghaScript *script, void *pBuffer, const uint32_t bytesize);
```
- pops n amount of bytes from the stack and writes them to `pBuffer`. Same warning with `TaghaScript_push_nbytes`, careful using this with pointers as `pBuffer` is also dereferenced and used as an array of bytes.
