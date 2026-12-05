# Power on and power off
## leave standby
Leaving standby is easy. Simply call 
```URL 
/raumserver/controller/leaveStandby?id=<RoomName>&scope=room
```

## enter standby
there are two ways of entering standby, because there are two ways how to send a Raumfeld device to the standby. 

### enterManualStandby
This sends the Raumfeld device to the standby the same ways as it does when you press the power button on the device while it is powered on. 

```URL
/raumserver/controller/enterManualStandby?id=<RoomName>&scope=room
```

In manual standby the speaker does not wake up by itself: load requests and station buttons sent from the raumserver are not played until you call `leaveStandby` (see [Standby and load requests](#standby-and-load-requests)). 

### enterAutomaticStandby
Entering the eco-mode triggeres the same behaviour on the Raumfeld device you get when e.g. playback is paused and the time passed which you defined in the Raumfeld app under Settings > Room and Device Configuration > Speaker > Players in this Room: <Speakername> > Activate ECO automatically: After \<x\> Minutes.   

This is the way you may favour, at least in case you are using Spotify Connect. When your Raumfeld device is in the so called ECO mode you can still see it in the "available devices"-menu within the Spotify apps. 

```URL
/raumserver/controller/enterAutomaticStandby?id=<RoomName>&scope=room
```

## Standby and load requests
Tested in December 2026 with a Stereo M (room in its own zone), using `loadStationButton` with a radio station and with Spotify. Other load requests set the music the same way, so they most likely behave the same:

| State of the room | Load request |
|---|---|
| automatic standby (ECO) | the room wakes up and plays |
| manual standby | the music is loaded but not played, the room stays in standby. After `leaveStandby` it is still stopped, so call the load request again |

So to start music in a room which may be in manual standby, call `leaveStandby` first:

```URL
/raumserver/controller/leaveStandby?id=Livingroom&scope=room
/raumserver/controller/loadStationButton?id=Livingroom&value=1
```

The zone of the room is kept in both kinds of standby.

### Spotify and standby
In 2018 a user reported in [#68](https://github.com/ChriD/node-raumserver/issues/68#issuecomment-444266316) that a Raumfeld system in manual standby logs out of Spotify: after `leaveStandby` it had to be played to from the Spotify app again before Spotify could be started from outside, and services using the Spotify Web API (e.g. Alexa skills) did not see it until then. In automatic standby it stayed logged in. As a workaround one speaker was kept in automatic standby with its volume muted.

In the test in December 2026 this did not happen: after about three minutes of manual standby and `leaveStandby`, a Spotify station button played right away without the Spotify app. Another room of the same system was in automatic standby during the test, which may have kept the system logged in. If a zone stays in `TRANSITIONING` after a standby, play something from the Spotify app to the Raumfeld system once, see [Playing Spotify](Spotify#requirements).
