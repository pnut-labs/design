# RFC 0032: Audio

- **Status:** Accepted
- **Author:** Mateusz Pianka
- **Created:** 2026-11-12
- **Last changed:** 2026-12-23
- **Supersedes / superseded by:** —

## Summary

Audio owns the codec, the amplifier and the switch in front of it, the
speaker and the microphone. It plays sounds and streams mixed together,
the lower ones quieter under the higher, decodes WAV, Opus and MP3,
plays internet radio itself, records from the microphone, gives the
speaker to the modem for a call, and keeps three volumes. It runs in the
**media** program ([RFC 0007](0007-services.md)).

## Problem

RFC 0007 lists Audio among the services, but no RFC
says what it does, and others wait for it:

- Notifications asks Audio for an alert's sound
  ([RFC 0020](0020-notifications.md)).
- A call needs the speaker switched to the modem, and an incoming call
  rings ([RFC 0030](0030-telephony.md)): calls wait for Audio.
- Apps play sounds and record ([RFC 0008](0008-runtime.md)), and a music
  or podcast app plays files from apps' storage
  ([RFC 0011](0011-storage.md)).

What the first device has, and what the port to it has shown:

- **One codec, mono:** its digital-to-analog side feeds the amplifier and
  the speaker, its analog-to-digital side the microphone. Both share one
  I2S bus and one clock, so playing and recording run at one rate.
- **The modem has its own microphone,** and its speaker output reaches
  the amplifier through a switch, the codec's or the modem's: the two
  cannot be heard together.
- **The amplifier has a power rail** of its own, on the I/O expander.
- **NuttX's audio driver** offers the codec as an output and an input
  device. A player killed while playing leaves the codec reserved until a
  restart, and the I2S driver has open follow-ups from its review; the
  speaker has not been heard on this port yet.

## Proposal

### What others see

| Call | Does |
|---|---|
| **Play** | a sound: a built-in one by name, or a file handed over as an open file (RFC 0011), with its use (below), once or looping; returns a handle |
| **Stop** | a sound, or the stream from the network, by its handle |
| **PlayStream** | a stream of MP3 from the network, by its `http://` URL, with its use (below, Streams from the network); returns a handle at once, before it connects |
| **SetMediaVolume** | the media volume, 0 to 10, from an app's volume control (below, Volumes); returns the volume in effect |
| **Output** | a stream of samples the caller writes: its rate, channels and use; returns a ring in shared memory ([RFC 0005](0005-communication.md)) |
| **Input** | a stream from the microphone, at a rate and channels the caller asks; returns a ring |
| **Route** | the speaker to the modem for a call, and back (Telephony only) |

A topic, **`audio`**, says what plays (each use, and whether the call
route is on) and whether the microphone is recording, for the status bar.
It says how the stream from the network goes: its handle (none when no
stream), its state (connecting, playing, buffering, failed), why it
failed and the HTTP status, its bitrate as decoded (kbps), how much waits
to be played (ms, to a tenth of a second) and the times it ran dry while
playing, these two at most once a second. It says the media volume in
effect, for an app's volume control. The volumes are settings (below).

### Uses, and what plays over what

Every sound and stream has a **use**, which sets its volume and how it
meets the others:

| Use | Volume | Over a lower use |
|---|---|---|
| **call** | call | the speaker goes to the modem: nothing else is heard |
| **alarm** | ring, never silent | lower uses are muted while it plays |
| **ring** | ring | lower uses are muted while it plays |
| **notification** | ring | lower uses are ducked: quieter, by a set amount |
| **interface** (key clicks, sounds of the system UI) | ring | mixed in as they are |
| **media** (music, podcasts, games, an app's sounds) | media | — |

- **A software mixer** adds every sound and stream playing into one
  output, at one rate: each is decoded, resampled to that rate, scaled by
  its volume and by any ducking or muting, and summed with clipping.
- **A stream that is muted** goes on being read, so its owner keeps its
  pace; the `audio` topic says it is muted, so a player can pause
  instead.
- **During a call** the switch gives the speaker to the modem, and the
  codec's output is not heard: alerts that come meanwhile are left to
  Haptics and the screen, as Notifications decides (RFC 0020). What plays
  is muted, still read, and heard again once the route is given back.
  The amplifier is held on for the call, whatever the codec plays. The
  route is given back too if Telephony's connection goes, so a crash
  cannot leave the speaker the modem's. The microphone stays free, since
  the modem has its own.
- **The ring** is played again every 2.5 s by the system UI rather than
  looped, so it can never outlive the system UI.

### Volumes

Three settings ([RFC 0025](0025-settings.md)), 0 to 10:
`audio.volume.ring` (ring, alarms, notifications, the interface),
`audio.volume.media` and `audio.volume.call`. An alarm plays at the ring
volume but at least at 1. The call volume is the modem's speaker gain,
which Telephony sets (RFC 0030). Whether an alert makes a sound at all is
Notifications' decision, with the focus modes (RFC 0020); Audio plays
what it is asked to.

**An app's volume control** sets the media volume with SetMediaVolume, 0
to 10 (above 10 is 10). It takes effect at once, on a stream playing
from the next buffer the mixer fills, and is written to the setting
`audio.volume.media`, so it lasts. The reply carries the volume in
effect, and the `audio` topic says it too. While Settings cannot be
reached it is refused, and nothing changes; should Settings not keep it,
the volume goes back to the setting's.

### Formats

| Format | Decoder | License | Why |
|---|---|---|---|
| WAV (PCM, 8, 16 or 24 bits) | Audio's own | — | built-in sounds, recordings |
| Opus, in Ogg | libopus, opusfile, libogg | BSD | small files of good quality: ringtones, voice |
| MP3 | minimp3, in libpnut (`pnut/mp3.h`), layer III alone | public domain (CC0) | the format most owners' own sounds and music, and internet radio, come in |

- **Built-in sounds** are short files in the firmware
  (`/usr/share/sounds`, [RFC 0010](0010-file-layout.md)): a ringtone, an
  alarm, a notification, a key click, an error.
- **libmad,** the MP3 decoder nuttx-apps carries, is GPL, and is not
  used: the firmware is Apache-2.0.
- Decoding runs on the media program's worker, ahead of the mixer, so a
  slow decode never stops the output; a stream from the network is
  decoded on a thread of its own (below).
- **The MP3 decoder is libpnut's,** so that other programs decode MP3 as
  Audio does.

### The output

- **One rate for the device,** a starting value: 48 kHz, 16 bits, mono
  on the first device, as Opus decodes at 48 kHz and the codec is mono.
  MP3 at 44.1 kHz and WAV at any rate are resampled.
- **The mixer runs on its own thread,** at a priority above the event
  loop's, and fills the codec's buffers a period at a time (20 ms to
  start with): the loop takes requests, the thread only mixes.
- **The amplifier is powered only while something plays,** and for a
  moment after, so that a run of key clicks does not switch it on and off
  each time; it is switched with the output silent, against clicks in
  the speaker.
- **Recording** shares the clock: the microphone is read at the output's
  rate and resampled to what each caller asked.
- **The codec is opened once** and kept by Audio, so no player of its own
  can leave it reserved; NuttX's driver fix for a killed user stays
  wanted, for the developer's shell.

### Streams from the network

**Internet radio plays in Audio itself,** by the owner's choice. An app,
the Radio app, is only its remote: it asks for a station with
PlayStream, stops it with Stop, sets the media volume and follows the
`audio` topic. Leaving the app, or the system UI stopping it, never stops
the stream, so it goes on whichever app is open.

- **An `http://` URL of MP3,** of at most 255 bytes, with its use: the
  Radio app's is media, so the stream plays at the media volume, muted or
  ducked as that use is (above), and is read at the output's pace
  meanwhile. Up to 3 redirects are followed. An `https://` URL is
  answered with a handle and fails at once, and a redirect to one fails
  as it comes: not yet. Any other URL is refused (`invalid`).
- **One stream at a time:** a new one replaces the one playing. It is
  started before that one is stopped, so if it is refused (`busy`), the
  old one goes on; one that fails at once (`https://`, no speaker) still
  replaces it. Stop, with its handle, ends it, and the topic then says
  none. Neither waits for the stream's threads: they end in their own
  time (a name being looked up cannot be interrupted). While 3 streams'
  threads still run, a new one is refused (`busy`).
- **Two threads of its own:** a reader fetches it with libpnut's HTTP
  client and keeps about 4 s of MP3 ahead, in a ring of 64 KB, and always
  more than the decoder's 16 KB; a decoder decodes it just in time into a
  ring of half a second of the output's frames, which the mixer reads as
  one more sound. Two, since the client's calls block: one thread cannot
  both wait for the network and decode on time. The decoder runs above
  the programs (priority 110, below the output's thread), in bursts of
  20 ms with a pause of 5 ms after each, or of 100 ms while its ring is
  less than half full, so that the threads below it still run.
- **It starts playing once about 2 s of the stream have arrived**, as
  received bytes not yet decoded and samples in the ring, **and 0.85 s
  of them are decoded** in the ring (the output's four buffers of 170 ms
  and one more); or sooner, when the ring is full or the server has sent
  all there is. When the mixer finds the ring dry, it is *buffering*,
  and it plays again on the same terms.
- **It fails** with a reason, which the topic gives, and its threads end:

| Reason | When |
|---|---|
| **no network** | no name, no connection, or no byte in time (10 s to connect, and for each byte); or a station at a local address (below) |
| **HTTP** | an answer other than 200: the topic gives its status |
| **not MP3** | no frame of MP3 in the first 32 KB, or an answer that is not HTTP |
| **https** | `https://`, or a redirect to it: not yet |
| **ended** | the server ended it, once all that came has played |
| **no speaker** | the device has none, or it failed |

- **Public addresses only:** the stream's HTTP client connects only to
  addresses a server on the Internet can have. A station at a local
  network's or a loopback address, or a public server's redirect to one,
  is refused before anything is sent to it, and the stream fails with *no
  network*. A station's URL comes from the network, from a directory
  anyone can add a station to, so it could name the owner's router or the
  phone itself.

### Who may play and record

- **Playing** needs no permission while the app is on screen; in the
  background, the app needs the permission to stay running
  (RFC 0008). A stream from the network is Audio's once asked for, and
  plays on after its app is left or stopped: the app need not stay in
  the background for it. The app that asks for one needs the Internet
  permission first ([RFC 0015](0015-network.md)), as if it fetched the
  stream itself.
- **The media volume** may be set by any caller, for now
  (SetMediaVolume).
- **Recording** needs the microphone permission, asked when first needed
  (RFC 0008). While anything records, the status bar shows it, from the
  `audio` topic.
- **Route** is Telephony's alone (RFC 0005's caller identity).
- Services (Notifications, Time's alarms, the system UI) play sounds as
  callers like any other, with their uses.

### Where it runs

The media program (RFC 0007): its event loop, a worker for decoding, the
mixer's thread, and, while a stream from the network plays, its reader's
and its decoder's threads. Board's description
([RFC 0024](0024-board.md)) lists the codec, the amplifier's rail and
the switch; a device without them has no Audio.

## Rules it follows

- **One owner per device** ([RFC 0004](0004-layers.md)): Audio alone
  opens the codec and switches the amplifier and the speaker's source;
  Telephony asks for the speaker rather than switching it.
- **Streams through shared memory** (RFC 0005): an output stream drops
  its oldest block when its ring is full (live audio), a recording makes
  the producer wait.
- **Policy where it belongs:** whether to sound is Notifications'; how
  loud is the owner's, in the volumes; what plays over what is Audio's.

## Alternatives

- **One sound at a time, by priority, without mixing.** Simpler, no
  resampling, little processor time; a notification would pause music
  instead of playing over it.
- **WAV only to start,** with a compressed format added when an app
  needs one: less code now, but the owner's own ringtones and music
  could not be played.
- **Two volumes** (everything but calls, and calls), or **four**, like
  Android (ring, notifications, media and alarm apart).
- **NuttX's player** (`nxplayer`) as the service: it plays one file at a
  time, with no mixing, no streams and no uses.
- **The Radio app playing a station itself,** through Output: less in
  Audio, but the stream would stop when the app is left or stopped,
  unless the app stayed in the background.

## Costs and risks

- **Flash:** libopus with opusfile and libogg about 150-200 KB, minimp3
  about 20 KB; to be measured.
- **Memory and processor:** each decoder's state (Opus about 20-30 KB,
  MP3 about 10 KB), the rings and the mixer's buffers, in external RAM
  where they can be; resampling and mixing at 48 kHz keep the processor
  busier while something plays, and the power with it.
- **A stream from the network** takes about 230 KB of the heap while it
  plays: its MP3 ring (64 KB), the decoder (its 16 KB of input and its
  state), a second of the output's frames (96 KB of mono, a stereo
  stream's two channels averaged) and its threads' stacks (12
  and 24 KB). Its decoding must keep up on the device: on the first
  device it ran dry with an app open until Wi-Fi's receive thread ran
  above the programs too. Its underruns count only the decoded sound
  running out; a click from elsewhere (a flash write) is found only by
  listening.
- **The I2S driver's open follow-ups** (stops that leak buffers in
  flight, playback resetting a recording's transmitter on the shared
  clock) are fixed in the NuttX fork before Audio relies on both
  directions at once.
- **The speaker has not been heard on this port:** the first slice
  starts by playing a built-in sound and listening.
- **A switch, not a mixer, in front of the amplifier:** nothing but the
  call is heard during one, on the first device.
