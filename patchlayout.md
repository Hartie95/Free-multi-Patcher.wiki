##Version 0
### Not final
used types:
* [[kernelVersion|kernelVersion]]
* [[firmwareVersion|firmwareVersion]]
* [[regions|regions]]
* [[devices|devices]]
* [[nands|nands]]

```C
typedef struct patchStruct
{
    u32    version;              //0 for development, 1 after first release
    u32   patchSize;
    u32   patchNameSize;
    u32   descriptionSize;
    u32   processNameSize;
    u32   originalcodeSize;
    u32   patchcodeSize;
    u32   processType;          //ARM9 = 0, ARM11 = 1
    kernelVersion       minKernelVersion;
    kernelVersion       maxKernelVersion;
    firmwareVersion     minFirmwareVersion;
    firmwareVersion     maxFirmwareVersion;
    devices devicesSupported;
    regions regionsSupported;
    nands   nandCompability;
    u32     patchType;          //0->search code, 1->overwrite code, 2->search String, 3->overwrite string
    u32     startAddressProcess;
    u32     startAddressGlobal;
    u32     searchAreaSize;     //0 overwrite all apearences
    u32     patchOffset;        //strings offset between each character, code offset wer to patch based on originalcode  
    u32     numberOfReplacements;
    char binaryData[];
} binPatch;
```
### searchAreaSize     
* 0 overwrite all apearences

### patchOffset
* strings offset between each character
* code offset where to patch based on 

### processType
* 0 -> ARM9
* 1 -> ARM11