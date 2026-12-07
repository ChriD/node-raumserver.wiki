# Start node-raumserver automatically

If you start node-raumserver by hand with `node raumserver.js`, it stops as soon as you close the terminal or SSH session, and it doesn't come back after a reboot. To keep it running permanently, let the operating system start it.

Whatever you use to start it, node-raumserver has to run **in its module folder** (`<install directory>/node_modules/node-raumserver`). It reads `config/default.json` and writes the log files into the folder set with `logpath`, by default `./logs` relative to the current working directory (see [Logging](Logging)). If it's started from another folder, it ignores your configuration and uses the defaults.

## Linux with systemd
Most current Linux distributions (Ubuntu, Debian, Raspberry Pi OS, …) use systemd.

Find out the full path of NodeJS:

```bash
which node
```

Create the file `/etc/systemd/system/raumserver.service` (e.g. with `sudo nano /etc/systemd/system/raumserver.service`) and adjust the user, the paths and the path to NodeJS:

```ini
[Unit]
Description=node-raumserver
Wants=network-online.target
After=network-online.target

[Service]
User=<user>
WorkingDirectory=/home/<user>/raumserver/node_modules/node-raumserver
ExecStart=/usr/bin/node raumserver.js
Restart=on-failure
RestartSec=10

[Install]
WantedBy=multi-user.target
```

Enable and start the service:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now raumserver
```

From now on node-raumserver starts at every boot and is restarted if it crashes. Useful commands:

```bash
sudo systemctl status raumserver    # is it running?
sudo systemctl restart raumserver   # e.g. after an update or a change to config/default.json
sudo systemctl stop raumserver
journalctl -u raumserver -f         # follow the output
```

node-raumserver also prints its log to the console, so systemd keeps it in the journal (`journalctl`). The `logs` folder is therefore optional when you run it as a service.

After an [update](Updates), restart the service so the new version is loaded.

## Synology NAS
In [#82](https://github.com/ChriD/node-raumserver/issues/82) a user reported running node-raumserver on a Synology DS216j. Docker wasn't available on that ARM model, so they installed NodeJS from the Synology Package Center and followed the guide [nodejs4synologynas](https://github.com/StephanThierry/nodejs4synologynas) to start it at boot. We haven't tested this ourselves.

In short, the guide works like this:

* Install the NodeJS package from the Package Center.
* Enable SSH (Control Panel > Terminal & SNMP) to install node-raumserver as described in [Manual install on a Linux operating system](Linux). SSH can be disabled again afterwards.
* Write a small start script and add it in Control Panel > Task Scheduler as a triggered task with the event **Boot-up**, run as `root`. The guide also adds a stop script for **Shutdown**.

Things to watch out for:

* **NodeJS version:** The user in #82 used NodeJS 8 in 2019. The current `master` branch needs **NodeJS 10 or above**, so pick the newest NodeJS package the Package Center offers for your model.
* **Working directory:** Change into the module folder in your start script before starting node-raumserver (see above), e.g.
  ```sh
  #!/bin/sh
  cd /volume1/raumserver/node_modules/node-raumserver
  /full/path/to/node raumserver.js > /dev/null 2>&1 &
  ```
  Use the path that `which node` prints in an SSH session. Create a `logs` folder in the module folder if you want a log, see [Logging](Logging).
* **Line endings:** Save the scripts with Unix line endings (LF). Scripts saved with Windows line endings (CRLF) fail with errors like `$'\r': command not found`.
* **Disk space:** If you use [forever](https://github.com/foreversd/forever) to keep the process running, as the guide does, it writes its own logs to `/root/.forever`. These can fill up the system partition and block DSM updates; the guide describes how to clean them up. node-raumserver deletes its own log files after 7 days (`logkeepdays`, see [Logging](Logging)), but `exceptions.log` keeps growing.

## Raumfeld devices
The user in #82 first tried to install node-raumserver directly on a Teufel Stereo One M, but newer firmware versions restrict SSH access to the devices, so this isn't possible there. Run node-raumserver on another device in the same network instead (e.g. a Raspberry Pi or a NAS).
