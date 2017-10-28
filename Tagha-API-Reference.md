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
#define TAGHA_VERSION_STR		"0.0.15a"
```

# Typedefs
```c
typedef struct TaghaScript		Script_t;
typedef struct TaghaVM			TaghaVM_t;
typedef struct DataTable		DataTable_t;
typedef struct FuncTable		FuncTable_t;
typedef struct NativeInfo		NativeInfo_t;
typedef union Param			Param_t, Arg_t;
typedef		void (*fnNative_t)(struct TaghaScript *, union Param [], union Param **, const uint32_t);
```

# Structs
```c
struct FuncTable {
	uint32_t	uiParams;
	uint32_t	uiEntry;
};

struct DataTable {
	uint32_t	uiBytes;
	uint32_t	uiOffset;
};

struct NativeInfo {
	const char	*strName;	// use as string literals
	fnNative_t	pFunc;
};

struct TaghaScript {
	uint8_t
		*m_pMemory,	// stack and data stream. Used for stack and data segment
		*m_pText,	// instruction stream.
		*m_pIP,		// instruction ptr.
		*m_pSP,		// stack ptr.
		*m_pBP		// base ptr / stack frame ptr.
	;
	char	**m_pstrNatives;	// natives table as stored strings.
	Map_t
		*m_pmapFuncs,	// stores the functions compiled to script.
		*m_pmapGlobals	// stores global vars like string literals or variables.
	;
	uint32_t
		m_uiMemsize,	// size of m_pMemory
		m_uiInstrSize,	// size of m_pText
		m_uiMaxInstrs,	// max amount of instrs a script can execute.
		m_uiNatives,	// amount of natives the script uses.
		m_uiFuncs,	// how many functions the script has.
		m_uiGlobals	// how many globals variables the script has.
	;
	bool	m_bSafeMode : 1;	// does the script want bounds checking?
	bool	m_bDebugMode : 1;	// print debug info.
};

struct TaghaVM {
	Vec_t	*m_pvecScripts;
	Map_t	*m_pmapNatives;
};
```

# Unions
```c
union Param {
	int8_t Char;
	int16_t Short;
	int32_t Int32;
	int64_t Int64;
	
	uint8_t UChar;
	uint16_t UShort;
	uint32_t UInt32;
	uint64_t UInt64;
	
	float Float;
	double Double;
	void *Pointer;
	const char *String;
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