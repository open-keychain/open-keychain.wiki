
## Hardware

| Token | Implementation | NFC | USB | sign/decrypt | put key | reset | key gen on-card (NFC) |
|------|------|------|------|------|------|------|------|
| [Fidesmo](https://www.fidesmo.com/) | [ykneo-openpgp fork](https://github.com/fidesmo/ykneo-openpgp) | yes | no | yes | yes | ? |
| [YubiKey NEO](https://www.yubico.com/products/yubikey-hardware/yubikey-neo/) | [ykneo-openpgp](https://github.com/yubico/ykneo-openpgp) | yes | yes | yes | yes | yes | ? |
| [SIGILANCE](https://www.sigilance.com/) | [ykneo-openpgp fork](https://github.com/panchromatic/sigilance-openpgp) | yes | no | yes | yes | yes | ? |
| [Nitrokey Pro](https://www.nitrokey.com) | [own](https://github.com/nitrokey) | no | yes | yes | broken! | ? | ? |
| [GNUK](https://www.fsij.org/gnuk/) |  | no | ? | ? | ? | ? |? |
| [Nitrokey Start](https://www.nitrokey.com) |  | no | ? | ? | ? |? | ? |
| [Nitrokey Storage](https://www.nitrokey.com) |  | no | ? | ? | ? |? | ? |
| [TREZOR 2](https://trezor.io/) | proprietary protocol | no | ? | ? | ? | ? |? |

## OpenPGP applets for Java Cards
* https://github.com/ANSSI-FR/SmartPGP (OpenPGP card spec v3)
* https://github.com/Yubico/ykneo-openpgp (OpenPGP card spec v2)
* https://github.com/FluffyKaon/OpenPGP-Card (not completely following spec)
* https://github.com/jderuiter/javacard-openpgpcard , previously http://sourceforge.net/p/javacardopenpgp/

## Other Implementations
* http://git.gniibe.org/gitweb/?p=gnuk/gnuk.git
* https://github.com/Nitrokey/nitrokey-storage-firmware
