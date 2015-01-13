KB = Keybase.io. OKC = OpenKeychain. Yubi = YuiKey Neo

When all this is working together, the experience is very compelling.  What works: 

- I can discover keys & import them from KB & SKS Keyservers automatically and nicely, it’s called “Cloud search”. Since OKC integrates with the Android Contacts list, and usually you want to communicate with people in your contacts, the amount of awkward mobile-screen typing is minimal.
- On the mobile device, I can sign and decrypt just by slapping the Yubi to the back of the Android, because OKC will (optionally, right?) remember the PIN for you. No passphrase!

What isn’t polished yet, or civilian-acceptable:

- Generating the keypair on the Yubi means I have to run its own dorky command-line program to get it into the right mode, then some gpg commands to finish the job. 
- Since the private key stays inside the Yubi, I can’t put it in the KB website, which means I have to use the command-line for everything, and civilians just won’t use command lines.
- The vast majority of keys generated in GPG-land have a UserID that begins with the person’s name. KB-generated keys UserIDs begin with “keybase.io/whoever” so it’s extra work to produce a nice-looking keychain listing sorted by actual human name or email.
- Moving my own keypair into OKC: I export the keypair from gpg and put it in DropBox and import it to OKC. I want to do this by putting the Yubi on the back of the Android.
- NFC stands for Near-Field Communication and they mean NEAR. In practice, it means the Yubi can’t be on a physical keychain with my home/bike keys, because it won’t lie flat agains the Android, and the Android can’t have one of those nice cases to keep it from shattering when dropped.
- There’s an OKC bug where I can’t use Android sharing to send encrypted texts for Yubi-based decryption, I have to copy & decrypt from the clipboard.



