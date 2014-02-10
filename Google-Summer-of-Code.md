# About OpenPGP Keychain
OpenPGP Keychain is an OpenPGP implementation for Android.
<img src="http://sufficientlysecure.org/wp-content/uploads/openpgp_device-613x1024.png" alt="Drawing" height="512" "width="306" align="right" />
It serves as a key management tool for encryption, decryption, signature generation, and signature verification. We are working together with K-9 Mail to provide email security according to the OpenPGP standard. It also allows encryption of files and provides an API for other developers to use. Thus, other Android applications will hopefully utilize this API in the future.

It can be installed from [Google Play](https://play.google.com/store/apps/details?id=org.sufficientlysecure.keychain).

### Features
* OpenPGP Keychain is Open Source and Free Software (GPLv3+) (-> verifiable cryptography)
* All basic OpenPGP operations: encrypt/decrypt/sign/verify
* NFC/QR code key exchange
* Key management (import/export/sign/upload)
* Import/export of GPG key rings and exported keys from/to the SD card
* Basic keyserver support
* Easy API

# Contribution Guidelines

1. Join the development mailinglist at http://groups.google.com/d/forum/openpgp-keychain-dev
2. Lookout for interesting ideas on this page and choose multiple according to the time you expect to work on them.
3. Tell us about your plans on the mailinglist
4. Read this README, especially the notes about coding style
5. Fork OpenPGP Keychain and contribute code (the best part ;) )
6. Open a pull request on Github. I will help with occuring problems and merge your changes back into the main project.

Additionally, for students participating in the Summer of Code, we encourage to open a blog and write about their progress.

I am happy about every code contribution and appreciate your effort to help us developing OpenPGP Keychain!

# Ideas

### Rewrite keyserver query backend
**Brief explanation:** The current implementation of the OpenPGP HTTP Keyserver Protocol (HKP) is based on parsing HTML output, resulting from a GET request. A better implementation should use machine readable output as specified by the Internet-Draft ["The OpenPGP HTTP Keyserver Protocol (HKP)"](https://tools.ietf.org/html/draft-shaw-openpgp-hkp-00). No meaningful error messages are shown to the user. This should also be fixed according to the Internet-Draft.
Additionally, a way to automatically switch to the next server if one is not reachable should be implemented.

**Expected results:** A revamped backend for keyserver queries.

**Knowledge Prerequisite:** Java programming

**Skill level:** low.

**Mentor:** Dominik Schürmann
