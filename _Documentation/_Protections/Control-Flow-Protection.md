ID: _ctrl flow_  
Preset: Normal

This protection mangles the code in the methods so that decompilers cannot 
decompile the methods.

Parameters
----------

__type__: 
This parameter define how ConfuserEx mangles the method code. Supported values 
are:

- _switch_: 
ConfuserEx would insert a switch-base state machine to reorder the codes.

- _jump_: 
ConfuserEx would inserts jumps in methods to produce traditional spaghetti code.
(**Produces unverifiable modules**)

Default is _switch_.

__predicate__: 
This parameter define how ConfuserEx store the state variable if __type__ is 
set to _switch_. Supported values are:

- _normal_: 
ConfuserEx would use the state variable directly.

- _expression_: 
ConfuserEx would encode the state variable using dynamically generated 
expressions.

- _x86_: 
ConfuserEx would encode the state variable using dynamically generated native 
x86 expressions. (**Produces unverifiable modules**)

Default is _normal_.

__intensity__: 
This parameter is a integer value from 0 to 100, indicates how large is each 
split code block. Default is 60.

__depth__: 
This parameter define how deep is the generated expression if __predicate__ is 
set to _expression_ or _x86_. Default is 4.

__junk__: 
This parameter is a boolean value indicates whether junk codes would be 
inserted. Default is `false`. (**Produces unverifiable modules**)
