### Current OpenPGP security choices in OpenKeychain
* All pre-configured keyservers use HKPS
* The default keyserver is hkps://hkps.pool.sks-keyservers.net using a pinned certificate (can be found in assets)
* When updating a key from a keyserver, the fingerprint of the downloaded key is checked to match the fingerprint of the existing key
* We never generate v3 signatures, always v4
* We do not import v3 keys (https://github.com/coruus/cooperpair/tree/master/keysteak)
* If a v4 key is imported with a long key id that already exists in the database, the import is canceled. (see https://github.com/coruus/cooperpair/tree/master/pgpv4 for test keys)
* We never use MD5 for generating signatures
* No verification of signatures with MD5 hashes
* Sensible list of [allowed hash algorithms, symmetric encryption algorithms](https://github.com/open-keychain/open-keychain/blob/development/OpenKeychain/src/main/java/org/sufficientlysecure/keychain/pgp/PgpConstants.java)
* Sensible key generation defaults: SHA-256 with AES-256 where possible, preferred ciphers up to date

### ToDo?
Show warning on...
* We still verify v3 signatures
* signatures with RSA 1024

### Key defaults
* Similar to [Debian suggestions](https://wiki.debian.org/Subkeys)
* 3 RSA 4096 keys:
  * 1 master key with certify flag
  * 2 subkeys: one sign and one encrypt subkey
* This allows to strip the master key from the PGP key and use the subkeys alone
* No expiry (see below)

Future: Generate ECC curve25519 keys?

#### No expiry?
We don't see any advantages in setting an expiry date for PGP keys.
If set, the user is required to extend the key before it reaches the expiry date (-> more interaction needed, less usable).
It does not prevent any attack scenario (if set to e.g. 2 years in the future):
If a secret key is lost, the public key is still valid for 1 year in average and eventually will be used by others to encrypt stuff.
Some argue that expiry dates helps keeping the keyservers clean from valid but unused keys:
Anyone could upload keys with User IDs containing the email of others, thus it is easy to flood keyservers with valid keys without the consent of the entity who controls the email address.
Thus, expiry dates are no valid fix for a much bigger problem that lies in the way PGP keyservers operate currently.
In general, PGP keys need to be validated through other channels than keyservers to rely on them.

#### Revocation certificate?
TODO

### Relevant links
* https://gist.github.com/coruus/68a8c65571e2b4225a69
* https://help.riseup.net/en/security/message-security/openpgp/best-practices (I don't agree on setting expiration dates, there is also no explanation why, simply "so you keep your OpenPGP skills fresh" is not enough)
* https://github.com/coruus/cooperpair
* https://evil32.com/
* https://github.com/lachesis/scallion
* http://blog.cryptographyengineering.com/2014/08/whats-matter-with-pgp.html (also https://news.ycombinator.com/item?id=8174143)
* http://secushare.org/PGP