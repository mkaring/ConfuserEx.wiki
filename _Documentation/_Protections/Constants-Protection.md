__ID__:     _`constants`_  
__Preset__: Normal  
__Availability__:
![ConfuserEx](_Images/ConfuserEx_16.png)
![ConfuserEx 2](_Images/ConfuserEx2_16.png)

This protection encodes and compresses constants (numbers, strings, and 
initializers) in the code.

## Parameters

* __`mode`__: This parameter define the way ConfuserEx encode the constants.
              Supported values are:
  * _`normal`_:  ConfuserEx would use static algorithms with random parameters
                 to encode the constants. _(default)_
  * _`dynamic`_: ConfuserEx would use dynamically generated algorithms to
                 encode the constants.
  * _`x86`_:     ConfuserEx would use dynamically generated native x86
                 expressions to encode the constants. This mode will 
                 disable the "AnyCPU" mode of an assembly.  
                 (**Produces unverifiable modules**)

* __`decoderCount`__: This parameter is an integer value defining how many
                      constant decoder ConfuserEx would generate.
                      Default is 5.  
                      Since each decoder has slight differences, more decoders
                      would make manual decoding of constants by attackers more
                      annoying, but the result file size would increase.

* __`elements`__: This parameter defines what type of constants would be
                  encoded. Possible values are a combination of:
  * _`S`_: String constants (excluding primitive constants)
  * _`N`_: Numeric constants (excluding primitive constants)
  * _`P`_: Primitive constants (empty strings and commonly used numbers,
           e.g. 0, -1, 1, 2, etc.). Only works in combination with `S` or `N`.
  * _`I`_: Array initializer (Those using RuntimeHelpers.InitializeArray)

  The value is case-insensitive. For example, a value of `SI` indicates
  non-empty strings and initializers should be encoded. Default is `SI`.

* __`cfg`__: This parameter is a boolean value whether decoding of constants
             are based on a control flow dependent state variable.
  * _`true`_:  The values are decoded using the control flow dependent variable
  * _`false`_: The values are decoded using random static values _(default)_

  Enabling it would greatly enhance the strength of protection but the runtime
  performance may have a impact.

* __`compressor`__: Only in ConfuserEx 2
                    ![ConfuserEx 2](_Images/ConfuserEx2_16.png)  
                    Select the compression algorithm that is used to compact
                    the data block containing the protected constants.
                    Supported values are:
  * _`None`_:    No compression is being applied
  * _`Deflate`_: The default deflate algorithm is applied, decompression 
                 is handled by the native implementation of the
                 .NET Framework.
  * _`Lzma`_:    LZMA compression is being applied. Decompression is handled
                 by the runtime embedded into the assembly. _(default)_
  * _`Lz4`_:     Lz4 compression is being applied. Decompression is handled
                 by the runtime embedded into the assembly.

  ConfuserEx is always using the LZMA compression.

* __`compress`__: Only in ConfuserEx 2
                  ![ConfuserEx 2](_Images/ConfuserEx2_16.png)  
                  Set if any compression is applied. Supported values are:
  * _`Auto`_:  The datablock is being compressed. In case the compressed data
               block including it's header is smaller than the decompressed
               data, the compressed data is used. Otherwise the uncompressed 
               data is used. _(default)_
  * _`Force`_: The compressed data block is used in any case.
  * _`Off`_:   No compression is being applied.

  ConfuserEx is always forcing the compression.

## Example

For ConfuserEx ![ConfuserEx](_Images/ConfuserEx_16.png):
```XML
<protection id="constants">
  <argument name="mode" value="x86" />
  <argument name="decoderCount" value="10" />
  <argument name="elements" value="SNI" />
  <argument name="cfg" value="true" />
</protection>
```

For ConfuserEx 2 ![ConfuserEx 2](_Images/ConfuserEx2_16.png):
```XML
<protection id="constants">
  <argument name="mode" value="x86" />
  <argument name="decoderCount" value="10" />
  <argument name="elements" value="SNI" />
  <argument name="cfg" value="true" />
  <argument name="compressor" value="Lz4" />
  <argument name="compress" value="Force" />
</protection>
```

## Remarks

Protecting the constants may have a significant impact on the performance of
the protected assembly. It's usually a good idea to activate this protection
selectively. There is no point in protecting the string constants in the
view-model of a WPF application, where the strings are just the names of the
property they are located in.