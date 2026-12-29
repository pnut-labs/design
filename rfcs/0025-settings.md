# RFC 0025: Settings

- **Status:** Accepted
- **Author:** Mateusz Pianka
- **Created:** 2026-10-08
- **Last changed:** 2026-12-29
- **Supersedes / superseded by:** —

## Summary

Settings holds every setting. A setting is named by its owner and its
key; services register their schemas at start-up and apps at install;
the values live in one file per owner, written whole; a change is
announced on one topic by name, and readers fetch the value. Secrets are
encrypted at rest. An owner reaches only its own settings, the system UI
all of them, and anyone the public ones.

## Problem

- [RFC 0007](0007-services.md) makes Settings the owner of every
  setting, its schema and its change events.
- [RFC 0008](0008-runtime.md) puts an app's schema in its manifest (keys,
  types, defaults, ranges or choices, labels, groups); Settings stores the
  values, and the system UI draws the screens from the schemas
  ([RFC 0019](0019-system-ui.md)).
- [RFC 0009](0009-packages.md) has Settings take an app's schema at
  install and drop its settings at removal.
- [RFC 0010](0010-file-layout.md) puts default settings in `/etc` and
  services' state in `/var/lib`.

The previous system kept one file per key and hit littlefs's 32-character
limit on file names, so it hashed them.

## Proposal

### Naming

A setting is named by **two fields: its owner and its key.**

- **The owner** is a service's name or an app's id. An app never names
  it: the runtime supplies the app's identity (RFC 0008), so an app
  reaches only its own settings. Services and the system UI name the
  owner.
- **The key** is a short name within the owner, lowercase, with dots for
  grouping (`display.timeout`). Nothing is parsed out of it: grouping for
  the screens comes from the schema.

### The schema

Every setting is declared before it is used; Settings refuses a key it
does not know.

| Type | With |
|---|---|
| **boolean** | — |
| **integer** | a range, and a unit for the screen |
| **string** | a maximum length |
| **choice** | the list of values |
| **secret** | a maximum length; stored encrypted (below) |

Each setting carries its default, a label and a group, translated
([RFC 0017](0017-i18n.md)), and may be marked **public** (below). A
secret that seals a key file is marked so in its schema, since a reset
keeps it (Reset and backup).

| Owner | Registers | When |
|---|---|---|
| a service | a schema generated with its interface from its `.proto` file ([RFC 0023](0023-service-library.md)) | at start-up |
| an app | the schema in its manifest | at install (RFC 0009) |

A service declares its settings in its `.proto` file as a message, one for
each owner, each field a setting with its options: range, default, label,
group, unit, choices, public, and a key when it is not the field's name.
The generator writes the schema the service registers, and typed access:
the message's own struct holds the values, which the service library
reads again when the settings topic announces a change. The service
reads plain fields; a change goes to Settings and comes back through the
topic. Secrets are not in the struct: Settings neither lists nor sets
their values until it can encrypt them (below, from
[RFC 0031](0031-wifi.md)'s first step), and an owner then reads its own
secrets' values through a request to Settings.

When a new version of a service or app changes its schema, added
settings take their defaults, removed ones lose their values, and a
setting whose type changed is treated as removed and added.

**Screens drawn from a schema come later.** Until the system UI draws
them ([RFC 0019](0019-system-ui.md)), it has hand-written pages for the
system's own settings, as Wi-Fi's are, and for the built-in mesh
providers' ([RFC 0039](0039-mesh.md)). An installed provider, or any
installed app with settings of its own, has no settings screen until
then.

### Defaults

A setting's default comes from its schema, **overridden per target** by
the firmware's defaults file: written as `configs/<target>/defaults.toml`
([RFC 0022](0022-build.md)) and compiled into `/etc` with the rest of the
firmware's configuration (RFC 0010). So one service or app can start
with different values on different devices.

The build checks each default against its owner's schema (so far only
services' schemas are there to check against) and writes the file as a
Protocol Buffers message, `/etc/pnut/defaults.pb`. Settings
reads it once as it starts, and takes a setting's default from it when
the owner registers its schema, if it fits the declaration.

### Storage

- **One file per owner,** a Protocol Buffers message holding that owner's
  values, in `/var/lib/settings/`. A change writes the file beside the
  old one and renames it over, so a crash never leaves half a file.
- **Values stay in memory** while the device runs, in fixed pools
  (RFC 0023); a read is answered from memory.
- **Writes are gathered:** a burst of changes makes one write, a moment
  later, on the program's worker, since a littlefs commit is slow. So a
  change is answered about a second before it is on the flash.
- **A secret that seals a key file** is the exception
  ([RFC 0023](0023-service-library.md)): a new value is answered only
  once it is on the flash, or with an error when it could not be
  written. So no file is sealed with a secret that a power cut could
  still take.

### Changes

One uORB topic, **`settings`**, carries each change as the owner, the
key and a version number, never the value: topics are open to all native
code ([RFC 0005](0005-communication.md)), and values may be secrets.
Readers fetch the value. An empty key means that several of the owner's
settings may have changed: its schema was registered, or all were reset.
The version counts Settings' changes, all owners' together, one up for
each message, so a reader checks every message's version: a reader that
sees a gap, or a smaller one (Settings restarted), missed changes and
reads its settings again. The runtime passes an app only the
changes to its own settings (RFC 0008).

### Secrets

A secret (a Wi-Fi passphrase, a token) is **encrypted at rest** under a
key Security derives from the device key alone
([RFC 0014](0014-security.md)), not from the unlock key; until Security
derives it, under a weak key of Settings' own
([RFC 0031](0031-wifi.md)). A passphrase is
needed before the first unlock, so that Wi-Fi connects after a restart. A
copy of the flash away from the device cannot read it; native code on the
device can, as RFC 0014 accepts for the flat build. A secret is never
logged, the system UI shows it as dots, and only its owner reads it.

**Many keys, one secret.** An owner with a list of keys, which settings
cannot hold, keeps them in a sealed key file
([RFC 0023](0023-service-library.md)) sealed by one secret of its own:
the mesh layer seals its identities and private channel keys so, and
takes one of the device's secrets, however many keys it keeps.

### Access

| Who | May |
|---|---|
| a service | read and write its own settings, and register its schema |
| an app | read and write its own, through the runtime |
| the system UI | read and write every setting, through the schema |
| a command typed in the developer's shell ([RFC 0012](0012-developer-access.md)) | the same as the system UI |
| anyone | read a setting marked **public**: the language and the region, 12 or 24 hours, and the like |

A service is known by the program that calls: Service states says which
program a task is, and `/etc/pnut/programs` which services it runs
([RFC 0006](0006-manager.md), RFC 0007). The system UI owns settings of its own too, as the
service `ui`. Any other caller is refused with an error that says so;
one whose program cannot be told now is answered "unavailable", to try
again.

A task that is no program is known by the nearest program among its
parents: Service states follows its parent, then the parent's, four
steps at most. A command typed in a shell is the shell's. The shells are
the console's NSH and, for `adb shell`, adb's daemon: `nxinit`'s services
`console` and `adbd`, named by a firmware option. A task started by any
other program is a stranger, with the public settings only. In the flat
build this check keeps the rules; it keeps no native code out
([RFC 0002](0002-build-mode.md)), and the shell has full rights anyway
(RFC 0012). The shell's first command is `settings`: `list`, `get`,
`set` and `reset`.

### Reset and backup

- **From the system UI, the device's owner can reset** a service's or an
  app's settings to their defaults; a factory reset erases them all
  (RFC 0010).
- **A reset keeps the secret that seals a key file** (above, Many keys,
  one secret), since every key in the file would be lost with it. So
  resetting the mesh's settings keeps the mesh identity: only Erase
  everything (the factory reset) and New identity
  ([RFC 0039](0039-mesh.md)) remove it. Any other secret, a Wi-Fi
  passphrase for one, goes with the reset.
- **Backup and restore,** to external storage or a computer, is a later
  RFC.

### Settings itself

Settings runs in the system program (RFC 0007) and is among the first
services ready: most others wait for it
(RFC 0006). Its own state is the schemas and the
values.

### Starting values

To be measured:

| Limit | Value |
|---|---|
| A key | 64 characters |
| A string | 256 characters |
| A secret | 1 KB |
| Settings per owner | 128; 64 in a service's typed struct |
| The wait before a write | 1 s |

## Alternatives

- **One string, `<owner>.<key>`,** with registered owners and the longest
  prefix winning. One field, but string rules to get right, and an app
  could name another's owner.
- **One file per key.** Each write small, but many tiny files, and names
  too long for littlefs.
- **SQLite.** Queries are not needed, and a commit on littlefs took
  seconds in the previous system.
- **Values on the topic.** No fetch after a change, but secrets would
  travel on a topic any native code can read, and messages have a fixed
  size.
- **Secrets under the unlock key** (RFC 0014). Safer at rest, but Wi-Fi
  could not connect until the owner's first unlock after a restart.
- **Keys unregistered,** any owner writing any key. Nothing to declare,
  but no screens could be drawn, and typos would make new settings.
- **A sealing secret answered at once, as any other,** its owner waiting
  some seconds before it seals the file. Nothing new in Settings, but a
  write that failed or took longer would leave a file nobody can open.
- **A reset that makes a new mesh identity,** the sealing secret gone
  with the rest. Nothing to mark, but a reset meant for a preset would
  make the owner a stranger to every friend's phone.

## Costs and risks

- **Every value in memory,** bounded per owner; the pools' sizes need
  measuring with real schemas.
- **A write per burst of changes:** flash wear in proportion to how often
  settings change.
- **Secrets are readable by native code** on the device, with the flat
  build.
- **A schema registered at every start** costs time at boot, in
  proportion to the number of settings.
