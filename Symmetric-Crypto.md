Ciphers
-------

Currently, AES is the only implemented cipher.


Cipher Modes
------------

Out of the box, SJCL supports three [cipher modes](http://en.wikipedia.org/wiki/Block_cipher_mode_of_operation):  [CCM](http://en.wikipedia.org/wiki/CCM_mode), [GCM](http://en.wikipedia.org/wiki/Galois/Counter_Mode), and [OCB2](http://en.wikipedia.org/wiki/OCB_mode).

The default cipher mode is CCM, although you can choose any other with a `mode` parameter:
```javascript
sjcl.encrypt("password", "Your plaintext", {mode : "ccm || gcm || ocb2"})
sjcl.decrypt("password", ciphertext) // Mode can be inferred.
```

All three cipher modes are authenticated and confidential.  There's often little to no reason to change the cipher's mode of operation except for compatibility with another system.  OCB2 is the only one of the three that's encumbered by patents in the United States.