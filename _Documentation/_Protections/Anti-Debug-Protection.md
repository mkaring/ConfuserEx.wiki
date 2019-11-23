__ID__:     _`anti debug`_  
__Preset__: Minimum  
__Availability__:
![ConfuserEx](/_Images/ConfuserEx_16.png)
![ConfuserEx 2](/_Images/ConfuserEx2_16.png)

This protection prevents the assembly from being debugged or profiled.

## Parameters

* __`mode`__: This parameter define the used anti debug engine.
              Supported values are:
  * _`safe`_:    ConfuserEx would detect debugger/profiler using managed API
                 _(default)_
  * _`win32`_:   ConfuserEx would detect debugger/profiler using unmanaged
                 WinAPI (**Incompatible with OS other than Windows**)
  * _`antinet`_: ConfuserEx would detect debugger/profiler using 
                 [antinet] by @0xd4d
                 (**Produces unverifiable modules, incompatibile with Mono**)

## Example

```XML
<protection id="anti debug">
  <argument name="mode" value="win32" />
</protection>
```

## Remarks

It's in general only useful to apply this protection to the main assembly of an
application. It can be applied to all assemblies, but this may add some
additional CPU load to the application as the protection code will maintain an
dedicated thread to monitor for a debugger. If the protection is applied to
multiple assemblies, there will be as many monitoring threads.

This protection only provides a minimal amount of additional protection, as it
can be quite easily be removed by applications like [dnspy] by @0xd4d.

The protection can be safely applied to applications and is very unlikely to
cause runtime issues or trigger false positives in anti virus scanners.

[antinet]: https://github.com/0xd4d/antinet
[dnspy]: https://github.com/0xd4d/dnSpy
