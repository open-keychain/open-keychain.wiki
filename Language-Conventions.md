# English

## OpenPGP not PGP/GPG
OpenPGP is the open standard, PGP is a program developed by Phil Zimmermann, GPG is a program developed primarily by Werner Koch. Wikipedia clearly differentiates between the program and the standard.

## OpenPGP terminology
* "keyserver" not "key server", [HKP Draft](http://tools.ietf.org/html/draft-shaw-openpgp-hkp-00)
* "sign" texts and files, but "certify" keys, [RFC4880](http://tools.ietf.org/html/rfc4880)
* "passphrase" not "pass phrase", [RFC4880](http://tools.ietf.org/html/rfc4880)
* ASCII "Armor" not "Armour", [RFC4880](http://tools.ietf.org/html/rfc4880)

## OpenKeychain specific
We try to provide a better terminology when we think that the traditional one is flawed:
* identities instead of user ids
* instead of "sign keys"/"certify keys", we speak of "certify identities", german: "beglaubige Identitäten" (that's what you are doing: certify identities, not the key (nobody understands the abstract definition of key))
* don't speak of public and private keys, only keys (only in rare circumstances (in export?): private key?)


# Other languages
Help us translating at [OpenKeychain on Transifex](https://www.transifex.com/projects/p/open-keychain/).
* Sometimes the translations of Enigmail can help: http://sourceforge.net/p/enigmail/source/ci/master/tree/lang/
* On Transifex, please do not subdivide languages into regions, e.g. don't specify ``Italian (Italy)``, instead please only specify ``Italian``.
* Exception: Put simplified chinese in "zh" (on transifex: ``Chinese``) and traditional chinese in "zh-rTW" (on transifex: ``Chinese (Taiwan``). See http://stackoverflow.com/q/7459367 and http://stackoverflow.com/q/4189875