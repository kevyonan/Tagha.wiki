# Defines
* TAGHA_VERSION_STR
* WORD_SIZE - 4
* NULL_ADDR - 0xFFFFFFFF

# Typedefs
* `uchar` - unsigned char
* `bytecode` - unsigned char[]
* `ushort` - unsigned short
* `uint` - unsigned int
* `i64` - long long int
* `u64` - unsigned long long
* `Word_t` - uint (aka unsigned int)
* `Script_t` - struct TaghaScript
* `TaghaVM_t` - struct TaghaVM
* `fnNative_t` - void (*fnNative_t)(Script_t *restrict script, const uint argc, const uint bytes, uchar *arrParams);
* `NativeInfo_t` - struct nativeinfo

# Structs
* struct nativeinfo
```c
const char	*strName;
fnNative_t	pFunc;
```
* struct TaghaScript
```c
uchar	*pbMemory, *pbStack, *pInstrStream;
char	**ppstrNatives;	// natives table as stored strings.
Word_t	ip, sp, bp;
uint	uiMemsize;
uint	uiStksize;
uint	uiMaxInstrs;
uint	uiNatives;		// count how many natives script uses.
bool	bSafeMode;
```
* struct TaghaVM
```c
// vector *Scripts;
Script_t *pScript;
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
* `Tagha_init(TaghaVM_t *vm)` - intializes `pScript` member to NULL but allocates `pmapNatives`. Prints a console message is `pmapNatives` could not be allocated.
* `Tagha_load_script(TaghaVM_t *restrict vm, char *restrict filename)` - opens a file as a .tbc script and allocates the `pScript` member. if any of the loading process fails except for natives table, `pScript` is promptly freed and set to NULL.
* `Tagha_free(TaghaVM_t *vm)` -  frees `pScript` and sets whatever is needed to NULL, then frees `pmapNatives`
* `Tagha_exec(TaghaVM_t *vm)` -  executes the instructions of a loaded script until the script halts or an error occurs.
* `Tagha_register_natives(TaghaVM_t *restrict vm, NativeInfo_t *arrNatives)` - registers an array of natives to Tagha's native map. returns 1 on success, 0 on failure. 0 can occur if `vm`, `arrNatives`, or `vm->pmapNatives` are NULL.

# Tagha Script oriented Functions
* `TaghaScript_debug_print_ptrs(const Script_t *script)` - prints the scripts the values of the instruction, stack, and base pointers.
* `TaghaScript_debug_print_stack(const Script_t *script)` -  prints every byte of a script's stack until the top of stack is reached.
* `TaghaScript_debug_print_memory(const Script_t *script)` -  prints every byte of a script's memory that is not 0.
* `TaghaScript_reset(Script_t *script)` -  zeroes out the script's stack and memory, then resets the scripts stack and base pointer to 0.

### script stack functions
* `TaghaScript_push_longfloat(Script_t *restrict script, const long double val)` - pushes a long double value to a script's stack.
* `TaghaScript_pop_longfloat(Script_t *script)` - pops 12 or 16 bytes (depends on your compiler and architecture) from a script's stack and return it as a long double value.
* `TaghaScript_push_int64(Script_t *restrict script, const u64 val)` - pushes an 8-byte int value to script's stack.
* `TaghaScript_pop_int64(Script_t *script)` - pops 8 bytes from a script's stack and returns it as an 8-byte int value.
* `TaghaScript_push_float64(Script_t *restrict script, const double val)` - pushes an 8-byte floating point value to script's stack.
* `TaghaScript_pop_float64(Script_t *script)` - pops 8 bytes from a script's stack and returns it as an 8-byte floating point value.
* `TaghaScript_push_int32(Script_t *restrict script, const uint val)` - pushes a 4-byte int value to script's stack.
* `TaghaScript_pop_int32(Script_t *script)` - pops 4 bytes from a script's stack and returns it as a 4-byte int value.
* `TaghaScript_push_float32(Script_t *restrict script, const float val)` - pushes a 4-byte floating point value to script's stack.
* `TaghaScript_pop_float32(Script_t *script)` - pops 4 bytes from a script's stack and returns it as a 4-byte floating point value.
* `TaghaScript_push_short(Script_t *restrict script, const ushort val)` - pushes a 2-byte int value to script's stack.
* `TaghaScript_pop_short(Script_t *script)` - pops 2 bytes from a script's stack and returns it as a 2-byte int value.
* `TaghaScript_push_byte(Script_t *restrict script, const uchar val)` - pushes a single byte value to script's stack.
* `TaghaScript_pop_byte(Script_t *script)` - pops 1 byte from a script's stack and returns it.
* `TaghaScript_push_nbytes(Script_t *restrict script, void *restrict pItem, const Word_t bytesize)` - pushes a buffer of size n-bytes to the stack. Careful using with pointers as `pItem` **is dereferenced** and used as an array of bytes to copy to the stack.
* `TaghaScript_pop_nbytes(Script_t *restrict script, void *restrict pBuffer, const Word_t bytesize)` - pops n amount of bytes from the stack and writes them to `pBuffer`. Same warning with `TaghaScript_push_nbytes`, careful using this with pointers as `pBuffer` is also dereferenced and used as an array of bytes.

### script memory functions
* `TaghaScript_read_longfloat(Script_t *restrict script, const Word_t address)` - returns a 12-byte or 16-byte long double value from a script's global memory using `address`.
* `TaghaScript_write_longfloat(Script_t *restrict script, const long double val, const Word_t address)` - writes a long double value to a script's area in global memory using `address`.
* `TaghaScript_read_int64(Script_t *restrict script, const Word_t address)` - returns an 8-byte int value from a script's global memory using `address`.
* `TaghaScript_write_int64(Script_t *restrict script, const u64 val, const Word_t address)` - writes an 8-byte int value to a script's area in global memory using `address`.
* `TaghaScript_read_float64(Script_t *restrict script, const Word_t address)` - returns an 8-byte floating point value from a script's global memory using `address`.
* `TaghaScript_write_float64(Script_t *restrict script, const double val, const Word_t address)` - writes an 8-byte floating point value to a script's area in global memory using `address`.
* `TaghaScript_read_int32(Script_t *restrict script, const Word_t address)` - returns a 4-byte int value from a script's global memory using `address`.
* `TaghaScript_write_int32(Script_t *restrict script, const uint val, const Word_t address)` - writes a 4-byte int value to a script's area in global memory using `address`.
* `TaghaScript_read_float32(Script_t *restrict script, const Word_t address)` - returns a 4-byte floating point value from a script's global memory using `address`.
* `TaghaScript_write_float32(Script_t *restrict script, const float val, const Word_t address)` - writes a 4-byte floating point value to a script's area in global memory using `address`.
* `TaghaScript_read_short(Script_t *restrict script, const Word_t address)` - returns a 2-byte int value from a script's global memory using `address`.
* `TaghaScript_write_short(Script_t *restrict script, const ushort val, const Word_t address)` - writes a 2-byte int value to a script's area in global memory using `address`.
* `TaghaScript_read_byte(Script_t *restrict script, const Word_t address)` - returns a byte value from a script's global memory using `address`.
* `TaghaScript_write_byte(Script_t *restrict script, const uchar val, const Word_t address)` - writes a byte value to a script's area in global memory using `address`.
* `TaghaScript_read_nbytes(Script_t *restrict script, void *restrict pBuffer, const Word_t bytesize, const Word_t address)` - reads an n amount of bytes to a buffer from a script's global memory using `address`. Careful using pointers on this because `pBuffer` will be dereferenced as a char array.
* `TaghaScript_write_nbytes(Script_t *restrict script, void *restrict pItem, const Word_t bytesize, const Word_t address)` - writes an n amount of bytes from `pItem` to a script's area in global memory using `address`. Careful using this as `pItem` will be dereferenced as a byte array like the other `nbytes` functions.

### unused but working script stack and memory functions
```c
long double	*TaghaScript_addr2ptr_longfloat(Script_t *restrict script, const Word_t address);
u64		*TaghaScript_addr2ptr_int64(Script_t *restrict script, const Word_t address);
double	*TaghaScript_addr2ptr_float64(Script_t *restrict script, const Word_t address);
uint	*TaghaScript_addr2ptr_int32(Script_t *restrict script, const Word_t address);
float	*TaghaScript_addr2ptr_float32(Script_t *restrict script, const Word_t address);
ushort	*TaghaScript_addr2ptr_short(Script_t *restrict script, const Word_t address);
uchar	*TaghaScript_addr2ptr_byte(Script_t *restrict script, const Word_t address);


long double *TaghaScript_stkaddr2ptr_longfloat(Script_t *restrict script, const Word_t address);
u64		*TaghaScript_stkaddr2ptr_int64(Script_t *restrict script, const Word_t address);
double	*TaghaScript_stkaddr2ptr_float64(Script_t *restrict script, const Word_t address);
uint	*TaghaScript_stkaddr2ptr_int32(Script_t *restrict script, const Word_t address);
float	*TaghaScript_stkaddr2ptr_float32(Script_t *restrict script, const Word_t address);
ushort	*TaghaScript_stkaddr2ptr_short(Script_t *restrict script, const Word_t address);
uchar	*TaghaScript_stkaddr2ptr_byte(Script_t *restrict script, const Word_t address);
```