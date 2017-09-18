# Defines
* TAGHA_VERSION_STR

# Typedefs
* `uchar` - unsigned char
* `ushort` - unsigned short
* `uint` - unsigned int
* `i64` - long long int
* `u64` - unsigned long long
* `Word_t` - uint (aka unsigned int)
* `Script_t` - struct TaghaScript
* `TaghaVM_t` - struct TaghaVM
* `fnNative_t` - void (*fnNative_t)(Script_t *script, const uint argc, const uint bytes);
* `NativeInfo_t` - struct nativeinfo
* `FuncTable_t` - struct func_tbl
* `DataTable_t` - struct data_tbl

# Structs
* struct func_tbl
```c
	char	*pFuncName;
	uint	uiParams;
	uint	uiEntry;
```
* struct data_tbl
```c
	char	*pVarName;
	uint	uiBytes;
	uint	uiAddress;
```
* struct nativeinfo
```c
	const char	*strName;
	fnNative_t	pFunc;
```
* struct TaghaScript
```c
	uchar	*pbMemory, *pInstrStream;
	char	**ppstrNatives;	// natives table as stored strings.
	FuncTable_t	*pFuncTable;
	DataTable_t	*pDataTable;
	Word_t	ip, sp, bp;
	uint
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
uint	ui;
int	i;
float	f;
ushort	us;
short	s;
u64	ull;
i64	ll;
double	dbl;
uchar	c[8];
	
uint	mmx_ui[2];
int	mmx_i[2];
float	mmx_f[2];
ushort	mmx_us[4];
short	mmx_s[4];
char	mmx_c[8];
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