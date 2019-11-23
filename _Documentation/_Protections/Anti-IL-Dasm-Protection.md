__ID__:     _`anti ildasm`_  
__Preset__: Minimum  
__Availability__:
![ConfuserEx](/_Images/ConfuserEx_16.png)
![ConfuserEx 2](/_Images/ConfuserEx2_16.png)

This protection marks the module with a attribute that discourage ILDasm from 
disassembling it.

## Parameters

This protection has no parameters.

## Example

```XML
<protection id="anti ildasm" />
```

# Remarks

This applies the attribute [`SuppressIldasmAttribute`][1] to the assembly.

The protection does not add any additional meaningful protection for
the assembly. It's absolutely safe and very compatible. It will not break the
application and won't introduce any incompatibility.

The bad news is that this attribute means:
> Please don't disassamble this assembly. Pretty please. 🥺

Most modern decompilers just ignore this attribute, but it just does not hurt
to add it. 

[1]: https://docs.microsoft.com/dotnet/api/system.runtime.compilerservices.suppressildasmattribute
