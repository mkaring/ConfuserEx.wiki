__ID__:     _`anti tamper`_  
__Preset__: Maximum  
__Availability__:
![ConfuserEx](_Images/ConfuserEx_16.png)
![ConfuserEx 2](_Images/ConfuserEx2_16.png)

This protection ensures the integrity of application.

This protection encrypts the methods with the checksum of the whole module, to 
ensure that the module will load only if no modification has been made to it.

The side effect of this protection is that any decompilers will only show empty
method bodies when disassembling the assembly.

## Parameters

* __`mode`__: This parameter define the way ConfuserEx decrypts the methods.
              Supported values are:
  * _`normal`_: ConfuserEx would validate the checksum and decrypt the methods
                at the start of application. _(default)_
  * _`jit`_:    ConfuserEx would validate the checksum at the start of
                application, and decrypt the methods right before each method
                is being compiled using JIT hooks.  
                (**Incompatibile with Mono, and potentially future version of
                .NET Framework. Use with care.**)

* __`key`__: This parameter define the way ConfuserEx derives the decryption
             key. Supported values are:
  * _`normal`_:  ConfuserEx would use static algorithms with random parameters
                 to derive the decryption key. _(default)_
  * _`dynamic`_: ConfuserEx would use dynamically generated algorithms to
                 derive the decryption key.

## Example

```XML
<protection id="anti tamper">
  <argument name="mode" value="normal" />
  <argument name="key" value="dynamic" />
</protection>
```

## Remarks

**This protection produces unverifiable modules.**

This protection is incompatible with OS other than Windows due to usage of 
WinAPI.
