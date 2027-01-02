# RFC 0020: Notifications

- **Status:** Accepted
- **Author:** Mateusz Pianka
- **Created:** 2026-10-06
- **Last changed:** 2027-01-01
- **Supersedes / superseded by:** —

## Summary

How notifications work: what one carries (little, since screens are
small), channels with an importance the owner can change, asking an app
whether it may post, focus modes such as do not disturb, alerts, and a
history. The Notifications service keeps them; the system UI shows them.

## Problem

- [RFC 0007](0007-services.md) gives the notifications currently posted
  to the Notifications service: services and apps post them, the system
  UI shows them ([RFC 0019](0019-system-ui.md)).
- [RFC 0008](0008-runtime.md) lets manifests declare notification
  channels, and a notification's buttons call the app's actions.
- [RFC 0009](0009-packages.md) asks for permissions when they are first
  needed.
- Haptics owns vibration, Audio sound, and Board the notification lights
  (RFC 0007).

## Proposal

### What a notification carries

Little, since screens are small:

- **who posted it,** an app or a service, whose icon comes with it, and
  **its channel;**
- **a title and a short text,** and the time;
- **a group,** such as one conversation, so several become one entry;
- **a main action,** called when the notification is opened, and **up
  to three more actions,** each shown as a button with its key (a
  check-in that comes due: 1 sends OK, H adds an hour, X cancels;
  [RFC 0039](0039-mesh.md)); each calls one of the app's actions
  (RFC 0008), or is the service's own (below). On a locked device the
  key of every notification's action is held for about 1 s, not pressed
  ([RFC 0027](0027-input.md)). An action may need the unlock: it then
  asks to unlock first, so nobody else can take it;
- **a text for a locked screen,** with no names, shown there in place of
  the title and text;
- **whether it breaks through typing:** while the owner types in a
  field, a new notification's banner waits until they leave the field,
  an Urgent one too. A service's Urgent prompt with a deadline may be
  marked to show at once, like an alarm (the check-in that comes due,
  RFC 0039);
- **whether it is ongoing,** such as a call in progress, and cannot be
  dismissed.

What of it is shown, and where, is the visual design's choice.

**A press says whether a person made it.** An app opened by a press on
its notification, or told of one while it runs, learns whether a
person's own key or tap made that press ([RFC 0027](0027-input.md)): one
from the developer's shell did not. An app that sends something on it, as
Messages does on "Send via SMS", sends only on a person's
([RFC 0037](0037-apps-and-the-system-ui.md)).

**A service's own action.** A service that posts a notification marks a
keyed action as its own when what it changes is the service's, as the
check-in is the mesh layer's. Notifications hands a press on it, with
the action's name and data, to that service, on the connection it
already has. No app starts, though the channel is an app's. So it works
on a locked device, and before the first unlock, when the action needs
no unlock. Notifications knows the service by its program
([RFC 0006](0006-manager.md)), so a service that restarted gets the
press on its new connection.

**While that service is restarting,** and so not connected, Notifications
keeps the press, and the notification shows that it waits. It keeps the
last one for each notification: the check-in's H, pressed twice
meanwhile, adds one hour. Once the service is back, Notifications hands
it the presses it kept before it answers any call on the new connection,
so the service can act on them before it goes on with its work.

The wait ends after 1 minute (a guess), when the manager marks the
service `failed`, or when the notification goes. The press is then
dropped, and a notification still there alerts again, as when it came,
so the owner knows to press again.

### Channels and importance

Each channel is declared in the manifest with a default importance, or
added at run time, by the app or by the service that posts for it, with
a name and a default importance, and removed with what it was for: a
channel of its own for one Messages conversation, for one. An app has at
most 32 channels, those added at run time with them; one more is
refused. The owner can change the importance of every channel:

| Importance | Does |
|---|---|
| **Urgent** | sound or vibration, and wakes the screen |
| **Normal** | sound or vibration |
| **Quiet** | in the list and the status bar, without sound |
| **Silent** | in the list only |

**In Settings › Notifications** the apps stand in the order of the names
shown. An app's page lists its channels in the owner's language, when the
app brings translations ([RFC 0017](0017-i18n.md)). An app that has no
channel has no heading for them.

### Asking whether an app may post

Posting is a permission, asked for the first time an app posts
(RFC 0009), on the system's own sheet, by the rules of every
permission's ([RFC 0019](0019-system-ui.md), Permission sheets):
"Podcasts wants to use notifications for:", then the app's reasons. So
after Back nothing of the app's is posted, and nothing is asked, until
the owner next opens the app. The owner answers:

| Answer | Means |
|---|---|
| **Allow** | as each channel says |
| **Allow quietly** | posted, but every channel quiet: no sound, no vibration, no waking |
| **Don't allow** | not posted |

The answer can be changed in Settings, for the app or each channel.

### Focus modes

A focus mode lets through only what is on its **list of people and apps**;
everything else goes at once, quietly, to the list of notifications.

- **Do not disturb** is the first mode: its list starts with alarms, and
  the owner adds people and apps.
- **The owner can make other modes,** such as work or sleep, each with a
  list of its own.
- **A mode can switch on by itself,** on a schedule (from 23:00 to 7:00)
  or at a place, through Location (RFC 0007) and with its permission:
  from satellites, or more cheaply from cell towers. Later, perhaps, by
  touching an NFC tag. The system offers these; the owner chooses whether
  to use them.

### Alerts

Notifications decides how to alert, as the channel and the focus mode
say, and asks the services that own the hardware: Audio for a sound,
Haptics for a vibration pattern, Board for a notification light.

- **On e-paper,** new notifications are gathered into one redraw of the
  status bar, at most once every few seconds; only urgent ones wake the
  screen at once.
- **The lock screen,** part of the system UI, reads the notifications
  like the rest of it, and takes from them only what the visual design
  shows there (RFC 0019).

### History

Dismissed notifications are kept for a few days, in a history the owner
can open from the list.

### Later

**Push from the internet,** where one connection carries messages for
every app instead of each app keeping its own, comes in an RFC of its own;
UnifiedPush, an open standard for it, is the starting point. Until then,
apps allowed to run in the background keep their own connections
([RFC 0015](0015-network.md)).

### Starting values

Set for each device, in Board's description; to be measured:

| What | Value |
|---|---|
| A notification's title | 100 characters |
| A notification's text | 1,000 characters; the system UI shortens it to what the screen fits |
| An app's channels, with those added at run time | 32 |
| A press kept for a service that is restarting | 1 minute (a guess), one for each notification |
| The shortest time between redraws for new notifications, on e-paper | 5 s |
| How long the history is kept | 7 days |

## Alternatives

- **Rich notifications,** with pictures, progress and replies typed in
  place. More in each one, but no room for it on a small screen.
- **A press enough on a locked device too.** Quicker, but a key pressed
  in a pocket would take an action: a check-in would say that the owner
  is fine when they are not.
- **Only the check-in's keys held there.** One press is enough for the
  others, but a pocket presses their keys too, and the owner would have
  to know which notification wants which.
- **One button only,** as this RFC first said: less to draw, but a
  check-in that comes due has three answers, each with its key.
- **A service's action passed on by the app** whose channel it is on.
  Every action would be an app's, but the system UI would start that
  app, on a locked device too, only to hand the press on.
- **A press on a restarting service's action dropped at once,** the
  notification staying to be pressed again. Nothing to keep, but the
  owner may not see that the press did nothing.
- **Such a press kept until the service is back,** however long that
  takes. Never lost, but it could act long after the owner gave up on it.
- **Allowing every app to post by default.** One question fewer, but the
  owner would first learn of a noisy app from its noise.
- **Do not disturb as a single switch** with fixed exceptions. Simpler,
  but one list cannot suit both a night and a meeting.
- **Showing notifications' content on the lock screen,** as a choice. More
  at a glance, but anyone holding the device could read it.

## Costs and risks

- **Place-based focus modes** cost power while Location watches where the
  device is; less from cell towers than from satellites. It is the owner's
  choice.
- **Every app keeping its own connection** for its notifications costs
  power until the push RFC.
- **The history** is private data about the owner, kept on the device.
- **32 channels an app** are more than the 8 the built code holds, in
  the manifest and in Notifications: both grow.
