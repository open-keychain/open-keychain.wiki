This page deals with security choices related to the app in relation to the Android OS. Keep in mind that these decision are not set in stone, they are temporary decisions in an ongoing design process.

### Backup
* ``AndroidManifest.xml`` has ``android:allowBackup="false"``.  
From ``./lint --show AllowBackup``:   
> This may have security consequences for an application. adb backup allows users who have enabled USB debugging to copy application data off of the device. Once backed up, all application data can be read by the user. adb restore allows creation of application data from a source specified by the user. Following a restore, applications should not assume that the data, file permissions, and directory permissions were created by the application itself.

* Due to ``android:allowBackup="false"``, apps such as [Helium](https://play.google.com/store/apps/details?id=com.koushikdutta.backup) will **not** work
* We explicitly do **not** implement a [Backup Agent](http://developer.android.com/guide/topics/data/backup.html), so no keys are transferred to Google's cloud.
* All keys (secret and public) are stored inside the app's sqlite database. It resides in ``/data/data/org.sufficientlysecure.keychain/databases/openkeychain.db``
* Like every app on Android OS, OpenKeychain is [sandboxed to prevent other apps from accessing OpenKeychain's data](https://source.android.com/devices/tech/security/#the-application-sandbox). To emphasize this again: This means that other apps **cannot** access the keys of OpenKeychain under Android's security model.
* There is only one way to get around this: If you install apps that you allow root access or apps that exploit bugs in the Android distribution on your device to do privilege escalation attacks. Even then, apps can only retrieve the secret keys containing the private values in an [encrypted format](http://tools.ietf.org/html/rfc4880#section-5.5.3). Thus, getting the private values requires reading the memory of OpenKeychain while a key is unlocked.

### Why is OpenKeychain's database not encrypted?
* Public keys are public, why encrypt them?
* Secret keys contains private values in encrypted format, see above, encrypting them "again" on top of the encrypted private values makes no sense
* We could use [SQLCipher](https://guardianproject.info/code/sqlcipher/), but I am unsure what attack scenarios this would prevent:
    * Other apps already cannot access Openkeychain's stored data, this is enforced by Android's sandboxing
    * If a malicious app executes an exploit and gains root access, again: It can access the stored but encrypted secret keys, getting the private values requires reading the memory, this attack is not prevented by encrypting the database as they are in memory.
    * We would require another password for unlocking the SQLCipher database, so more inconvenience
    * The only argument, I can think of is protecting against root apps dumping the database and then gaining access to all public keys and thus a nice social graph, but hey, there are easier ways to get that information, maybe simply dumping the address database ;)
    * SQLCipher makes sense for apps such as TextSecure or Threema to protect the **decrypted** messages, but OpenKeychain does not store anything besides keys.


### So how to backup/synchronize keys?
* Synchronize public keys with keyservers -> you achieve the same certifications on all modern OpenPGP clients
* In OpenKeychain, go to the main key list -> Overflow menu -> "Export all keys" -> check "Also export secret keys".

### Passphrase Cache
TODO, also: https://github.com/open-keychain/open-keychain/issues/894


### Attacking passphrase cache with root access

A testkey has been created with the passphrase `zeitgeist`

1. start Android Device Monitor 
2. 'Dump HPROF file' of `org.sufficientlysecure.keychain:passphrase_cache`
3. execute:
```
hprof-conv org.sufficientlysecure.keychain:passphrase_cache.hprof passphrase_cache.hprof
jhat passphrase_cache.hprof
```
1. open `http://localhost:7000`
2. search for **org.sufficientlysecure.keychain.service.PassphraseCacheService$CachedPassphrase**, see [PassphraseCacheService.java#L517](https://github.com/open-keychain/open-keychain/blob/development/OpenKeychain/src/main/java/org/sufficientlysecure/keychain/service/PassphraseCacheService.java#L517)
3. any of the references under `References to this object:` will have the passphrase as instance data member

![](https://github.com/open-keychain/open-keychain/raw/master/Resources/docs/passphrase1.png)
![](https://github.com/open-keychain/open-keychain/raw/master/Resources/docs/passphrase2.png)
![](https://github.com/open-keychain/open-keychain/raw/master/Resources/docs/passphrase3.png)

#### Outcome
Passhrases are in memory, even after timeout! Thus:

Protects against: Attacker taking a misplaced smartphone, were the passphrase is still cached and no unlock screen is enabled -> signs/decrypts things

Does not protect against: memory dumps

#### Why not char[] instead of String?

* Passphrase is already a ``CharSequence`` when retrieved from ``EditText``, thus it is already in memory as something different than ``char[]`` (``String extends CharSequence``)
* Possible solution: http://stackoverflow.com/questions/10393951/getting-a-char-array-from-the-user-without-using-a-string
* Complicates the implementation (pass ``byte[]`` in ``Parcelables`` instead of ``Strings``?)
* No convincing attack scenario (see argument below)

##### Attack scenario?
> Some people believe that you have to overwrite the memory used to store the password once you no longer need it. This reduces the time window an attacker has to read the password from your system and completely ignores the fact that the attacker already needs enough access to hijack the JVM memory to do this. An attacker with that much access can catch your key events.

(from http://stackoverflow.com/a/8881461)

Attack scenario that is left:
* Someone copies the memory of the device physically by accessing the RAM module.
* ``char[]`` would prevent that theft when the passphrase is no longer cached (zeroed out ``char[]``). Strings would still be in memory
* Still no protection against an attacker that copies the memory while the passphrase is cached (window of opportunity)

### Links
* http://blog.sei.cmu.edu/post.cfm/secure-coding-for-the-android-platform
* https://www.securecoding.cert.org/confluence/pages/viewpage.action?pageId=111509535
* https://github.com/mwrlabs/drozer
* http://sseblog.ec-spride.de/tools/flowdroid/