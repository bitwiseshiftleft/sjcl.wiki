Cipher Modes
------------

Out of the box, SJCL supports three [cipher modes](http://en.wikipedia.org/wiki/Block_cipher_mode_of_operation):  [CCM](http://en.wikipedia.org/wiki/CCM_mode), [GCM](http://en.wikipedia.org/wiki/Galois/Counter_Mode), and [OCB2](http://en.wikipedia.org/wiki/OCB_mode).

The default cipher mode is CCM, although you can choose any other with a `mode` parameter:
```javascript
sjcl.encrypt("password", "Your plaintext", {mode : "ccm || gcm || ocb2"})
sjcl.decrypt("password", ciphertext) // Mode can be inferred.
```

All three cipher modes are authenticated and confidential.  There's often little to no reason to change the cipher's mode of operation except for compatibility with another system.  OCB2 is the only one of the three that's encumbered by patents in the United States.


Authenticated Data
------------------

All of the cipher modes above support *associated data*--data that's authenticated by the secret key (so it can't be changed), but is un-encrypted (so it can be read by anybody).

Associated data is often used to attach public header information to a ciphertext to allow sorting or indexing without enabling decryption.  Another more security-conscious use would be putting timestamps or counters in the associated data to deter replay attacks.

SJCL puts associated data in the `adata` parameter and assumes that it is either a string or a bit array.

```javascript
sjcl.encrypt("password", "Secrets!", {adata: "Not secrets!"})
```

Unfortunately, there's no way to retrieve the associated data from the `decrypt` function, so you have to decode the message and pull it out yourself:
```javascript
sjcl.decrypt("password", ciphertext) // Look for any thrown errors.

// Output will be a bit array.
sjcl.json.decode(ciphertext).adata
```

Hashing
-------

SJCL supports [SHA-1](http://en.wikipedia.org/wiki/SHA-1), [SHA-256](http://en.wikipedia.org/wiki/SHA-2), and SHA-512, but only SHA-256 is enabled by default.  The other two can be included with the `--with-sha1` or `--with-sha512` options.  (See [[Getting Started]])

Hashing a string is as simple as:
```javascript
sjcl.hash.sha256.hash("Hello World!")
```

The above will return a bit array, which you can convert into a more tractable form with any of the [[Codecs]].  (Bit arrays can also be passed as input for handling encodings other than utf8.)

SJCL hashes can also be used similar to the way that Node.js does hashing:
```javascript
var h = new sjcl.hash.sha256()
h.update(data[0])
...
h.update(data[n - 1])

var out = h.finalize()
```

Hashing this way requires multiple lines of code but makes it easier to handle large files or streams.


HMAC
----

SJCL supports building [HMACs](http://en.wikipedia.org/wiki/Hash-based_message_authentication_code) with any of the implemented hashes.  Once a secret key (*not a password!*) and a hash algorithm have been passed in, they work a lot like a hash.

Their one-line API looks like:
```javascript
var key = ... // Either from an RBG or a PBKDF.
var hmac = new sjcl.misc.hmac(key, sjcl.hash.sha256)

hmac.encrypt("Hello World!") // Contrary to the name, there is no decrypt.
```

And their stream-centric API looks like:
```javascript
var key = ... // Still from an RBG or a PBKDF.
var hmac = new sjcl.misc.hmac(key, sjcl.hash.sha256)

hmac.update(data[0])
...
hmac.update(data[n - 1])

hmac.digest()
```

**Note:**  Once again, the only real purpose of using HMACs in SJCL is for compatibility with other protocols/systems.  If you just want data integrity without confidentiality, using [Authenticated Data](#authenticated-data) may be a safer option.

***

### Footnotes
1.  [sjcl.misc.pbkdf2](http://bitwiseshiftleft.github.io/sjcl/doc/symbols/sjcl.misc.html#.pbkdf2) :  For key derivation and stretching ([More info](http://en.wikipedia.org/wiki/PBKDF2))