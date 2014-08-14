ToDo:
* re-certification: https://github.com/open-keychain/open-keychain/issues/523
* stop importing v3 keys: https://github.com/open-keychain/open-keychain/issues/742
* handle v4 key id collisions: https://github.com/coruus/cooperpair/tree/master/pgpv4
* test with android pentesting software
* moarr tests

Done:
* we pin the sks-keyserver certificate (can be found in assets)
* when updating a key from a keyserver, the fingerprint is checked after download to match the existing key