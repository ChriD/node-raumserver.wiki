# Logging

## Enable Logging
Enabling the logging is easy. Just create a folder called "logs" and you're done. 
The log output on the console is always there, the folder is only needed for the log files. node-raumserver does not create it.
Be careful that the folder has to be created in the current working directory. That means that you have to do e.g. 
```bash
cd /home/user/raumserver/node_modules/node-raumserver/
mkdir logs
node raumserver.js
```

It is not (!) the same as 
```bash
cd /home/user/raumserver/node_modules/node-raumserver/
mkdir logs
cd /home/user/
node raumserver/node_modules/node-raumserver/raumserver.js
```
in this case raumserver would expect the logs folder in the current working directory, which in the above example would be _/home/user/logs_

After creating the logs folder, node-raumserver has to be restarted to apply the logging. 

## Move the logs folder
The folder is set with `logpath` in _config/default.json_, e.g. to use `/var/log/raumserver`:
```JSON
{
    "raumserver": {
        //...
        "logpath" : "/var/log/raumserver"
    }
    //...
}
```
Create the folder first and make sure the user which runs node-raumserver can write to it. A relative path like the default `./logs` is relative to the current working directory.

## Define a loglevel
The loglevel is specified in the file _config/default.json_. E.g.
```JSON
{
    "raumserver": {
        //...
        "loglevel" : 2 
    }
    //...
}
```

### 0=error
### 1=warnings
### 2=info
### 3=verbose 
### 4=debug
### 5=silly

## Log files and rotation
node-raumserver writes two kinds of files into the logs folder:

* `app.<date>.log`: the regular log. A new file is started every day (log rotation, the date is in UTC like the timestamps in the file), so the log does not grow into one huge file.
* `exceptions.log`: unhandled exceptions.

Log files older than 7 days are deleted automatically, at the start and whenever a new day begins. The number of days is set with `logkeepdays` in _config/default.json_, 0 keeps all files:
```JSON
{
    "raumserver": {
        //...
        "logkeepdays" : 7
    }
    //...
}
```

`exceptions.log` is not rotated and not deleted. If it gets too big, delete it; node-raumserver creates it again when needed.