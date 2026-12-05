# Updates

Generally speaking, node-raumserver is handled as every other npm package. In case you aren't familiar with them (like me), here are the most important commands. Run them in the directory you installed node-raumserver to (the one containing the `node_modules` folder).

How to update depends on where you installed node-raumserver from (see [Manual install on a Linux operating system](Linux)). At the moment the GitHub `master` branch is newer than the last release on the npm registry (0.1.9).

## update an installation from GitHub (`master`)
Run the install command again. It fetches the current `master` branch:
```bash
npm install github:ChriD/node-raumserver
```

## update an installation from the npm registry
```bash
npm update
```
This only updates to the latest release on the npm registry, which is still 0.1.9. To get the fixes made after that release, switch to the GitHub installation with the command above.

## view current installed version
```bash
npm ls node-raumserver
```
**Note:** `master` still has the version number 0.1.9, the same as the last npm release, so both installations show 0.1.9.

## view latest version on the npm registry
```bash
npm view node-raumserver version
```
This shows the latest release on the npm registry, not the state of `master`.
