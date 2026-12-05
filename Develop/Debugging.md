# Debugging with VS Code

node-raumserver supports **Node 10 and above** (see [#107](https://github.com/ChriD/node-raumserver/issues/107)). Changes should therefore be tested with the oldest supported version (Node 10) and with a current one. The repository contains debug configurations for [Visual Studio Code](https://code.visualstudio.com/) for both.

## Set up the project
```bash
git clone https://github.com/ChriD/node-raumserver.git
cd node-raumserver
npm ci
```

Both Node versions can use the same `node_modules` folder, as there are no native modules. Running `npm ci` once is enough.

## Debug configurations
Open the debug view in VS Code (`Ctrl+Shift+D`), select a configuration and press `F5`.

| Configuration | Description |
|---|---|
| **Raumserver (system Node)** | starts the server with the Node version installed on your system (the one on the `PATH`) |
| **Raumserver (Node 10)** | starts the server with the Node version in the folder the environment variable `NODE10_HOME` points to |
| **Attach to running Raumserver** | attaches to a server started with `node --inspect raumserver.js` (port 9229) |

The server runs in the project folder, so it uses `config/default.json` and writes its logs to `logs/` there. The first line in the debug console shows which Node executable is used.

## Install a second Node version
You don't have to replace the Node version installed on your system. Just download a second one as an archive and unpack it somewhere:

* **Windows:** [node-v10.24.1-win-x64.zip](https://nodejs.org/dist/v10.24.1/node-v10.24.1-win-x64.zip), e.g. unpacked to `C:\tools\node-v10.24.1-win-x64`
* **Linux:** [node-v10.24.1-linux-x64.tar.xz](https://nodejs.org/dist/v10.24.1/node-v10.24.1-linux-x64.tar.xz)
* **macOS:** [node-v10.24.1-darwin-x64.tar.gz](https://nodejs.org/dist/v10.24.1/node-v10.24.1-darwin-x64.tar.gz) (Intel build, runs with Rosetta on Apple Silicon)

Other versions can be found at [nodejs.org/dist](https://nodejs.org/dist/). If you use a version manager like [nvm](https://github.com/nvm-sh/nvm) or [nvm-windows](https://github.com/coreybutler/nvm-windows), you can install it with `nvm install 10.24.1` instead.

## Set the environment variable NODE10_HOME
`NODE10_HOME` has to point to the folder which **contains the Node executable** (`node.exe` on Windows, `node` on Linux and macOS). Note that on Linux and macOS the executable is in the subfolder `bin`.

**Windows** (PowerShell, for the current user):
```powershell
[Environment]::SetEnvironmentVariable('NODE10_HOME', 'C:\tools\node-v10.24.1-win-x64', 'User')
```

**Linux / macOS** (add to `~/.bashrc`, `~/.zshrc` or similar):
```bash
export NODE10_HOME="$HOME/tools/node-v10.24.1-linux-x64/bin"
```

**With nvm:** the folder is the one `nvm which 10.24.1` (Linux/macOS) or `nvm root` + `\v10.24.1` (Windows) shows.

Afterwards **close VS Code completely and start it again**, otherwise it doesn't see the new variable. On macOS, start VS Code from a terminal with `code .`, as apps started from the Dock don't get the variables from your shell profile.

### Using a different Node version
The configuration "Raumserver (Node 10)" doesn't check the version: it uses whatever Node version is in the folder `NODE10_HOME` points to. If you want to test with another old version (e.g. Node 12), just point the variable to that folder. Keep in mind that Node 10 is the version we promise to support, so test with it before you open a pull request.

## Troubleshooting
* **"Can't find Node.js binary" / "spawn … ENOENT"** when starting "Raumserver (Node 10)": `NODE10_HOME` is not set, points to the wrong folder, or VS Code was not restarted after setting it.
* **"Cannot find module …"**: run `npm ci` in the project folder.
* **"listen EADDRINUSE :::8080"**: another raumserver is already running on port 8080. Stop it or change the port in `config/default.json`.
