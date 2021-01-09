__ID__:     _`ctrl flow`_  
__Preset__: Normal  
__Availability__:
![ConfuserEx](_Images/ConfuserEx_16.png)
![ConfuserEx 2](_Images/ConfuserEx2_16.png)

This protection mangles the code in the methods. While it is possible to
decompile the mangled code, the result won't make any sense to a human reading
it.

## Parameters

* __`type`__: This parameter define how ConfuserEx mangles the method code.
              Supported values are:
  * _`switch`_: ConfuserEx would insert a switch-base state machine to
                reorder the codes. _(default)_
  * _`jump`_:   ConfuserEx would inserts jumps in methods to produce
                traditional spaghetti code.
                (**Produces unverifiable modules**)

* __`predicate`__: This parameter define how ConfuserEx store the state
                   variable if __`type`__ is set to _`switch`_.
                   Supported values are:
  * _`normal`_:     ConfuserEx would use the state variable directly.
                    _(default)_
  * _`expression`_: ConfuserEx would encode the state variable using
                    dynamically generated expressions.
  * _`x86`_:        ConfuserEx would encode the state variable using
                    dynamically generated native x86 expressions. This mode
                    will disable the "AnyCPU" mode of an assembly.  
                    (**Produces unverifiable modules**)

* __`intensity`__: This parameter is a integer value from 0 to 100, indicating
                   how large is each split code block. _Default is 60_.
* __`depth`__: This parameter define how deep is the generated expression if
               __`predicate`__ is set to _`expression`_ or _`x86`_.
               _Default is 4_.
* __`junk`__: This parameter is a boolean value indicates whether junk codes
              would be inserted. _Default is `false`_.
              (**Produces unverifiable modules**)

## Example

```XML
<protection id="ctrl flow">
  <argument name="type" value="switch" />
  <argument name="predicate" value="expression" />
  <argument name="intensity" value="70" />
  <argument name="depth" value="6" />
  <argument name="junk" value="true" />
</protection>
```