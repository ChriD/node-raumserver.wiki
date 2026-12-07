Raumserver is a webserver which is used to control the Raumfeld Multiroom System via http requests. It can be installed on raumfeld devices with the help of an installer (not ready yet) or it can be installed manually on several architectures and operating systems where there are nodeJs binaries for.

## Getting started
Before starting make sure your Raumfeld system has Spotify's multiroom mode enabled even if you have only one speaker. [Otherwise raumserver won't fully work](https://github.com/ChriD/node-raumserver/issues/36). To do so, open the Raumfeld app on your mobile device. Click the three dashes on the upper left corner, select **Spotify** and next to **MULTIROOM MODE** shift the switch to On, so it gets orange colored.

In single room mode, the current `master` branch can read the state of the room playing Spotify, change its volume and control the playback (play, pause, next, …), but it can't load other music into that room (see [Rooms without a zone](Usage#rooms-without-a-zone)). npm release 0.1.9 can't do any of this.
### Install
* [Manual install on a Linux operating system](Linux)
* [Start node-raumserver automatically](Autostart)
* [Updates](Updates)
* [Configuration options](Config)

There won't be an executable installer: [#16](https://github.com/ChriD/node-raumserver/issues/16) 

### Using the Server
* [How to use the server](Usage)
* [Available requests](Requests)
* [Playing Spotify](Spotify)
* [Station buttons and line in](StationButtons)
* [Power on and power off](Standby)
* [Logging](Logging)

### Development
* [Debugging with VS Code](Debugging)

[Official Readme](https://github.com/ChriD/node-raumserver/blob/master/README.md)  
[Changelog](https://github.com/ChriD/node-raumserver/releases)  
