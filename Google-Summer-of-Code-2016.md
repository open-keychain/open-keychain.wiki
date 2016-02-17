This is a page showing all proposed ideas for our application for the [Google Summer of Code 2016](https://summerofcode.withgoogle.com/).

# About OpenKeychain
[OpenKeychain](https://www.openkeychain.org/) is an OpenPGP implementation for Android.
<img src="http://www.openkeychain.org/public/images/screen1.png" alt="Screenshot" height="512" width="306" align="right" />
Similar to what the well-known GnuPG software does on desktop systems, OpenKeychain primarily serves as a key management tool, but with a stronger focus on usability. Modern mobile devices allow new features like key exchange via QR or NFC, and support for secret keys stored on Yubikey devices.

On its own, OpenKeychain supports encryption, decryption, signature generation, and signature verification of files and text. In addition to stand-alone use, it comes with an API which makes crypto operations available for other apps. At the moment, we are also [actively working on K-9 Mail](https://openkeychain.org/k-9) to bring secure email based on the OpenPGP standard to Android.

OpenKeychain can be installed from [Google Play](https://play.google.com/store/apps/details?id=org.sufficientlysecure.keychain) and [F-Droid](https://f-droid.org/app/org.sufficientlysecure.keychain).

# Prerequisites
* Be a student enrolled at a university
* Solid understanding of Java
* Knowledge of OpenPGP ([RFC 4880](https://tools.ietf.org/html/rfc4880)) is recommended

# Contribution Guidelines
1. Join the development mailinglist at http://groups.google.com/d/forum/openpgp-keychain-dev
2. Read the [README](https://github.com/openpgp-keychain/openpgp-keychain/blob/master/README.md), especially the notes about coding style
3. Fork OpenKeychain and contribute code (the best part ;) )
4. If you have questions ask on the mailinglist, or in #openkeychain on irc.freenode.net!
5. Open a pull request on Github. We will help with occurring problems and merge your changes back into the main project.

We are happy about every code contribution and appreciate your effort to help us developing OpenKeychain!

# "One patch" rule
We require one accepted patch (pull request) from each potential GSoC student, before accepting the student for GSoC participation.  
The reason for this requirement is that you can show us that you have succeeded in building OpenKeychain, and that you have understood a little piece of OpenKeychain's code and are able to improve it. 
This requirement is based on the "two patches" rule applied by projects such as Inkscape and Subsurface.

To make it easier for you to get started, we picked some (hopefully) easy issues for this purpose: https://github.com/openpgp-keychain/openpgp-keychain/issues?labels=simple-one-patch&page=1&state=open

# Google Summer of Code Registration Procedure
1. Have one patch accepted in OpenKeychain (see "one patch" rule)
2. Lookout for interesting ideas on this page and choose multiple according to the time you expect to work on them. You can also propose your own ideas
3. Tell us about your plans on the mailinglist
4. [Apply officially on the Google Summer of Code page](https://summerofcode.withgoogle.com/org-signup/) (**Registration opens on March 14th 2016**)

# Evaluation 
GSoC has two formal evaluation points, at the mid-term and at the end. These evaluations determine if you receive the stipend from Google. In order to receive a pass for the evaluations you will need to show adequate progress toward your project's goals. We have a number of mechanisms to help you meet your goals and get in touch with us and other developers:

* We have a weekly developer meeting on IRC, where all students talk about their last week's progress, challenges and milestones. We will also inform you about our own progress and current plans during this meeting.
* You need to have a public OpenKeychain branch for your code to which you commit regularly. To this end, you will be granted write access to our repository after we accept your first larger pull request.
* Students are encouraged to track their progress and milestones on our [issue tracker](https://github.com/open-keychain/open-keychain/issues).
* You are encouraged to write blog posts for [our website](http://www.openkeychain.org).

Remember: we want you to succeed and we'd like you to stick around. 

# Ideas

This is a list of larger tasks which we have on our roadmap, and which we feel are well suited for GSoC projects.


## Improved Key Search UI
**Brief explanation:** The current dialog for search and import of keys is,
compared to most of our other activities, quite outdated. Besides weaknesses in
UI design, it is lacking a number of features, most notably display of
information from the local database in addition to the data obtained from
keyservers, and download and viewing of keys prior to actual import. However,
these use cases are quite different from what the relevant code was originally
designed for, which is why implementation of those new features will involve
some rewrites.

**Expected results:** Rewritten key search user interface and backend

**Priority:** high

**Knowledge Prerequisite:** Java programming

**Skill level:** medium-high

**Mentor:** Vincent Breitmoser / Adithya Philip

**Contact:** [Mailinglist](http://groups.google.com/d/forum/openpgp-keychain-dev) or over XMPP (Jabber-ID: dominik@dominikschuermann.de)


## Move from Passwords to App Lock Mechanism
**Brief explanation:** At the moment, keys are individually encrypted with
their passphrases, prompting the user for the password before each use (with
possible caching). This is mostly a historical design decision since it's what
GnuPG does. At this point however, we believe that most users are better served
with a simple and easily understandable "app lock" mechanism.

Technically, this task involves moving the encryption of keys from the
operations which work on them into the DataAccessObject. It also makes
re-encryption of secret keys during import necessary, making that an
interactive process.

**Expected results:** Individual passphrase mechanism is replaced by an "App Lock" one

**Priority:** high

**Knowledge Prerequisite:** Java programming

**Skill level:** medium

**Mentor:** Vincent Breitmoser / Adithya Philip

**Contact:** [Mailinglist](http://groups.google.com/d/forum/openpgp-keychain-dev) or over XMPP (Jabber-ID: dominik@dominikschuermann.de)


## Keyserver Sync Preference per Key
**Brief explanation:** While communication with keyservers and upload of keys
is a feature of OpenKeychain which technically works, this area is quite
lacking in usability. Many users have also expressed a desire to keep their
keys off keyservers. A good way to deal with both of these problems is to mark
the user's keys on creation whether they should be distributed via keyservers
or not, and equivalently making other keys aware of whether they are already
available on keyservers or have been obtained by different means. This
information should then be used as a basis to decide how to deal with
publication of certificates, and solve cases where a key has new certifictes
locally but is not updated on keyservers.

**Expected results:** A per-key preference on whether the key should be kept in
sync with keyservers, and relevant behavior based on that preference.

**Priority:** medium

**Knowledge Prerequisite:** Java programming

**Skill level:** medium

**Mentor:** Vincent Breitmoser / Adithya Philip

**Contact:** [Mailinglist](http://groups.google.com/d/forum/openpgp-keychain-dev) or over XMPP (Jabber-ID: dominik@dominikschuermann.de)


## TOFU Trust Model
**Brief explanation:** In addition to the current model of direct
verifications, we would like to add support for a "Trust on First Use" trust
model. This is also in the works in GnuPG, who also have a good [description
of the concept](https://lists.gnupg.org/pipermail/gnupg-devel/2015-July/030150.html)
on their mailing list. The general idea is to optimistically assume that a key
which is initially used to establish communication with any one communication
partner is likely correct, and that if was no man in the middle attack happened
there, all further communication with the same key will be safe as well. To
this end, a list of keys trusted in this way should be maintained, instances of
its use should be counted (how many e-mails did I encrypt to this key? how many
signatures did I receive from it?), and an alarm raised if the same
communication partner switches to a different key.

**Expected results:** Support for a trust model based on the TOFU assumption

**Priority:** medium

**Knowledge Prerequisite:** Java programming

**Skill level:** medium-high

**Mentor:** Vincent Breitmoser / Adithya Philip

**Contact:** [Mailinglist](http://groups.google.com/d/forum/openpgp-keychain-dev) or over XMPP (Jabber-ID: dominik@dominikschuermann.de)


# Secondary Ideas

This is a list of smaller tasks, which we expect to take one or two weeks at most. We encourage students to pick one of these along with their main task in their proposal, because after several weeks of working on one task it can be refreshing to just do something different for a while.


## Detached Signatures
**Brief explanation:**

**Expected results:** 

**Priority:** 

**Knowledge Prerequisite:** Java programming

**Skill level:** medium

**Mentor:** Vincent Breitmoser / Adithya Philip

**Contact:** [Mailinglist](http://groups.google.com/d/forum/openpgp-keychain-dev) or over XMPP (Jabber-ID: dominik@dominikschuermann.de)


## UI Integration Tests
**Brief explanation:**

**Expected results:** 

**Priority:** 

**Knowledge Prerequisite:** Java programming

**Skill level:** medium

**Mentor:** Vincent Breitmoser / Adithya Philip

**Contact:** [Mailinglist](http://groups.google.com/d/forum/openpgp-keychain-dev) or over XMPP (Jabber-ID: dominik@dominikschuermann.de)


## Deterministic Builds
**Brief explanation:**

**Expected results:** 

**Priority:** 

**Knowledge Prerequisite:** Java programming

**Skill level:** medium

**Mentor:** Vincent Breitmoser / Adithya Philip

**Contact:** [Mailinglist](http://groups.google.com/d/forum/openpgp-keychain-dev) or over XMPP (Jabber-ID: dominik@dominikschuermann.de)


## Support Yubikey PIN Change
**Brief explanation:**

**Expected results:** 

**Priority:** 

**Knowledge Prerequisite:** Java programming

**Skill level:** medium

**Mentor:** Vincent Breitmoser / Adithya Philip

**Contact:** [Mailinglist](http://groups.google.com/d/forum/openpgp-keychain-dev) or over XMPP (Jabber-ID: dominik@dominikschuermann.de)


## Improved Yubikey Import
**Brief explanation:**

**Expected results:** 

**Priority:** 

**Knowledge Prerequisite:** Java programming

**Skill level:** medium

**Mentor:** Vincent Breitmoser / Adithya Philip

**Contact:** [Mailinglist](http://groups.google.com/d/forum/openpgp-keychain-dev) or over XMPP (Jabber-ID: dominik@dominikschuermann.de)