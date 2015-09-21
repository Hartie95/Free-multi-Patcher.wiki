This struct includes all types of nands, that could be used. Also a placeholder for possible future types is included.
```C
typedef struct nandTypesStruct
{
    u32 System : 1;
    u32 Emu : 1;
    u32 placeholder : 6;
} nands;
```