# Supported NFC/USB Security Tokens

| Token | Supported? | NFC | USB | sign/ decrypt | setup (put key/ reset) | Implementation |
|------|------|------|------|------|------|------|
| [Fidesmo](https://www.fidesmo.com/) | FULL | ✔ | 𐄂  | ✔ | ✔ | [fork of ykneo-openpgp](https://github.com/fidesmo/ykneo-openpgp) |
| [Gnuk](https://www.fsij.org/gnuk/) | FULL if >= 1.2.5 | 𐄂 | OTG | ✔ | >= 1.2.5 | [gnuk](http://git.gniibe.org/gitweb/?p=gnuk/gnuk.git) |
| [Nitrokey Start](https://www.nitrokey.com) | FULL if >= 1.2.5 | 𐄂 | OTG | ✔ | >= 1.2.5 | [fork of gnuk](https://github.com/Nitrokey/nitrokey-start-firmware) |
| [Nitrokey Pro](https://www.nitrokey.com) | FULL | 𐄂 | OTG | ✔ | ✔ | [nitrokey-pro-firmware CcidLocalAccess.c](https://github.com/Nitrokey/nitrokey-pro-firmware/blob/master/src/ccid/CcidLocalAccess.c) |
| [Nitrokey Storage](https://www.nitrokey.com) | FULL | 𐄂 | OTG | ✔ | ✔ | [nitrokey-storage-firmware OpenPGP_V20.c](https://github.com/Nitrokey/nitrokey-storage-firmware/blob/master/src/CCID/LOCAL_ACCESS/OpenPGP_V20.c) |
| [YubiKey NEO](https://www.yubico.com/products/yubikey-hardware/yubikey-neo/) | FULL | ✔ | OTG | ✔ | ✔ | [ykneo-openpgp](https://github.com/yubico/ykneo-openpgp) |
| [YubiKey 4](https://www.yubico.com/product/yubikey-4-series/) | FULL | 𐄂 | OTG | ✔ | ✔ | closed |
| [YubiKey 4 Nano](https://www.yubico.com/product/yubikey-4-series/) | FULL | 𐄂 | OTG | ✔ | ✔ | closed |
| [YubiKey 4C](https://www.yubico.com/product/yubikey-4-series/) | FULL | 𐄂 | USB-C | ✔ | ✔ | closed |
| [YubiKey 4C Nano](https://www.yubico.com/product/yubikey-4-series/) | FULL | 𐄂 | USB-C | ✔ | ✔ | closed |

# NOT supported

| Token | Supported? | NFC | USB | sign/ decrypt | setup (put key/ reset) | Implementation |
|------|------|------|------|------|------|------|
| [Ledger Nano S](https://www.ledgerwallet.com/products/12-ledger-na𐄂-s) | NO ([#2135](https://github.com/open-keychain/open-keychain/issues/2135)) | 𐄂 | OTG | 𐄂 | 𐄂 | [blue-app-openpgp-card](https://github.com/LedgerHQ/blue-app-openpgp-card) |
| [TREZOR 2](https://trezor.io/) | NO | 𐄂 | OTG | 𐄂 | 𐄂 | Not OpenPGP Card Spec compatible |


## NFC on-card key-gen
Roughly every third key generation on card fails with all tested smart cards and YubiKey NEO. For more details see our [research paper](https://www.ibr.cs.tu-bs.de/papers/schuermann-imwut2017.pdf). OpenKeychain currently generates keys on the smartphones and then moves them to the card.


## No longer manufactured
| Token | Supported? | NFC | USB | sign/ decrypt | setup | Implementation |
|------|------|------|------|------|------|------|
| [SIGILANCE](https://www.sigilance.com/) | FULL | ✔ | 𐄂 | ✔ | ✔ | [fork of ykneo-openpgp](https://github.com/panchromatic/sigilance-openpgp) |

## Are there other compatible security tokens besides the recommended ones?
Besides Fidesmo, YubiKey, we don't know of other NFC-enabled security tokens that support OpenPGP out of the box. You can however buy one of the following products and install [ykneo-openpgp](https://github.com/Yubico/ykneo-openpgp) by yourself. We wouldn't encourage you to do this as it requires to install special tools.

  * [J3D081, JCOP v2.4.2 Card from cryptoshop.com](http://www.cryptoshop.com) (TESTED, works with ykneo-openpgp applet)
  * [JCOP-Card from javacardos.com](http://www.javacardos.com) (TESTED, works with ykneo-openpgp applet)
  * [A22CR & A40CR from javacardos.com](http://www.javacardos.com) (NEEDS HACK; Secure Messaging support needs to be stripped from ykneo-openpgp)
  * [JavaCOS A22 dual interface Java card - 150K from smartcardfocus.us](http://www.smartcardfocus.us) (NOT RECOMMENDED; has issues with RSA signing)
  * [J3A040 or J3A080 from smartcardsource.com](http://www.smartcardsource.com) (NOT TESTED)
  * [J3A040 or J3A080 from motechno.com](http://www.motechno.com) (NOT TESTED)

## Are external USB Smartcard Reader supported?
Not officially. However, you can turn on "Allow untested USB Devices", under experimental settings and try your reader. It must have a CCID interface and you should insert the OpenPGP card before plugging in the reader. We found that Nexus 5X reboots, but Nexus 6P works. Readers on [this page](https://pcsclite.alioth.debian.org/ccid/supported.html) will work with higher probability but we cannot provide any recommendations, we still recommend one of the supported security tokens from the table above. Some discussions about this is in [#1912](https://github.com/open-keychain/open-keychain/issues/1912)

## No OpenPGP support
These security tokens do not support OpenPGP:
* Yubico FIDO U2F Security Keys
* YubiKey Edge (discontinued)
* Other U2F tokens

## How to import an existing key onto a security token?
Follow [https://developers.yubico.com/PGP/Importing\_keys.html](https://developers.yubico.com/PGP/Importing_keys.html)

## How to use two different apps with a USB Security Token (Yubico Authenticator and OpenKeychain)?
Never set one app as the default in Android's selection dialog! Only the app selected in this dialog gets the permission to communicate with the USB device! To reset the default open the app details page and clear the default associations with the button at the bottom.


# OpenPGP Applets

## OpenPGP Card Specification
* https://g10code.com/p-card.html

## OpenPGP applets for Java Cards
* https://github.com/ANSSI-FR/SmartPGP (OpenPGP card spec v3)
* https://github.com/Yubico/ykneo-openpgp (OpenPGP card spec v2)
* https://github.com/FluffyKaon/OpenPGP-Card (not completely following spec)
* https://github.com/jderuiter/javacard-openpgpcard , previously http://sourceforge.net/p/javacardopenpgp/

## Other Implementations
* http://git.gniibe.org/gitweb/?p=gnuk/gnuk.git
* https://github.com/Nitrokey/nitrokey-storage-firmware


# Problems with Smartphones and NFC

* [HTC One M7](https://github.com/open-keychain/open-keychain/issues/990)
* [Samsung Galaxy S3](https://github.com/open-keychain/open-keychain/issues/990)
* [Samsung Galaxy S5 Mini](https://github.com/open-keychain/open-keychain/issues/2179) (APDU chaining, i.e., decryption does not work, probably because NFC stack crashes)
* [Samsung Note 3 LTE (SM-N900W8) running Android 4.3 stock ROM](https://github.com/open-keychain/open-keychain/issues/1484)

## Try out

1. Hold the NEO between your forefinger and thumb with the NEO's "button" facing away from your palm
2. Make sure that the NEO is slightly inset between your thumb and finger - by about 1/4"
3. Place your thumb and forefinger against the back of the HTC One with the NEO parallel to the phone and the NEO's "button" directly over the camera lens.
4. When you do this the NEO will not be touching the phone - but be about 1/4" away from the phone.

Just placing the NEO directly against the back of the phone over the camera lens area mostly led to failed NFC communication attempts and sometimes nothing happening at all. Having the NEO further than about a 1/4" away also resulted in failures.

from [Yubico forum](http://forum.yubico.com/viewtopic.php?f=26&t=1297)
