# Manual install on a Linux operating system

## Installing NodeJS
The NodeJS version you need depends on where you install node-raumserver from:

| Source | What you get | NodeJS |
|---|---|---|
| GitHub (`npm install github:ChriD/node-raumserver`) | the current `master` branch with all fixes | 10 or above, tested with NodeJS 10 and 26 |
| npm registry (`npm install node-raumserver`) | release 0.1.9 from 2022 | 7.6 or above, but it doesn't start on current NodeJS versions |

There is no newer release on the npm registry yet, so we recommend installing from GitHub as described below. Fixes made after release 0.1.9 (e.g. support for current NodeJS versions and for Spotify in single room mode) are only available on `master`.

Please report any problems in the [issue tracker](https://github.com/ChriD/node-raumserver/issues).

The easiest way to get a current NodeJS LTS version on Ubuntu or Debian is the setup script from [NodeSource](https://github.com/nodesource/distributions):

```bash
# Using Ubuntu
curl -fsSL https://deb.nodesource.com/setup_lts.x | sudo -E bash -
sudo apt-get install -y nodejs

# Using Debian, as root
curl -fsSL https://deb.nodesource.com/setup_lts.x | bash -
apt-get install -y nodejs
```

With the installation comes npm, **N**odeJSs **P**acket **M**anager. We will use npm to install node-raumserver itself.

## Installing node-raumserver package

```bash
cd <directory you want to install node-raumserver to>
npm install github:ChriD/node-raumserver
```

This installs the current `master` branch from GitHub. npm installs node-raumserver as a module, so the server itself ends up in the subfolder `node_modules/node-raumserver`. npm may print warnings about a missing `package.json` in your install directory; they can be ignored.

**Note:** `master` still has the version number 0.1.9, the same as the last npm release. The version number alone therefore doesn't tell you which of the two you have installed.

## Start node-raumserver
Change into the module folder and start the server from there:

```bash
cd <directory you installed node-raumserver to>/node_modules/node-raumserver
node raumserver.js
```

node-raumserver will startup and use port 8080, which is the default port. You can change that in the file `config/default.json`, see [Configuration options](Config).

The server stops when you close the terminal. To start it automatically at boot, see [Start node-raumserver automatically](Autostart).
