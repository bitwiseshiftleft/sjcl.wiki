Cipher Modes
------------

Out of the box, SJCL supports three [cipher modes](http://en.wikipedia.org/wiki/Block_cipher_mode_of_operation):  [CCM](http://en.wikipedia.org/wiki/CCM_mode), [GCM](http://en.wikipedia.org/wiki/Galois/Counter_Mode), and [OCB2](http://en.wikipedia.org/wiki/OCB_mode).

The default cipher mode is CCM, although you can choose any other with a `mode` parameter:
```javascript
sjcl.encrypt("password", "Your plaintext", {mode : "ccm || gcm || ocb2"})
sjcl.decrypt("password", ciphertext) // Mode can be inferred.
```

All three cipher modes are authenticated and confidential.  There's often little to no reason to change the cipher's mode of operation except for compatibility with another system.  OCB2 is the only one of the three that's encumbered by patents in the United States.


Hashing
-------

SJCL supports [SHA-1](http://en.wikipedia.org/wiki/SHA-1), [SHA-256](http://en.wikipedia.org/wiki/SHA-2), and SHA-512, but only SHA-256 is enabled by default.  The other two can be included with the `--with-sha1` or `--with-sha512` options.  (See [[Getting Started]])

Hashing a string is as simple as:
```javascript
sjcl.hash.sha256.hash("Hello World!")
```

The above will return a bit array, which you can convert into a more tractable form with any of the [[Codecs]].  (Bit arrays can also be passed as input for handling encodings other than utf8.)