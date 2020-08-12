__ID__:     _`harden`_  
__Preset__: Minimum  
__Availability__:
![ConfuserEx](_Images/ConfuserEx_16.png)
![ConfuserEx 2](_Images/ConfuserEx2_16.png)

This protection enhances the runtime code of all other protections to make it
significantly more difficult to disable and reverse the protection.

## Parameters

This protection has no parameters.

## Example

```XML
<protection id="harden" />
```

## Remarks

This protection only works together with other protection. It breaks the common
ways the break the protections of ConfuserEx.

There is only a minor impact on the runtime performance during the
initialization of the assembly. The protection does not have any impact on the
original code of the assembly.