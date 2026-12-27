# RFC 0015: Network access for apps

- **Status:** Accepted
- **Author:** Mateusz Pianka
- **Created:** 2026-10-05
- **Last changed:** 2026-12-27
- **Supersedes / superseded by:** —

## Summary

A Network service owns connectivity and carries apps' traffic: HTTP(S)
requests, TCP and UDP connections with TLS done for them, and downloads
written straight into a file. Apps reach only the hosts their manifest
names, over whichever link is up, and each connection is logged. Until
apps have TLS, their connections are plain HTTP, and the permission's
sheet says so.

## Problem

- [RFC 0008](0008-runtime.md) gives apps no network until it has an
  owner: WASI's sockets answer "not supported".
- [RFC 0007](0007-services.md) gives each radio an owner (Wi-Fi the Wi-Fi
  radio, Telephony the modem and its mobile data, carried by NuttX's
  `pppd`), but no service owns connectivity itself: which link is in use,
  name lookups, what a link costs.
- Native code uses the kernel's sockets directly
  ([RFC 0002](0002-build-mode.md)).

nuttx-apps has mbedtls (3.6.2) for TLS, an HTTP/1.1 client that can use
TLS, and MQTT and WebSocket clients.

## Proposal

### The Network service

**Network** is a service in the network program, beside Wi-Fi
([RFC 0031](0031-wifi.md); RFC 0007). It owns:

- **connectivity:** which links are up (Wi-Fi, mobile data, others later)
  and which one carries traffic, and whether a link costs money;
- **name lookups** (DNS);
- **apps' connections,** with TLS and the trusted certificates;
- **what each app uses,** for Settings.

The runtime checks an app's permissions and passes its calls on, marked
with the app ([RFC 0005](0005-communication.md)). Every call is
asynchronous; data arriving on a connection comes to the app as events,
with credit ([RFC 0004](0004-layers.md)).

RFC 0007's list of services gains Network, in the network program.

### What apps get

| What | For |
|---|---|
| **HTTP(S) requests** | most apps: a method, a URL, headers and a body; the answer comes back as events, the body in pieces |
| **TCP and UDP connections,** with TLS done by Network when asked | other protocols: mail, chat, MQTT |
| **Downloads into a file** | large files: Network writes the body straight into a file in the app's places, handed over by Storage ([RFC 0011](0011-storage.md)), so a podcast never passes through the app |
| **Connections from the local network** | an app serving devices on the same network, with the local-network permission (below); nothing from the internet |

Names are looked up through Network, and apps are told when the link in
use changes, or costs money, so they can wait for Wi-Fi.

### Permissions and hosts

- **Internet** is a permission, asked for when first needed, like every
  other ([RFC 0009](0009-packages.md)), before the app's first request,
  on the system's own sheet ([RFC 0019](0019-system-ui.md), Permission
  sheets), with the app's reasons and its hosts. A native app asks for
  it with Ask ([RFC 0037](0037-apps-and-the-system-ui.md)). An app that
  plays a stream asks too, though Audio fetches it
  ([RFC 0032](0032-audio.md)): the Radio app, for one.
- **The hosts an app talks to** are named in its manifest, at most 8,
  as domains (a domain covers the names under it), or "any". Network
  refuses a connection anywhere else. Native apps name them too, and the
  library's fetch helper keeps to them (below); whether and how they are
  enforced is open (Open questions).
- **A host is a domain's name and nothing else:** lowercase letters,
  digits and hyphens, in at least two labels parted by dots; or "any",
  alone. The SDK's tool refuses anything else, and the system UI checks
  again before it asks, since a name goes on the sheet and into the file
  of answers. An app whose manifest has anything else there is never
  asked about, and does not get the internet.
- **The sheet names the hosts that fit,** each whole, and always says
  how many it leaves out: "and 3 more", with the letter H beside it. H
  opens a list of all of them, from where Back returns to the sheet with
  nothing answered (RFC 0019). So the owner knows that there are others,
  and can read them before answering. They come in the manifest's order,
  but where the sheet asks again because an update added some (below):
  there the added ones come first, on the sheet and in H's list, since
  the question is about them. The sheet opened from Settings is the same
  one, so every host can be read there at any time. For "any", the sheet
  says that it is any site.
- **A host that an update adds is asked about again, if the owner had
  allowed the app the internet:** that Allow is for the hosts its sheet
  had, named or only counted. With a new one it no longer counts, and the
  question comes again, with the new list, before the app's next
  request. After Don't allow nothing is asked: the refusal covers the
  new host too, and the owner can change it in Settings. An update that
  only drops hosts asks nothing.
- **Every connection is logged:** which app, which host, when. The owner
  sees it in Settings. Native apps' connections are not: they use
  sockets directly (below), past Network (Open questions).
- **The local network** (other devices on the same Wi-Fi) is a separate
  permission, so an app cannot look around the owner's network unasked.

### Which links an app may use

Every link. An app has the internet or it does not: the permission covers
Wi-Fi, mobile data and any link added later, and nobody chooses links for
an app, on the sheet or in Settings. An app that moves much data keeps to
Wi-Fi itself, since it is told what the link in use costs (above), as the
Radio app does.

In Settings, the owner can choose for each app **whether it may use the
network in the background,** beside the background permissions of
RFC 0008, so an app may run in the background yet stay offline there.
Native apps use sockets directly, and are not limited by this.

### Until apps have TLS

Network carries WebAssembly apps' connections once the runtime is built;
native apps use sockets directly (above). Neither has TLS yet.
Meanwhile:

- **Native apps fetch with the library's fetch helper**
  ([RFC 0023](0023-service-library.md)): a deadline, a size cap, only
  the hosts the manifest names, and nothing before the owner has allowed
  the app the internet. For native apps its host check
  guards against mistakes, not intent ([RFC 0002](0002-build-mode.md)).
  It is shaped like the HTTP requests above, so WebAssembly apps get the
  same calls through Network later.
- **Apps' connections are plain HTTP:** the library's client refuses
  `https://`. The Internet sheet then carries one more line, for any
  app: "Not encrypted: your network can see it". The owner sees it
  before the app's first request.
- **A service that moves to https only** cannot be reached; the app says
  so ("needs https: not yet"), as Radio does today.
- **TLS for apps' connections comes later,** as this RFC designs it
  (below, Certificates). Most web APIs need it.

### Certificates

- **The trusted root certificates** ship in the firmware, in `/etc/ssl`,
  and are updated with it ([RFC 0013](0013-firmware-updates.md)).
- **An app can pin** its own server's certificate, for its connections.
- **The owner can add certificates** in Developer options, for a home
  server for example.

### Limits

Set for each device, in Board's description; starting values, to be
measured:

| Limit | Value |
|---|---|
| Connections open per app | 8 |
| Requests waiting per app | 8; another fails at once with "busy" |
| TLS handshakes at once | 2 |
| Connection log kept | 7 days |

## Alternatives

- **The owner choosing links for each app,** in Settings, or "Wi-Fi only"
  as a third answer on the sheet. It would keep a careless app off mobile
  data, but asks every owner one more thing about every app, and the
  sheet has little room.
- **The hosts always in the manifest's order on the sheet.** Simpler,
  but after an update the new one, which the question is about, could be
  among those only counted.
- **The runtime carrying apps' traffic** in its own event loop. One step
  fewer, but TLS handshakes are heavy, and the runtime has one worker,
  shared with every app.
- **Sockets and TLS inside each app.** Nothing to design, but TLS
  compiled into every app is large, and slow when interpreted; and
  nothing could check where apps connect.
- **HTTP(S) only.** The simplest, but no mail, chat or MQTT.
- **Sockets only.** General, but every app would carry its own HTTP.
- **No list of hosts.** One permission fewer, but the owner could not see
  or limit where an app connects.
- **At most 4 hosts for one app,** what the sheet has room for. The owner
  would always see every host, but an app that needs more would have to
  ask for "any".
- **A host added after Don't allow asked about too,** since the app may
  now need the internet for something else. But an owner who said no
  would be asked again because of an update.

## Costs and risks

- **Every byte crosses a program** on its way to an app: from the kernel
  to Network, then to the runtime.
- **A list of domains is coarse:** "any" gives an app the whole
  internet, and a domain covers all the names under it.
- **The owner may allow a host without having seen it,** when the sheet
  has no room for all: the count and H tell them that there are more,
  and nothing makes them look.
- **The connection log** is private data about the owner, kept on the
  device.
- **TLS takes memory** for every open connection, and a handshake takes
  time; to be measured.
- **Plain HTTP until TLS:** what an app sends and what it gets, the
  network can read and change. The sheet's line says so; it does not
  protect.
- **A service may drop plain HTTP** at any time; its apps then wait for
  TLS.

## Open questions

- **Whether and how native apps' hosts are enforced, and their
  connections logged:** native apps use sockets directly (above), so
  only the fetch helper keeps to their hosts, and Network logs none of
  their connections. Options: their requests go through Network too,
  which refuses other hosts and logs each connection as it does for
  WebAssembly apps, and "Native apps use sockets directly" above
  changes; or only the library keeps to their hosts, since native apps
  are trusted ([RFC 0002](0002-build-mode.md)), and their connections
  stay out of the log, or the fetch helper adds each one to it.
