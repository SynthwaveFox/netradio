# radio-server

Live netradio for a VRChat world. Three flavours live in this folder:

| File | What it is | Needs |
|---|---|---|
| `netradio.js` | **Self-contained live stream server** (recommended). One shared playhead, HLS + Icecast-style MP3, now-playing JSON. | Node 18+, ffmpeg + ffprobe on PATH |
| `importer.mjs` | optional add-on: import Spotify/YouTube playlists into `songs/<folder>` | yt-dlp (auto-downloaded) |
| `server.cjs` | Older playout that pushes into a separate Icecast server | Node, ffmpeg, Icecast |
| `radio.liq` | Liquidsoap playout into Icecast (WSL) | Liquidsoap, Icecast |

## Why this is "synced" and a file server is not

A file server hands every client its own copy of a file, so every client has its own
playhead — everyone hears a different song at a different moment. `netradio.js` has
exactly **one** playhead on the server: a single real-time encoder produces one MP3
byte stream, and every connected listener is fed the same bytes as they are produced
(plus a ~2 s "burst" of the most recent audio so players start instantly). That is the
same model Icecast/SHOUTcast use. Late joiners land at the live edge; all listeners are
within a couple of seconds of each other (their own player buffer is the only difference).

## Folders

```
songs/            music library (mp3/flac/wav/m4a/aac/ogg/opus)
songs/<name>/     a playlist named <name> (scanned recursively); loose files in songs/ = "default"
songs/.../order.txt  optional play order for sequential mode (written by `import`, editable)
intros/songs/     optional song-specific intros, named like the song: "artist-title.mp3"
intros/generic/   generic bumpers, one is played before songs (see BUMPER_EVERY)
intros/hourly/          top-of-hour time checks, one per hour: 0..23 or 1am..12pm
intros/raw/             unprocessed bumpers: echo effect + gain     → intros/generic/
intros/raw/clean/       gain only (no echo)                         → intros/generic/
intros/raw/songs/       unprocessed song intros: echo + gain        → intros/songs/
intros/raw/songs/clean/ gain only                                   → intros/songs/
intros/raw/hourly/      unprocessed time checks                     → intros/hourly/
intros/raw/hourly/clean/ gain only                                  → intros/hourly/
```

All folders are rescanned before every playout block, so files added or removed over
SFTP take effect at the next break without a restart (`library changed: …` in the log).

### Playlists

Every sub-folder of `songs/` is a playlist; files sitting directly in `songs/` are the
`default` playlist. `PLAYLIST=` in `.env` picks the one to start with (`default`, a folder
name, `all`, or a comma list like `retro,synth`). Switch at runtime with the console:

```
playlists                    list playlists with song counts, show the active one and its order
playlist halloween           switch after the current song finishes
playlist halloween now       switch immediately
playlist halloween sequential   play it in order instead of shuffled
playlist sequential          change only the order, keep the playlist
playlist retro,synth         play a merge of several
playlist all                 play everything
playlist reset               forget the saved choice, go back to .env
```

or `POST /playlist?token=…&name=retro[&now=1][&order=sequential][&reset=1]`. `/now.json`
reports `playlist.active`, `playlist.order` and `playlist.available`. A switch drops whatever
was queued from the old playlist. If the selected playlist does not exist or is empty,
everything is played (with a warning) rather than going silent.

**Display names.** `playlist-names.json` next to the server maps folder names to what
listeners see:

```json
{ "default": "Starlight Rotation", "halloween": "Halloween Spooktacular" }
```

Anything not listed falls back to the folder name tidied up (`synthwave-80s` →
`Synthwave 80s`). The file is re-read when it changes, so renaming needs no restart. The
name appears on the web page, in `/now.json` as `playlist.display`, in `/now.txt` as
`playlist=` (with the raw folder in `playlistId=`), and in the `playlists` console output.
`playlist-names.example.json` is a starting point.

**The choice persists across restarts** — playlist and order are saved to
`playlist-state.json`, and the startup banner shows `(sequential, restored)`. `PLAYLIST` /
`PLAYLIST_ORDER` in `.env` are only the defaults before anything has been chosen;
`playlist reset` deletes the saved state and returns to them.

**Starting part-way in.** `jump <song>` drops you at a chosen point and runs on in order:
it switches the playlist to sequential, parks the cursor just before that song, and plays it.
`jump <song> next` does the same but lets the current track finish. Use it to pick up a
Halloween set at the track you want rather than from the top. (`play <song>` is different —
a one-off request, after which sequential carries on from wherever it was.)

**Order.** `random` (the default) reshuffles the pool each cycle. `sequential` follows the
folder's `order.txt` if there is one, and otherwise natural filename order (`track2` before
`track10`), then loops.

`order.txt` is written by `import`, listing the source playlist's own order — so a Spotify
playlist plays in *your* order rather than alphabetically. It is a plain list of file names,
one per line, `#` for comments, and you can edit or write it by hand; files not listed play
after the listed ones in name order. Re-running an import rewrites it. The `playlist` status
line tells you which is in force (`12/55 from order.txt`, or `no order.txt, so name order`). A
sequential run also remembers its position, so a restart continues with the next song
rather than starting the playlist over. Files added or removed mid-run slot into the right
place without skipping or repeating anything; switching playlists (or re-issuing
`playlist <name> sequential`) starts a run from the top.

### Importing playlists (Spotify / YouTube) — optional

Lives in `importer.mjs`. Upload it next to `netradio.js` to enable; leave it out and the
server runs identically minus the `import` command (no extra keys, no yt-dlp).

```
import <spotify or youtube playlist url> [folder] [max tracks]
imports                                   progress of the running import
ytdlp                                     update yt-dlp
```

`import https://open.spotify.com/playlist/... retro` reads the playlist, looks each track up
on YouTube Music (the audio-only "songs" results), verifies title and duration (±12 s),
downloads it with yt-dlp as 192k mp3 tagged with the playlist's artist/title, and drops it
into `songs/retro/` — where it is live immediately. It also writes `songs/retro/order.txt`
with the playlist's own running order, which `playlist retro sequential` then follows. Tracks already in the folder are skipped,
so re-running an import after you add songs to the Spotify playlist only fetches the new
ones. Tracks with no confident match are listed in `songs/<folder>/import-misses.txt` rather
than guessed. YouTube / YouTube Music playlist URLs work too (no matching needed). Same over
HTTP: `POST /import?token=…&url=…&folder=…[&limit=N]`.

- **Spotify, no setup:** playlists are read from the public embed page. No keys, but it lags
  playlist edits (minutes to hours) and stops at 100 tracks. Playlist must be public.
- **Spotify, live:** Spotify no longer gives app-only tokens playlist contents, so the live
  path needs a one-time login with *your* account:
  1. developer.spotify.com/dashboard → Create app → Web API, redirect URI **exactly**
     `https://<your PUBLIC_URL>/spotify/callback`.
  2. `.env`: `SPOTIFY_CLIENT_ID`, `SPOTIFY_CLIENT_SECRET`, `PUBLIC_URL`, `ADMIN_TOKEN`. Restart.
  3. Open `https://<PUBLIC_URL>/spotify/login?token=<ADMIN_TOKEN>` in a browser, approve.
     The refresh token is saved to `spotify-auth.json` next to the server (keep it private).
  `spotify` in the console shows which mode is active. Falls back to the embed if the API fails.
- yt-dlp: found on PATH or in `bin/`; if missing, the official release is downloaded into
  `bin/` on first use (needs python3, which the Node.js egg image has). `ytdlp` updates it.
- If YouTube blocks the server's IP ("Sign in to confirm you're not a bot"), export cookies
  from a logged-in browser to a file and set `YTDLP_COOKIES=/home/container/cookies.txt`.
- Downloads run one at a time at low priority; expect ~10 s per track.

### Segues: overlapping transitions

Like a live DJ, the station overlaps what it can instead of playing items strictly back to back:

| Transition | What happens |
|---|---|
| song → song | the next song starts where the old one's fade begins; the fade plays out underneath |
| song → bumper / intro / time check | the voice talks over the fade, with the song ducked `TALKOVER_DUCK_DB` beneath it |
| bumper / intro → song | the song starts under the last `SEGUE_INTO_SONG_SECONDS` of the voice (longer for a song with a slow fade-in), held `SEGUE_UNDER_VOICE_DB` down while the voice talks and brought up to full as it finishes |
| voice → voice | back to back |

Leading and trailing silence is trimmed off every file. A song that ends hard (no fade) has
nothing to overlap, so it still plays to its last note before the next item starts.

Each file is measured once from a coarse level envelope and cached in `segue-cache.json`
(like the loudness cache; delete it to re-measure everything). A song's "fade" is where it
drops and stays `SEGUE_FADE_DB` below its body; a voice never overlaps more than half of
itself, so a short bumper gives a short talk-over. The console shows each hand-over on the
`▶` line, e.g. `[talkover 2.2s]`. Exports use the same transitions. `SEGUE=0` turns it all off.

Breaks (time checks, and anything queued with `bumper` / `cue` / `hourly play`) are decided a
few seconds before the song ends rather than at the last sample, so the clip is ready to talk
over the outro; queue one at least ~10 s before the end of a song to catch that break.

| Var | Default | |
|---|---|---|
| `SEGUE` | `1` | `0` = plain back-to-back playout, no trimming |
| `SEGUE_MAX_SECONDS` | `8` | longest song-into-song overlap |
| `TALKOVER_MAX_SECONDS` | `8` | longest a voice runs over an outro (or a fade-in runs under a voice) |
| `TALKOVER_DUCK_DB` | `-10` | how far the outro dips under the voice, and where a song starts under a bumper |
| `SEGUE_INTO_SONG_SECONDS` | `1.5` | how early a song starts under the end of a bumper |
| `SEGUE_UNDER_VOICE_DB` | `-18` | a starting song's level while the voice is still talking; lower = quieter under you |
| `SEGUE_FADE_DB` | `10` | how far below its body a song must fall to count as fading; lower = earlier, longer overlaps |
| `SEGUE_LEAD_MAX_SECONDS` | `4` | most leading silence trimmed from a file |

### Cues: world events synced to the audio (`intros/cues/`)

A cue is a clip that, when it airs, tells the world exactly when listeners will hear it —
so an animation in VRChat can land on the moment.

There are two ways to mark one, depending on whether the clip already plays by itself.

**A clip that already plays on its own** — a song intro, a bumper, an hourly check — is
tagged by path in `cues.json` next to the server:

```json
{ "intros/songs/Living Dead Girl.mp3": "hijack" }
```

Whenever that clip airs, for whatever reason, the cue fires. Paths are relative to the
server folder; slashes, case and a leading `./` do not matter. The file is re-read when it
changes, so no restart.

**Offset.** The cue fires at the *start* of the clip unless you say otherwise. If the moment
you want is a few seconds in — the glitch rather than the first word — use the long form:

```json
{ "intros/songs/Living Dead Girl.mp3": { "event": "hijack", "offset": 3.5 } }
```

Putting the offset here rather than in each Unity script means every receiver — animators,
blackout, anything you add later — lands on the same instant, and you can retune it by
editing one file with no rebuild and no restart.

**A clip you fire by hand** goes in its own folder:

```
intros/cues/hijack/interference.mp3     one or more clips; a random one is used
```

```
cues              list both kinds
cue hijack        play a folder clip at the next break, like `bumper`
```
or `POST /cue?token=…&event=hijack`. Clips in `intros/cues/` sit outside `intros/generic/`,
so they are never picked at random — they only play when you ask.

**How the sync works.** Polling can never be tight enough: VRChat allows one string
download every 5 seconds. So the world does not react to the cue, it *schedules* it. When
the clip hits the encoder, listeners will not hear it for another ~24 s (the HLS delay), and
`/now.txt?delay=hls` spends that time reporting:

```
cue=hijack
cueId=m2k4j1-hijack        unique per airing, so a client fires once
cueIn=13.19                seconds until THIS listener hears it start
```

`cueIn` counts down in the listener's own timeline and goes negative once it has begun.
`udon/StarlightNowPlaying.cs` takes that number, subtracts half the request round-trip, and
calls `SendCustomEventDelayedSeconds` — so the trigger fires on a local timer, accurate to
a fraction of a second, with no further requests. Every client computes from the same
countdown, so they fire together *and* in time with the audio each one is hearing. Nothing
is networked between players, so there is no owner, no late-joiner drift, and no VRChat
sync budget used.

**Several cues, different reactions.** There must only ever be **one** `StarlightNowPlaying`
in the world — each instance polls, and VRChat allows one string download every 5 seconds
per world. So the single poller fans out to receivers, and each receiver decides whether the
cue is its own: before calling the event it sets a `radioCue` field on each target, and
every receiver has an `onlyCueNamed` of its own. Leave the poller's own `onlyCueNamed`
empty and filter per receiver.

`udon/RadioCueAnimator.cs` is the drop-in for that: one per cue event, each with its own
`onlyCueNamed`, a list of `animators` and a trigger (plus an optional `delaySeconds` to
stagger receivers off one moment). List them all in the poller's `cueTargets`.

The poller's own `cueAnimators` list is simpler but unfiltered — it fires on every cue that
gets past the poller's gate, so it only suits a world with one cue.

Two ready-made receivers ship in `udon/`:

`udon/HijackFade.cs` — one small sphere that follows the local player's head, black out
instantly then fade back. One object and one material change per frame while fading, nothing
at all when idle, and it covers the skybox. This is the cheap one, and usually the one you
want.

`udon/HijackBlackout.cs` is the other look: 
it swaps every renderer under the roots you give it to one flat **unlit** material and back,
so the world becomes silhouettes rather than simply dark.
Udon cannot touch lightmaps at all — VRChat does not expose `LightmapSettings` — but an
unlit shader never samples them, so the swap gets the same silhouette effect. `toggleTimes`
drives a flicker pattern, and `showWhileBlack` switches on objects for the duration, which
is how you cover the skybox (a material swap cannot touch it). `restoreSeconds` brings the
renderers back a few at a time so the world does not snap back in one frame. It costs a
material swap per renderer, so for a big world prefer `HijackFade`. Someone who joins after the moment has passed gets a negative
`cueIn` and correctly does not fire.

### Top-of-hour time checks (`intros/hourly/`)

A clip per hour ("Good evening, the time is nine o'clock…"). At the first break after the
hour turns, that hour's clip replaces the generic bumper — once per hour. A song playing
across the hour is never cut off; the check simply waits for the break.

Name each file for its hour: `0.mp3` … `23.mp3`, or `1am.mp3` … `12pm.mp3`. An optional
`hour-` prefix and a `-suffix` are ignored, so `hour-21-evening.mp3` is also 9pm. Several
files for the same hour are picked between at random. Record them raw into
`intros/raw/hourly/` (or `…/hourly/clean/`) for the usual processing.

- The clock follows `STATION_TZ` (default `America/New_York`), never the container's `TZ`
  (Pterodactyl sets that to UTC). The startup banner prints the station time — check it.
- If the break lands more than `HOURLY_GRACE_MINUTES` (default 20) past the hour, the check
  is skipped rather than announcing a time that is already wrong.
- It fires once per hour even across restarts (`hourly-state.json`).
- Hours with no clip are simply skipped; you do not need all 24 to start.
- `hourly` in the console shows coverage, the station time, and this hour's status.
- `hourly play` / `hourly play 21` plays a time check at the next break for testing, without
  using up the real one for this hour.

### Song-specific intros (`intros/songs/`)

A "coming up next…" clip for one song. Name the file like the song — `Artist - Title.mp3`
(exactly what imports produce) or just `Title.mp3`; matching ignores case, punctuation and
spacing, so `owl-city-fireflies.mp3` matches `songs/retro/Owl City - Fireflies.mp3` in any
playlist. When a song has an intro it plays instead of a generic bumper, regardless of
`BUMPER_EVERY`. Record them raw and drop them in `intros/raw/songs/` (or `…/songs/clean/`)
to get the same processing as bumpers.

`intros` in the console reports coverage (`12/40 songs covered`), writes the songs that still
need one to `intros/songs/missing-intros.txt`, and flags intro files that match no song
(usually a typo in the name).

### Exporting a playlist to one file (archive)

Renders a whole playlist — bumpers, song intros and all — into a single mp3 for on-demand
listening. Nothing to do with the broadcast: it runs as fast as the CPU allows (roughly 90x
realtime) at low priority, and is safe to run while the station is live.

```
export halloween                     active order, bumpers included
export halloween sequential          force play order (order.txt, else file name)
export halloween random my-mixtape   random order, named output
export halloween nobumpers           songs only
export halloween random 20           cap at 20 songs
export cancel                        stop the running export
exports                              progress + what is already rendered
```

or `POST /export?token=…&playlist=halloween&order=random&name=…&bumpers=0&limit=20`.

Output lands in `exports/` as three files:

- `<name>.mp3` — one gapless render, with the same per-track loudness levelling the live
  stream uses, so it sounds like the station
- `<name>.txt` — tracklist with timestamps
- `<name>.cue` — so foobar2000/VLC can treat it as separate tracks; each track begins at its
  bumper, so skipping lands on the lead-in rather than mid-announcement

Download them over HTTP rather than SFTP: `GET /exports/` lists what is there and
`GET /exports/<name>.mp3` serves it (with Range support, so a browser can scrub). Those are
public — anyone with the URL can fetch a render — so keep that in mind if a playlist is not
something you want handed out. One export runs at a time.

### Bumper processing (`intros/raw/`)

Anything dropped into `intros/raw/` is processed by the server's ffmpeg and written to
`intros/generic/<name>.mp3`; the original moves to `intros/raw/done/`. Processing =

1. the broadcast voice chain below (high-pass, expander, de-esser, presence EQ,
   compressor, limiter) around the station's "radio voice" effect: Audacity **Echo,
   delay 0.01 s, decay 0.5** (a 10 ms feedback comb — reproduced exactly as a 12-tap
   `aecho`), then
2. peak-normalise to `PROCESS_PEAK_DB` (default -1 dB).

### The voice chain

Raw takes go through a standard broadcast chain before the echo, so a bedroom recording
comes out sounding like a station mic:

| | Stage | Default |
|---|---|---|
| 0 | **level the take** (so every later threshold means the same thing whatever you recorded at) | to -20 LUFS |
| 1 | **high-pass** — cuts rumble below the voice | 100 Hz, -3 dB at the corner |
| 2 | **downward expander** — fan, keyboard and breath get quieter between words | -32 dB, 2:1, max -16 dB |
| 3 | **de-esser** — tames sharp S sounds only | intensity 0.6 (~-5 dB on sibilance) |
| 4 | **presence EQ** — the band that makes words clear | +4 dB at 3500 Hz |
| — | **echo** — the station's robotic character | 10 ms / 0.5 |
| 5 | **compressor** — steadier volume, voice sits forward | 3:1 above -24 dB |
| 6 | **limiter** — a ceiling a laugh or shout cannot pass | -1 dB |

The echo sits after the expander (so its tails are not ducked as noise) and before the
dynamics (so the compressor evens it out and the limiter guarantees the ceiling). Every
stage has its own `VOICE_*` setting and can be switched off on its own; `VOICE_CHAIN=0`
leaves just the echo and gain, i.e. the old behaviour. `fx` in the console prints the
active chain and the exact ffmpeg filter string, so you can paste it elsewhere to A/B.

Two things worth knowing if you tune it:

- Because the take is levelled first, the same line recorded at -46 dB or -17 dB comes out
  identical. Record at whatever level is convenient.
- ffmpeg's de-esser does **nothing** below about `i=0.4` — the useful range is 0.5 to 1.0.

Files dropped into `intros/raw/clean/` skip step 1 and are only normalised — for clips that
should sound clean (sponsor reads, music stings). They land in the same `intros/generic/`
pool and rotate randomly with the rest.

A file is only picked up once its size has stopped changing, so an in-progress upload is
safe. `process` in the console forces an immediate pass. Do **not** put already-processed
bumpers in `raw/` — they would get the effect twice.

| Var | Default | |
|---|---|---|
| `RAW_INTROS_DIR` | `intros/raw` | |
| `RAW_CLEAN_INTROS_DIR` | `intros/raw/clean` | gain-only source folder |
| `PROCESS_ECHO_DELAY_MS` / `PROCESS_ECHO_DECAY` | `10` / `0.5` | the Audacity Echo settings |
| `PROCESS_PEAK_DB` | `-1` | normalisation target |

Song ↔ intro matching is by normalised file name (`Katy Perry - Firework.mp3` matches
`katy-perry-firework.mp3`, `firework.mp3`, ...). Songs prefer embedded ID3 title/artist
tags; otherwise `Artist - Title.ext` is parsed from the file name.

## Run

```bash
npm start
```

Then:

| URL | |
|---|---|
| `http://host:3722/hls/live.m3u8` | **HLS stream — this is the URL for the VRChat video player** |
| `http://host:3722/radio.mp3` | live MP3 stream (Icecast-style) for browsers, VLC, foobar, etc. |
| `http://host:3722/` | tiny web player / now-playing page |
| `http://host:3722/now.json` | current track, position, duration, next up, listener count |
| `http://host:3722/now.txt` | the same as flat `key=value` lines, for VRChat/Udon (see below) |
| `http://host:3722/history.json` | last 50 tracks |
| `POST /kofi/webhook` | Ko-fi payments for the supporter board (see below) |
| `POST /skip?token=…` | skip current track (needs `ADMIN_TOKEN`) |
| `POST /play?token=…&q=fireflies[&now=1]` | queue / play a specific song |
| `POST /seek?token=…&by=30` / `&by=-10` / `&to=90` | seek within the current track, relative or absolute seconds |
| `POST /reload?token=…` | rescan the library |

Console commands (type into the Pterodactyl console or the terminal):

| | |
|---|---|
| `skip` | next track |
| `cue <event>` / `cues` | fire a world-synced cue clip (see Cues) |
| `bumper` / `bumper <name>` | play a random / specific generic bumper at the next break, in place of that break's bumper |
| `jump <song>` / `jump <song> next` | start sequential playback at that song and carry on in order from there; switches to sequential (and to that song's playlist) automatically. `next` waits for the current track instead of cutting |
| `play <song>` / `play <song> now` | queue a specific song next (with its intro/bumper) or cut to it now; matches any words in the file name across all playlists, lists candidates if ambiguous |
| `seek +30` / `seek -10` | jump forward / back within the current track |
| `seek 90` / `seek 1:30` | jump to an absolute position |
| `now` | current track, position, next up, listener count |
| `playlists` / `playlist <name> [sequential\|random] [now]` / `playlist reset` | list / switch playlists and play order (see Playlists) |
| `import <url> [folder] [max]` / `imports` / `spotify` / `ytdlp` | import a Spotify/YouTube playlist into `songs/<folder>` (see Importing) |
| `intros` | song-intro coverage report + `missing-intros.txt` |
| `hourly` / `hourly play [hour]` | time-check coverage and station time / force one at the next break to test |
| `process` | process everything in `intros/raw/` now |
| `export <playlist> [sequential\|random] [nobumpers] [name]` / `exports` / `export cancel` | render a playlist to one mp3 for archiving (see Exporting) |
| `fx` | print the active voice chain and its ffmpeg filter string |
| `check` / `check all` / `check <playlist>` | full test-decode of bumpers+intros / everything in every playlist / one playlist's songs; reports FAIL with the decoder error |
| `queue`, `listeners`, `reload`, `stop`, `help` | |

Seeking restarts that track's decoder at the new position; listeners hear a clean cut
(no reconnect). Seeking past the end skips to the next track.

The stream endpoint answers `HEAD`, sends `Content-Type: audio/mpeg`, `icy-*` headers,
`Accept-Ranges: none`, no `Content-Length`, no chunked encoding, and supports
`Icy-MetaData: 1` (StreamTitle every 16000 bytes) — so VLC/foobar/browsers/yt-dlp all
treat it as a proper Icecast mount.

## Config (environment variables)

| Var | Default | |
|---|---|---|
| `PORT` / `HOST` | `3722` / `0.0.0.0` | |
| `MOUNT` | `/radio.mp3` | stream path (`/stream` and `/live` are aliases) |
| `PUBLIC_URL` | | e.g. `https://radio.example.com` — used in `/now.json` and the page |
| `SONGS_DIR`, `SONG_INTROS_DIR`, `GENERIC_BUMPERS_DIR` | see above | |
| `BITRATE` | `192` | MP3 kbps (CBR) |
| `BUMPER_EVERY` | `1` | generic bumper before every Nth song; `0` = never (song-specific intros always play) |
| `PLAYLIST` | `default` | playlist folder(s) to start with: a name, `all`, or `a,b`. Only used until a `playlist` command saves a choice |
| `PLAYLIST_ORDER` | `random` | `random` or `sequential`; likewise only the pre-choice default |
| `NORMALIZE` | `1` | loudness alignment per track: each file's integrated loudness is measured once (cached in `loudness-cache.json`) and ONE fixed gain is applied for the whole track. No compression or gain riding — dynamics within a song are untouched. `0` to disable |
| `NORMALIZE=peak` | | alternative: align every track's true peak to `NORMALIZE_PEAK` instead of its loudness. Simpler, but a dynamic voice clip and a compressed song at the same peak differ a lot in perceived volume |
| `NORMALIZE_TARGET` | `-16` | target LUFS (loudness mode) |
| `NORMALIZE_PEAK` | `-1` | true-peak ceiling in dBTP; a quiet track with big peaks gets less gain rather than clipping |
| `BUMPER_OFFSET_DB` | `-3` | bumpers, song intros and time checks are levelled this many dB below the songs |
| `STATION_TZ` | `America/New_York` | station clock: log timestamps and the top-of-hour time checks. Use a zone name (`America/Chicago`), which handles daylight saving; the container's own `TZ` is deliberately ignored |
| `HOURLY_GRACE_MINUTES` | `20` | skip the time check if the break comes later than this past the hour |
| `VOLUME` | `1` | extra linear gain |
| `BURST_SECONDS` | `8` | audio sent instantly to a new listener. This is the player's cushion against jitter; every listener starts from the beginning of it, so it delays everyone equally and does not loosen sync. Too small (< 5) makes AVPro stutter and re-sync a few seconds in |
| `STATION_NAME`, `STATION_DESCRIPTION`, `STATION_GENRE` | Starlight Radio… | icy headers |
| `ADMIN_TOKEN` | | enables `/skip` and `/reload` |
| `HLS` | `1` | also encodes an AAC HLS stream into `hls/` and serves `/hls/live.m3u8`. `0` disables |
| `HLS_BITRATE`, `HLS_SEGMENT_SECONDS` | `128`, `4` | |
| `HLS_WINDOW_SEGMENTS` | `6` | playlist length (x segment seconds). AVPro starts at the first listed segment, so this is the tune-in delay behind the server — keep it small |
| `HLS_KEEP_SEGMENTS` | `15` | expired segments kept on disk so a player that fell behind can still fetch them instead of jumping |

Settings can also go in a `.env` file next to `netradio.js` (see `.env.example`);
real environment variables take precedence. `PORT` falls back to `SERVER_PORT`, which is
what Pterodactyl sets from the allocation.

PowerShell example:

```powershell
$env:STATION_NAME="Fennia FM"; $env:ADMIN_TOKEN="changeme"; $env:HLS="1"; node netradio.js
```

## Deploying on Pterodactyl (Node.js egg)

1. Create a server with the generic **Node.js** egg (same as the music CDN). 512 MB RAM is
   plenty (two ffmpeg processes + node ≈ 150 MB). Pick a Node 18+ image.
2. Egg variables: `MAIN_FILE` = `netradio.js`. Leave `NODE_PACKAGES` empty (no deps).
   **Only one `*.js` file may sit in the container root** — the egg's start script does
   `[[ "$MAIN_FILE" == *.js ]]` and the glob expands if there are more (that is why the
   optional importer is `.mjs`).
3. Upload via SFTP (panel → Settings → SFTP details):
   - `netradio.js`, `package.json`
   - `songs/`, `intros/generic/`, `intros/songs/`
   - `.env` (copy `.env.example`, set `STATION_NAME`, `ADMIN_TOKEN`, `PUBLIC_URL`)
4. Start. The console should print `Live radio running at http://localhost:<port>/radio.mp3`
   with the allocation port. If it says it cannot run ffmpeg, the image lacks it: drop a
   static Linux build (johnvansickle.com/ffmpeg) into `bin/`, `chmod +x` them via SFTP, and
   set `FFMPEG_PATH=/home/container/bin/ffmpeg` and `FFPROBE_PATH=/home/container/bin/ffprobe`
   in `.env`. The parkervcp `yolks:nodejs_*` images ship ffmpeg, so this is normally not needed.
5. Open `http://<node-ip>:<port>/` in a browser and press play. Check `/now.json`.

## Testing that it is actually in sync

1. **Browser + VLC on the same PC**: open the web page in a browser and the stream URL in
   VLC (Media → Open Network Stream). Start them a few seconds apart; both should be on the
   same track within ~2–3 s of each other. VLC shows the StreamTitle metadata.
2. **`/now.json` is the source of truth**: its `position` is the server playhead. Any
   listener should be at `position` minus a couple of seconds.
3. **VRChat**: paste `http://<node-ip>:<port>/radio.mp3` into the world's AVPro player
   (enable "Allow Untrusted URLs" while testing on a bare IP). Have a second person join, or
   join from a second account/instance — everyone should hear the same moment of the same
   song. Compare against `/now.json` if in doubt.
4. Once it works, put it behind the same domain/TLS as the CDN so Quest users (https only)
   can tune in, then set `PUBLIC_URL` accordingly.

## Web player (`web/`)

`GET /` serves `web/index.html`: now playing, a segmented spectrum analyser with three other
visualizer modes (stereo mirror, oscilloscope, outrun sunset), level meters, the queue and the
supporter board. Upload the `web/` folder next to `netradio.js`. It is optional: without it the
server falls back to a plain built-in page. The file is re-read when it changes, so edits need
no restart, and anything else in `web/` (the fonts) is served under `/web/`.

- The meters read the audio in the browser (Web Audio), ahead of the volume control, so they
  show the programme and not how loud the listener has it. Until play is pressed, and in
  browsers that cannot analyse the stream, they idle on a slow wave at half brightness.
- iPhones and iPads always play the MP3 stream; everything else uses HLS where it can. Add
  `?stream=mp3` or `?stream=hls` to the page URL to force one (handy for testing).
- A cue (see "Cues" above) glitches the display at the moment listeners hear it.
- `/now.json` carries the supporter board as `donors: [{ name, amount }]` (`null` without
  `donors.mjs`). `KOFI_URL` in `.env` adds an "insert coin" link under the board.

## Supporter board (Ko-fi)

`/now.txt` also carries the top supporters as `donor1=50.00|Name` lines, so the world's board
needs no request of its own. Amount first, so a `|` in a name cannot break the line. Older
world builds ignore these lines.

Ko-fi has no read API: it only POSTs each new payment to a webhook. `donors.mjs` adds those up
in `donors-state.json`, and history comes from one import of Ko-fi's Supporters CSV.

1. Set `KOFI_VERIFICATION_TOKEN` (from ko-fi.com/manage/webhooks), `DONOR_HASH_KEY` and
   `KOFI_DRY_RUN=1` in `.env`, deploy, and set the webhook URL to
   `<PUBLIC_URL>/kofi/webhook`. Send a test from Ko-fi and check the console logged it.
2. Export the Supporters CSV and, on your own machine, run
   `DONOR_HASH_KEY=<same key> node tools/donors-seed.mjs Supporters.csv`. Upload only the
   resulting `donors-state.json`, next to `netradio.js`. Emails in it are keyed hashes.
3. Remove `KOFI_DRY_RUN` and restart.

Rules:
- One person's payments add up by email hash. Someone paying from a second email is a new row.
- `is_public=false` payments are not counted at all.
- `DONOR_HIDDEN_NAMES` (default `Ko-fi Supporter`) rows are counted but never published. Add a
  name here to take someone off the board.
- Only `DONOR_COUNTED_TYPES` count (default tips and memberships, not shop or commissions).
- Payments not in `DONOR_CURRENCY` go to `unconverted` in the state file instead of the total.
- Ties rank whoever reached that total first higher.
- Published names are cut to what the world's font can draw (plain ASCII, no `<` `>`, 20
  characters). A name with nothing left is counted but not shown.
- Ko-fi refunds do not arrive as a webhook as far as we know: correct `cents` in the state file
  by hand, with the server stopped.

## Now playing in the world (Udon)

`GET /now.txt` returns flat `key=value` lines — `station`, `kind`, `artist`, `title`,
`display`, `position`, `duration`, `next`, `playlist`, `playlistId`, `cue`, `cueId`,
`cueIn`, `listeners`, `delay`, `serverTime`, plus `donorN` — which Udon
can parse without a JSON step. `udon/StarlightNowPlaying.cs` is a ready UdonSharp script:
drop it on a GameObject, set the URL, assign TextMeshPro fields.

**Use `?delay=hls`.** An HLS listener hears the stream about `HLS_WINDOW_SEGMENTS ×
HLS_SEGMENT_SECONDS` seconds (~24 s) behind the server's playhead, so the plain endpoint
would change the on-screen title before anyone hears it. `?delay=hls` reports what a
listener is hearing right now, reconstructed from the play history; `?delay=12` sets an
explicit number of seconds. The same parameter works on `/now.json`.

How far behind a client actually is depends on the player: AVPro starts at the first segment
of the playlist (~24 s, what `delay=hls` returns), while hls.js in a browser sits ~13 s back.
The built-in web page therefore does not use `delay=hls` — it measures its own lag from the
stream's `EXT-X-PROGRAM-DATE-TIME` (`hls.playingDate` vs the response's `serverTime`) and
asks for exactly that many seconds, falling back to 3 segments if the player does not expose
it. The measured figure is shown on the page as `sync N.Ns behind live`.

That measurement alone is not exact: ffmpeg anchors the first `PROGRAM-DATE-TIME` about one
segment after the audio really entered the encoder, so `playingDate` reads late and the raw
measurement comes out low by roughly `HLS_SEGMENT_SECONDS` — which showed up as the title
changing before you heard the song. The page adds that one-segment correction automatically.
Add `?trim=N` to the page URL to shift it further by N seconds (`/?trim=2` later,
`/?trim=-2` earlier) if it still reads off by ear. If you build another
client, either measure the same way or pick a fixed `delay=` that matches it.

The page deliberately has no scrub bar: it is a live stream, so the player is reduced to
play/pause and volume. A native `<audio controls>` offers a seek bar over the HLS window,
which only breaks playback.

`next` is always the next **song** — bumpers, station IDs and time checks are skipped, so the
display never reads "up next: bumper14".

Long titles: the "…" cut-off is TextMeshPro's Ellipsis overflow mode, so set that component's
Overflow to Overflow (or enable Auto Size), or use the separate `artistText` / `titleText`
fields on two lines. The script also has an optional marquee (`scrollLongTitles`, off by
default) if you would rather scroll than wrap.

Limits that shape the script: VRChat allows **one string download every 5 seconds** per
world, so poll every 10 s and interpolate the position locally between polls (the script
does). String loading is also subject to VRChat's trusted-URL list — only Disbridge,
`*.github.io`, gist, pastebin and `*.vrcdn.cloud` are trusted — so for your own domain
viewers need **Allow Untrusted URLs**, which the stream audio already requires anyway.

## VRChat notes

- **Use the HLS URL in the world**: `https://your-domain/hls/live.m3u8`. Tested: the raw
  MP3 stream plays fine in browsers/VLC, but AVPro on PC (Media Foundation) stutters a few
  seconds in and then audibly re-syncs on a progressive MP3 stream; HLS plays cleanly.
  HLS is also what Quest prefers, and it needs **https**.
- Same rules as your music CDN: the domain must be on VRChat's allow list or users need
  "Allow Untrusted URLs".
- Because it is a live source, the world script does not need to sync a timestamp —
  just make everyone load the same URL. That is what keeps the room together.
- HLS listeners sit roughly `HLS_WINDOW_SEGMENTS × 4` s (~24 s) behind the server playhead
  (`/now.json` position). It is the same for everyone in the instance, so it does not affect
  sync between players.
- Any ordinary reverse proxy (nginx defaults included) works: HLS is just small HTTP files.
  `proxy_buffering off` on the MP3 mount only matters if you want the raw MP3 stream to
  behave exactly like Icecast for picky players; it is not needed for VRChat.

## Behaviour details

- Track changes are gapless; the encoder never restarts between tracks, so listeners
  never reconnect.
- If the library is empty or a decoder underruns, the timeline is padded with silence
  rather than stalling — the stream never drops.
- Slow listeners (over 1 MB of unsent data) are disconnected instead of stalling everyone.
- If the machine sleeps, lost time is skipped instead of being burst-sent on wake.
