# Available requests

All requests are called as described in [How to use the server](Usage):

```
http://<server-ip>:8080/raumserver/controller/<request>?id=<room>&<parameters>
```

Unless stated otherwise, every request accepts these parameters:

| Parameter | Description |
|---|---|
| `id` | room name or UDN. **If left out, the request is executed for all zones!** |
| `scope` | `room` to act on the room only. Default: the whole zone of the room |
| `confirm` | `1` to wait until the Raumfeld system has confirmed the change |

Boolean parameters like `relative` are switched on with `1`.

## Playback
These requests always act on the zone. `scope=room` is not allowed.

| Request | Parameters | Description |
|---|---|---|
| `play` | | start playback |
| `pause` | | pause playback |
| `stop` | | stop playback |
| `togglePlayPause` | | pause if playing, otherwise play |
| `next` | | next track |
| `prev` | | previous track |
| `seek` | `value`: position in seconds, `relative` | jump to a position in the current track. With `relative=1` the UPnP seek mode REL_TIME is used instead of ABS_TIME |
| `seekToTrack` | `trackNumber` (starting at 1) or `trackIndex` (starting at 0) | jump to a track in the current play list |
| `setPlayMode` | `mode`: `NORMAL`, `SHUFFLE`, `REPEAT_ONE`, `REPEAT_ALL`, `RANDOM` or `DIRECT_1` | set the play mode |
| `sleepTimer` | `secondsUntilSleep`, `secondsForVolumeRamp` | stop playback after the given time, fading out the volume over `secondsForVolumeRamp` seconds. `secondsUntilSleep=0` cancels the timer |

## Load music
These requests always act on the zone. `scope=room` is not allowed.

| Request | Parameters | Description |
|---|---|---|
| `loadUri` | `value`: URL | play a stream or file from a URL, e.g. a web radio stream |
| `loadPlaylist` | `value`: playlist name, `trackNumber` (default 1) | play a Raumfeld playlist |
| `loadContainer` | `value`: container id, `trackNumber` (default 1) | play a container (e.g. an album) of the media server. The ids can be found with `getMediaList` |
| `loadSingle` | `value`: item id | play a single item (e.g. a track or radio station) of the media server |
| `loadShuffle` | `value`: container id, `selection` | play a container in shuffle mode |
| `loadSpotify` | `value`: Spotify uri or link, `trackUri`, `position` | play a Spotify album, playlist or track. Needs Spotify multiroom mode, see [Playing Spotify](Spotify) |
| `loadLineIn` | `room` or `value`: room name | play the line in of the given room, by default of the room in `id`, see [Station buttons and line in](StationButtons#line-in) |
| `loadStationButton` | `value`: button number (1, 2, 3, ...) or `lineIn`, `room` | play what is stored on a station button, the same as pressing the button. The buttons of the room given in `id` are used, or those of `room` (needed if `id` is a zone UDN). `value=lineIn` plays the line in of that room. See [Station buttons and line in](StationButtons) |
| `AddCurrentItemToPlaylist` | `playlist`: playlist name | add the track which is playing to a playlist. Note the capital A |

## Volume

| Request | Parameters | Description |
|---|---|---|
| `setVolume` | `value`: 0-100, `relative`, `equalRooms` | set the volume. With `relative=1`, `value` is added to the current volume (negative values lower it). With `equalRooms=1`, all rooms of the zone are set to the same volume |
| `volumeUp` | `value`: step (default 1) | raise the volume by `value` |
| `volumeDown` | `value`: step (default 1) | lower the volume by `value` |
| `fadeToVolume` | `value`: 0-100, `duration`: ms, `relative` | change the volume slowly over `duration`. With `relative=1` the duration is ignored |
| `mute` | `value`: `1` (default) or `0` | mute or unmute |
| `unMute` | | unmute |
| `toggleMute` | | mute if unmuted, otherwise unmute |

**Note:** in version 0.1.9 and older, `volumeUp` and `volumeDown` without `value` change the volume by 1 in the wrong direction. Always pass `value` if you use one of these versions.

## Equalizer
Treble (`high`), mid (`mid`) and bass (`low`) of a room, the same as the equalizer in the Raumfeld app. These requests always act on the room given by `id`, not on a zone.

| Request | Parameters | Description |
|---|---|---|
| `setEqualizer` | `high`, `mid`, `low`: -10 to 10 | change the equalizer. Values which are not given keep their current value |
| `getEqualizer` | | read the equalizer, returns `high`, `mid` and `low` and the raw values `HighDB`, `MidDB` and `LowDB` |

The values are the steps of the sliders in the Raumfeld app: `0` is neutral, `-10` and `10` are the minimum and maximum (probably -6 dB and +6 dB, so 0.6 dB per step). After `setEqualizer` the speaker needs a short moment (about half a second) until `getEqualizer` returns the new values.

```
http://192.168.0.10:8080/raumserver/controller/setEqualizer?id=Kitchen&high=-2&low=5
```

**Raw values:** instead of a step, `setEqualizer` also takes the raw value of the speaker with `highDB`, `midDB` and `lowDB` (-1536 to 1536, step × 153.6). The speaker rounds a raw value to the nearest step, e.g. `100` becomes `154` (step 1). Use either the step or the raw value of a band, not both.

## Balance
The balance between the left and the right channel of a room. Like the equalizer, these requests always act on the room given by `id`, not on a zone.

| Request | Parameters | Description |
|---|---|---|
| `setBalance` | `value`: -100 to 100, `relative` | change the balance: `-100` is fully left, `0` the center, `100` fully right (the same as in the Raumfeld app). With `relative=1`, `value` is added to the current balance |
| `getBalance` | | read the balance, returns `value` and the raw value `Balance` |

How fine the balance can be set depends on the speaker. A Raumfeld Stereo L has steps of about 1 % (e.g. `value=10` becomes `9`), a Teufel Stereo M only has 12 steps on each side and rounds to the nearest one (e.g. `value=4` becomes `0`, `value=10` becomes `8`). `getBalance` returns the value the speaker really uses. After `setBalance` the speaker needs a short moment until `getBalance` returns it.

```
http://192.168.0.10:8080/raumserver/controller/setBalance?id=Kitchen&value=-20
```

**Raw values:** instead of `value`, `setBalance` also takes the raw value of the speaker with `raw` (-3072 to 3072, `value` × 30.72). The raw balance is also part of `getRendererState` with `scope=room`.

## Power
See [Power on and power off](Standby) for the difference between the two standby modes. On a zone, the request is executed for every room of the zone.

| Request | Parameters | Description |
|---|---|---|
| `leaveStandby` | | wake up from standby |
| `enterManualStandby` | | standby, like pressing the power button |
| `enterAutomaticStandby` | | ECO mode, the device stays visible for Spotify Connect |

## Zones
These requests always act on the room given by `id`.

| Request | Parameters | Description |
|---|---|---|
| `createZone` | | remove the room from its zone and create a new zone with it |
| `addToZone` | `zoneId`: name of a room in the target zone or the zone UDN | add the room to an existing zone |
| `dropFromZone` | | remove the room from its zone |

## Device settings
These requests always act on the room given by `id`.

| Request | Parameters | Description |
|---|---|---|
| `getDeviceSetting` | `key` | read a setting of the device |
| `setDeviceSetting` | `key`, `value` | change a setting of the device |

## Read data
Use these with the `/raumserver/data/` path.

| Request | Parameters | Description |
|---|---|---|
| `getRendererState` | `id`, `scope`, `onlyVirtual`, `onlyRaumfeld`, `updateId` | state of a zone (or a room with `scope=room`, or a room which is not part of any zone, see [Rooms without a zone](Usage#rooms-without-a-zone)): track, volume, mute, transport state, … Without `id` the states of all zones and rooms are returned. `onlyVirtual=1` returns zones only, `onlyRaumfeld=1` skips devices of other manufacturers |
| `getZoneConfig` | `updateId` | the current zones and the rooms in them |
| `getMediaList` | `id`: container id (default `0` = root) | browse the media server, e.g. to find ids for `loadContainer` and `loadSingle` |
| `getSleepTimerState` | | state of the sleep timer of a zone |
| `getVersion` | | version of node-raumserver and node-raumkernel |

`getRendererState` and `getZoneConfig` support long polling with `updateId`, see [How to use the server](Usage#long-polling).
