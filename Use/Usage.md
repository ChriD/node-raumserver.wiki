# How to use the server

node-raumserver is controlled with simple HTTP GET requests. You can send them from a browser, with `curl`, or from any home automation system (openHAB, FHEM, ioBroker, Home Assistant, …).

## Request URL
```
http://<server-ip>:<port>/raumserver/controller/<request>?<parameters>
http://<server-ip>:<port>/raumserver/data/<request>?<parameters>
```

* `<server-ip>` is the IP of the machine node-raumserver runs on, `<port>` is 8080 by default (see [Configuration options](Config)).
* By convention `controller` is used for requests which change something (play, volume, …) and `data` for requests which only read data (getRendererState, getZoneConfig, …). The server handles both paths the same way.
* The request name is **case sensitive**, e.g. `setVolume`, not `setvolume`. Parameter names are not case sensitive.

A list of all requests and their parameters can be found on the page [Available requests](Requests).

## Addressing rooms and zones: `id` and `scope`
Raumfeld groups rooms into **zones**. All rooms in a zone play the same music. A room which is not part of any zone can't play music until it is added to a zone (e.g. with `createZone`). Exception: with Spotify in single room mode, the room playing Spotify is taken out of its zone, see [Rooms without a zone](#rooms-without-a-zone).

* `id` is the name of a room as shown in the Raumfeld app (e.g. `id=Kitchen`), or the UDN of a room or zone. Room names with spaces have to be URL encoded, e.g. `id=Living%20Room`.
* By default a request acts on the **whole zone** the room belongs to. `/raumserver/controller/setVolume?id=Kitchen&value=30` changes the volume of the zone Kitchen is in.
* With `scope=room` the request acts on **the room only**. `/raumserver/controller/setVolume?id=Kitchen&scope=room&value=30` only changes the volume of Kitchen.
* Playback requests (`play`, `pause`, `loadUri`, …) always act on the zone, because a single room can't play something different from its zone. With `scope=room` they return an error.

**Careful:** if you leave out `id`, most requests are executed for **all zones**. E.g. `/raumserver/controller/pause` pauses every zone.

### Rooms without a zone
If `id` names a room which is not part of any zone (e.g. a speaker playing Spotify in single room mode), the request acts on the speaker of the room itself:

* `getRendererState` returns the state of the room. Long polling with `updateId` works as well.
* Volume, mute and standby requests act on the speaker of the room.
* Playback control works too: `play`, `pause`, `stop`, `togglePlayPause`, `next`, `prev`, `seek` and `setPlayMode`. The speaker only supports absolute positions, so `seek` with `relative=1` fails with `Seek mode not supported (710)`. If the speaker has nothing to play, it rejects the request with `Action … is currently not allowed (701)`.
* Requests which need a zone (`seekToTrack`, `sleepTimer`, `loadUri`, `loadPlaylist`, …) return an error: `<request> is not allowed to be used with room renderers!`

**Note:** this is only available on the GitHub `master` branch (see [Manual install on a Linux operating system](Linux)). In npm release 0.1.9 all these requests fail with `Media Renderer for id … not found`.

## Response
Every request returns a JSON object:

```JSON
{
    "requestUrl": "/raumserver/controller/setVolume?id=Kitchen&value=30",
    "action": "setVolume",
    "error": false,
    "msg": "",
    "data": { }
}
```

* `error` is `true` if the request failed, the reason is in `msg` and `data.errorMessage`.
* `data` contains the result of the request, e.g. the renderer state for `getRendererState`.

**Note:** the HTTP status code is always 200, even if the request failed. Always check the field `error`.

### Wait for confirmation
Many requests return as soon as the command was sent to the Raumfeld system. Add `confirm=1` if the server should wait until the Raumfeld system has confirmed the change, e.g. `/raumserver/controller/play?id=Kitchen&confirm=1`.

### Long polling
`getRendererState` and `getZoneConfig` return a response header `updateId`. If you send this value back with the next request (`&updateId=<value>`), the server doesn't answer until something has changed. This way you can watch the state of your system without polling it every second.

## Examples
```
# play / pause the zone of the kitchen
http://192.168.0.10:8080/raumserver/controller/play?id=Kitchen
http://192.168.0.10:8080/raumserver/controller/pause?id=Kitchen

# set the volume of the kitchen only to 25
http://192.168.0.10:8080/raumserver/controller/setVolume?id=Kitchen&scope=room&value=25

# turn up the volume of the whole zone by 5
http://192.168.0.10:8080/raumserver/controller/setVolume?id=Kitchen&value=5&relative=1

# play a web radio stream
http://192.168.0.10:8080/raumserver/controller/loadUri?id=Kitchen&value=http://example.com/stream.mp3

# get the state (track, volume, …) of the zone of the kitchen
http://192.168.0.10:8080/raumserver/data/getRendererState?id=Kitchen
```

## Security
node-raumserver has no authentication: everyone who can reach the server can control your speakers. Only run it in your home network and never make the port available from the internet.
