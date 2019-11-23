__ID__: _`compressor`_  
__Availability__:
![ConfuserEx](/_Images/ConfuserEx_16.png)
![ConfuserEx 2](/_Images/ConfuserEx2_16.png)

This packer reduces the size of output using LZMA compression algorithm. It 
packs all the dependency assemblies into the main assembly to there is just
one file to deploy.

## Parameters

* __`key`__: This parameter define the way ConfuserEx derives the decryption
             key. Supported values are:
  * _`normal`_:  ConfuserEx would use static algorithms with random parameters
                 to derive the decryption key. _(default)_
  * _`dynamic`_: ConfuserEx would use dynamically generated algorithms to
                 derive the decryption key.
* __`compat`__: Indicates whether ConfuserEx should use compatibility mode that
                works with Mono. Supported values are:
  * _`true`_:  Use the compability mode to support Mono.
  * _`false`_: Use the default mode. _(default)_

## Example

```XML
<packer id="compressor">
  <argument name="key" value="normal" />
  <argument name="compat" value="true" />
</packer>
```

## Remarks

Only one executable module may be in the project and it would be used as the 
main entry module.

Using the packer is known to trigger false positives for the application in
virus scanners. Be sure to verify if your application of affected by this or
not.

Very large applications may experience a significant impact on the startup
performance. The application needs to unpack before it's able to actually
start. This process may take a moment, depending on the size of the application
that is packed.
