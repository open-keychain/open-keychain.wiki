## Keyserver Security
* All pre-configured keyservers use HKPS
* The default keyserver is hkps://hkps.pool.sks-keyservers.net using a pinned certificate (can be found in assets)
* When updating a key from a keyserver, the fingerprint of the downloaded key is checked to match the fingerprint of the existing key

## OpenPGP Security Choices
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

## Key creation defaults
* Similar to [Debian suggestions](https://wiki.debian.org/Subkeys)
* 3 RSA 4096 bit keys:
  * master key: certify flag
  * subkey 1: sign flag
  * subkey 2: encrypt flag
* This allows to strip the master key from the OpenPGP key and use the subkeys alone
* No expiry (see below)

## No expiry?
We don't see any advantages in setting an expiry date for OpenPGP keys.
* If set, the user is required to extend the key before it reaches the expiry date (-> more interaction needed, less usable).
* It does not prevent any attack scenario (if set to e.g. 2 years in the future):
If a secret key is lost, the public key is still valid for 1 year in average and eventually will be used by others to encrypt stuff.
* Some argue that expiry dates help keeping the keyservers clean from valid but unused keys:
Anyone can upload keys with User IDs containing the email and names of other persons, thus it is easy to flood keyservers with valid keys without the consent of the entity who controls the email address.
Thus, expiry dates are no valid fix for a much bigger problem that lies in the way OpenPGP keyservers operate currently.
* In general, OpenPGP keys need to be validated through other channels than keyservers to rely on them.

### Arguments for expiry
from http://blog.josefsson.org/2014/08/26/the-case-for-short-openpgp-key-validity-periods/ (detailed arguments in the blog)
>  1. I don’t trust myself to keep track of a private key (or revocation cert) for 50 years.
>  2. I want people to notice my revocation certificate as quickly as possible.
>  3. I want people to notice other changes to my key (e.g., cipher preferences) as quickly as possible. 

1. The "keep keyservers clean" argument: Anyone can upload keys in your name
2. Updating from keyserver should be done automatically not enforced by short expiry dates.
3. Same as 2)

from https://help.riseup.net/en/security/message-security/openpgp/best-practices
> * You may think that is annoying and you don’t want to deal with it, but it is actually good to be doing this on a regular basis so you keep your OpenPGP skills fresh. It indicates to users that they key is still active, and that the keyholder is using it, and gives you an opportunity to review the current state of your tools, and best practices. Also, many people will not sign a key that has no expiration date!

No real argument here. Just shows that OpenPGP is complex.

#### Revocation certificate
TODO: Yes we must do this. Important TODO

#### Support for Image Attribute Subpacket?
No, in about 99% of all use cases there are better photos to be found in Android's contact database.

### Thesis
* OpenPGP is over-engineered
* Web of Trust has failed
* nobody understands tsigs
* nobody understands different trust levels

### Solution
* Identities **are** certified or **not**
* Alternately, trust is probabilistic. Keys have associated metadata which a potential user may examine to help in deciding whether to use them.  Web-of-trust and Keybase-style "proof" data could be included here, and it seems likely that other flavors of such metadata are likely to arrive.
* Hide Web-of-Trust


# Fingerprints and key IDs
* Don't prefix "0x", average users do not understand this
* handle key IDs like telephone numers
* no monospace for key IDs (do you use monospace on telephone numbers? no)
* Key IDs lower case to better differentiate numbers and letters
* Don't show key ids? (https://www.debian-administration.org/users/dkg/weblog/105)

# Key creation

## User ID comments
Considered harmful, so only in advanced key edit.
See https://www.debian-administration.org/users/dkg/weblog/97

## Password meters
  * ["How Does Your Password Measure Up? The Effect of Strength Meters on Password Creation."](https://www.usenix.org/system/files/conference/usenixsecurity12/sec12-final209.pdf)
  * "Does my password go up to eleven?: the impact of password meters on password selection"


### Relevant links
* https://gist.github.com/coruus/68a8c65571e2b4225a69
* https://help.riseup.net/en/security/message-security/openpgp/best-practices
* https://github.com/coruus/cooperpair
* https://evil32.com/
* https://github.com/lachesis/scallion
* http://blog.cryptographyengineering.com/2014/08/whats-matter-with-pgp.html (also https://news.ycombinator.com/item?id=8174143)
* http://secushare.org/PGP