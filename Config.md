# Config options

## the file config/default.json
```JSON
{
    "raumserver": {
        "port" : 8080,
        "loglevel" : 2,
        "logpath" : "./logs",
        "logkeepdays" : 7
    },
    "raumfeld": {
        "raumfeldHost"              : "0.0.0.0",
        "raumfeldHostRequestPort"   : 47365,
        "raumfeldManufacturerId"    : ["Raumfeld GmbH", "Lautsprecher Teufel GmbH"],
        "raumfeldVirtualMediaPlayerModelDescription" : "Virtual Media Player",
        "alivePingerIntervall"      : 2500,
        "ssdpDiscovertimeout"       : 5000,
        "bonjourDiscoverTimeout"    : 3000,
        "uriMetaDataTemplateFile"   : "lib/setUriMetadata.template",
        "rendererStateTriggerConfirmationTimout": 3500,
        "zoneTriggerConfirmationTimout": 6000
    }
}
```

## raumserver
### port
this is the port node-raumserver is available after it's start.

### loglevel
how detailed the log output is. 0=error, 1=warnings, 2=info, 3=verbose, 4=debug, 5=silly. See [Logging](Logging).

### logpath
the folder the log files are written to.  
**Note:** this option is currently ignored and the logs are always written to `./logs` in the current working directory, see [#77](https://github.com/ChriD/node-raumserver/issues/77).

### logkeepdays
how many days the log files are kept. Older `app.*.log` files are deleted at the start and whenever a new day begins. 0 keeps all files. Default: 7. See [Logging](Logging).

## raumfeld
### raumfeldHost
this option allows you to enter a static IP address one of you Raumfeld devices is available and node-raumserver can do it's discovery procedure. 0.0.0.0 means that the Raumfeld devices get autodetected by using [SSDP discovery](https://en.wikipedia.org/wiki/Simple_Service_Discovery_Protocol).

### raumfeldHostRequestPort
the port of the Raumfeld host on which it answers requests (e.g. for the zone configuration). There should be no need to change it.

### raumfeldManufacturerId
list of manufacturer names which are used to recognize Raumfeld devices during discovery. Devices were sold under "Raumfeld GmbH" and later "Lautsprecher Teufel GmbH". There should be no need to change it.

### raumfeldVirtualMediaPlayerModelDescription
model description which is used to recognize the virtual media renderers (zones) of the Raumfeld system. There should be no need to change it.

### alivePingerIntervall [ms]
intervall used to check if host is alive with a "ping" on the last know ip

### ssdpDiscovertimeout [ms]
If the host is not found via bonjour the kernel tries to find it via ssdp for this amount of milliseconds. If it does not find the host it starts again with the the bonjour search. This will be done until a host ist found

### bonjourDiscoverTimeout [ms]
If the system is searching for the host it first uses the bonjour discovery. If host is not found within this amount of time there is a fallback to ssdp-discovery

### uriMetaDataTemplateFile
template file for the metadata which is sent along when a uri is loaded (e.g. with `loadUri`).  
**Note:** this option is currently overridden by the server, which always uses `node_modules/node-raumkernel/lib/setUriMetadata.template` relative to the current working directory.

### rendererStateTriggerConfirmationTimout [ms] and zoneTriggerConfirmationTimout [ms]
are internal values which do not have any relation to finding/rediscovering the host
