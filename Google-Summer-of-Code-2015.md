# Tasks
## Improve keyserver support
* NetCipher or similar library (OkHttp?) for proxy support and Tor support (shadowing keyserver requests -> more privacy?) (https://github.com/open-keychain/open-keychain/issues/1025)
* Fix pull to refresh with lib: https://github.com/liaohuqiu/android-Ultra-Pull-To-Refresh / https://github.com/baoyongzhang/android-PullRefreshLayout, or other
* Make pull to refresh a parallel sync with many threads
* Periodic refresh of keys using a setting, use existing SyncAdapter for periodic schedule
* Replace KeyserverPreference with ListView implementation, redesign add and remove
* Verify that DNS support works

## Backup functionality
* timed reminder
* cloud/imap?

## p-25519 / eddsa support
* requies support from BouncyCastle, too

## More unit tests
* Serious test coverage
* (UI optional)

## Better Material Design

## Tasker Plugin

## Keys in DNSSEC/DANE?
* https://github.com/rtreffer/minidns/issues/7
* http://tools.ietf.org/html/draft-ietf-dane-openpgpkey-00
* http://tools.ietf.org/html/draft-ietf-dane-openpgpkey-usage-00