This struct is based on the layout the kernel version has on 3DS memory.
```C
typedef struct kernelVersionStruct
{
    u8 unknown;
    u8 revision;
    u8 minor;
    u8 major;
}kernelVersion;
```