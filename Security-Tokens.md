
## Hardware

| Token | Supported? | NFC | USB | sign/decrypt | put key | reset | key gen on-card (NFC) | Implementation |
|------|------|------|------|------|------|------|------|------|
| [Fidesmo](https://www.fidesmo.com/) | FULL | yes | no | yes | yes | ? | [1] | [ykneo-openpgp fork](https://github.com/fidesmo/ykneo-openpgp) |
| [YubiKey NEO](https://www.yubico.com/products/yubikey-hardware/yubikey-neo/) | FULL | yes | yes | yes | yes | yes | [1] | [ykneo-openpgp](https://github.com/yubico/ykneo-openpgp) |
| [SIGILANCE](https://www.sigilance.com/) | FULL | yes | no | yes | yes | yes | ? | [ykneo-openpgp fork](https://github.com/panchromatic/sigilance-openpgp) |
| [Nitrokey Pro](https://www.nitrokey.com) | PARTIALLY | no | yes | yes | broken! | ? | ? | [own](https://github.com/nitrokey) |
| [GNUK](https://www.fsij.org/gnuk/) | NO | no | ? | ? | ? | ? |? |  |
| [Nitrokey Start](https://www.nitrokey.com) | NO | no | ? | ? | ? |? | ? |  |
| [Nitrokey Storage](https://www.nitrokey.com) | NO | no | ? | ? | ? |? | ? |  |
| [TREZOR 2](https://trezor.io/) | NO | no | ? | ? | ? | ? |? | proprietary protocol |

[1] roughly every third key generation on card fails. For more details see our [research paper](https://www.ibr.cs.tu-bs.de/papers/schuermann-imwut2017.pdf). OpenKeychain currently generates keys on the smartphones and then moves them to the card.

## OpenPGP applets for Java Cards
* https://github.com/ANSSI-FR/SmartPGP (OpenPGP card spec v3)
* https://github.com/Yubico/ykneo-openpgp (OpenPGP card spec v2)
* https://github.com/FluffyKaon/OpenPGP-Card (not completely following spec)
* https://github.com/jderuiter/javacard-openpgpcard , previously http://sourceforge.net/p/javacardopenpgp/

## Other Implementations
* http://git.gniibe.org/gitweb/?p=gnuk/gnuk.git
* https://github.com/Nitrokey/nitrokey-storage-firmware
