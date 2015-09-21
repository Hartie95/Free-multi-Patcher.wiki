This struct includes all currently available 3DS Types. Also it includes a placeholder for possible future types.
```C
typedef struct devicesStruct
{
    u32 old3DS : 1;
    u32 old3DSXL : 1;
    u32 old2DS : 1;
    u32 new3DS : 1;
    u32 new3DSXL : 1;
    u32 placeholder : 3;
} devices;
```