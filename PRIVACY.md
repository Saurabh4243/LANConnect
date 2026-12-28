# LANConnect privacy and data removal

LANConnect has no developer-operated account system, analytics, crash reporting, or automatic device discovery. The Ubuntu installer uses APT. First launch downloads Python packages from PyPI and its file servers after confirmation. Those services receive ordinary download requests, including the client IP and package names. A changed dependency list or a cleared runtime cache can trigger another download.

The dashboard reads local interface and routing information. An approved scan runs Nmap on the selected local range and can issue DNS lookups. Service checks query Avahi for the selected service type and filter results for the selected interface and address. DNS, discovery and connection traffic can be visible to network operators and servers.

When you connect, the chosen server receives the account information and authentication exchange needed for the selected protocol. File operations send requests and file contents to the chosen endpoint. Select only authorized servers and verify SSH fingerprints with their owners. RustDesk runs separately under its own settings and privacy practices.

LANConnect stores device history, profile metadata, SSH key fingerprints, local and remote file paths, and audit events under `$XDG_DATA_HOME/lanconnect`, normally `~/.local/share/lanconnect`. The local database has owner-only file permissions and is unencrypted. Entries do not expire automatically. Secret storage is optional and uses the desktop login keyring. The runtime cache is normally under `~/.cache/lanconnect`.

To remove data, forget each saved credential in Saved Connections first. Disconnect, quit and remove the app, then remove the LANConnect data and cache folders using the file manager if you no longer need them. Deleting the data folder also removes SSH trust decisions. Copies of downloaded files, exports and backups remain wherever you saved them.
