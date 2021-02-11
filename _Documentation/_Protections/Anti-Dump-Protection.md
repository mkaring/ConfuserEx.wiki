__ID__:     _`anti dump`_  
__Preset__: Maximum  
__Availability__:
![ConfuserEx](_Images/ConfuserEx_16.png)
![ConfuserEx 2](_Images/ConfuserEx2_16.png)

This protection prevents the assembly from being dumped from memory.

## Parameters

This protection has no parameters.

## Example

```XML
<protection id="anti dump" />
```

## Remarks

**This protection produces unverifiable modules.**

This protection is incompatible with OS other than Windows due to usage of
WinAPI.
