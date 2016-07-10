Opportunistic Key Exchange

  * A: Send normal email with header ``OpenPGP: preference=signencrypt``
  * B: Receiver's normal response mail is signed and contains the key as attachment
  * A: Email is received, key is automatically imported and signature verified. Check that key corresponds to sig?
  * A: 3rd email is encrypted+signed in this exchange

[The "OpenPGP" mail and news header field](https://tools.ietf.org/html/draft-josefsson-openpgp-mailnews-header-07)


TODOs:
* enable header ``OpenPGP: preference=signencrypt`` in all email clients
* into bug tracker of Enigmail, KMail, etc