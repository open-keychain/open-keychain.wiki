This is a page showing all proposed ideas for our application for the [Google Summer of Code 2015](http://www.google-melange.com/gsoc/homepage/google/gsoc2015).

# About OpenKeychain
[OpenKeychain](http://www.openkeychain.org/) is an OpenPGP implementation for Android.
<img src="http://sufficientlysecure.org/wp-content/uploads/openpgp_device-613x1024.png" alt="Drawing" height="512" "width="306" align="right" />
Similar to what the well-known GnuPG software does on desktop systems, OpenKeychain primarily serves as a key management tool, but with a stronger focus on usability. Modern mobile devices allow new features like key exchange via QR or NFC, and support for secret keys stored on Yubikey devices.

On its own, OpenKeychain supports encryption, decryption, signature generation, and signature verification of files and text. In addition to stand-alone use, it comes with an API which makes crypto operations available for other apps. We are actively working together with K-9 Mail to bring secure email based on the OpenPGP standard to Android.

OpenKeychain can be installed from [Google Play](https://play.google.com/store/apps/details?id=org.sufficientlysecure.keychain) and [F-Droid](https://f-droid.org/app/org.sufficientlysecure.keychain).

# Prerequisites
* Be a student enrolled at a university
* Solid understanding of Java

# Contribution Guidelines
1. Join the development mailinglist at http://groups.google.com/d/forum/openpgp-keychain-dev
2. Read the [README](https://github.com/openpgp-keychain/openpgp-keychain/blob/master/README.md), especially the notes about coding style
3. Fork OpenKeychain and contribute code (the best part ;) )
4. If you have questions ask on the mailinglist!
5. Open a pull request on Github. We will help with occurring problems and merge your changes back into the main project.

We are happy about every code contribution and appreciate your effort to help us developing OpenKeychain!

# "One patch" rule
We require one accepted patch (pull request) from each potential GSoC student, before accepting the student for GSoC participation.  
The reason for this requirement is that you can show us that you have succeeded in building OpenKeychain, and that you have understood a little piece of OpenKeychain's code and are able to improve it. 
This requirement is based on the "two patches" rule applied by projects such as Inkscape and Subsurface.

I sorted out some probably easy issues and tagged them: https://github.com/openpgp-keychain/openpgp-keychain/issues?labels=simple-one-patch&page=1&state=open

# Google Summer of Code Registration Procedure
1. Have one patch accepted in OpenKeychain (see "one patch" rule)
2. Lookout for interesting ideas on this page and choose multiple according to the time you expect to work on them. You can also propose your own ideas
3. Tell us about your plans on the mailinglist
4. [Apply officially on the Google Summer of Code page](https://www.google-melange.com/gsoc/homepage/google/gsoc2015) (**Registration opens on March 16, 2015, 7 p.m. UTC.**)

# Evaluation 
GSoC has two formal evaluation points, at the mid-term and at the end. These evaluations determine if you receive the stipend from Google. In order to receive a pass for the evaluations you will need to show adequate progress toward your project's goals.

To help you meet your goals and so that your mentor can better evaluate your progress you need to:

* Track your progress and milestones on our [issue tracker](https://github.com/open-keychain/open-keychain/issues).
* Participate in discussions on our mailinglist
* Have a public OpenKeychain branch for your code to which you commit regularly. To this end, you will be granted write access to our repository after we accept your first larger pull request.
* You are encouraged to write blog posts for [our website](http://www.openkeychain.org).

Remember: we want you to succeed and we'd like you to stick around. 

# Ideas

## Improve keyserver support
* NetCipher or similar library (OkHttp?) for proxy support and Tor support (shadowing keyserver requests -> more privacy?) (https://github.com/open-keychain/open-keychain/issues/1025)
* Fix pull to refresh with lib: https://github.com/liaohuqiu/android-Ultra-Pull-To-Refresh / https://github.com/baoyongzhang/android-PullRefreshLayout, or other
* Make pull to refresh a parallel sync with many threads
* Periodic sync of keys using a setting, use existing SyncAdapter for periodic schedule
* Replace KeyserverPreference with ListView implementation, redesign add and remove
* Verify that DNS support works

## Backup functionality
* timed reminder
* cloud/imap?
* Evaluate approaches
* https://github.com/jberkel/sms-backup-plus
* see Threema, Textsecure backup functionality

## p-25519 / eddsa support
* requires support from BouncyCastle
* see Google's end-to-end
* see Internet-Draft http://www.ietf.org/id/draft-koch-eddsa-for-openpgp-01.txt
* see GnuPG implementation

## More unit tests
* Serious test coverage
* (UI optional)

## Tasker Plugin

## Keys in DNSSEC/DANE?
* https://github.com/rtreffer/minidns/issues/7
* http://tools.ietf.org/html/draft-ietf-dane-openpgpkey-00
* http://tools.ietf.org/html/draft-ietf-dane-openpgpkey-usage-00

## Activity hijack
* pic
https://github.com/open-keychain/open-keychain/issues/841

## Yubikey stuff
student will get yubikey.
* certifications
* pubkey -> secret key for initial yubikey registration
* progressbar
* better error handling
* make as operation

## Passphrase alternatives
* new lockpattern lib
* etc

## Deletion operations
* really delete? -> revocation?
* revocation certificates

## File decryption screen
* open files from OpenKeychain
* decrypt metadata first and display files as list with open/save button
* show recipient key/undisclosed recipient
* support undisclosed recipients in encryption
* "delete after decryption" rework
* detached signatures

## Build process
* gradle-witness, https://github.com/WhisperSystems/gradle-witness
* build gradle plugin for deterministic builds, http://imperceptiblethoughts.com/2013/12/20/reproducible-multi-project-gradle-builds-part-2.html https://wiki.debian.org/ReproducibleBuilds/TimestampsInJarFiles http://code.briarproject.org/akwizgran/sortjar

## privacyBox
https://github.com/dschuermann/privacy-box