# RFC 0034: Radio

- **Status:** Accepted
- **Author:** Mateusz Pianka
- **Created:** 2026-11-13
- **Last changed:** 2027-01-01
- **Supersedes / superseded by:** —

## Summary

Radio owns the low-power packet radios: LoRa and other sub-GHz radios,
and later 802.15.4 and UWB. It gives one caller at a time a radio with
the configuration it asks for, sends that caller's packets and passes it
the packets heard, and keeps every send within the rules of the owner's
region. Mesh networks such as MeshCore and Meshtastic reach it through
providers: built-in native programs now, installed WebAssembly packages
later ([RFC 0039](0039-mesh.md)). It runs in the **radios** program
([RFC 0007](0007-services.md)).

## Problem

RFC 0007 lists Radio among the services: it "sets a radio up and lends it
to whatever runs the protocol, such as a mesh app". No RFC says what it
offers, who gets the radio when two want it, or who keeps to the law: in
Europe the 868 MHz band is split into sub-bands, each with its own
transmit power and a share of air time per hour (1 %, 0.1 % or 10 %).

The first device has one radio, a Semtech SX1262 built for 863–870 MHz,
on an SPI bus it shares with the screen and the memory card. Its NuttX
driver sends and receives whole packets and is configured by ioctl; the
chip can also listen on a duty cycle, sleeping between short listens. A
radio hears one configuration at a time, so MeshCore and Meshtastic,
each on its own, cannot both listen at once.

## Proposal

### What others see

| Call | Does |
|---|---|
| **Open** | takes a radio, named as Board names it ([RFC 0024](0024-board.md)), with a configuration (below) and a way of listening; answered with a stream of the packets heard, which ends when the caller closes the radio, when its connection ends, or when the runtime stops its app ([RFC 0008](0008-runtime.md)) |
| **Send** | a packet, on the open radio's configuration; answered once it is on the air, or refused (below) |
| **Configure** | changes the open radio's configuration, between packets |
| **Close** | gives the radio back, ending the stream |
| **Check** | says whether a packet of a given size may be sent with a given configuration, in the owner's region or, with none set, in the plan Radio would suggest; its time on the air, the sub-band's share of an hour, and the most power allowed there. Nothing is opened, changed or sent |

A topic, **`radio`**, says for each radio whether it is open, by whom,
how it listens, and the air time used in the last hour, for the status
bar and the settings.

- **A configuration** is the radio's kind's own: for LoRa, frequency,
  bandwidth, spreading factor, coding rate, sync word, preamble length
  and transmit power. Each kind has its configuration message; an
  802.15.4 or UWB radio fits the same calls with its own.
- **A packet heard** comes with its signal strength, its signal-to-noise
  ratio and when it ended. The stream uses credit
  ([RFC 0004](0004-layers.md)): a caller that stops reading loses the
  oldest packets, never stalls the radio.
- **Check is for every program:** it says nothing of the owner. Settings
  asks it before it keeps a channel of the owner's own numbers or another
  power ([RFC 0039](0039-mesh.md)), so that nothing is kept that Radio
  would refuse to send; and it shows the time a message takes. It is
  worked out by the same code as a send's own check.

### One network at a time

A radio has one caller at a time. It goes to the program the owner chose
for it (a setting, below):

- **The owner's choice,** `radio.lora.app`, names the program the radio
  goes to, by its id (a mesh provider today: `org.pnut.mesh.mc`), or is
  `off`. Settings › LoRa writes it, with a row each for MeshCore,
  Meshtastic and Off, and one for each other program with `radio.lora`
  that is no part of the system, such as a raw LoRa or LoRaWAN app. The
  owner chooses there, or with the key of the notice in a quiet thread of
  Messages, Turn on or Switch (RFC 0039), which the system UI carries
  out. No other app chooses, and none raises a sheet for it. An app may
  have Settings › LoRa opened over itself, on a person's own press in it,
  and there the owner chooses
  ([RFC 0037](0037-apps-and-the-system-ui.md)). The setting is public, so
  the mesh layer reads it, and tells each provider whether to open the
  radio (RFC 0039).
- **The caller check:** Radio knows its caller by its program
  ([RFC 0023](0023-service-library.md)), and opens the LoRa radio only
  for a caller with the `radio.lora` permission; while the choice names
  a program, only for that program; while it is `off`, for none but
  Diagnostics, which is a part of the system UI, and the developer's
  shell. The built-in providers and the system UI have the permission in
  the programs' table ([RFC 0007](0007-services.md)), and `Services.Who`
  ([RFC 0006](0006-manager.md)) tells Radio whether its caller does; an
  app is asked for it as for any permission
  ([RFC 0037](0037-apps-and-the-system-ui.md), Permissions).
- **Off means off:** it closes the provider's stream, every LoRa
  conversation goes quiet, and the radio stays asleep, about 8 mA less
  on the first device, for every program, one with `radio.lora` too.
  Only Diagnostics and the developer's shell may still open it.

Another caller is told it is busy, and the `radio` topic says who has
it, so an app can tell its user why it cannot listen; while LoRa is
off, the choice, a public setting, says so.

### The region's rules

Radio checks every packet before it is sent:

- **Band:** the frequency and the whole bandwidth inside a sub-band of
  the region's band plan, and inside the band the radio is built for
  (Board's description).
- **Power:** at most the sub-band's limit, counted at the antenna, with
  the antenna's gain (Board's description gives each antenna's).
- **Air time:** each packet's time on the air, worked out from its
  length and configuration, counted per sub-band over the last hour. A
  packet over the sub-band's share is refused, with the seconds until it
  would fit (the error's `wait_s`, RFC 0023). The count is kept in memory
  only: after a restart it starts at zero.
- **A packet nobody waits for,** such as an advert or another node's
  packet passed on, is marked so by the program that sends it. Radio
  refuses it, as it does one over the share, once it would take the
  sub-band past half of its share (a guess), whatever used that half. So
  there is always room for what the owner sends. It holds for every
  program, also after the program restarted: the count is Radio's.

The band plans (EU868 first; others as devices for them come) are a
table in Radio, by name. The region is a setting, and **starts unset:**

- **No send before a region.** While `radio.region` is unset, Radio
  refuses every send (no plan), from every caller, Diagnostics too;
  listening is allowed. Nothing is assumed.
- **The owner confirms it** the first time a mesh is chosen, from that
  mesh's presets that fit the radio's band (RFC 0039). A suggestion from
  the mobile network's country waits until Telephony publishes it
  ([RFC 0030](0030-telephony.md) does not yet); until then the
  suggestion is the plan that matches the radio's band.
- **Confirmed for each mesh:** `radio.region` is one setting for every
  mesh, so it cannot say for which of them the owner chose. Each provider
  keeps that in a setting of its own, and sends nothing before it
  (RFC 0039).

### Sending when the channel is clear

Before a send, Radio checks that nobody else is sending on the channel
(the chip's channel activity detection), and waits while someone is, up
to 4 s, as MeshCore does. When the channel is still busy after that,
nothing is sent: Radio refuses the send as busy, and never sends it
later by itself. Every protocol gets the check, with nothing to write.

Until the LoRa driver can check whether somebody is sending, a build
sends without the check, and says so in its log. The driver's part comes
before any mesh program sends.

What follows a refusal is the caller's. On a mesh (RFC 0039), a DM or a
channel's text has three tries. One that finds the channel busy counts as
used, and the mesh's provider goes on with the next by itself. Only when
the channel was busy at all three is the message marked "Radio busy" in
Messages, to be sent again by hand. A receipt waits for the sender's next
try. A missed check-in, armed by hand, goes on for longer: the mesh layer
orders it again, about once a minute for about 10 minutes. To Radio, each
of these is a new send, refused like any other while the channel is busy.

Later, for Diagnostics and any radio app: the noise floor, and taking the
radio back from a provider while Diagnostics runs.

### Listening

Each caller chooses how its radio listens:

- **Always** (the default): the radio receives all the time, and each
  packet wakes the processor. About 13 mA in light sleep on the first
  device, with MeshCore listening.
- **Duty cycle:** the radio sleeps between short listens, for less
  current; it hears only senders whose preamble lasts longer than its
  sleep and one listen, so a protocol chooses it when its senders do
  that.

Between packets the processor sleeps; the radio's interrupt wakes it.

### Mesh networks are providers

MeshCore, Meshtastic and their like reach the radio through mesh
providers, under the mesh layer ([RFC 0039](0039-mesh.md)):

- **Native providers now:** built-in programs, `org.pnut.mesh.mc` and
  `org.pnut.mesh.mt`, behind the provider interface. Both start at boot
  and wait; only the one `radio.lora.app` names opens the radio.
- **Installed providers later,** as WebAssembly packages
  ([RFC 0008](0008-runtime.md)) with the runtime, through the same
  provider interface.
- **Their messages** reach the Messages store through the mesh layer's
  transports ([RFC 0029](0029-messages.md)).

### Settings

([RFC 0025](0025-settings.md))

| Setting | Starting value |
|---|---|
| `radio.region`: the band plan | unset: no send until the owner confirms one |
| `radio.<kind>.app`: the program the radio goes to (a mesh provider today), or `off` | `off`: LoRa starts Off until a first-start flow exists |
| `radio.<kind>.antenna`: internal or external, where the device has a switch | internal |

RFC 0025's settings are declared before use and have no lists, so the
per-radio settings are named by the radio's kind as Board names kinds
(`radio.lora.app`); a second radio of a kind would take numbered ones.

An external antenna fitted but not chosen detunes the internal one (by
about 15 dB on the first device): the setting switches the antenna line
Board's description names (the switch is Radio's, RFC 0024). The owner
sets it in Settings › LoRa: that page's Options have "Use external
antenna", and then "Use internal antenna" to go back, and the label at
the right of its header says which one is set. The phone never asks: most
owners never fit one (a guess), and whoever does looks for it.

### Who may use a radio

- **Apps** need the permission to use radios, asked when first needed,
  and declare the kinds they need in their manifest (RFC 0008), so a
  device without one does not offer them. For LoRa it is `radio.lora`:
  the built-in providers have it, and so does the system UI, for
  Diagnostics; Radio checks it by the caller's program (above, One
  network at a time). The sheet's extra line, for an app that may answer
  other phones by itself, is [RFC 0039](0039-mesh.md)'s.
- **The rules hold for everyone:** no caller, native or not, sends
  outside the region's rules; a native program that opened the driver
  itself would go around them, which RFC 0004's one owner per device
  forbids.

### Where it runs

The radios program (RFC 0007), beside Bluetooth and NFC, on its event
loop: packets are short and few, and the driver's waiting is in the
kernel.

## Rules it follows

- **One owner per device** ([RFC 0004](0004-layers.md)): Radio alone
  opens the radios' drivers; callers get packets, not the device.
- **Policy where it belongs:** the law is Radio's, every protocol keeps
  to it; which network has the radio is the owner's; the protocols are
  the providers' (RFC 0039).
- **No lending:** RFC 0004 lets an owner lend its device; Radio does not
  lend its radios, since a borrower could leave the region's rules. This
  changes RFC 0007, which had Radio lend a radio to the protocol.
- **Streams with credit** (RFC 0004): a slow reader loses packets, not
  the radio.

## Alternatives

- **Lending the device** (RFC 0004's lending): the protocol drives the
  radio itself, with the lowest latency; but the driver's own controls
  let it leave the rules, and WebAssembly apps hold no device files.
- **Time-sharing between networks:** Radio would alternate between
  configurations, and each network would miss what is sent while the
  other listens: worse for both than one that hears everything.
- **Air time left to the protocols:** less in Radio, but one careless
  app would break the law for the device.
- **Settings knowing the region's rules itself,** in place of Check: no
  call, but the law in two places, one of them bound to fall behind.
- **Each protocol keeping its own automatic packets to half:** nothing
  to mark, but each would have to know the law's share, and would forget
  its count as it restarts.
- **Mesh protocols only as WebAssembly apps,** as this RFC first said:
  each would come and be updated through the store, but nothing could
  run until the runtime, Packages and settings from a schema are built.
  Built-in providers come first instead (RFC 0039); installed ones
  later.
- **A region assumed from the radio's band,** as this RFC first said:
  nothing to confirm, but the design's first start never assumes the
  region; the owner confirms it.
- **An app asking for the LoRa radio on a sheet,** which writes the
  owner's choice: one step fewer, but one answer to an app's question
  would take the radio from the owner's mesh, away from the page that
  shows who has it. The notice in a quiet thread is a second place too,
  but Messages', where the owner meets a network that is off.
- **The region alone to say that the owner confirmed it:** no setting
  more, but the second mesh would take the first one's region as its own,
  and a region set in the developer's shell would count as the owner's.
- **Sending on a channel still busy after the wait,** as if the check
  had passed: no refusal to handle, but the packet would collide with
  the one on the air.
- **Asking for the antenna when the radio is first used,** as this RFC
  first said: whoever has fitted one could not miss it, but everybody
  else gets one page more before their first message. **Or a row on the
  LoRa page:** in sight of all, but with a row for each mesh the page no
  longer fits one screen.
- **The hour's air time kept on flash:** the count would outlast a
  restart, at the cost of a write for every packet sent.

## Costs and risks

- **Exact timing through packets:** LoRaWAN's receive windows open a set
  time after a send, to within microseconds. Packets through Radio would
  need "listen at" times; left until a LoRaWAN app comes.
- **The band plans are law,** and laws change: the table is data, kept up
  to date like the time zones.
- **Air time is counted, not measured:** from each packet's length and
  configuration, by the chip maker's formula, rounded up, so that an
  error keeps within the law.
- **A restart forgets the hour's air time:** a phone that sent much just
  before one could send more than the hour's share in that hour.
- **An external antenna fitted and forgotten in Settings** costs about
  15 dB, and only Settings › LoRa says which one is set.
- **The shared SPI bus:** a packet is a few hundred bytes; a screen
  refresh may delay it a little, not lose it.
- **Waiting for a clear channel** delays a send by up to 4 s in a busy
  mesh, and a send may then be refused. Until the driver can look at the
  channel, nothing is checked, and packets may collide.
