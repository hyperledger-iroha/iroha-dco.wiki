Iroha uses this public encryption and cryptographic hash.
- ed25519
- sha3

# ed25519

[ed25519](https://ed25519.cr.yp.to/)

# sha3
Iroha uses the SHA-3 series.  
As a reason for that, SHA-3 is designed to resist Collision, "second preimage attack
(an attack for obtaining a message giving the same hash value for a given message)"
and "length-extension attacks (y = H(secret + x) and if  attacker knows value of y, x,
 they can  obtain value of (Secret + x + z) without the value of secret) " by contrast with SHA-2.  
So, it is the most secure of the current Hash algorithm.  
[keccak](http://keccak.noekeon.org/)  

sample  
```
sha3_256(iroha) = 91f2d81f6008bb98bb79e28b227f02b91b2642ad945213c2c1715d934feace01
```
