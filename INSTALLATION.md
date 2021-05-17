# Overview

- The `sec-vault` toolkit is available on the `snap` store and is also present in the Python package index (PyPI) at the moment.
- Further development is underway for cross-platform compatibility with Windows and MacOS as a standalone utility. 
- Windows users can work with the toolkit using the [Windows System for Linux](https://ubuntu.com/wsl) for the time being.

## Installation from source

- A working `Python 3.x` environment is required for this purpose (`> 3.6` recommended)
- Fork the repository, or unzip the source tarball from the [releases section](https://github.com/siddharths2710/sec-vault/releases)
- Create a build of the package using the command: `python setup.py build`
- Install the package using `python setup.py install`

## Installation from `egg` or `wheel` archives

- A working `Python 3.x` environment with `pip` is required for this purpose (`> 3.6` recommended)
- The command to install is: `pip install sec-vault.egg`

## Installation from snapcraft
The installation is as simple as `snap install sec-vault`

## Installation from PyPI index
- A working `Python 3.x` environment with `pip` is required for this purpose (`> 3.6` recommended)
- The command to install is: `pip install sec-vault`