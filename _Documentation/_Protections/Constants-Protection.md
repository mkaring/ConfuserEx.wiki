ID: _constants_  
Preset: Normal

This protection encodes and compresses constants (numbers, strings, and 
initializers) in the code.

Parameters
----------

__mode__: 
This parameter define the way ConfuserEx encode the constants. Supported values 
are:

- _normal_:
ConfuserEx would use static algorithms with random parameters to encode the 
constants.

- _dynamic_: 
ConfuserEx would use dynamically generated algorithms to encode the constants.

- _x86_: 
ConfuserEx would use dynamically generated native x86 expressions to encode the 
constants. (**Produces unverifiable modules**)

Default is _normal_.

__decoderCount__: 
This parameter is an integer value defining how many constant decoder 
ConfuserEx would generate. Default is 5.

Since each decoder has slight differences, more decoders would make manual 
decoding of constants by attackers more annoying, but the result file size 
would increase.

__elements__: 
This parameter defines what type of constants would be encoded. Possible values 
are a combination of:

- _S_: 
String constants (excluding primitive constants)

- _N_: 
Numeric constants (excluding primitive constants)

- _P_: 
Primitive constants (empty strings and commonly used numbers, e.g. 0, -1, 1, 2, 
etc.)

- _I_: 
Array initializer (Those using RuntimeHelpers.InitializeArray)

The value is case-insensitive. For example, a value of "SI" indicates non-empty 
strings and initializers should be encoded. Default is "SI".

__cfg__:
This parameter is a boolean value whether decoding of constants are based on a 
control flow dependent state variable. Default is `false`.

Enabling it would greatly enhance the strength of protection but the runtime 
performance may have a impact.
