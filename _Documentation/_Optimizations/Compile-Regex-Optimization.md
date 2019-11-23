__ID__: _`compile regex`_  
__Availability__:
![ConfuserEx 2](/_Images/ConfuserEx2_16.png)

This optimization compiles the regular expressions that are used in an assembly
into static code. The code is generated using the facilities of the .NET
Framework that allow the [`Regex.CompileToAssembly`][1] method to work.

The compiled expressions perform with the same performance gain as expressions
that are maked with [`RegexOptions.Compiled`][2], but without the slowdown when loading the expression.

## Parameters

* __`compiled`__: This parameter is a boolean value indicating if all regular
                  expressions should be compiled, or only the ones with the
                  [`RegexOptions.Compiled`][2] flag.
  * _`true`_:  Only regular expressions with the [`RegexOptions.Compiled`][2]
               flag will be compiled to static code.
  * _`false`_: All regular expressions are subject of being compiled.
               _(default)_

* __`i18nSafe`__: This parameter is a boolean value indicating that only
                  regular expressions are compiled that are compiled exactly 
                  the same way for every culture. The expression won't be
                  compiled if it's flagged with 
                  [`RegexOptions.CaseInsensitive`][2] or if it contains
                  case-insenstive areas, unless it is also flagged with
                  [`RegexOptions.CultureInvariant`][2].
  * _`true`_:  Skip expressions that are unsafe to compile with regards to the
               culture.
  * _`false`_: Ignore possible issues with the culture and compile the
               expressions for the invariant culture. _(default)_

* __`skipBroken`__: This parameter is a boolean value indicating how to handle
                    invalid regular expressions.
  * _`true`_:  Warn about invalid regular expressions and leave them as is.
  * _`false`_: Cancel the obfuscation in case an invalid regular expression is
               encountered. _(default)_

## Example

```XML
<protection id="compile regex">
  <argument name="compiled" value="false" />
  <argument name="i18nSafe" value="true" />
  <argument name="skipBroken" value="false" />
</protection>
```

## Remarks

This optimization needs to identify both the pattern and the options for the
regular expression. This only works in case both are constant values. If either
the pattern or the options are not constant, the call to the expression will
not be optimized.

Enabling this optimization is in general a safe thing to do. It increases the
size of the assembly, depending on the amount and the complexity of the
expressions. The performance gain depends on the complexity of the expressions.
In case the same expression is used multiple times in the assembly, the
compiled code is reused.

If the increase in side is a concern it's useful to limit the compiling of the
regular expressions to the ones that are most critical for the performance.
This can be done either by setting the [`RegexOptions.Compiled`][2] and setting
the __`compiled`__ parameter to _`true`_ or be enabling this optimization only 
for specific methods and types.

[1]: https://docs.microsoft.com/dotnet/api/system.text.regularexpressions.regex.compiletoassembly
[2]: https://docs.microsoft.com/de-de/dotnet/api/system.text.regularexpressions.regexoptions
