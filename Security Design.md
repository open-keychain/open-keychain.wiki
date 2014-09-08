* All pre-configured keyservers use HKPS
* The default keyserver is hkps://hkps.pool.sks-keyservers.net using a pinned certificate (can be found in assets)
* when updating a key from a keyserver, the fingerprint of the downloaded key is checked to match the fingerprint of the existing key
* we never generate v3 signatures, always v4
* we never use MD5 for generating signatures
* We do not import v3 keys (https://github.com/coruus/cooperpair/tree/master/keysteak)
* If a v4 key is imported with a long key id that already exists in the database, the import is canceled. (see https://github.com/coruus/cooperpair/tree/master/pgpv4 for test keys)
* Sensible key generation defaults: SHA-256 with AES-256 where possible, preferred ciphers up to date

ToDo:
* re-certification: https://github.com/open-keychain/open-keychain/issues/523
* test with android pentesting software
* moarr tests

Questionable:
* We still verify v3 signatures
* Are we still verifying sigs with MD5? (test!)

Relevant websites:
* https://github.com/coruus/cooperpair
* https://evil32.com/
* https://github.com/lachesis/scallion
* http://blog.cryptographyengineering.com/2014/08/whats-matter-with-pgp.html (also https://news.ycombinator.com/item?id=8174143)

Android Security:
* http://blog.sei.cmu.edu/post.cfm/secure-coding-for-the-android-platform
* https://www.securecoding.cert.org/confluence/pages/viewpage.action?pageId=111509535
* https://github.com/mwrlabs/drozer
* http://sseblog.ec-spride.de/tools/flowdroid/

Other:
* OpenITP (https://prb.openitp.org/developers.html).