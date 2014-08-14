ToDo:
* re-certification: https://github.com/open-keychain/open-keychain/issues/523
* stop importing v3 keys: https://github.com/open-keychain/open-keychain/issues/742
* handle v4 key id collisions: https://github.com/coruus/cooperpair/tree/master/pgpv4
* test with android pentesting software
* moarr tests

Done:
* we pin the sks-keyserver certificate (can be found in assets)
* when updating a key from a keyserver, the fingerprint is checked after download to match the existing key
* we never generate v3 signatures, always v4
* we never use MD5 for generating signatures

Questionable:
* We still verify v3 signatures
* We still verify sigs with MD5?

Relevant websites:
* https://github.com/coruus/cooperpair
* https://evil32.com/
* https://github.com/lachesis/scallion
* http://blog.cryptographyengineering.com/2014/08/whats-matter-with-pgp.html