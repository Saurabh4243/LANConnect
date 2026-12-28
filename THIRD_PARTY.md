# Third-party software

The public installer contains LANConnect's own code and assets. Ubuntu supplies system packages, including Python, Avahi, Nmap and GNOME Keyring. The application calls Nmap and Avahi as external commands. RustDesk is separately installed and optional.

First-run setup downloads unmodified Python wheels directly from PyPI. The table lists upstream metadata and project links. The full license texts and upstream package notices govern use of the libraries. Exact download hashes are in requirements-ubuntu.lock. Where supplied by upstream, package notices are in the corresponding .dist-info folders in the runtime cache.

LANConnect uses Qt via the PySide6 Essentials bindings and Shiboken6 from The Qt Company and contributors. These shared libraries are loaded dynamically. See [Qt licensing](https://www.qt.io/development/open-source-lgpl-obligations), [Qt sources](https://download.qt.io/archive/qt/), [Qt for Python sources](https://download.qt.io/archive/QtForPython/) and the installed Ubuntu license texts /usr/share/common-licenses/LGPL-3 and /usr/share/common-licenses/GPL-3. To use a compatible replacement library, close LANConnect and replace the relevant library under the current runtime directory in ~/.cache/lanconnect, or run the source project in a Python environment with your modified bindings.

| Project | Version | Upstream license |
| --- | --- | --- |
| [bcrypt](https://pypi.org/project/bcrypt/5.1.0/) | 5.1.0 | Apache-2.0 |
| [cffi](https://pypi.org/project/cffi/2.1.1/) | 2.1.1 | MIT-0 |
| [cryptography](https://pypi.org/project/cryptography/51.0.1/) | 51.0.1 | Apache-2.0 OR BSD-3-Clause |
| [invoke](https://pypi.org/project/invoke/3.0.3/) | 3.0.3 | BSD-2-Clause |
| [jaraco.classes](https://pypi.org/project/jaraco.classes/3.4.0/) | 3.4.0 | MIT |
| [jaraco.context](https://pypi.org/project/jaraco.context/6.1.2/) | 6.1.2 | MIT |
| [jaraco.functools](https://pypi.org/project/jaraco.functools/4.6.0/) | 4.6.0 | MIT |
| [jeepney](https://pypi.org/project/jeepney/0.9.0/) | 0.9.0 | MIT |
| [keyring](https://pypi.org/project/keyring/25.7.0/) | 25.7.0 | MIT |
| [more-itertools](https://pypi.org/project/more-itertools/11.2.1/) | 11.2.1 | MIT |
| [paramiko](https://pypi.org/project/paramiko/5.1.0/) | 5.1.0 | LGPL-2.1 |
| [psutil](https://pypi.org/project/psutil/7.2.2/) | 7.2.2 | BSD-3-Clause |
| [pycparser](https://pypi.org/project/pycparser/3.12/) | 3.12 | BSD-3-Clause |
| [PyNaCl](https://pypi.org/project/PyNaCl/1.6.2/) | 1.6.2 | Apache-2.0 |
| [PySide6_Essentials](https://pypi.org/project/PySide6_Essentials/6.12.1/) | 6.12.1 | LGPL-3.0-only OR GPL-2.0-only OR GPL-3.0-only |
| [pyspnego](https://pypi.org/project/pyspnego/0.13.0/) | 0.13.0 | MIT |
| [SecretStorage](https://pypi.org/project/SecretStorage/3.5.0/) | 3.5.0 | BSD-3-Clause |
| [shiboken6](https://pypi.org/project/shiboken6/6.12.1/) | 6.12.1 | LGPL-3.0-only OR GPL-2.0-only OR GPL-3.0-only |
| [smbprotocol](https://pypi.org/project/smbprotocol/1.18.0/) | 1.18.0 | MIT |
