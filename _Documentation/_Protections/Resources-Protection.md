__ID__:     _`resources`_  
__Preset__: Normal  
__Availability__:
![ConfuserEx](/_Images/ConfuserEx_16.png)
![ConfuserEx 2](/_Images/ConfuserEx2_16.png)

This protection encodes and compresses the embedded resources.

## Parameters

* __`mode`__: This parameter define the way ConfuserEx encodes the resources.
              Supported values are:
  * _`normal`_:  ConfuserEx would use static algorithms with random parameters
                 to encode the resources. _(default)_
  * _`dynamic`_: ConfuserEx would use dynamically generated algorithms to
                 encode the resources.

## Example

```XML
<protection id="resources">
  <argument name="mode" value="dynamic" />
</protection>
```

## Remarks

The resources are decompressed and decoded upon loading the assembly, so they
can be properly accessed. This has an impact on the startup performance when
using an assembly with this protection.

If the protection is only used for the sake of the compression and the
_`compressor`_ packer is used as well, this protection should be disabled to
avoid the compression to be applied twice.