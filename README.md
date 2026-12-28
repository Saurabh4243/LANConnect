# LANConnect

Discover devices on your local network and move files between Ubuntu and authorized SFTP or encrypted SMB shares.

**[Download LANConnect 1.0.1 for Ubuntu 24.04 (amd64)](https://github.com/Saurabh4243/LANConnect/releases/download/v1.0.1/lanconnect_1.0.1-1_amd64.deb)** · [Release notes and assets](https://github.com/Saurabh4243/LANConnect/releases/tag/v1.0.1)

## Install

Use Ubuntu 24.04 on a 64-bit Intel or AMD computer. Open a terminal in the folder containing the downloaded installer and run

```bash
sudo apt install ./lanconnect_1.0.1-1_amd64.deb
lanconnect
```

You can also open **LANConnect** from Applications. On first launch, confirm the one-time download of about 93 MB of verified dependencies from PyPI. Allow about 700 MB of free space for setup, plus any Ubuntu dependencies.

The installer is unsigned. To check your download, run `sha256sum lanconnect_1.0.1-1_amd64.deb` and compare the output with the published SHA-256 digest.

```text
56f951be64e44fe40817b3f683151286497fb623eb7b78d925345642531368db
```

## Using LANConnect

- Choose the local network in **Network Scanner** and confirm the range. Only scan networks you have permission to use.
- Open **New connection** to sign in to an authorized SFTP account or an owner-provided SMB 3 share. Verify the SSH host fingerprint directly with the server owner.
- Select files in the remote or local pane and choose **Download** or **Upload**. Manage the queue in **File Transfers**.
- Save trusted profiles and optionally keep passwords or passphrases in your desktop login keyring.

![LANConnect file browser showing sample folders](Files.png)

## Terms and support

LANConnect is free to install and use for personal and organizational purposes. The publisher reserves other rights. Read the [application terms](LICENSE), [privacy guide](PRIVACY.md), [security reporting guidance](SECURITY.md) and [third-party notices](THIRD_PARTY.md).

This repository distributes installers and documentation. For installation problems, see [troubleshooting and removal](RELEASE.md). Never include passwords, private keys or personal network details in public issues.
