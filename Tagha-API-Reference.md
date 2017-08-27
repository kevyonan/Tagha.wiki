# Defines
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
	int		i;
	float	f;
	ushort	us;
	short	s;
	u64		ull;
	i64		ll;
	double	dbl;
	uchar	c[8];
	
	uint	mmx_ui[2];
	int		mmx_i[2];
	float	mmx_f[2];
	ushort	mmx_us[4];
	short	mmx_s[4];
	char	mmx_c[8];
```

# Functions
