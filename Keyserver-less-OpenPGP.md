Opportunistic Key Exchange

This does not discuss trust, only key discovery!

  * A: Send normal email with header ``OpenPGP: preference=signencrypt``
  * B: Receiver's normal response email is signed and contains the key as attachment
  * A: Email is received, key is automatically imported and signature verified. Check that key corresponds to sig?
  * A: 3rd email is encrypted+signed in this exchange

[The "OpenPGP" mail and news header field](https://tools.ietf.org/html/draft-josefsson-openpgp-mailnews-header-07)

Tracking in email client bug trackers:
* [Enigmail](https://sourceforge.net/p/enigmail/bugs/627/)
* KMail
* gpg4o
* GPGOL
* GPGTools
* r2mail2
