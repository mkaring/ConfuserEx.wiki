ID: _anti debug_  
Preset: Minimum

This protection prevents the assembly from being debugged or profiled.

Parameters
----------

__mode__: 
This parameter define the used anti debug engine. Supported values are:

- _safe_: 
ConfuserEx would detect debugger/profiler using managed API

- _win32_: 
ConfuserEx would detect debugger/profiler using unmanaged WinAPI
(**Incompatible with OS other than Windows**)

- _antinet_: 
ConfuserEx would detect debugger/profiler using 
[antinet by 0xd4d](https://github.com/0xd4d/antinet)
(**Produces unverifiable modules, incompatibile with Mono**)

Default is _safe_.
