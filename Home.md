The Stanford Javascript Crypto Library is a project by the Stanford Computer Security Lab to build a secure, powerful, fast, small, easy-to-use, cross-browser library for cryptography in Javascript.

SJCL is easy to use: simply run
```javascript
sjcl.encrypt("password", "data")
```
to encrypt data, or 
```javascript
sjcl.decrypt("password", "encrypted-data")
```
 to decrypt it. For users with more complex security requirements, there is a much more powerful API, described in the [technical documentation](http://bitwiseshiftleft.github.io/sjcl/doc/) and illustrated in this [demo page](http://bitwiseshiftleft.github.io/sjcl/demo/).

SJCL is small but powerful. The [minified version](http://bitwiseshiftleft.github.io/sjcl/sjcl.js) of the library is under 6.4KB compressed, and yet it posts impressive speed results.

SJCL is secure. It uses the industry-standard AES algorithm at 128, 192 or 256 bits; the SHA256 hash function; the HMAC authentication code; the PBKDF2 password strengthener; and the CCM and OCB authenticated-encryption modes. Just as importantly, the default parameters are sensible: SJCL strengthens your passwords by a factor of 1000 and salts them to protect against rainbow tables, and it authenticates every message it sends to prevent it from being modified. We believe that SJCL provides the best security which is practically available in Javascript. (Unforunately, this is not as great as in desktop applications because it is not feasible to completely protect against code injection, malicious servers and side-channel attacks.)

SJCL is cross-browser. We hope. We've tested it on all the install browsers on the security lab computers (including various versions of Internet Explorer, Chrome, Firefox, Safari and Opera on Mac, Linux and Windows) and on the rhino engine, but still need to do more comprehensive testing. We have a [test page](http://bitwiseshiftleft.github.io/sjcl/browserTest/) up on this site; if it reports any failures, please [report an issue](http://github.com/bitwiseshiftleft/sjcl/issues).

SJCL is open. You can use, modify and redistribute it under a BSD license or under the GNU GPL, version 2.0 or higher.

SJCL also supports elliptic curve cryptography (ECDH public key encryption and ECDSA signatures). If you want to use it, you will have to compile your own version of sjcl.js

SJCL was written by Emily Stark, Mike Hamburg and Dan Boneh at Stanford University. Special thanks to Aldo Cortesi and Roy Nicholson for reporting bugs in earlier versions of SJCL. A [whitepaper](http://bitwiseshiftleft.github.io/sjcl/acsac.pdf) on SJCL (also by Emily Stark, Mike Hamburg and Dan Boneh) was published in the 2009 [Annual Computer Security Applications Conference](http://www.acsac.org/).
