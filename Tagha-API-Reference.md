# API Functions/Methods
```c
void Tagha_Init(struct Tagha *vm, void *script);
```
- intializes the Tagha VM with a script pointer.

```c
void Tagha_InitNatives(struct Tagha *vm, void *script, const struct NativeInfo natives[]);
```
- intializes the Tagha VM with a script pointer and registers a set array of natives in one go.

```c
int32_t Tagha_RunScript(struct Tagha *vm, int32_t args, char *argvector[]);
```
- executes a script loaded on the vm by calling it's `main` function until the script halts, returns on empty stack, or an error occurs. Returns an error if `main` doesn't exist.

```c
bool Tagha_RegisterNatives(struct Tagha *vm, const struct NativeInfo natives[]);
```
- registers an array of natives to Tagha's native map. returns `true` on success, `false` on failure. `false` can occur if `vm` or `natives` is `NULL`, or `Natives` Hashmap methods returns false.
```c
int32_t Tagha_CallFunc(struct Tagha *vm, const char *funcname, size_t args, union Value values[]);
```
- matches `strFunc` in a script's function table to invoke the function. Returns an error if the function's name doesn't exist.

```c
void *Tagha_GetGlobalVarByName(struct Tagha *vm, const char *varname);
```
- matches `varname` in a script's var table to retrieve the address of the global variable and returns it as a `void *` pointer. Returns `NULL` if the variable doesn't exist.
```c
union Value Tagha_GetReturnValue(struct Tagha *vm);
```
- gets the value of the VM's `Alaf` register.