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
zzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzz
```
- bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb
```c
zzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzz
```
- bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb
```c
zzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzz
```
- bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb
```c
zzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzz
```
- bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb
```c
zzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzz
```
- bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb
```c
zzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzz
```
- bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb
```c
zzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzz
```
- bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb
```c
zzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzz
```
- bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb
```c
zzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzz
```
- bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb
```c
zzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzz
```
- bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb
```c
zzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzz
```
- bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb
```c
zzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzz
```
- bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb
```c
zzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzz
```
- bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb
```c
zzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzz
```
- bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb
```c
zzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzz
```
- bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb
```c
zzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzz
```
- bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb
```c
zzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzz
```
- bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb
```c
zzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzz
```
- bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb
```c
zzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzz
```
- bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb
```c
zzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzz
```
- bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb
```c
zzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzz
```
- bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb
```c
zzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzz
```
- bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb
```c
zzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzz
```
- bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb
```c
zzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzz
```
- bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb