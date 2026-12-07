# Logging

## Enable Logging
Enabling the logging is easy. Just create a folder called "logs" and you're done. 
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

The option `logpath` in _config/default.json_ is currently ignored, so the logs folder can't be moved yet (see [#77](https://github.com/ChriD/node-raumserver/issues/77)).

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