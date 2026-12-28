# LANConnect 1.0.1 for Ubuntu 24.04

Discover devices on your private network, connect to an authorized SFTP account or encrypted SMB share, and transfer files in a two-pane desktop browser.

## Install

Download **lanconnect_1.0.1-1_amd64.deb** for Ubuntu 24.04 on a 64-bit Intel or AMD computer. An internet connection is required for setup. From the folder containing the installer, run

```bash
sudo apt install ./lanconnect_1.0.1-1_amd64.deb
lanconnect
```

You can also launch **LANConnect** from Applications. Use your ordinary desktop account. Confirm the first-run download of roughly 93 MB of dependencies from PyPI. Allow about 700 MB of free space during setup in addition to Ubuntu dependencies.

## Changes since the local build

- The smaller installer now downloads dependencies directly from PyPI as the desktop user and checks each file against the release's SHA-256 hashes.
- First-run setup now has a progress dialog and a retry path. No setup downloads run in package installation scripts.
- The package includes privacy information and third-party notices. Each account has its own runtime cache and device history.

## Scope and limitations

This release supports Ubuntu 24.04 amd64. It has one interactive file session and one running transfer at a time. SMB requires encryption and an owner-provided share name. SSH uses SFTP with password or private key authentication. RustDesk is optional. Discovery requires explicit permission. MAC addresses and vendors may be unavailable to non-root users.

The package is unsigned. The release includes SHA256SUMS. For troubleshooting, run `lanconnect --setup` from a terminal. To uninstall, close the application and run `sudo apt remove lanconnect`. Uninstalling preserves local data and keyring entries.
