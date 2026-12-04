# Manual install on a Linux operating system

## Installing NodeJS
node-raumserver requires NodeJS 7.6 or above. It was originally developed against NodeJS 7 and 8, which are end-of-life by now. Current LTS versions have not been officially tested yet, so please report any problems in the [issue tracker](https://github.com/ChriD/node-raumserver/issues).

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

npm installs node-raumserver as a module, so the server itself ends up in the subfolder `node_modules/node-raumserver`. npm may print warnings about a missing `package.json` in your install directory; they can be ignored.

## Start node-raumserver
Change into the module folder and start the server from there:

```bash
cd <directory you installed node-raumserver to>/node_modules/node-raumserver
node raumserver.js
```

node-raumserver will startup and use port 8080, which is the default port. You can change that in the file `config/default.json`, see [Configuration options](Config).
