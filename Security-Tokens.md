## OpenPGP applets for Java Cards
* https://github.com/ANSSI-FR/SmartPGP (OpenPGP card spec v3)
* https://github.com/Yubico/ykneo-openpgp (OpenPGP card spec v2)
* https://github.com/FluffyKaon/OpenPGP-Card (not completely following spec)
* https://github.com/jderuiter/javacard-openpgpcard , previously http://sourceforge.net/p/javacardopenpgp/

## Other Implementations
* http://git.gniibe.org/gitweb/?p=gnuk/gnuk.git
* https://github.com/Nitrokey/nitrokey-storage-firmware

## Hardware

| Token | Applet | NFC | USB | put key | reset | key gen on-card (NFC) |
|------|------|------|------|------|------|------|
| Fidesmo | [ykneo-openpgp fork](https://github.com/fidesmo/ykneo-openpgp) | works | no | yes | yes | ? |
| YubiKey NEO | [ykneo-openpgp](https://github.com/yubico/ykneo-openpgp) | works | works | yes | yes | ? |
| [SIGILANCE](https://www.sigilance.com/) | [ykneo-openpgp fork](https://github.com/panchromatic/sigilance-openpgp) | works | no | yes | yes | ? |
| GNUK |  | no | ? | ? | ? | ? |
| Nitrokey Start |  | no | ? | ? | ? | ? |
| Nitrokey Storage |  | no | ? | ? | ? | ? |
| Nitrokey Pro |  | no | ? | ? | ? | ? |
| [TREZOR 2](https://trezor.io/) |  | no | ? | ? | ? | ? |