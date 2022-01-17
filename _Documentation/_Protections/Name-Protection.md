__ID__:     _`rename`_  
__Preset__: Minimum  
__Availability__:
![ConfuserEx](_Images/ConfuserEx_16.png)
![ConfuserEx 2](_Images/ConfuserEx2_16.png)

This protection obfuscate the symbols' name so the decompiled source code can 
neither be compiled nor read.

## Parameters

* __`mode`__: This parameter define the way  ConfuserEx renames symbols.
              Supported values are:
  * _`empty`_:      ConfuserEx would rename all symbols to a empty string.  
                    **Expect many problems when using this mode.**
  * _`unicode`_:    ConfuserEx would rename symbols to Unicode unreadable
                    characters.  
                    **Reflection may not work in this mode.** _(default)_
  * _`ascii`_:      ConfuserEx would rename symbols to readable ASCII
                    characters.  
                    **Reflection may not work in this mode.**
  * _`reflection`_: ConfuserEx uses symbols that are safe for reflection to
                    rename the symbols. This matches mostly the _`acscii`_
                    mode, with the exception of a few characters that may cause
                    issues for reflection access.
  * _`letters`_:    ConfuserEx would rename symbols to English letters. 
  * _`decodable`_:  ConfuserEx would rename symbols to decodable string. 
                    The obfuscated name mapping would be saved to output folder
                    in the file "symbols.map". 
  * _`sequential`_: ConfuserEx would rename symbols to sequential string. 
                    The obfuscated name mapping would be saved to output folder
                    in the file "symbols.map". 
  * _`reversible`_: ConfuserEx would encrypt the symbols.
                    The obfuscated names could be decoded by providing the
                    password used in obfuscation. 
  * _`retain`_:     ConfuserEx does not alter the names at all.
  * _`debug`_:      ConfuserEx would add an underscore before the symbols. 
                    Not intended for production use.

* __`password`__: This parameter is a string value, indicates the password
                  ConfuserEx should use to encrypt the symbol names when
                  __`mode`__ is set to _`reversible`_.
                  Only effective on modules. This parameter is not set by
                  default.

* __`generatePassword`__: This parameter is a boolean value, indicating if
                          a random __`password`__ should be generated. This
                          is only done, in case __`password`__ is not supplied.
                          The password is written into a file called `password`
                          in the output directory.
                          
* __`renameArgs`__: This parameter is a boolean value, indicates whether
                    ConfuserEx should remove the name of methods' parameters.
  * _`true`_:  Rename the parameters of methods. _(default)_
  * _`false`_: Don't rename the parameters.

* __`renEnum`__: This parameter is a boolean value, indicates whether
                 ConfuserEx should change the name of enum values.
  * _`true`_:  Rename the members of `enum`s.
  * _`false`_: Don't rename the members of `enum`s. _(default)_

* __`flatten`__: This parameter is a boolean value, indicates whether
                 ConfuserEx should flatten the types by removing the
                 namespaces.
  * _`true`_:  Remove the namespaces of renamed types. _(default)_
  * _`false`_: Keep the namespaces as they are.

* __`forceRen`__: This parameter is a boolean value, indicates whether
                  ConfuserEx should rename the symbols even if the analyzer
                  shows that it should not be renamed.
  * _`true`_:  Always rename the type or member. This shouldn't be enabled for
               every member under any circumstances. Enabling it for single
               types or members were the analyzer came to the wrong conclusion
               can improve the obfuscation.
  * _`false`_: Rename the member only in case the analyzer deems to safe to
               rename. _(default)_

* __`preserveGenericParams`__: This parameter is a boolean value, indicating if
                               the names of generic types and members should
                               follow the naming pattern of the .NET compiler.
                               Generic types and members have a backtick (``)
                               followed by the number of generic parameters in
                               their name. This name is given during the
                               compilation. If the code contains a type
                               `MyType<T>`, the compiled result will contain
                               the type named `MyType``1`. 
  * _`true`_:  Keep this naming pattern after renaming. Any new name will still
               contain the suffix for the generic parameters. _(default)_
  * _`false`_: The suffix will be discared. This slightly improves the
               protection, but it may break access by reflection.

* __`renPublic`__: This parameter is a boolean value, indicates whether
                   ConfuserEx should rename the symbols even if the item is
                   visible outside the assembly.
  * _`true`_:  Rename members and types visible outside of the assembly.
  * _`false`_: Don't rename members and types visible outside of the assembly.
               _(default)_
  
  Types that are declared `public`, but are located in executable assemblies,
  are not considered to be visible outside of the assembly and will be renamed
  even if this parameter is set to _`false`_.

*  __`renPdb`__: This parameter is a boolean value, indicates whether
                 ConfuserEx should rename the variable names and the file names
                 in PDB. 
  * _`true`_:  Rename the values in the pdb file.
  * _`false`_: Don't rename anything in the pdb file. _(default)_

  Enabling this is only useful in case you want to public the debug symbole
  file, but you don't want anyone to be able to reconstruct part of the code
  using it. Usually it's a good idea to avoid deploying the pdb file to the
  users.

* __`renXaml`__: This parameter is a boolean value, indicates whether
                 ConfuserEx should rename the XAML file name.
  * _`true`_:  Rename the file names of XAML files. _(default)_
  * _`false`_: Don't rename the XAML files.

  Renaming the XAML files assumes that the UI framework used is [WPF].
  @AvaloniaUI is currently not supported.

* __`shortNames`__: This parameter is a boolean value, indicating whether the
                    type and member names are handled by the short or by the
                    full name.
  * _`true`_:  Limits the capabilities of the renamer, expecially in the
               _`decodable`_ and the _`sequential`_ __`mode`__. With this
               option set, every member with matching names in the source
               assembly, will get the same name in the obfuscated assembly. The
               advantage is that the `symbol.map` file is substantially smaller.
  * _`false`_: Every member is handled by the full name, including the type
               name, the namespace and the signature. This allows to apply new
               names even to methods that were overloads before inside the same
               type. This option increases the size of the `symbol.map` file.
               _(default)_ 

## Example

```XML
<protection id="rename">
  <argument name="mode" value="unicode" />
  <argument name="password" value="This password is secret" />
  <argument name="renameArgs" value="true" />
  <argument name="renEnum" value="true" />
  <argument name="flatten" value="true" />
  <argument name="forceRen" value="false" />
  <argument name="renPublic" value="false" />
  <argument name="renPdb" value="true" />
  <argument name="renXaml" value="true" />
</protection>
```

Types that are marked as serializable are in general not renamed, to ensure 
that the serialized data can be deserialized across assemblies that are 
obfuscated differently. In case the serialization is only used for cross-domain
communication for example, it may be useful to enforce renaming in this case.

```XML
<rule pattern="not is-public() and is-type('serializable')">
  <protection id="rename">
    <argument name="forceRen" value="true" />
  </protection>
</rule>
```

## Remarks

This is a highly effective and irreversible protection for the assembly.
Tuning this protection to obfuscate as many names as possible should always be
a focus. Using the __`mode`__ values _`unicode`_ and _`ascii`_ creates
names compiler is not able to use. So the directly decompiled code will not
compile properly.

Deobfuscators have no way to restore the original naming and are only able to
guess the original names or use a default pattern for restored names.

[WPF]: https://docs.microsoft.com/de-de/dotnet/framework/wpf/