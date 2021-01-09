__ID__:     _`ref proxy`_  
__Preset__: Normal  
__Availability__:
![ConfuserEx](_Images/ConfuserEx_16.png)
![ConfuserEx 2](_Images/ConfuserEx2_16.png)

This protection encodes and hides references to type/method/fields.

## Parameters

* __`mode`__: This parameter define the way ConfuserEx hide the references.
              Supported values are:
  * _`mild`_:   ConfuserEx would add an indirection method as proxy.
                _(default)_
  * _`strong`_: ConfuserEx would add a dynamic method delegate as proxy.

* __`encoding`__: This parameter define the way ConfuserEx encodes the method
                  references. These encoding modes are only used for the _`strong`_ __`mode`__. Supported values are:
  * _`normal`_:     ConfuserEx would use static algorithms with random
                    parameters to encode the references. _(default)_
  * _`expression`_: ConfuserEx would use dynamically generated expressions to
                    encode the references.
  * _`x86`_:        ConfuserEx would use dynamically generated native x86
                    expressions to encode the references. This mode will 
                    disable the "AnyCPU" mode of an assembly.  
                    (**Produces unverifiable modules**)

* __`internal`__: This parameter is a boolean value, indicates whether
                  ConfuserEx should also hide internal references.
  * _`true`_:  Protect calls to members inside the same assembly.
  * _`false`_: Only protect calls to members in other assemblies. _(default)_

* __`typeErasure`__: This parameter is a boolean value, indicates whether
                     ConfuserEx should hide the types of method parameters.
  * _`true`_:  Parameters of the proxy methods are declared as
               [`System.Object`] if possible.
  * _`false`_: Parameters of the proxy methods are declared with the real
               types. _(default)_

* __`depth`__: This parameter define how deep is the generated expression if
               __`encoding`__ is set to _`expression`_ or _`x86`_.
               _Default is 3_.

* __`initCount`__: This parameter define how many delegate initializer should
                   be added if __`mode`__ is set to _`strong`_.
                   _Default is 16_.

## Example

```XML
<protection id="ref proxy">
  <argument name="mode" value="strong" />
  <argument name="encoding" value="x86" />
  <argument name="internal" value="false" />
  <argument name="typeErasure" value="false" />
  <argument name="depth" value="4" />
  <argument name="initCount" value="32" />
</protection>
```

[`System.Object`]: https://docs.microsoft.com/dotnet/api/system.object
