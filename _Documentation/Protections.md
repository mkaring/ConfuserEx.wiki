Protections in ConfuserEx have a unique identifer and a preset indicates the
property of the protections: 

1. **Minimum**:
   The protection provides basic security. All applications are advised to use
   at least this preset.

2. **Normal**: 
   The protection provides normal security for public release. All applications
   are advised to use this preset unless problems occured.

3. **Aggressive**: 
   The protection provides better security with observable performance impact.
   Applications requires strong security are recommended to use this preset.

4. **Maximum**: 
   The protection provides strongest security with possible incompatibility. 
   Applications requires extremely strong security are recommended to use this 
   preset.
   
Protections may have parameters for different behaviors. Currently, ConfuserEx 
has the following built-in protections:

* [[Anti Debug Protection]]
* [[Anti Dump Protection]]
* [[Anti IL Dasm Protection]]
* [[Anti Tamper Protection]]
* [[Constants Protection]]
* [[Control Flow Protection]]
* [[Invalid Metadata Protection]]
* [[Name Protection]]
* [[Protection Hardening]]
* [[Reference Proxy Protection]]
* [[Resources Protection]]
* [[Type Scramble Protection]]
* [[Watermark]]