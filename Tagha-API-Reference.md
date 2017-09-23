# Defines
* TAGHA_VERSION_STR

# Typedefs
* `Word_t` - uint32_t (aka unsigned int)
* `Script_t` - struct TaghaScript
* `TaghaVM_t` - struct TaghaVM
* `fnNative_t` - void (*fnNative_t)(Script_t *script, const uint argc, const uint bytes);
* `NativeInfo_t` - struct nativeinfo
* `FuncTable_t` - struct func_tbl
* `DataTable_t` - struct data_tbl
* `Handle_t` - struct handle

# Structs
* struct func_tbl
```c
	uint32_t	uiParams;
	uint32_t	uiEntry;
```
* struct data_tbl
```c
	uint32_t	uiBytes;
	uint32_t	uiAddress;
```
* struct nativeinfo
```c
	const char	*strName;
	fnNative_t	pFunc;
```
* struct handle
```c
	void		*pHostPtr;
	uint32_t	uiHNDL;
```
* struct TaghaScript
```c
	uint8_t	*pbMemory, *pInstrStream;
	char	**ppstrNatives;	// natives table as stored strings.
	dict	*pmapFuncs;
	dict	*pmapGlobals;
	vector		*pvecHostData;
	Word_t	ip, sp, bp;
	uint32_t
		uiMemsize,
		uiInstrSize,
		uiMaxInstrs,
		uiNatives,
		uiFuncs,
		uiGlobals
	;
	bool	bSafeMode, bDebugMode;
```
* struct TaghaVM
```c
	vector	*pvecScripts;
	dict	*pmapNatives;
```

# Unions
* union conv_union
```c
	uint32_t	ui;
	int32_t		i;
	float		f;
	uint16_t	us;
	int16_t		s;
	uint64_t	ull;
	int64_t		ll;
	double		dbl;
	uint8_t		c[8];
	
	uint64_t	mmx_ull[2];
	int64_t		mmx_ll[2];
	uint32_t	mmx_ui[4];
	int32_t		mmx_i[4];
	float		mmx_f[4];
	uint16_t	mmx_us[8];
	int16_t		mmx_s[8];
	int8_t		mmx_c[16];
	uint8_t		mmx_uc[16];
```

# TaghaVM oriented Functions
* `Tagha_init(TaghaVM_t *vm)` - intializes and allocates `pmapNatives` hashmap and `pvecScripts` vector. Prints a console message if `pmapNatives` or `pvecScripts` could not be allocated.
* `Tagha_load_script(TaghaVM_t *restrict vm, char *restrict filename)` - opens a file, allocates a script, and allocates memory for it, once verified and header is valid, the script is then pushed to `pvecScripts`. if any of the loading process fails except for natives table, the script is promptly freed.
* `Tagha_free(TaghaVM_t *vm)` -  frees all scripts and their data in `pvecScripts`, frees `pvecScripts` and sets whatever is needed to NULL, then frees `pmapNatives`.
* `Tagha_exec(TaghaVM_t *vm)` -  executes the instructions of a loaded script until the script halts or an error occurs.
* `Tagha_register_natives(TaghaVM_t *restrict vm, NativeInfo_t *arrNatives)` - registers an array of natives to Tagha's native map. returns 1 on success, 0 on failure. 0 can occur if `vm`, `arrNatives`, or `vm->pmapNatives` are NULL.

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
* `TaghaScript_call_func_by_addr(Script_t *script, const Word_t func_addr)` - executes the function at `func_addr`.
* `TaghaScript_get_global_by_name(Script_t *script, const char *strGlobalName)` - matches `strGlobalName` in the `pmapGlobals` hashmap to retrieve the virtual address of the global variable, converts the virtual address to a physical address and returns the `uint8_t *` pointer of the global variable.

* `TaghaScript_store_hostdata(Script_t *script, void *data)` - stores `data` to our host data table and returns a unique integer handle to `data`.
* `TaghaScript_get_hostdata(Script_t *script, const uint32_t id)` - uses `id` which is an integer handle to return a host data pointer as `void*`.
* `TaghaScript_del_hostdata(Script_t *script, const uint32_t id)` - uses `id` to remove the reference to a host data pointer. You should use this if you free'd the pointer the host data table originally held.

### script stack functions
* `TaghaScript_push_longfloat(Script_t *script, const long double val)` - pushes a long double value to a script's stack.
* `TaghaScript_pop_longfloat(Script_t *script)` - pops 12 or 16 bytes (depends on your compiler and architecture) from a script's stack and return it as a long double value.
* `TaghaScript_push_int64(Script_t *script, const u64 val)` - pushes an 8-byte int value to script's stack.
* `TaghaScript_pop_int64(Script_t *script)` - pops 8 bytes from a script's stack and returns it as an 8-byte int value.
* `TaghaScript_push_float64(Script_t *script, const double val)` - pushes an 8-byte floating point value to script's stack.
* `TaghaScript_pop_float64(Script_t *script)` - pops 8 bytes from a script's stack and returns it as an 8-byte floating point value.
* `TaghaScript_push_int32(Script_t *script, const uint val)` - pushes a 4-byte int value to script's stack.
* `TaghaScript_pop_int32(Script_t *script)` - pops 4 bytes from a script's stack and returns it as a 4-byte int value.
* `TaghaScript_push_float32(Script_t *script, const float val)` - pushes a 4-byte floating point value to script's stack.
* `TaghaScript_pop_float32(Script_t *script)` - pops 4 bytes from a script's stack and returns it as a 4-byte floating point value.
* `TaghaScript_push_short(Script_t *script, const ushort val)` - pushes a 2-byte int value to script's stack.
* `TaghaScript_pop_short(Script_t *script)` - pops 2 bytes from a script's stack and returns it as a 2-byte int value.
* `TaghaScript_push_byte(Script_t *script, const uchar val)` - pushes a single byte value to script's stack.
* `TaghaScript_pop_byte(Script_t *script)` - pops 1 byte from a script's stack and returns it.
* `TaghaScript_push_nbytes(Script_t *script, void *restrict pItem, const Word_t bytesize)` - pushes a buffer of size n-bytes to the stack. Careful using with pointers as `pItem` **is dereferenced** and used as an array of bytes to copy to the stack.
* `TaghaScript_pop_nbytes(Script_t *script, void *pBuffer, const Word_t bytesize)` - pops n amount of bytes from the stack and writes them to `pBuffer`. Same warning with `TaghaScript_push_nbytes`, careful using this with pointers as `pBuffer` is also dereferenced and used as an array of bytes.
* `TaghaScript_addr2ptr(Script_t *script, const Word_t stk_address)` - returns the unsigned char pointer of a specific address (index really) of the script's memory. Required if your natives have pointer arguments. Works a little similar to `loadsp` and `storesp`. `TaghaScript_addr2ptr` can be used for almost any size of bytes necessary. Returns `NULL` if the script is null, stack is null, OR `stk_address` is equal or larger than the stack memory size.
```