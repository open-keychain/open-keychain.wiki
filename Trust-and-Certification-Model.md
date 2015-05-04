### Decrypt/Verify Cases

| verify/dec | Case | Action | Color | Explanation |
|-----       |----- |----    |------ |------       |
| verify | No signature | shown on top | red | Not a real error, TODO: maybe overlay? |
|  | master key expired | simple error | red | In most cases: Passphrase or secret key lost, key expired after some time, no real attack in 99% of the cases|
| | master key revoked | hard error (overlay) | red | Secret key stolen, used on a compromised device |
| | Unknown master key | Lookup button | red | Maybe change to automatic download in most cases? Currently red, because without a key it says nothing and can be at worst revoked/wrong sig, etc. | 
| | subkey expired | | red | see master key expired |
| | subkey revoked | | red | see master key revoked |
| | Insecure signature key crypto | no action currently | red | TODO: Show error for insecure crypto | 
| | Invalid signature | no action currently | red | attack | 
| | Confirmed key | - | green | everything good | 
| | Unconfirmed key | - | orange | not certified yet | 
| dec | No encryption | shown on top | red | Not a real error, maybe overlay? |
| | master key expired | nothing | - | TODO: implement? |
| | master key revoked | nothing | - | TODO: implement? |
| | subkey key expired | nothing | - | TODO: implement? |
| | subkey key revoked | nothing | - | TODO: implement? |
| | Insecure dec key crypto | nothing | - | TODO: implement? | 

### Key Confirmations

see https://github.com/open-keychain/open-keychain/blob/development/OpenKeychain/src/main/res/raw/help_certification.html

### Trust
* We do not support "trust signatures" because they are rarely used and complex to implement.
* There are currently no plans to switch to a more complex model (like ownertrust). 

### Certification screen
* Selection of names only, emails are grouped under names
* Do not allow selection of keyserver, this only confuses users where to upload the key (keyservers are federated). If the user really needs a separate un-federated keyserver, she can set the keyserver using the preferences as the preferred one.
* Instead of upload key, talk of "synchronize key"

### Reasons
* Email verification is too difficult to implement in an automatic fashion (requires certifying the user ids separately and sending these pub keys to the email addresses, then receive all those keys and import them again.)
* Names as a reality anchor: By asking the user if the person you see/hear corresponds to the key you received you prevent injection of keys with names from other people.