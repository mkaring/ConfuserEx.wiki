ID: _rename_  
Preset: Minimum

This protection obfuscate the symbols' name so the decompiled source code can 
neither be compiled nor read.

Parameters
----------

__mode__: 
This parameter define the way  ConfuserEx renames symbols. Supported values are:

- _empty_: 
 ConfuserEx would rename all symbols to a empty string.  
**Expect many problems when using this mode.**

- _unicode_:
 ConfuserEx would rename symbols to Unicode unreadable characters.  
**Reflection may not work in this mode.**

- _ascii_: 
 ConfuserEx would rename symbols to readable ASCII characters.  
**Reflection may not work in this mode.**

- _letters_: 
 ConfuserEx would rename symbols to English letters. 

- _decodable_: 
 ConfuserEx would rename symbols to decodable string. 
The obfuscated name mapping would be saved to output folder in the 
file "symbols.map". 

- _sequential_: 
 ConfuserEx would rename symbols to sequential string. 
The obfuscated name mapping would be saved to output folder in the 
file "symbols.map". 

- _reversible_: 
 ConfuserEx would encrypt the symbols. 
The obfuscated names could be decoded by providing the password used 
in obfuscation. 

- _debug_: 
 ConfuserEx would add an underscore before the symbols. 
Not intended for production use.

Default is _unicode_.

**Other parameters :**

- __password__: 
This parameter is a string value, indicates the password ConfuserEx should use 
to encrypt the symbol names when reversible mode is used. Only effective on modules. 
Default is null.

- __renameArgs__: 
This parameter is a boolean value, indicates whether ConfuserEx should remove 
the name of methods' parameters. Default is `true`.

- __renEnum__:
This parameter is a boolean value, indicates whether ConfuserEx should change the name of enum values. Default is `false`.

- __flatten__: 
This parameter is a boolean value, indicates whether ConfuserEx should flatten 
the types by removing the namespaces. Default is `true`.

- __forceRen__: 
This parameter is a boolean value, indicates whether ConfuserEx should rename 
the symbols even if the analyzer shows that it should not be renamed. 
Default is `false`.

- __renPublic__: 
This parameter is a boolean value, indicates whether ConfuserEx should rename 
the symbols even if the item is visible outside the assembly. 
Default is `false`.

- __renPdb__: 
This parameter is a boolean value, indicates whether ConfuserEx should rename 
the variable names and the file names in PDB. 
Default is `false`.

- __renXaml__:
This parameter is a boolean value, indicates whether ConfuserEx should rename 
the XAML file name. Default is `true`.

Usage in CLI
----------

```
<protection id="rename">
  <argument name="mode" value="unicode" />
  <argument name="renEnum" value="true" />
</protection>
```