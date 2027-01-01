# RFC 0019: The system UI

- **Status:** Accepted
- **Author:** Mateusz Pianka
- **Created:** 2026-10-05
- **Last changed:** 2027-01-01
- **Supersedes / superseded by:** —

## Summary

How the system UI works: one program, built on LVGL, owns the screen and
every input. Apps describe their screens from building blocks, with a
canvas for what must be drawn, and the system UI draws them, adapting to
the kind of screen. Every screen works with keys alone and with touch
alone. How it looks is designed apart from the RFCs.

## Problem

- [RFC 0004](0004-layers.md) and [RFC 0007](0007-services.md) make the
  system UI one program that owns the screen and all input: keys,
  keyboards, touch and the rest.
- [RFC 0008](0008-runtime.md) gives apps screens only through the system
  UI's public interface, and lets manifests declare widgets, notification
  channels and a settings schema that Settings draws.
- Later RFCs give the system UI its prompts and confirmations: permissions
  and installs ([RFC 0009](0009-packages.md)), the USB port
  ([RFC 0012](0012-developer-access.md)), the lock screen
  ([RFC 0014](0014-security.md)), each use of the security key
  ([RFC 0018](0018-authenticator.md)), and the scripts, fonts and
  keyboard layouts of [RFC 0017](0017-i18n.md).
- Screens differ widely between devices: an e-paper screen is 1-bit and
  takes most of a second to refresh; an LCD has colour and redraws at
  once.

nuttx-apps has LVGL 9, a widely used toolkit that handles 1-bit screens
and input devices, and NuttX's own NX windowing, which is older and
little used.

## Proposal

### How it works, not how it looks

This RFC defines how the system UI behaves. How it looks (layouts,
spacing, icons, the arrangement of each screen) is designed apart from
the RFCs, in the project's visual design, which is still in progress.
Themes (below) carry that design to the device.

### One program, on LVGL

The system UI is the `ui` program (RFC 0007), built on **LVGL**:

- **LVGL runs on the program's event loop** (RFC 0004): its timers are
  the loop's timers, and drawing happens there.
- **It is a client of services, and nothing below calls it** (RFC 0004).
  When a service needs the owner (a permission, an install, a security
  key's use, preparing a memory card), it announces it; the system UI asks
  the owner and sends the answer back.
- **It owns every input device** and every screen, and lends neither.

### The kind of screen

The system UI adapts to the screen that Board's description names
(RFC 0007):

| | E-paper | LCD |
|---|---|---|
| Colour | 1-bit, or a few greys | colour |
| Redrawing | slow: each action costs one redraw, changes are gathered into one, nothing moves | fast: transitions may move |
| Long lists | page | scroll |
| Ghosting | a full refresh after every few partial ones; the owner sets how many (below) | — |

The same building blocks work on both; apps do not know which screen they
are on.

**Clearing ghosts on e-paper** is the system UI's alone:

- **A full refresh is due** after the owner's number of partial ones,
  the same on every screen (5 until the owner's setting is built). It
  is taken when the screen changes.
- **On a screen changed in place,** where the owner stays (a Board, a
  Grid, a Readout, Month
  ([RFC 0037](0037-apps-and-the-system-ui.md)), a canvas when it comes,
  any other), a due full refresh also comes with a redraw that answers
  the owner's next own action. These count:
  - a move, on a Board or a Grid; on a canvas, a pan or a zoom the app
    answered;
  - a piece placed on a Board: a square chosen after which no piece is
    left picked up, as in reversi;
  - an option, and a value or a text submitted, Calculator's Enter too;
  - a template's middle action, such as a stopwatch's Lap;
  - a Grid's cell chosen, and a Month's date chosen.

  An option or a middle action counts while a piece is picked up too: it
  is the owner's own action, and the piece stays picked up.
- **What does not count:** a piece picked up, changed for another, or
  put down with Back; a move, a square or a cell whose answer changes
  nothing, such as a square where nothing can be played, or changes only
  the words of a Board's line, such as why it cannot; a switch turned in
  a Form; a step, the cursor's, the focus's, a Detail's level or a
  chart's window; and a redraw nobody's key caused: a game's reply, a
  move arriving, a position fix. After those the refresh waits for the
  next action that counts, or the next screen. A game the other side
  ends gets its clean-up with the owner's next action that counts.
- **It never comes while a text field has the keys,** an empty one too:
  a Form's text row, an Editor, a sheet's field. A line that has them
  for as long as its screen is there (a Board's, a Readout's, a
  conversation's composer) holds it back only while there is typed text
  in it: not while it is empty, nor once the text is submitted, nor
  while a bubble has the focus and a draft waits.
- **It does not wait for a pause:** it may come while the owner steers
  quickly, through screens or with moves on a Grid.
- **On a Board, the app's answer to a square chosen or a move tells** a
  piece moved or placed from one picked up or changed for another, since
  either event may be either (RFC 0037). While that answer still marks a
  square picked up, the refresh waits; once it marks none, the refresh
  comes with it. So in a draughts run it waits for the last jump.
- **Apps never ask for a full refresh,** and have no field for one: an
  LCD has none, and the same app runs on both.

### Input

**Every screen works with keys alone, and with touch alone,** since a
device may lack either.

- **Building blocks carry meaning,** not keys: the primary action, the
  options, going back, moving between items. The system UI maps them to
  what the device has: softkeys, navigation keys, a keyboard, touch keys,
  a touch screen.
- **Options can suggest a letter,** so an important action is one key
  away on a keyboard; the system UI gives the final letters, so they never
  clash.
- **Text is entered through the system UI,** which owns keyboard layouts,
  letters with diacritics, and an on-screen keyboard on devices without
  keys; apps receive the text.

### Keys and chords

A keyboard driver delivers characters as printed on the keys, and tells
which modifiers are in effect ([RFC 0024](0024-board.md)); what a key or a
chord means on screen is the system UI's, the same in every app. Input
([RFC 0027](0027-input.md)) brings the keys to it, repeated when held.

| Keys | Meaning |
|---|---|
| **Function keys,** three | the options, the primary action, back, left to right |
| **Function keys,** two | the options, back; the primary action is the steering's (below); on a Board, whose cursor has Enter and E, once Space has hidden the cursor |
| **Alt and Enter** | the options, in a text field too |
| **Space; Shift and Space** | outside a text field: the next page; the previous one. On a Board, with a typed line or without, either hides or shows the board's cursor ([RFC 0037](0037-apps-and-the-system-ui.md)) |

- **A chord counts the modifier in effect,** however it came to be: held,
  tapped before the key, or locked.
- **Find is a role,** given to a key by the keyboard's description: on a
  keyboard with a Sym key, Sym.

### Steering with a keyboard

A keyboard is often a device's only way to move between items. The system
UI suggests this map; a device's description may name its own instead
(RFC 0024), and the system UI follows it.

| Keys | Outside a text field | While typing in one |
|---|---|---|
| **W, S** | up, down | type |
| **A, D** | left, right, where the screen has a row (tabs, choices, a slider); the previous and the next page where it has not | type |
| **Q, Backspace** | back | Q types; Backspace deletes |
| **E, Enter** | the primary action | E types; Enter confirms a one-line field and moves to the next item, or starts a new line |
| **Find held, with W, A, S, D** | as W, A, S, D | arrows: the cursor, and past the text's edge the neighbouring item |
| **Find held, with Q; with E** | back; the primary action | leaving the field, its text kept; the screen's primary action |
| **Find tapped** | find, in the screen's list; where the app answers it, what is typed is told to the app (RFC 0037) | — |

- **Arrow keys and a navigation's centre,** where the device has them, do
  what W, A, S, D and E do, while typing too.
- **The letters a map steers with** (W, A, S, D, Q and E in this one) are
  never given to commands, so an option's letter never moves the screen.
- **A plain Confirm that deletes** (RFC 0037), such as the one before a
  conversation goes, is the exception to Enter and E: there they do
  nothing. It is confirmed by the left function key, by a tap, or by Alt
  and Enter, and has no primary action.
  It is the same for a plain Confirm that deletes nothing.
- **Backspace only deletes** while typing, even in an empty field: held,
  it would otherwise delete the text and then leave the screen. Find's
  field is the exception: pressed anew on an empty one, never held on,
  Backspace closes it.
- **A Board's typed line** (RFC 0037) is a text field that keeps the
  keys while the board is shown and its cursor hidden, though the owner
  counts as typing only while it holds text. W, A, S, D, Q and E type,
  Find held with W, A, S or D moves the board's cursor, and letters
  choose no option. It ignores the keyboard's language: each
  letter key types its Latin letter, never the digit printed on it, and
  a digit or "-" is typed as in any text field (with Alt on the first
  device's keyboard, where they are printed on letter keys). The chord
  that opens the notification centre stays the system's: the line never
  takes the character it would type. Each key is drawn at once and sent
  to the app at once, so the app's answer comes in the key's own redraw.
- **How the hints look,** a letter beside an option for one, is the visual
  design's.

### Apps' screens

Apps never draw pixels on their own. They describe screens from
**building blocks**, through the system UI's public interface, and the
system UI draws them:

| Building blocks | For |
|---|---|
| **Lists** | rows with a title, details, an icon, a value, a mark, a switch, a tag of up to 3 plain letters or digits; a row greyed, as a quiet network's is; a heading between rows; long lists are fetched a page at a time ([RFC 0005](0005-communication.md)) |
| **Forms** | text, numbers, choices, dates and times, switches |
| **Text and images** | text with simple styling, pictures, progress |
| **Headlines and charts** | the one value a screen is about, large, with its icon; values over time as a line and bars, moved through by the system UI ([RFC 0037](0037-apps-and-the-system-ui.md)) |
| **Boards** | a game of pieces on squares: pictures the app ships, its marks, a cursor the system UI moves, typed moves (RFC 0037) |
| **Actions** | the primary action, options, confirmations |
| **A canvas** | what must be drawn: maps, charts beyond a line and bars, simple games |

- **A conversation's quiet notice** stands in for its composer while its
  network cannot send, for any of the reasons in
  [RFC 0029](0029-messages.md), with the reason's line and a key to act
  on it, such as Switch ([RFC 0039](0039-mesh.md), RFC 0037).
- **A screen is a tree of blocks,** each with an id. An app changes a
  screen by sending only the blocks that changed.
- **Events come back as events** (RFC 0005): a row opened, a value
  changed, text entered, an option chosen, back.
- **The system UI draws every block and formats every typed value:** a
  time in the owner's clock, a measure (a temperature, a speed, a
  length, a pressure) in the owner's units, from the region
  ([RFC 0017](0017-i18n.md)). An app sends values, and at most the unit
  of a setting of its own, never how they look; a chart's window moves
  in the system UI, without the app.
- **A canvas** takes drawing commands or a picture from the app, and is
  redrawn only when the app asks; on e-paper that matters most. Keys and
  touches on it go to the app.
- **The system UI keeps the stack of screens,** the apps' and its own,
  and decides when an app's screen is shown: only while the app is open
  (RFC 0008).
- **The exact catalogue** of building blocks, and how screens are
  encoded, are set in the system UI's reference documentation, written
  later.

### Surfaces apps contribute to

Apps can contribute to the system's own surfaces, declared in their
manifest (RFC 0008) and built from the same blocks:

- **widgets** on the home screen;
- **glances** on the lock screen, such as a count;
- **icons** in the status bar.

Later, with the widgets' records (RFC 0037): a widget may show an icon
of the system's set in place of the app's, and an app may give a line
of its own text for the sleep screen, 24 bytes at most, off until the
owner adds it.

The app updates their content through the public interface, even while it
runs in the background; the system UI decides where they go and when they
are redrawn, so an e-paper screen is not refreshed for every change. The
owner chooses which of them are shown.

### The system's own screens

The system UI draws, with the same building blocks:

- the **lock screen** and unlocking (RFC 0014);
- the **home screen** and the **list of apps**, which opens an app through
  its `open` action (RFC 0008);
- the **status bar** and the **notifications** on screen. A
  notification's keyed actions, up to three
  ([RFC 0020](0020-notifications.md)), are drawn as buttons with their
  keys, and its keys work while it is shown. On a locked device it shows
  its text for a locked screen, with no names, its keys are held, and an
  action that needs the unlock asks for it first. While the owner types
  in a field, a banner waits until they leave it, but for one marked to
  break through (RFC 0020). While any share of the device's position
  runs, the system's or one an app armed (RFC 0039), the status bar
  shows the sharing icon, a solid place pin with a wave: first there,
  before the other icons, and never left out for want of room;
- **Settings,** including every app's settings, drawn from their schemas
  (RFC 0008). Until screens are drawn from schemas, the system's own
  pages are written by hand, as Wi-Fi's are, Settings › LoRa and each
  built-in mesh provider's among them; an installed mesh provider has
  no settings screen until then. An app may have one of the system's
  pages opened over itself, on a person's own press in it, and Back
  returns to the app (RFC 0037, A page of Settings, from an app);
- the **store** (RFC 0009);
- **Diagnostics,** which may open the LoRa radio while LoRa is off
  (RFC 0034);
- **prompts and confirmations:** permissions, installs, the USB port,
  intents' choice of app (RFC 0008), the security key, preparing a
  memory card ([RFC 0010](0010-file-layout.md)), shaking the phone
  before a mesh identity is made (RFC 0039), or before the open app has
  another key made (RFC 0037). A permission's sheet has rules of its own
  (below, Permission sheets). An app's Confirm with up to three answers
  (RFC 0037), a game's invitation, is drawn by the system UI in the same
  layout, over the app's screen, with the app's name in the heading: the
  system UI writes it, and the app cannot remove it.

### Permission sheets

An app's permission is asked on a sheet of the system's own, over the
screen: the internet ([RFC 0015](0015-network.md)), location
([RFC 0035](0035-location.md)), notifications
([RFC 0020](0020-notifications.md)), LoRa and mesh data
([RFC 0039](0039-mesh.md)), and those that come later. No app draws its
own. All of them follow the same rules:

- **What it says,** from the top: a heading in capitals, PERMISSION; one
  sentence, "Weather wants to use the internet for:"; the app's reasons,
  a bullet each ("fetching the forecast", "finding a place by name");
  the system's own lines for that permission, such as the hosts or how
  rough a position is; and the answers.
- **Whose words they are:** the app writes the bullets and nothing else,
  in its manifest ([RFC 0008](0008-runtime.md)). Each line of a reason
  has its bullet or is indented under it; the system's lines never are.
  The app's name in the sentence is the manifest's, drawn as every name
  is: a character that is invisible, or a letter that would pass for a
  Latin one, shows as its bytes.
- **Too tall for the screen,** the sheet first covers the app's title,
  up to the status bar. Then the reasons give way: the last one that
  takes more than a line is cut to one, with "…", then the one before
  it; then the last is left out, then the second. The first always
  stays. Only then are hosts left out, and counted (next). The system's
  other words are never cut: if they cannot all fit (for the internet,
  with at least one host and the count), no sheet comes, and the app
  does not get the permission.
- **Hosts that do not fit are counted, never dropped in silence.** An
  app may name up to 8 (RFC 0015). Each is on the sheet whole, not
  shortened, or it is one of those the last line of the hosts counts:
  "and 3 more", with the letter H at its end, as the answers have
  theirs. H, or a tap on that line, opens a list of all the hosts, those
  on the sheet too. A list of several pages says which one shows ("2/3"),
  with S and W beside it, which turn them. Back there returns to the
  sheet, with nothing answered.
- **The answers** are Allow, Y, and Don't allow, N; notifications have a
  third (RFC 0020).
- **No answer is highlighted when a sheet opens,** and Enter, E and the
  middle softkey do nothing until one is. The first step down highlights
  the top answer, the first step up the bottom one. An answer's letter,
  or a tap on it, answers at once, as soon as the sheet takes keys.
- **A new sheet takes no key and no tap at first,** Back neither, until
  the screen has shown it for 0.5 s: so one meant for the screen beneath
  never answers it. Nor does a key held down: a sheet takes a press, not
  its repeats.
- **Only a person allows:** a key from the developer's shell cannot, nor
  can it highlight an answer ([RFC 0027](0027-input.md)).
- **When it comes:** an app asks just before it first needs the
  permission, not as it opens (RFC 0037, Permissions), and the sheet
  comes over that app's own screen; notifications', which a first post
  brings, over whichever screen is in front. It waits while something
  there waits for the owner: a sheet of the app's own, an open menu, a
  text field that has the keys (a Board's line only while it holds
  text). A Busy asks nothing, and does not hold it back. One sheet comes
  at a time.
- **Allow and Don't allow are kept,** and the question does not come
  again, with one exception: after Allow, for a host that an update adds
  (RFC 0015).
- **Back answers nothing:** the app works without the permission, and
  the question comes again only when the owner next opens the app: each
  time they bring it to the screen from Home, Menu, Recent apps or a
  notification, kept in memory or not (RFC 0037, Permissions). The app's
  next need in the same visit does not bring it, nor does another app
  that opens it.
- **In Settings,** an app's permissions are under Notifications, on the
  app's own page, until apps have pages of their own. Each permission
  the manifest names has a row with its answer (Allowed, Not allowed,
  Not asked), which opens the same sheet: so the hosts, with H for all
  of them, and the system's other lines, such as "Not encrypted", are
  there whenever something is allowed. The owner can change an answer at
  any time, and an app that runs is told.

### Themes and fonts

- **A theme** carries the visual design to the device: colours or greys,
  fonts, sizes, spacing, icons. It is made for a kind of screen, and
  changes how things look, never how they work.
- **Themes are packages,** installed in the package store like language
  packs (RFC 0017); a default theme comes with the firmware.
- **Icons:** one set, the system's, which apps name (RFC 0037). It grows
  with what apps need, in the set's own style and original art: weather
  conditions, by day and night where they differ; the sharing icon of
  the status bar (above). Each icon comes in the small sizes of rows and
  headers, and at 44 px for a headline. The set carries a number, so an
  app can tell whether a name will draw.
- **Fonts:** one default family, covering Latin and Cyrillic now (as
  built) and Greek next (RFC 0017), and signs that apps' texts use, such
  as Chess's ♟ (RFC 0039), chosen with the visual design.
- **A character the fonts do not have** shows as one "�", in a name or a
  text from outside: an emoji, one made of several too, or a letter of
  another script. Two kinds still show as their bytes: a character that
  is invisible or turns the writing, as on a permission's sheet (above);
  and, in the name of a Wi-Fi network, every character that is missing,
  since there the name is all there is to go by.
- **Changing the theme** takes effect at once: the system UI and open
  apps' screens are drawn again. A change of language or region restarts
  the device (RFC 0037).

## Alternatives

- **NuttX's NX widgets.** Already in NuttX, but older and little used.
- **A small renderer of the project's own.** Less code, but every widget,
  font and input to write.
- **Only building blocks, no canvas.** Every app consistent, but maps,
  charts and games impossible.
- **Apps drawing everything themselves.** Freedom, but every app would
  have to handle e-paper, keys and touch on its own, and look different.
- **Designing the look in the RFCs.** One place for everything, but the
  look changes far more often than how the system works.
- **Clearing ghosts only when the screen changes,** on a screen changed
  in place too. Nothing new, but a long game or map session builds up
  ghosting for its whole length.
- **Clearing them with any redraw a key or a tap caused,** while nothing
  is typed. Simpler, but the flash can come on a cursor step, a piece
  picked up, Space, or a Backspace that empties the line.
- **Clearing them with any redraw while nothing is typed.** A game's
  reply would flash while the owner reads it, and a map left open on a
  bike every few position fixes.
- **A due refresh held until the keys pause.** No long flash among quick
  moves, when a few are played before the screen shows them, but one
  more rule of timing; to be tried if the flash annoys on the device.
- **An app marking a natural break** (a game over, a new area) for the
  clean-up. The app would then be handling refresh.
- **A count of its own for boards,** such as 10. A second count, for
  one kind of screen.
- **Allow highlighted as a permission's sheet opens.** One key fewer, but
  an Enter pressed for something else would allow it.
- **One reason, in quotes,** in place of the list. Less to lay out, but
  an app with two uses for a permission has to squeeze both into one
  line.
- **A permission closed with Back asked for again each time the app needs
  it.** Nothing to remember, but an owner who said neither yes nor no
  would be asked over and over.
- **A missing character shown as its bytes,** as first built. Never the
  same twice, but a row is half full of them after one emoji. **Or an
  emoji left out:** tidy, but two different names would look the same,
  and nothing would say that something is missing.

## Costs and risks

- **Every app screen crosses programs** as a description, and is drawn by
  the system UI; to be measured on e-paper and LCD.
- **The building blocks limit apps** to what they can express; the canvas
  is the way out, and costs a redraw each time.
- **Fonts take flash** for every size and script; whether to render them
  from outlines at run time instead is to be measured.
- **A name in a script the fonts lack** is a row of the same sign, and
  two such names of one length look alike. Who it is, the number or the
  key tells.
- **The 44 px icons take flash too:** about 10 KB for the whole set,
  measured on the built set.
- **A screen changed in place, left open with nothing pressed,** keeps
  its ghosts until the owner's next action of those that clear them
  (above): a game the other side ended, a map following the position.
- **A fault in the system UI** takes every screen with it, until the
  manager restarts it ([RFC 0006](0006-manager.md)).
