# RFC 0023: The service library

- **Status:** Accepted
- **Author:** Mateusz Pianka
- **Created:** 2026-10-08
- **Last changed:** 2026-12-29
- **Supersedes / superseded by:** —

## Summary

The code every program shares, `libpnut`: an event loop on `epoll`, a
fixed pool of workers, the message header and status codes, clients that
time out and reconnect, caller identity, readiness, and memory from fixed
pools. For native apps it also fetches from the internet: an HTTP
client, a fetch helper and a JSON reader; and it runs long work as
background jobs, below every program. For every program it gives one
crypto library, with the random numbers keys are made of, and sealed key
files. Its client and service code is generated from the `.proto` files.
Its NuttX-specific parts sit behind small interfaces, so it builds on
Linux for tests. This RFC fixes the library's shape; its details (the
header's fields, the status codes, the values) are a first proposal,
expected to move as the code is written.

## Problem

The RFCs so far fix how programs behave, not the code they do it with:

- one event loop and a small pool of workers per program; handlers return
  quickly; modules need no locks ([RFC 0004](0004-layers.md), sizes in
  [RFC 0007](0007-services.md));
- local stream sockets with a small fixed header, nanopb between
  programs, plain structs inside one, uORB for events, everything
  asynchronous and bounded ([RFC 0005](0005-communication.md));
- `ready` reported to nxinit directly, states mirrored by the Service
  states module, caller identity from `SO_PEERCRED` and `who`
  ([RFC 0006](0006-manager.md));
- sockets at well-known paths under `/var/run`
  ([RFC 0010](0010-file-layout.md)).

Every service would otherwise write these again. NuttX always builds
`epoll`; `eventfd`, `timerfd` and `signalfd` are options; nuttx-apps has
a package for nanopb, which downloads it, unchecked; uORB topics are
file descriptors.

## Proposal

### What is fixed, and what will move

This is the first RFC written for code about to be started, and the code
will teach. Two kinds of things are in it:

- **The shape,** which this RFC decides: one loop on `epoll` and a fixed
  pool of workers; client and service code generated from the `.proto`
  files; a fixed header; bounded everything, with memory from fixed
  pools; a library that builds on Linux.
- **The details,** which are a first proposal: the header's exact fields,
  the status codes, the starting values. They are expected to change
  while the library is written. The library's reference documentation,
  next to the code ([RFC 0003](0003-repositories.md)), is where they are
  kept once implemented; this RFC is then corrected to match, as the
  process allows for changes that do not touch a decision.

### The library

**`libpnut`** is one static library, in `lib/`, linked into every program.

- **A program's `main`** creates the loop, adds its modules, and runs it.
- **A module** declares the interfaces it serves, the topics it
  subscribes to, and its timers; the library calls its handlers on the
  loop.
- **Readiness:** the program reports `ready` to nxinit (RFC 0006) once
  every module has said it is ready; a module that depends on another
  service waits for its state on the Service states topic.
- **Stopping:** nxinit's `SIGTERM` arrives on the loop as an event
  (`signalfd`). A module with work that has to end in order first, such
  as a modem powered down ([RFC 0030](0030-telephony.md)), says so, and
  the loop runs on until it has finished, or for the program's finish
  time, which stays under nxinit's gentle kill time; then the library
  stops every module, and exits.

### The loop

The loop waits with **`epoll`** on everything a program listens to:

| Source | Through |
|---|---|
| sockets: the services' listening sockets, connections, clients | the socket |
| uORB topics | the topic's file descriptor |
| workers' results, and shared-memory rings (RFC 0005) | `eventfd` |
| timers | `timerfd` |
| signals | `signalfd` |

NuttX's `EVENT_FD`, `TIMER_FD` and `SIGNAL_FD` options go into the
configuration fragment ([RFC 0022](0022-build.md)). A handler returns
within its budget (RFC 0007); the library measures each handler and logs
the ones that run over.

### Code from the `.proto` files

| Generator | Writes |
|---|---|
| **nanopb's,** as packaged | the message structs, with a maximum size for every string and list |
| **the project's,** in `tools/`, in Python | the client and service code for each interface, the runtime's bindings ([RFC 0008](0008-runtime.md)), the uORB topic definitions, and the reference documentation |

Both read the same `.proto` files. The project's generator reads **custom
options:** a method's number, version and permission; a topic's message
and queue depth. Generated code is made at build time and never committed;
`protoc` and nanopb's plugin are in the container image (RFC 0022).

- **nanopb,** at a release the build pins and checks against its SHA-256
  (RFC 0022): the version lives there, and moves on purpose. nuttx-apps'
  package and the unit tests build from that copy. Its generator writes
  names in C style (`settings_get_request_t`, not `settings_GetRequest`),
  as NuttX's style wants.
- **A program keeps a server object** for each interface it serves, and a
  **client object** for each connection it makes, statically or in a
  module's state. They hold the buffers a request or an answer is decoded
  into and encoded from, sized from nanopb's maximum sizes, so nothing is
  allocated and nothing large goes on the stack.
- **Handlers and calls are typed:** a server's handler receives the
  decoded request; a call's handler, the decoded answer. A decoded body
  is valid while its handler runs; a request answered later is kept as a
  copy. A method a server leaves without a handler is answered
  `not found`.
- **Every message has bounds:** a string or a list without a maximum size
  does not build, so every message has a largest encoding, which the
  answers' room (below) relies on.

**Inside a program,** a call to another module is delivered as the struct,
with no socket and no encoding (RFC 0005): the generator knows the
grouping of services into programs (RFC 0007), and writes the direct path
where both ends share a program.

### The header

Every message on a socket starts with a **16-byte header, little-endian.**
A first layout:

| Bytes | Field |
|---|---|
| 1 | header version |
| 1 | kind: request, reply, event, stream data |
| 2 | interface |
| 2 | method |
| 1 | the method's version (RFC 0005) |
| 1 | status, in replies (below) |
| 2 | sequence number: a reply carries its request's |
| 2 | payload length |
| 2 | app, on the runtime's connections (RFC 0005, RFC 0008) |
| 2 | reserved |

- **Interface and method numbers** are assigned in the `.proto` files, as
  field numbers are, and never reused; one file in `proto/` lists the
  interfaces and their numbers.
- **A message is at most 4 KB,** header included; anything larger is
  paged or streamed (RFC 0005).

### Status codes

A first set:

| Code | Means |
|---|---|
| ok | done |
| busy | the queue is full; try later (RFC 0004) |
| denied | the caller lacks the permission |
| not found | no such interface, method, or thing |
| invalid | the request does not parse, or asks for the impossible |
| unavailable | the service is not ready, or its hardware is absent |
| timeout | no reply in time |
| internal | the service failed |

**An error's detail.** The body of an error answer may be one common
message, `pnut.Error` (`proto/pnut/error.proto`). Its `code` is one of the
interface's own numbers, listed as an enum in its `.proto`; 0 means none.
Its `text` is short, at most 63 bytes; a longer one is cut at a
character's start. The code tells programs which error of the status's
kind it was; the text is for the log and developers, never shown on a
screen, where text is translated ([RFC 0017](0017-i18n.md)), and never
carries the user's data ([RFC 0026](0026-log.md)). Its `wait_s` says in
how many seconds asking again may succeed, where the service knows, as
for the hour's air time used up ([RFC 0034](0034-radio.md)); 0 when it
does not. A server gives the detail with the generated `*_fail()`, or
with `*_fail_wait()` when it has a wait to give; a caller's handler
receives it beside the status, when the server gave one. A detail that
does not decode is dropped, and the status stands. Every method's room
for its answer (below) counts it.

### Services

- **Room for every answer.** Each method declares the largest answer it
  gives (its answer's largest encoding, or an error's detail's, whichever
  is larger, from the `.proto`). A connection
  takes a request only with that much room kept in its send buffer, until
  the answer is given, now or later; so an answer never finds the buffer
  full, however slowly the caller reads. The requests after one with no
  room yet wait in the socket.
- **An answer larger than its method declared** is refused
  (`-EMSGSIZE`), so it cannot take room kept for another. An event takes
  only room that is not kept.
- **Requests in flight** per connection are bounded; one more is answered
  `busy` at once. Every request is answered, and once: one never answered
  keeps its room until the connection closes.
- **Connections per caller** are bounded: a program, known by
  `SO_PEERCRED`, holds at most a few of a service's connections; one more
  is closed as soon as it is accepted, and logged. So one program cannot
  take every connection and lock the others out. A service may allow a
  program more: Settings allows 4, since the system UI holds three at
  once while a settings screen is open (its log levels, its call screen's
  watch of the call volume, the screen's own watch), and one more lets a
  client reconnect before Settings has seen its old connection close.
  A caller whose pid
  cannot be read is not counted, since it cannot be told from the others.
  Apps reach services through the runtime's one connection each
  (RFC 0008), so this is about native programs.

### Clients

- **Every request has a timeout,** 5 s unless the call says otherwise;
  a reply that comes later is dropped, and the caller got `timeout`.
- **A stream given up before it opened** (cancelled, or timed out) is
  ended at the service too: if the late answer says it was opened after
  all, the client ends it at once. Until that answer comes or the
  connection is lost, it counts among the client's calls under way. So
  no service keeps what a stream took, such as the LoRa radio, for a
  caller that has gone.
- **When a service dies,** its connections drop (RFC 0005). The library
  reconnects with a growing delay, watching the service's state on the
  Service states topic, and tells the module when the connection is back,
  so it reads the service's state again (RFC 0004). **The delay starts
  again from the shortest only after a connection that lasted:** a
  service that closes a connection as soon as it is accepted, because it
  has no room for it, sees the delay grow, not a try every 100 ms.
- **A client keeps one timer,** for its next try while it is not
  connected and for its calls' deadlines while it is; so the timers' pool
  holds one per client, whatever its calls.

### Caller identity

A service learns the task behind a connection from `SO_PEERCRED` when it
accepts it, and asks the Service states module once which program it is
(RFC 0006). On a connection from the runtime, the header's app field
names the app (RFC 0008); the library accepts the field only there.
Both reach a handler with every request.

### Workers

- **A fixed pool** per program, sized in RFC 0007, with a **bounded job
  queue;** a full queue answers `busy`.
- **A job gets copies of its input,** never a module's state, and posts
  its result to the loop through an `eventfd`; the loop calls the module
  with it (RFC 0004).
- **Stacks of at least 4 KB** (RFC 0007).
- **Background jobs,** for an app's long work: a chess engine's
  search, Files' copies, Notes' search, a map's tiles later.
  `pnut_job_submit_background()` queues a job as any other, but the
  worker runs it below every program's priority, so keys and the
  screen never wait for it, and returns to the normal priority before
  it hands the result back. It is per job, not per program: the same
  app's other jobs, its saves, run at the normal priority. The
  background priority is a setting of the library, below every
  program's.
- **Hurrying a background job:** the job checks a cancel flag of the
  app's own, an atomic one (C11's `atomic_bool`), since the loop sets it
  while the worker reads it: a plain or `volatile` one is not enough.
  After setting it, the app calls `pnut_job_hurry()`, which raises the
  running job to the normal priority, so it reaches its next check
  soon. Stopping a program hurries its background job
  first, so the 3 s Stop ([RFC 0037](0037-apps-and-the-system-ui.md))
  holds.

### Fetching from the internet

For native apps, which use the kernel's sockets directly
([RFC 0015](0015-network.md)). Each part serves any app that calls a
web API.

- **The HTTP client,** first written for Radio: plain HTTP (1.0 and
  1.1), one GET at a time, up to 3 redirects followed, public addresses
  only unless its caller allows local ones, the body read as it comes.
  Each call blocks, so it runs on a worker, never on the loop. An
  `https://` URL is refused until apps have TLS (RFC 0015).
- **A URL is up to 768 bytes,** its NUL included, grown from 512: a
  forecast's request, which names each field it wants, is 579
  characters. The client's three URL-sized buffers grow with it: a
  client, about 3 KB today, takes about 768 bytes more, and each other
  holder of a URL (Radio's directory, for one) 256 bytes. The request
  is still built in its 1 KB buffer, each byte outside ASCII escaped to
  three: a URL whose escaped path and headers pass 1 KB is refused.
- **The fetch helper** fetches a URL on a worker and answers on the
  loop, with:
  - a deadline for the whole fetch, which the app gives with each
    fetch: when it passes, the helper answers the app at once with
    `timeout`, without waiting for the worker. A fetch in a scheduled
    run answers within the run's 10 s ([RFC 0008](0008-runtime.md))
    only if the app's deadline is under 10 s;
  - a cap on the body's size, which the app gives with each fetch too:
    a larger body fails. Whether the helper has defaults for the
    deadline and the cap is open (Open questions);
  - nothing before the owner has allowed the app the internet
    (RFC 0015): the app gives the owner's answer with each fetch, and one
    without it is refused before anything is sent;
  - only the hosts the app's manifest names (RFC 0015), for the URL and
    for each redirect: any other is refused before anything is sent to
    it, so the client checks a redirect's host as well as its address.
    Where the helper reads the hosts is open (Open questions);
  - the body written to a file when asked, beside the old one and
    renamed over it ([RFC 0011](0011-storage.md)), so a failed fetch
    never leaves half a file, nor replaces the last good one;
  - the body in pieces as it comes, when the app gives a handler for
    them, called on the worker: into a file or not;
  - a cancel that returns without waiting for the worker, but for a call
    of that handler under way, which is short.

  **A reply that looks right and is not** is stopped twice:
  - **by the library:** an empty body is a failure, and so is one it can
    tell was cut short, with fewer bytes than its Content-Length or
    without its last chunk. The app gets an error, never half an answer.
    A body with neither a length nor chunks ends where the server
    closes, and a cut there cannot be told;
  - **by the app,** before the old file is replaced: with a file, the
    same handler sees each piece first, and is called once more at the
    end. A refusal at any piece or at the end is the fetch's failure,
    and the last good file stays. A Wi-Fi network's login page comes
    with status 200, so only the app can tell it from its own content.

  The app's own request headers go to the URL's own host and port only.
  A redirect elsewhere is followed without them, also to another host
  the manifest names, so that a key in one is not read by another
  server.

  A fetch whose deadline passed, or that was cancelled, stops at the
  worker's next step: it connects to nothing more, reads no more, and
  renames nothing over the last good file; its answer is dropped. A
  name lookup under way cannot be interrupted, though: NuttX's lookup
  gives up only after its own timeouts, 35 s or more with NuttX's
  defaults (three tries, of 5, 10 and 20 s; to be measured). The fetch
  stops once the lookup returns. Until then it holds the app's one
  worker (RFC 0007), and the app's other jobs wait (Costs and risks,
  Open questions).

  It is shaped like the HTTP requests Network carries (RFC 0015): a
  method, a URL, headers, the answer's body in pieces. So WebAssembly
  apps get the same calls through Network later.
- **The JSON reader** reads a reply a byte at a time as it comes, so a
  reply is never held whole: objects and arrays, nested, each value
  named by its path. A key or a value longer than its buffer is cut, and
  marked so. A path has at most 8 levels, for every program: what lies
  deeper is passed over, still checked as JSON, and the rest of the reply
  is read; the object or array it was left out of is marked. Its memory
  is fixed, sized at build time (below, Memory and Starting values). It
  grows from Radio's reader of an array of flat objects, and Radio moves
  onto it.

### Crypto

One crypto library for every native program, documented for any app,
first for the mesh layer ([RFC 0039](0039-mesh.md)):

- **AES** in ECB, CTR and CCM, with 128- and 256-bit keys, from mbedTLS
  (Apache-2.0, in nuttx-apps), in software: it runs in the simulator
  too. The chip's AES may replace it later, behind the same calls, if
  it is measured too slow.
- **Ed25519 and X25519, SHA-256 and SHA-512, HMAC,** from libsodium,
  already in the build for Settings' secrets; and signing with an
  expanded Ed25519 key, for an identity brought from MeshCore in its
  own form.
- **Checked on published vectors** (NIST's for AES, RFC 3610's for CCM)
  in the unit tests.

**What a random byte is made of.** Keys, seeds and nonces are made of
random bytes (`pnut_random()`): the chip's generator, with more mixed in.

- **The generator is not trusted alone.** Espressif vouches for the first
  device's only while Wi-Fi or Bluetooth is on, or while the ADC's noise
  source is, which MCUboot ([RFC 0013](0013-firmware-updates.md)) turns
  off before it starts the firmware. Otherwise an oscillator of the chip
  is all that feeds it.
- **At start-up,** the ADC's noise source gives the first seed, before
  any key is made.
- **While the phone is used,** movement, whenever the motion sensor is on
  ([RFC 0036](0036-motion.md)), and the moments of key presses and
  touches ([RFC 0027](0027-input.md)) are mixed in.
- **Mixed in, never instead:** none of this replaces the generator. A
  phone lying still, or one without a motion sensor, still makes its
  keys, and a source that fails, or that somebody can foresee, takes
  nothing away.
- **More for one key:** before the owner's mesh identity is made, the
  phone also asks them to shake it (RFC 0039). An app with a key meant
  to last can have it ask the same
  ([RFC 0037](0037-apps-and-the-system-ui.md)).

WebAssembly apps get the same through the runtime later
([RFC 0008](0008-runtime.md)).

### Sealed key files

A program's keys in **one file**, sealed with XChaCha20-Poly1305 under
**one secret** of the program's own in Settings
([RFC 0025](0025-settings.md)):

- **Written whole,** beside the old file and renamed over it, as
  [RFC 0011](0011-storage.md)'s whole files are; read at start.
- **For lists of keys** that Settings cannot hold: it has no lists, and
  the device's secrets are few (24 in all). The mesh layer's identities
  and private channel keys are the first; Passwords and the
  Authenticator ([RFC 0018](0018-authenticator.md)) may use it too.
- **The first save waits for Settings' answer** to the new secret, which
  comes once the secret is on the flash (RFC 0025): a power cut never
  leaves a file whose secret is lost.
- **Erased by Erase everything,** the factory reset
  ([RFC 0010](0010-file-layout.md)). A reset of the program's settings to
  their defaults leaves the secret, and so the keys (RFC 0025).
- **As weak as the secret** that seals it: until Security derives
  Settings' key ([RFC 0014](0014-security.md)), whoever reads the flash
  can open it, as Wi-Fi's passwords ([RFC 0031](0031-wifi.md)). The
  keys move to Security when it is built.

### Memory

Everything a program needs comes from **fixed pools, sized at build time**
in the configuration fragment: connections, requests in flight, jobs,
buffers, timers. `malloc` is used only while a program starts, never in a
handler. When a pool is empty, the answer is `busy` or `unavailable`, not
a failed allocation. Internal RAM is scarce and fragments; this is what
keeps a program up for weeks.

### Building on the computer

The library's NuttX-specific parts (uORB, nxinit's socket, device files)
sit behind small interfaces, with a Linux side for each. `epoll`,
`eventfd`, `timerfd` and `signalfd` exist on Linux as they are. So the
library and the services' logic build on Linux, for the unit tests and
the light runner ([RFC 0021](0021-sdk.md), RFC 0022).

### Starting values

Set for each program in the fragment; to be measured:

| What | Value |
|---|---|
| A handler's budget | 10 ms (RFC 0007) |
| A request's timeout | 5 s |
| Requests in flight per connection | 8 |
| Reconnecting | after 100 ms, doubling to 5 s |
| A message | 4 KB at most |
| Connections per service | 8 |
| Connections per caller | 2; Settings 4 |
| A connection's send buffer | 8 KB |
| A URL, in the HTTP client | 768 bytes, its NUL included; a constant of the library, not set in the fragment |
| A key; a value, in the JSON reader | 32 bytes; 256 bytes, each with its NUL, as Radio's reader has them, as constants of its code, not set in the fragment |
| A background job's priority | below every program's; a setting of the library |

## Alternatives

- **libuv,** which nuttx-apps has and `adbd` uses. A proven loop, but its
  handles are allocated on the heap, against fixed pools, and it knows
  nothing of uORB.
- **Dispatch written by hand,** with only nanopb generated. Less tooling,
  but every interface would repeat the same code, and the bindings and
  documentation would drift.
- **Committing the generated code.** No `protoc` at build time, but every
  `.proto` change would land twice.
- **Interface numbers hashed from names.** Nothing to assign, but a
  collision would be found only when two interfaces met.
- **`malloc` in handlers.** Simpler code, but fragmentation of scarce RAM
  over weeks, and failures nowhere to answer `busy`.
- **A NuttX-only library.** One platform to write for, but every test
  would need the simulator.
- **A whole message's room kept for every request,** instead of each
  method's declared answer. Nothing to declare, but 4 KB per request: with
  8 KB buffers, a service that answers later would stop reading after
  two.
- **Closing a connection whose answer does not fit.** Simple, but a slow
  caller is not a dead one, and every call it had in flight would fail.
- **An error message for each method,** declared with an option. Typed
  details, but more to declare and to generate, for no interface that
  needs it yet; it can come later, beside the common one.
- **No error detail at all,** with results in the answer's own fields.
  Nothing to add, but every interface would invent its own way to say
  which error it was.
- **Idle connections closed after a while,** against one program holding
  many. But a connection that only waits for events is idle, and would be
  closed for doing its job.
- **A JSON reader that builds the whole reply in memory.** Simpler to
  use, but a reply of a few kilobytes held at once, from scarce memory;
  the streaming one keeps only the path, a key and a value.
- **Each app fetching on its own.** Nothing shared to keep, but each app
  would write its own deadlines, size caps and file writes again, and
  WebAssembly apps could not have the same calls later.
- **A priority per program,** for all its jobs. Fewer lines, but every
  job of that program would run in the background, its saves too.
- **Each app lowering its own worker.** Nothing in the library, but
  every app writes it again, so it is no facility.
- **Long work run by the system for an app,** such as a chess engine in
  the system. As fast as the app's own native code, but it would serve
  one app; the app runs it as a background job instead.
- **The chip's AES now,** through the fork's driver: faster, but off
  today, missing in the simulator, and not measured; it can come later
  behind the same calls.
- **TinyCrypt** for AES (BSD, in nuttx-apps too): small, but it has
  only AES-128, and Meshtastic's DMs need AES-256 (RFC 0039).
- **Each key a Settings secret of its own:** nothing new, but the device
  holds 24 secrets in all, Wi-Fi may take 16, and Settings has no lists.
- **Keys made of movement alone:** nothing of the chip's to trust, but a
  phone lying still has none, and nobody can say how much a shake holds.
- **Keys made of the chip's noise alone:** nothing to mix, but every key
  would rest on one source, with no second one if it is weaker than
  believed.

## Costs and risks

- **A generator to keep,** and `protoc` in every build.
- **Fixed pools hold memory while idle,** and refuse work when full; their
  sizes need measuring on each device.
- **Two paths to test** for every call: inside a program, and across
  programs.
- **16 bytes on every message,** about a tenth of a typical one
  (RFC 0005).
- **The Linux side** of each interface is one more thing to keep in step
  with the NuttX side.
- **Every message needs bounds,** which the generator enforces; an answer
  larger than declared is refused at run time, a bug found by its caller's
  `timeout`.
- **The HTTP client is plain HTTP** until apps have TLS: what it sends
  and receives, the network can read, and a service that moves to
  https only cannot be reached (RFC 0015).
- **A longer URL** costs each HTTP client about 768 bytes more, and each
  other holder of a URL 256 bytes.
- **A name lookup with no answer** holds its worker past a cancel or a
  fetch's deadline, until NuttX's own timeouts end it: 35 s or more with
  NuttX's defaults. A program has one worker (RFC 0007), so an app has
  none left meanwhile: its loop still runs, but every later fetch and
  file job waits in the queue, and a full queue answers `busy`.
- **A background job costs battery:** while it runs, the processor stays
  at full speed and the device cannot sleep, so a long one costs power,
  not only waiting.
- **A job queued behind a background one waits** for it to end, since a
  program has one worker (RFC 0007).
- **mbedTLS's AES in flash:** small, to be measured with the first
  build that links it.
- **A sealed key file is only as safe as its secret,** weak until
  Security.
- **How much randomness movement gives is not known:** nobody can
  measure it on the device, so nothing counts on it.

## Open questions

- **A name lookup with no answer, in any fetch:** it holds the app's
  one worker until NuttX's lookup timeouts end it (by default three
  tries, of 5, 10 and 20 s), while the app's other fetches and file
  jobs wait, whether the app is open or in a scheduled run. Options:
  - shorter timeouts in the device's fragment, so a lookup ends sooner.
    They apply to every program's lookups, not only apps': where the
    name server is slow, lookups that would have succeeded fail, in
    every program;
  - the defaults stay: a scheduled run stopped at its deadline ends the
    lookup with the app's program
    ([RFC 0037](0037-apps-and-the-system-ui.md)), and an open app's
    jobs wait;
  - a second worker for an app that fetches, so a lookup holds only
    one: another stack of at least 4 KB (RFC 0007) for each such app.
- **The fetch helper's defaults:** a deadline and a size cap for a
  fetch that names none. Options: none, so every fetch names both; or
  defaults of the library's, set from the first apps' fetches (a
  deadline under a scheduled run's 10 s), then measured.
- **Where the fetch helper reads an app's hosts:** the manifest's
  Internet entry ([RFC 0008](0008-runtime.md)), which no code reads
  yet. Options: the helper reads them from the app's manifest when the
  app starts, as the system UI gets the app's templates from it
  ([RFC 0037](0037-apps-and-the-system-ui.md)); or the app's build puts
  them into its code, from the same manifest, and the helper takes them
  from there.
