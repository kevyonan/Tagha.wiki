# Defines
* TAGHA_VERSION_STR			"0.0.11a"
* PRIWord				PRIu64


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

# TaghaVM oriented Functions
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

# Tagha Script oriented Functions
* `TaghaScript_debug_print_ptrs(const Script_t *script)` - prints the scripts the values of the instruction, stack, and base pointers.
* `TaghaScript_debug_print_memory(const Script_t *script)` -  prints every byte of a script's memory for debugging.
* `TaghaScript_reset(Script_t *script)` - zeroes out the script's stack and memory, then resets the scripts stack and base pointer to 0.
* `TaghaScript_free(Script_t *script)` - frees all the allocated data of a single script.

* `TaghaScript_stacksize(const Script_t *script)` - returns the stack/memory size the script has allocated.
* `TaghaScript_instrsize(const Script_t *script)` - returns the size of the instruction stream of the script.
* `TaghaScript_maxinstrs(const Script_t *script)` - returns the max instructions remaining for the script.
* `TaghaScript_nativecount(const Script_t *script)` - returns the amount of natives used by the script.
* `TaghaScript_funcs(const Script_t *script)` - returns the amount of functions compiled in the script.
* `TaghaScript_globals(const Script_t *script)` - returns the amount of global variables in the script.
* `TaghaScript_safemode_active(const Script_t *script)` - returns true or false if safe mode is enabled for the script.
* `TaghaScript_debug_active(const Script_t *script)` - returns true or false if debug mode is enabled for the script.

* `TaghaScript_call_func_by_name(Script_t *script, const char *strFunc)` - matches `strFunc` in the `pmapFuncs` hashmap to retrieve a function address and invokes the function at said address.
* `TaghaScript_call_func_by_addr(Script_t *script, const uint64_t func_addr)` - executes the function at `func_addr`.
* `TaghaScript_get_global_by_name(Script_t *script, const char *strGlobalName)` - matches `strGlobalName` in the `pmapGlobals` hashmap to retrieve the virtual address of the global variable, converts the virtual address to a physical address and returns the `uint8_t *` pointer of the global variable.


### script stack functions
* `TaghaScript_push_longfloat(Script_t *script, const long double val)` - pushes a long double value to a script's stack.
* `TaghaScript_pop_longfloat(Script_t *script)` - pops 12 or 16 bytes (depends on your compiler and architecture) from a script's stack and return it as a long double value.
* `TaghaScript_push_int64(Script_t *script, const uint64_t val)` - pushes an 8-byte int value to script's stack.
* `TaghaScript_pop_int64(Script_t *script)` - pops 8 bytes from a script's stack and returns it as an 8-byte int value.
* `TaghaScript_push_float64(Script_t *script, const double val)` - pushes an 8-byte floating point value to script's stack.
* `TaghaScript_pop_float64(Script_t *script)` - pops 8 bytes from a script's stack and returns it as an 8-byte floating point value.
* `TaghaScript_push_int32(Script_t *script, const uint32_t val)` - pushes a 4-byte int value to script's stack.
* `TaghaScript_pop_int32(Script_t *script)` - pops 4 bytes from a script's stack and returns it as a 4-byte int value.
* `TaghaScript_push_float32(Script_t *script, const float val)` - pushes a 4-byte floating point value to script's stack.
* `TaghaScript_pop_float32(Script_t *script)` - pops 4 bytes from a script's stack and returns it as a 4-byte floating point value.
* `TaghaScript_push_short(Script_t *script, const uint16_t val)` - pushes a 2-byte int value to script's stack.
* `TaghaScript_pop_short(Script_t *script)` - pops 2 bytes from a script's stack and returns it as a 2-byte int value.
* `TaghaScript_push_byte(Script_t *script, const uint8_t val)` - pushes a single byte value to script's stack.
* `TaghaScript_pop_byte(Script_t *script)` - pops 1 byte from a script's stack and returns it.
* `TaghaScript_push_nbytes(Script_t *script, void *restrict pItem, const uint32_t bytesize)` - pushes a buffer of size n-bytes to the stack. Careful using with pointers as `pItem` **is dereferenced** and used as an array of bytes to copy to the stack.
* `TaghaScript_pop_nbytes(Script_t *script, void *pBuffer, const uint32_t bytesize)` - pops n amount of bytes from the stack and writes them to `pBuffer`. Same warning with `TaghaScript_push_nbytes`, careful using this with pointers as `pBuffer` is also dereferenced and used as an array of bytes.
* `TaghaScript_addr2ptr(Script_t *script, const uint64_t stk_address)` - returns the unsigned char pointer of a specific address (index really) of the script's memory. Required if your natives have pointer arguments. Works a little similar to `loadsp` and `storesp`. `TaghaScript_addr2ptr` can be used for almost any size of bytes necessary. Returns `NULL` if the script is null, stack is null, OR `stk_address` is equal or larger than the stack memory size.
```