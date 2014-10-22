This page deals with security choices related to the app in relation to the Android OS. Keep in mind that these decision are not set in stone, they are temporary decisions in an ongoing design process.

### App Security
TODO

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

Based on https://fluidnexus.net/blog/post/6

1.   Start OpenKeychain

2.   Sign something, caching the passphrase

3.   Open a shell and execute these commands:
     ```bash
someuser@somehost platform-tools> ./adb shell
$ su
$ chmod 777 /data/misc
$ ps
USER     PID   PPID  VSIZE  RSS     WCHAN    PC         NAME
[...snip...]
app_110   17973 2381  217088 24612 ffffffff afd0ee48 S org.sufficientlysecure.keychain
shell     18061 2390  648    336   c031b39c afd0eafc S /system/bin/sh
root      18062 18061 648    336   c031b39c afd0eafc S sh
app_107   18064 2381  209388 15956 ffffffff afd0ee48 S com.noshufou.android.su
root      18071 18062 796    336   00000000 afd0dbbc R ps
$ kill -10 17973
$ ls /data/misc
bluetoothd
bluetooth
keystore
vpn
systemkeys
radio
wifi
dhcp
heap-dump-tm1313820900-pid16096.hprof
heap-dump-tm1313854763-pid17973.hprof
$ cp /data/misc/heap-dump-tm1313854763-pid17973.hprof /sdcard/
someuser@somehost platform-tools> ./adb pull /sdcard/heap-dump-tm1313854763-pid17973.hprof .
2666 KB/s (4361160 bytes in 1.597s)
someuser@somehost platform-tools> ../tools/hprof-conv heap-dump-tm1313854763-pid17973.hprof apg.hprof
someuser@somehost platform-tools> jhat apg.hprof
     ```

4.   Open a browser with ``http://localhost:7000`` and find ``CachedPassphrase`` class, see [PassphraseCacheService.java#L517](https://github.com/open-keychain/open-keychain/blob/development/OpenKeychain/src/main/java/org/sufficientlysecure/keychain/service/PassphraseCacheService.java#L517)

### API Security
See [[API wiki page|API-Design]]

### Links
* http://blog.sei.cmu.edu/post.cfm/secure-coding-for-the-android-platform
* https://www.securecoding.cert.org/confluence/pages/viewpage.action?pageId=111509535
* https://github.com/mwrlabs/drozer
* http://sseblog.ec-spride.de/tools/flowdroid/