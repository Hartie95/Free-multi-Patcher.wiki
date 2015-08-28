##Version 0
### Not final
```C
typedef struct regionsStruct
{
    u32 japan:1;
    u32 northAmerica:1;
    u32 europe:1;
    u32 australia:1;
    u32 china:1;
    u32 korea:1;
    u32 taiwan :1;
    u32 placeholder :1;
} regions;

typedef struct nandTypesStruct
{
    u32 System:1;
    u32 Emu:1;
    u32 placeholder:6;
} nands;

typedef struct patchStruct
{
    u8      version;
    u32     patchNameSize;
    u32     descriptionSize;
    u32     processNameSize;
    u32     originalcodeSize;
    u32     patchcodeSize;
    u32     processType;
    u32     minKernelVersion;
    u32     maxKernelVersion;
    regions regionsSupported;
    nands   nandCompability;
    u8      patchType;
    u32     startAddressProcess;
    u32     startAddressGlobal;
    u32     searchAreaSize;
    u32     numberOfReplacements;
    u8      binaryData[];
} binPatch;
```