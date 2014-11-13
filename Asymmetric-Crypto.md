Asymmetric crypto first has to be enabled with the `--with-ecc` option (see [[Getting Started]]).  Once enabled, SJCL provides EC-ElGamal (for [Diffie-Hellman exchanges](http://en.wikipedia.org/wiki/Diffie%E2%80%93Hellman_key_exchange)) and [ECDSA](http://en.wikipedia.org/wiki/Elliptic_Curve_Digital_Signature_Algorithm) implementations.


Curves
------

SJCL implements most of the NIST curves:

| Name  | Location             | Good Until |
|-------|--------------------- |-----------:|
| P-192 | sjcl.ecc.curves.c192 | 2020       |
| P-224 | sjcl.ecc.curves.c224 | 2030       |
| P-256 | sjcl.ecc.curves.c256 | >2030      |
| P-384 | sjcl.ecc.curves.c384 | >>2030     |
| K-192 | sjcl.ecc.curves.k192 | 2020       |
| K-224 | sjcl.ecc.curves.k224 | 2030       |
| K-256 | sjcl.ecc.curves.k256 | >2030      |

Curves beginning with a P have a large prime characteristic and are generally the standard choice.

Curves beginning with a K are called Koblitz curves--their defining feature is that they operate in a field of characteristic 2.  Koblitz curves operate faster, but many people are reluctant to use them in practice because small characteristic fields are less understood.

The number at the end of the name denotes the curve's bitsize.  On a curve of `n` bits, the private key is `n` bits and the public key is `2n` bits.


Key Pair Generation
-------------------

Generating a key pair is as simple as choosing the purpose and size:

```javascript
// Curve P-256.  If only a bitsize is given, SJCL assumes a P-* curve.
sjcl.ecc.elGamal.generateKeys(256)
sjcl.ecc.ecdsa.generateKeys(256)

// Curve K-256.
sjcl.ecc.elGamal.generateKeys(sjcl.ecc.curves.k256)
sjcl.ecc.ecdsa.generateKeys(sjcl.ecc.curves.k256)
```

Generating key pairs requires that the DRBG be seeded.  For more information, see [Generating Random Bytes](https://github.com/bitwiseshiftleft/sjcl/wiki/Symmetric-Crypto#generating-random-bytes)

*(Do not use an ElGamal key pair as an ECDSA key pair or vice versa!)*


Serializing Key Pairs
---------------------

Sometimes it's necessary to serialize a public or private key for transmission or storage, so SJCL allows converting keys to and from bit arrays, which can then be fed through any of the [[Codecs]].

```javascript
var pair = sjcl.ecc.elGamal.generateKeys(256)
var pub = pair.pub.get(), sec = pair.sec.get()

// Serialized public key:
pub = sjcl.codec.base64.fromBits(pub.x.concat(pub.y))
// uQuXH/yeIpQq8hCWiwCTIMKdsaX...

// Unserialized public key:
pub = new sjcl.ecc.elGamal.publicKey(
    sjcl.ecc.curves.c256, 
    sjcl.codec.base64.toBits(pub)
)


// Serialized private key:
sec = sjcl.codec.base64.fromBits(sec)
// IXkJSpYK3RHRaVrd...

// Unserialized private key:
sec = new sjcl.ecc.elGamal.secretKey(
    sjcl.ecc.curves.c256,
    sjcl.ecc.curves.c256.field.fromBits(sjcl.codec.base64.toBits(sec))
)
```