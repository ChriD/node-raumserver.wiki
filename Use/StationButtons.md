# Station buttons and line in

## Station buttons
The buttons 1, 2, 3, … on a Raumfeld speaker play what you saved on them in the Raumfeld app: a radio station, a playlist, a Spotify album or playlist, … With the request `loadStationButton` the current `master` branch does the same as pressing the button. npm release 0.1.9 can't do this.

```URL
/raumserver/controller/loadStationButton?id=<RoomName>&value=<ButtonNumber>
```

* `id`: the room (or the zone) in which the music is played. As with all load requests, the room has to be part of a zone.
* `value`: the number of the button, e.g. `1`, or `lineIn` for the line in (see below).
* `room` (optional): the room whose buttons are used. By default these are the buttons of the room in `id`. `room` is needed if `id` is the UDN of a zone, and it lets you play a button of another room, e.g. button 2 of the kitchen in the living room:

```URL
/raumserver/controller/loadStationButton?id=Livingroom&room=Kitchen&value=2
```

If nothing is saved on the button, the request fails with `Station button <n> of room '<room>' is not assigned`.

A room in automatic standby (ECO) wakes up and plays. A room in manual standby does not: call `leaveStandby` first, see [Standby and load requests](Standby#standby-and-load-requests).

A button with Spotify content needs the same [requirements](Spotify#requirements) as `loadSpotify`: Spotify multiroom mode, and the Raumfeld system has to be logged in to Spotify. Like the button on the speaker it starts with the track which was playing when the button was saved, at the same position. To start a Spotify playlist at its beginning or with another track, use [`loadSpotify`](Spotify).

### How it works
The media server stores each button as an item `0/Renderers/<speaker UDN>/StationButtons/<id>`. `loadStationButton` asks the media server which item is saved on the button and loads it into the zone together with its metadata, the same way the speaker does it when the button is pressed. For Spotify the item contains a `spotify-preset://` uri, which is loaded directly, because the Raumfeld host does not start Spotify otherwise. See [#68](https://github.com/ChriD/node-raumserver/issues/68).

To see which uri a button press (or the Raumfeld app) sets on a zone, set the loglevel to 5 (see [Logging](Logging)) and look for lines like `[MediaRenderer|<zone>] AVTransportURI has changed from ... to ...`. A log like this in [#68](https://github.com/ChriD/node-raumserver/issues/68#issuecomment-2571636468) shows how a Spotify button press turns into a `spotify-preset://` uri.

## Line in
Speakers with a line in (e.g. Stereo M, Stereo L) can play what is plugged in there, e.g. a TV or a record player. The line in can be played in every zone, not only in the room of the speaker. There are two requests for it:

```URL
/raumserver/controller/loadLineIn?id=<ZoneRoom>&value=<RoomWithLineIn>
/raumserver/controller/loadStationButton?id=<ZoneRoom>&value=lineIn&room=<RoomWithLineIn>
```

* `id`: the room (or the zone) in which the line in is played. The room has to be part of a zone.
* `value` of `loadLineIn` (or `room`): the room whose line in is played.
* `room` (or with `loadLineIn` `value`) can be left out to play the line in of the room in `id`, like the line in button on the speaker. This needs the current `master` branch; with npm release 0.1.9 `loadLineIn` always needs `value` or `room`:

```URL
/raumserver/controller/loadLineIn?id=Livingroom
/raumserver/controller/loadStationButton?id=Livingroom&value=lineIn
```

`loadLineIn` is part of npm release 0.1.9, `loadStationButton` only of the current `master` branch. Both play the same. On the current `master` branch both answer with `Room '<room>' has no line in` if the room has no speaker with a line in, and they send the metadata along, so the zone shows the speaker name as title.

### Line in and audio delay
Another way to start the line in is a Raumfeld playlist which contains it, loaded with `loadPlaylist`. A user reported in [#68](https://github.com/ChriD/node-raumserver/issues/68#issuecomment-544242455) that with such a playlist the sound of a TV was delayed (lips and sound not in sync), and that the delay was gone when the line in was loaded directly. So for a TV use `loadLineIn` or `loadStationButton` instead of a playlist.
