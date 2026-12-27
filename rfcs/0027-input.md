# RFC 0027: Input

- **Status:** Accepted
- **Author:** Mateusz Pianka
- **Created:** 2026-10-09
- **Last changed:** 2026-12-27
- **Supersedes / superseded by:** —

## Summary

How input reaches the screen. A part of the system UI, Input, opens every
input device the device's description names, and turns keyboards,
function keys, navigation, buttons and touch into one stream for the
screen in front: it repeats held keys, adds the letters of the owner's
languages, and leaves what keys mean to the system UI. The kinds of input
are generic, so the same code serves every device.

## Problem

The RFCs so far each hold a piece of input:

- the system UI **owns every input device** ([RFC 0004](0004-layers.md),
  [RFC 0007](0007-services.md));
- it **maps meanings to keys:** every screen works with keys alone and
  with touch alone, and chords and function keys have their meanings
  ([RFC 0019](0019-system-ui.md));
- **keyboard layouts and letters with diacritics** are left to be designed
  with the system UI ([RFC 0017](0017-i18n.md));
- the device's description **names its inputs,** and every keyboard driver
  delivers characters as printed on the keys, with the modifiers in effect
  ([RFC 0024](0024-board.md)).

What no RFC says yet: how input moves from the drivers to a screen, what
happens when a key is held, how a letter with a diacritic is typed, what
function keys are on a device that has them and on one that does not,
what buttons do, what reaches apps, what works while the device is
locked, and how input is tested without hands.

NuttX offers a keyboard upper half (`/dev/kbdN`: characters, special keys,
modifiers), a touchscreen upper half, buttons, and the ability to inject
events into a keyboard. LVGL takes keypads, pointers, encoders and
buttons as input devices.

## Proposal

### One part of the system UI

**Input** is a module of the system UI's program (RFC 0007), on its event
loop ([RFC 0023](0023-service-library.md)):

- it opens **every input device Board's description names** (RFC 0024),
  and nothing else opens them;
- it feeds them to **LVGL's input devices,** so the building blocks of
  RFC 0019 receive keys and touches as LVGL does;
- it adds **what depends on the owner,** never on the hardware: repeat,
  languages, long presses. What a key or a chord means stays the system
  UI's (RFC 0019); what is printed on the keys stays the driver's
  (RFC 0024).

The moments of key presses and touches, not which keys, are also mixed
into the system's random numbers (RFC 0023, Crypto).

### The kinds of input

| Kind | The driver gives | Input makes of it |
|---|---|---|
| **Keyboard** | characters as printed, special keys, the modifiers in effect | text and keys; repeat; the letters of the owner's languages; chords, for the system UI |
| **Function keys** | presses and releases, each key numbered from the left | the screen's soft keys (below) |
| **Navigation** | arrows, the centre, a wheel's steps | moving between items; the primary action |
| **Buttons** | presses and releases, each with its role | by role (below) |
| **Touch** | points and their movement | taps, long presses, swipes, through LVGL |

A device may have any of them; a touch-only device and a keys-only device
are both whole (RFC 0019).

### Function keys

Function keys are **soft keys,** as on a classic phone: the screen shows,
above or beside each key, what it does now, and RFC 0019 gives them their
meanings (the options, the primary action, back).

- **Physical keys or touch keys on the glass** are function keys alike,
  numbered from the left.
- **A device without them** shows the same actions as touchable buttons,
  or reaches them with the keyboard's chords (RFC 0019).
- **A long press** of a function key may be given a place to open by the
  owner, in Settings; none by default.

### Holding a key

- **Backspace, Space, the arrows, the navigation and the keys steering**
  (W, A, S and D outside a text field, or with Find held, in the system
  UI's suggested map, RFC 0019) repeat while held: after half a second,
  then 20 times a second, to start with. The owner sets the delay and the
  rate, or turns repeating off.
- **A letter being typed does not repeat:** held, it offers its variants
  (below).
- **Modifiers, Enter and the function keys** never repeat.
- **Input repeats, not the drivers,** which report a press and a release
  only. On an e-paper screen, repeated keys are gathered into one redraw
  (RFC 0019).

### Letters of the owner's languages

The keys give what is printed on them; letters with diacritics come from
the **owner's languages** (RFC 0017), not from the keyboard:

- **Holding a letter** offers its variants in the owner's languages: `ą`
  for `a` in Polish, `ä` and `à` in German and French; the key again, or
  the navigation, moves between them, and letting go of the letter types
  the one chosen.
- **What variants a letter has** comes with each language: English's in
  the firmware, the others' in their language packs (RFC 0017).
- **Text reaches apps as text,** whatever keys made it (RFC 0019).

### Buttons

| Role | Does |
|---|---|
| **Power** | a press locks the screen, or wakes it; a long press offers to switch off or restart |
| **Volume** | steps the volume of what plays, through Audio |
| **Others** | what the owner gives them in Settings, from the system UI's actions |

### What reaches apps

- **Apps never see input devices.** Their screens' building blocks give
  them events with meanings: a row opened, an option chosen, text entered
  (RFC 0019).
- **A canvas** receives keys and touches in the system UI's terms:
  characters, special keys, the modifiers in effect, touch points.
- **Every event says whether it was made by hand:** true only while the
  system UI handled a person's own key or tap. A key from the developer's
  shell (below, Testing) and an event made with no key in hand (a draw, a
  timer's echo) are not by hand.

### While the device is locked

- **The power button** wakes the screen to unlock it; the owner may let
  any key do so instead.
- **Touch and function keys** do nothing until it is unlocked, so a
  device carried in a pocket stays still.
- **The key that answers a call, and the keys of every notification's
  actions** ([RFC 0020](0020-notifications.md)), are held for about 1 s;
  a short press does nothing, since a key may be pressed in a pocket.
- **Unlocking itself,** a PIN or a password, is typed as everywhere else
  ([RFC 0014](0014-security.md)).

### Testing

Keys can be **injected** without hands, so the system tests of
[RFC 0022](0022-build.md) drive the system UI: the simulator has a
keyboard and a pointer, and on a device the developer's shell types
through a **virtual keyboard** (NuttX's uinput keyboard,
`/dev/ukeyboard`). No image lets a task write into a real input device,
and taps cannot be injected.

- **Input marks every key from the virtual keyboard,** and the mark stays
  with the key through holds, repeats and a press owed to a screen still
  being drawn.
- **A marked key never calls, answers, sends tones, holds, sends an SMS,
  submits the SIM's PIN or PUK, or allows an app anything.** The system
  UI's own screens refuse it, and apps refuse an event that is not by
  hand (RFC 0037). On a call screen a marked key may end or decline the
  call, step the call's volume, move the focus over its tiles, and hide
  the keypad or close the Call ended screen. It never answers, opens the
  keypad, sends a tone, mutes or holds. On a permission's sheet ([RFC
  0019](0019-system-ui.md)) it may choose Don't allow by its letter, go
  Back, or open the list of hosts with H, which answers nothing. It
  highlights no answer, since a person's Enter after it would then choose
  one; Allow, and notifications' Allow quietly, take a person's own key
  or tap.
- So no key a script, test or agent types can make the device call or
  send anything, or allow an app anything, whatever screen is in front.
- **The shell's own commands are not keys.** `telephony answer` and
  `hangup`, `telephony pin` and `puk`, and `messages send` stay the
  developer's commands ([RFC 0030](0030-telephony.md),
  [RFC 0029](0029-messages.md)). A script run in the shell can type
  them too; they never dial.
- **`notify answer` allows no app anything:** it refuses an app its
  notifications, or has the owner asked again. Notifications takes Allow
  and Allow quietly from the system UI alone.

## Rules it follows

- **One owner per device** (RFC 0004): Input, in the system UI.
- **Facts, choices and meanings apart:** what is printed on the keys is
  the driver's and the description's (RFC 0024); repeat, languages and
  long presses are the owner's, in Settings; what keys mean is the system
  UI's (RFC 0019).
- **Calls down, events up** (RFC 0004): Input asks Audio for the volume;
  it does not reach into it.

## Alternatives

- **Repeat in the drivers.** Each driver would do it again, and the owner
  could not set it.
- **Letters with diacritics as keyboard layers,** in the driver's keymap.
  But the owner's languages are not a fact of the hardware, and a keymap
  per language per device would follow.
- **Input as a service of its own,** in another program. Every keystroke
  would cross programs, and the system UI owns input anyway.
- **Function keys as plain keys** (F1 to F3) with meanings fixed per
  device. Simpler, but it ties the meanings to one device.
- **Letters that repeat when held,** as on a computer. But holding a
  letter is the quickest way to its variants, and a repeated letter is
  rarely wanted on a phone.

## Costs and risks

- **Holding a letter** no longer repeats it; someone used to that loses
  it.
- **Variants per language** have to be made and kept with the language
  packs.
- **On e-paper,** every key is a redraw; repeat and fast typing depend on
  gathering them.
- **A test driven from the shell cannot allow a permission:** a person
  allows it first, or the test starts with the answer kept. A developer
  can still write the kept answer itself, a setting (`settings set`) or a
  file: the shell has full rights
  ([RFC 0012](0012-developer-access.md)). These rules keep a script from
  answering the sheet for the owner; they do not guard the phone against
  its developer.

## Open questions

- **Which variants each language offers,** and in what order: from
  CLDR's tables, or chosen by hand.
- **Alt with a letter** for a language's commonest variant, on keyboards
  whose Alt layer leaves letters free.
