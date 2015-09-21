##Version 0
### Not final
used types:
* [[kernelVersion|kernelVersion]]
* [[firmwareVersion|firmwareVersion]]
* [[regions|regions]]
* [[devices|devices]]
* [[nands|nands]]
```C
typedef struct patchCollectionStruct
{
    u8   version;
    u32   collectionNameSize;
    u32   descriptionSize;
    u32   numberOfPatches;
    u32   processType;
    kernelVersion     minKernelVersion;
    kernelVersion     maxKernelVersion;
    firmwareVersion   minFirmwareVersion;
    firmwareVersion   maxFirmwareVersion;
    devices devicesSupported;
    regions regionsSupported;
    nands   nandCompability;
    char    binaryData[];
} binPatchCollection;

```
After the name and description, the binaryData includes binary patches based on the [[patchLayout|patchlayout]]