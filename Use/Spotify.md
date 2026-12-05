# Playing Spotify

With the request `loadSpotify` the current `master` branch can play a Spotify album, playlist or track or your Liked Songs on a zone, e.g. from a home automation system or a voice assistant. npm release 0.1.9 can't do this.

```
http://<server-ip>:8080/raumserver/controller/loadSpotify?id=Livingroom&value=spotify:album:1Zw5RQlTFL520baBQt5FDT
```

| Parameter | Description |
|---|---|
| `id` | room name or UDN. The request plays on the whole zone of the room |
| `value` | a Spotify uri (`spotify:album:…`, `spotify:playlist:…`, `spotify:track:…`, …) or a Spotify link (`https://open.spotify.com/album/…`). To get one, choose **Share** in the Spotify app and copy the link |
| `trackUri` | optional, the track to start with: a Spotify track uri or link of a track of the album or playlist. Default: the first track |
| `position` | optional, the position in seconds within the first track to start at. Default: 0 |
| `confirm` | `1` to wait until the Raumfeld system has taken the uri |

## Finding the Spotify uri

A Spotify uri has the form `spotify:<type>:<id>`, e.g. `spotify:album:1Zw5RQlTFL520baBQt5FDT`. `loadSpotify` also accepts the matching link `https://open.spotify.com/<type>/<id>`, so in most cases you can simply copy the link.

| Type | Example |
|---|---|
| Album | `spotify:album:1Zw5RQlTFL520baBQt5FDT` or `https://open.spotify.com/album/1Zw5RQlTFL520baBQt5FDT` |
| Playlist | `spotify:playlist:4Iw1lNNRxf8VKuXDmIcGNd` or `https://open.spotify.com/playlist/4Iw1lNNRxf8VKuXDmIcGNd` |
| Track | `spotify:track:4MVu2AqiA4eiZGoLZLwF8t` or `https://open.spotify.com/track/4MVu2AqiA4eiZGoLZLwF8t` |
| Liked Songs | `spotify:user:<username>:collection` (no link available) |

### Spotify app (mobile or desktop)
Open the album, playlist or track, tap **⋯** (or right-click it on the desktop) and choose **Share** → **Copy link**. The copied link looks like `https://open.spotify.com/album/1Zw5RQlTFL520baBQt5FDT?si=…`. It can be used as it is: `loadSpotify` ignores the `?si=…` part. Remember to URL-encode it when you put it into a request, e.g. with `curl -G --data-urlencode "value=<link>"`.

In the desktop app you can also hold **Alt** (Windows) or **Option** (macOS) while opening the **Share** menu: it then offers **Copy Spotify URI**.

### Spotify web player
Open the album, playlist or track on [open.spotify.com](https://open.spotify.com). The address in the browser is the link, e.g. `https://open.spotify.com/playlist/4Iw1lNNRxf8VKuXDmIcGNd`.

### The track which is playing
While a zone plays Spotify, `getRendererState` shows the uri of the current track in `CurrentTrackMetaData`, in the `res` element:

```
<res duration="0:03:51.000" protocolInfo="spotify:*:audio/spotify-track:*">spotify:track:1RnPpOuPH42JRTlGooziGU</res>
```

Only the track is shown there, not the album or playlist it is played from.

### Liked Songs
Your Liked Songs have no link. Use `spotify:user:<username>:collection`, where `<username>` is the username shown in your Spotify account settings at [spotify.com/account](https://www.spotify.com/account/) (not your display name or e-mail address).

## Order of the tracks

An album or playlist plays in the order in which it is stored in Spotify, starting with the first track. For a playlist this is the **custom order** you can change in the Spotify app by dragging the tracks. Sorting a playlist by title, artist or date in the Spotify app only changes the view in the app, it does not change the order in which other devices play it.

To control the order:

* start with a certain track using `trackUri`, e.g. the track which was playing when you saved a station button:
  ```
  /raumserver/controller/loadSpotify?id=Livingroom&value=spotify:playlist:4Iw1lNNRxf8VKuXDmIcGNd&trackUri=spotify:track:4MVu2AqiA4eiZGoLZLwF8t
  ```
* play in random order: call `setPlayMode` with `mode=SHUFFLE`. The play mode stays set for the zone, also for music loaded later. To play in order again, set `mode=NORMAL` or `mode=REPEAT_ALL`. If a playlist does not start with its first track, check the play mode with `getRendererState` (`CurrentPlayMode`)
* to play the tracks sorted in another way, create a playlist in the Spotify app in that order and load this one

A track number ("start with the 3rd track") is not possible: the Raumfeld host ignores it. Use `trackUri` instead.

A station button which stores a Spotify playlist starts with the track which was playing when the button was saved, at the same position. That is why it may start with another track than `loadSpotify`.

To play a station button itself from outside, use the request `loadStationButton`, e.g. `/raumserver/controller/loadStationButton?id=Livingroom&value=1` (see [Station buttons and line in](StationButtons)).

## Requirements

* **Spotify multiroom mode** has to be enabled in the Raumfeld app (see [Getting started](HOME)). In single room mode Spotify is played by the speaker itself and can't be started from outside.
* The Raumfeld system has to be **logged in to Spotify**: play something from the Spotify app to the Raumfeld system once. Without this the zone stays in the state `TRANSITIONING` and nothing plays.
* The room has to be part of a **zone**. If it is not, create one first with `createZone`.
* The room must not be in **manual standby**: there the music is loaded but not played. Call `leaveStandby` first. A room in automatic standby (ECO) wakes up by itself. See [Standby and load requests](Standby#standby-and-load-requests), also for older reports that manual standby logs the system out of Spotify.

Once playback runs, the usual requests like `pause`, `next` or `setVolume` work as for any other music.

## How it works

When a station button stores a Spotify playlist, the Raumfeld host saves a `spotify-preset://` uri for it. `loadSpotify` creates such a uri for the given Spotify uri and loads it into the zone together with matching metadata. The host then starts playback itself, the same way as when a station button is pressed. See [#83](https://github.com/ChriD/node-raumserver/issues/83) and [#68](https://github.com/ChriD/node-raumserver/issues/68).
