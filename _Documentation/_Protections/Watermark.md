__ID__:     _`watermark`_  
__Preset__: All  
__Availability__:
![ConfuserEx](_Images/ConfuserEx_16.png)
![ConfuserEx 2](_Images/ConfuserEx2_16.png)

This enables or disables the watermarking of the assembly. It adds an attribute
to all assemblies that marks the assembly to be obfuscated by ConfuserEx.

If you don't want ConfuserEx to brag that the assembly is obfuscated by it, you
can disable this protection.

## Parameters

This protection has no parameters.

## Example

```XML
<protection id="watermark" action="remove" />
```

## Remarks

This "protection" is enabled automatically for all projects. You are able to
disable it using the example line above. Note that the action needs to be set
to `remove`.