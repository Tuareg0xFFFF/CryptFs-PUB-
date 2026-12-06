# CryptFs Vault

**The gocryptfs client for iPhone, iPad and Mac.**

CryptFs Vault opens and creates encrypted vaults in the [gocryptfs](https://github.com/rfjakob/gocryptfs) format. You can use the same vault with gocryptfs on Linux and with CryptFs on your Apple devices. The app shows on your device as "CryptFs".

[![Download on the App Store](https://developer.apple.com/assets/elements/badges/download-on-the-app-store.svg)](https://apps.apple.com/app/cryptfs-vault/id6829277063)

One purchase (US $3.99) is for iPhone, iPad and Mac. There is no subscription, no account and no data collection.

<p>
  <img src="images/iphone-vaults.jpg" alt="The vault list on iPhone" width="230">
  <img src="images/iphone-documents.jpg" alt="The files in a vault on iPhone" width="230">
  <img src="images/iphone-unlock.jpg" alt="The unlock screen with the Face ID switch on iPhone" width="230">
</p>

<img src="images/mac-documents.jpg" alt="The vault list and the files of a vault on Mac" width="720">

## What it does

- It opens vaults in iCloud Drive, in Dropbox or in a folder on your device.
- It shows each vault in the Files app and in Finder. Thus other apps can open and save the files.
- It creates new vaults. gocryptfs on Linux and macOS mounts them.
- It unlocks a vault with the password, or with Face ID or Touch ID.
- It encrypts and decrypts on your device. The storage service gets only encrypted contents and encrypted names.
- It is a native app: one Swift code base for iPhone, iPad and Mac.

## Use a vault from Linux on your iPhone

1. On Linux, make the vault in a folder that your storage service syncs. Example: `gocryptfs -init ~/Dropbox/Vaults/Work`
2. In CryptFs, tap **+** (Add Vault).
3. Below "Open an Existing Vault", select **Dropbox**, **iCloud Drive** or **Folder…**.
4. Select the folder that contains `gocryptfs.conf`.
5. Type the password of the vault.
6. Optional: turn on "Allow Unlock with Face ID".

The vault then shows in CryptFs, and in the Files app or Finder. Changes that you make go back to the same folder, and gocryptfs on Linux sees them.

## Compatibility with gocryptfs

| Vault | Read | Write |
|---|---|---|
| `gocryptfs -init` with the default options (gocryptfs 2.x) | Yes | Yes |
| `-xchacha` (XChaCha20-Poly1305) | Yes | Yes |
| `-plaintextnames` | Yes | Yes |
| `-deterministic-names` | Yes | Yes |
| `-longnamemax` | Yes | Yes |
| gocryptfs 1.x vaults | Yes | No |
| Reverse mode (`-reverse`), AES-SIV | No | No |
| FIDO2 security key | No | No |
| Vaults from gocryptfs before 1.0 | No | No |

CryptFs tells you when it finds a vault that it cannot open.

### How the compatibility is tested

- CryptFs is an independent implementation in Swift. It contains no gocryptfs code.
- The tests read reference vaults that the real gocryptfs made.
- A round-trip test runs against the real gocryptfs on Linux (versions 2.6.1 and 2.7.0). CryptFs writes a vault, and gocryptfs mounts it and compares each file. The test also does the reverse.
- The vaults that CryptFs writes pass `gocryptfs -fsck`.

### Limits

- CryptFs shows symbolic links, but it does not create them.
- CryptFs writes full files. A small change to a large file uploads the full file again.
- From version 1.1.1, CryptFs stores the name of a new file in the Unicode form NFC, the same as gocryptfs 2.7 on macOS. Files that are already in a vault keep their names.
- CryptFs needs iOS 18, iPadOS 18 or macOS 15, or later.

## Source code and trust

CryptFs is closed source. The vault format is the open gocryptfs format, so you do not depend on CryptFs: you can always open your vaults with gocryptfs itself.

CryptFs is not part of the gocryptfs project. Thank you to the gocryptfs developers for the software and for the clear documentation of the format.

## Help and privacy

- [Support](SUPPORT.md): help, bug reports and feature requests
- [Privacy Policy](PRIVACY.md): CryptFs collects no data
- Questions and bug reports: [open an issue](https://github.com/Tuareg0xFFFF/CryptFs-PUB-/issues)

Do not put a vault password, a `gocryptfs.conf` file or encrypted files into a public issue.
