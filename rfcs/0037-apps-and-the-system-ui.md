# RFC 0037: Apps and the system UI

- **Status:** Accepted
- **Author:** Mateusz Pianka
- **Created:** 2026-11-16
- **Last changed:** 2027-01-01
- **Supersedes / superseded by:** —

## Summary

How an app, a program of its own, reaches the screen: one connection to
the system UI, who the app is, when it runs and stops, what it may put on
the screen, how keys and back reach it, how it opens other apps, how it
works while it is not open, and what happens when it fails. Apps draw
only on a canvas; everything else they describe as layouts, and the
system UI draws them. Native apps come first; WebAssembly apps use the
same interface through the runtime.

## Problem

- [RFC 0019](0019-system-ui.md) has apps describe their screens from
  building blocks, and leaves "the exact catalogue of building blocks,
  and how screens are encoded" for later.
- [RFC 0008](0008-runtime.md) gives WebAssembly apps a life cycle, a
  memory budget, intents and actions, all run by the runtime. Native apps
  have no runtime to do it for them.
- The first apps are native programs apart from the system UI, built
  before the runtime: Messages, Phone and Contacts, Calendar, Reminders,
  Notes, Weather, Clock, Calculator and Files, in that order, in English,
  Polish and French from the start.
- The visual design's catalogue of templates exists (the design canvas's
  Components page): what each template shows and which events it sends.
  What is missing is the plumbing between an app and the system UI.
- The manager ([RFC 0006](0006-manager.md)) restarts a service that exits
  on its own, so an app could never be closed; it caps service names at
  31 bytes; adding and removing services is planned, not built.

## Proposal

### What an app draws, and what the system UI owns

- **An app draws only on a canvas** (RFC 0019). Every other screen it
  sends as a layout: a template filled with blocks, which the system UI
  draws for the kind of screen it has.
- **What must work outside an app is the system UI's:** incoming calls
  and calls in progress, an alarm ringing, the lock and the SIM PIN,
  banners and the notification centre, prompts. A call can be answered,
  muted and ended while the device is locked, and after the Phone app
  has failed.

### The connection

Each app holds **one connection to the system UI**, opened by the app and
kept for its life, in the system UI's public interface
([RFC 0004](0004-layers.md), RFC 0019), over the local sockets of
[RFC 0005](0005-communication.md). The app sends requests; the system UI
sends events back on the same connection. Events have no replies, so the
system UI keeps its own timers for answers an app owes it (below,
Failures).

| From the app | Does |
|---|---|
| **Open** | the first message: the app's id, the catalogue level it was built for, what it can do (a canvas, images) |
| **Show** | a whole screen: an id the app chooses, a template, its content, the focused item, the header's tag, and whether its Options are each row's own (below, The screen); or a sheet over the screen |
| **Update** | changes to the screen on top: a row's title, detail, value or mark; a Detail's item, headline or chart, in place; a field's text; a switch; the rows of a range; the middle softkey's label, or whether it is enabled; the title; the header's tag; progress; the options of a row, when they were asked for; a Grid's cells and status line; a Board's squares, marks, labels and line |
| **Rows** | a page of rows the system UI asked for, naming the screen and the first row |
| **Text** | a long text block for an Editor, written down in chunks |
| **ReadText** | the owner's text an Editor told of (`edited`), read back in chunks by its serial |
| **Bubbles** | a page of a Conversation's bubbles the system UI asked for, or an empty one |
| **Read** | the next chunk of the launch's data |
| **Close** | leave: the app is done, or back was pressed on its first screen; with the answer, when another app's intent asked for one |
| **Resume** | the app's resume token (below), at most 512 bytes |
| **Intent** | another app, explicitly or by kind (RFC 0008) |
| **Settings** | a page of Settings over the app, or what a choice there does (below, A page of Settings, from an app) |
| **Ask** | a permission its manifest names, just before the app first needs it (below, Permissions) |
| **Shake** | the screen that asks the owner to shake the phone, before the app has a key made that is meant to last; and what the key is for (below, A shake for a key) |

| To the app | When |
|---|---|
| **Welcome** | the answer to Open: the kind of screen, rows per page, text limits, the languages in order, the region, the owner's units and decimal sign, the 12- or 24-hour clock, the theme; the catalogue level, the icon set's number and, for WebAssembly apps, the host API level; the launch's reason (opened, action, intent, result, resumed, scheduled run, background start), its data's first chunk and total size (an intent's come in Called, and a result's in Result), and the resume token |
| **The template's events** | below, Templates |
| **Back** | the owner pressed back |
| **Shown** | the app is on top again, after another app or a system screen; it answers with Show of its current screen, inside the key's window when it is still running |
| **Page needed** | rows from a given one, for a list; older bubbles, or the newest back, for a Conversation |
| **Called** | another app's intent: who sent it, the verb, the type and the data (below, Moving between apps) |
| **Result** | the answer to an intent the app sent, once the other app has left; empty when nothing came of it |
| **Permission** | the owner's answer to an Ask, or a change of it in Settings (below, Permissions) |
| **Shaken** | how a Shake ended |
| **Stop** | save and exit |

**Who the app is.** An app's id is its service's name in the manager:
the line that declares Messages names it `org.pnut.messages`, so Service
states' `Who` gives the system UI the app's id from the connection's
`SO_PEERCRED`. The manager's names grow to 63 bytes (below, the
manager). A connection from a task the manager does not know is refused.
One from a program started at the developer's shell is accepted only
while Developer options are on, under the id it gives in Open, and is
logged as such, as [RFC 0030](0030-telephony.md) lets the developer's
shell do what the system UI may. That id may not be an app's: one that
has a manifest, or one that is open, is refused. A shell's program has
no resume token kept and no crashes counted, so it never changes an
app's.

**Versions.** Methods carry versions as every interface does (RFC 0005).
The templates and blocks are numbered together as one **catalogue
level**: a new field is free, a new template or block raises the level.
The system UI gives its level in Welcome, and answers `invalid` to a
template it does not know, so an app built for a newer level can fall
back. A block or a field it does not know, inside a template it knows,
is mostly skipped as the message is decoded, and the rest is drawn: a
Detail without its headline, a value left empty. Two cases are answered
`invalid` instead: a Show whose focus names a block it does not know (a
chart), and an Update whose change it does not know (a headline's, a
chart's, the header's tag). So an app reads the level in Welcome before
it sends a newer block, and below that level sends the same content in
older ones, as text in a Detail's items. Icons are numbered apart
(below, Templates).

### The life cycle

The states of RFC 0008, for native apps too, plus one:

| State | What it means |
|---|---|
| **Not running** | no task |
| **Open** | its screen is on top |
| **Behind** | another app was opened from it (below, Moving between apps), or the owner went Home; still running, or stopped with its resume token kept |
| **Called** | started for an action, an intent or a scheduled run, without a screen |
| **Background** | allowed to stay (RFC 0008's permission) |
| **Stopping** | asked to stop, finishing |

The system UI decides every change, since it alone knows what is on
screen; Service states and the manager carry them out for native apps,
and the runtime for WebAssembly apps.

- **Opening:** the system UI asks Service states to start the app, waits
  for Open, sends Welcome and draws the app's first screen. Nothing new
  is drawn for the first 0.7 s, which is one redraw anyway; after it, the
  Busy template with the app's name. An app whose last task has not
  exited yet, or one tapped while no other app may run, shows the Busy
  at once and starts as soon as it can; Home, its Cancel or another app
  forgets it. A task that opens after a newer start of the same app is
  told to stop, and its exit is no crash.
- **One app kept warm:** the app that was open before stays running, so
  going back to it is immediate. A third app, or memory running short
  under Board's budget ([RFC 0024](0024-board.md)), stops it first. The
  budget's values for native apps are measured on the device before they
  are set.
- **Stopping:** the system UI sends Stop; the app saves and exits within
  RFC 0008's deadline of 3 s. Past it, Service states stops the task
  (terminate, then kill). An app that closes, or whose connection
  closes, has 3 s for its task to exit too, and is then stopped the same
  way. The system UI follows Service states' services topic to see apps'
  tasks start and exit, and asks Service states when the topic may have
  missed an exit (a gap in the topic, or a tap on an app still waiting).
- **The resume token:** an opaque message of at most 512 bytes an app
  gives with Resume whenever its place changes: which screen, which item,
  a draft's id. The system UI keeps it in memory, and gives it back in
  each Welcome with the reason *resumed*, until the app gives another or
  an empty one, closes, or crashes, or the owner closes the app while
  waiting for it or when it isn't responding (below, Failures). A Close
  that answers Stop keeps it: the app saved its place as it stopped. So
  does an app taken off for not keeping up, which is no crash (below,
  Failures). The tokens of a few apps are kept
  (below, Starting values); a new app's replaces the oldest. An app does
  not write flash each time it is left; anything larger it saves itself.

### The screen

Layers, bottom to top:

| Layer | What | Who |
|---|---|---|
| 1 | Home, Menu, Settings | the system UI |
| 2 | **the open app's screen** | the app's layout |
| 3 | **a sheet** over it: Confirm (with up to three answers), Choice, the Date, Time and Number pickers, Busy, Options | the app asks; the system UI draws |
| 4 | the status bar, banners, the Find bar | the system UI |
| 5 | incoming calls and calls in progress, an alarm ringing, the sleep and lock screens, the SIM PIN, prompts (permissions, installs, the USB port, the choice of app for an intent), a low battery | the system UI |

- **An app keeps its own stack of screens.** The system UI keeps the
  stack of apps (the chain, below) and, for the open app, only the
  screen on top: its description, the rows loaded so far, the focus.
  Opening a deeper screen is a Show with a new screen id; going back is
  the app's own Show of the screen before (below, Back).
- **At most one sheet** is open over an app's screen; the system UI
  closes it when the owner answers, and sends the answer. Back on a sheet
  cancels it. An app closes its own sheet (Busy, once the work is done)
  with Show of the screen beneath.
- **Options** belong to the screen: the app gives the list, with a letter
  for each and submenus; the system UI opens and closes it, and sends the
  option chosen.
  - **Options that differ by row,** for any List, Detail or
    Conversation: a message that failed can be tried again, the one above
    it cannot. The app says so with the screen. Opening the Options is
    then told to it, with the row, and it answers with that row's options
    within 200 ms, so that they come in the key's own redraw (below,
    E-paper). Until they come the screen stays as it is, and every key
    works. An answer is dropped once the focus has moved or a sheet has
    opened, and one later than 3 s is an answer owed (below, Failures).
    With no row focused, as in a composer, the screen's own options open
    at once.
  - **Over a message's options** stand "Options" and the message's first
    words, cut to the line, so that the owner sees which one they are
    for. The system UI has the text, so this is so in every Conversation.
- **The header** of every app screen carries the app's icon, from the
  system's icon set and named in the app's manifest, never chosen per
  screen; the title is the screen's, set by the app ("New message"), and
  changed with Update.
- **No template lacks a header,** and locked screens have none, so no app
  screen can pass for the lock, the PIN or a call. The screens of layers
  4 and 5 are the system UI's own code, not templates.
- **System screens are the system's alone:** banners, the
  notification centre, incoming calls and calls in progress, an alarm
  ringing. No app can show them. An app raises them only through the
  service that owns the event: a notification it posts
  ([RFC 0020](0020-notifications.md)) makes the banner; a call
  (Telephony) makes the call screens; an alarm (Time) rings full screen.

### Templates

The design canvas's templates, with the events each sends, and the
catalogue level each came with (below). Focus moves, paging through rows
already sent, Find over loaded rows, and opening and closing Options are
the system UI's, never sent, but for Options that are each row's own
(above), whose opening is told; a Board's cursor is the system UI's too,
but told to the app (below).

Every input and text event carries **`by_hand`**: true only when a
person's own key or tap made it (RFC 0027). So does a press on one of the
app's notifications, in Welcome for an app it starts, and in the event
that tells an app already running (RFC 0020). A key from the developer's
shell, or an event the system UI makes with no key in hand (a draw, a
timer's echo), is not by hand; a field left unset reads false. **An app
never places a call, answers one, sends tones or sends a message on an
event that is not by hand,** but in two cases of mesh data, each armed
by hand (below, Sends nobody pressed for).

| Template | For | Events to the app |
|---|---|---|
| **List** (with views) | inboxes, contacts, recents, notes, files | row opened, option chosen, options asked for, page needed, find (past 200 rows, or where the app answers it), back |
| **Detail** (with options and submenus, levels, a headline and a chart) | a contact, an event, a reminder; a volume; a forecast | row opened, option chosen, options asked for, value changed (a level stepped, a chart's window moved), back |
| **Form** | a new event, a timer, an alarm | value changed, text (submitted, or the row left), row opened, back |
| **Conversation** (with a quiet notice) | a thread of messages, a USSD session | text submitted, page needed (older, or the newest back), option chosen, options asked for, the way a message goes pressed, middle action (the notice's), back |
| **Editor** | a message, a note; read-only, a long text in pages | edited (after a pause, on Done, before leaving), back (with whether it was typed in), the line over the text pressed; read-only: middle action, back |
| **Choice** (sheet or screen) | one of several | choice made; back, or cancelled as a sheet |
| **Confirm** (sheet) | deleting, leaving with changes; something only told, with Back alone; an invitation, with up to three answers | confirmed, or the answer chosen; cancelled |
| **Empty** | nothing yet | middle action, option chosen, back |
| **Busy** (sheet or screen) | waiting, copying | cancelled |
| **Date; Time** (sheets) | a day, a time | date chosen; time set; cancelled |
| **Number** (sheet) | a value in a range | value set, cancelled |
| **Readout** | the dialler, the calculator, a timer, a stopwatch, an alarm's face | value changed, middle action, option chosen, back |
| **Month; Day** | Calendar | as Date, with marks on days; as List, with a time column |
| **Grid** | a board's game, a table of short values | move, cell chosen, middle action, option chosen, back |
| **Board** | a game of pieces on squares: chess, draughts, reversi | square chosen, move (from and to), cursor moved, text (at each key, or submitted), middle action, option chosen, back |

- **A row's tag,** for any List: up to 3 plain Latin letters or digits
  in a frame at the row's right end, with the time to its left, such as a
  network's ("MC", "MT"). No other letters: a List's message has no room
  for more bytes (below, Whole screens, then changes). An app with a
  network of its own marks its rows with its tag. In place of a tag, a
  row may have the small icon of the way its message went: SMS, chat or
  LoRa. An app's own icon there, as the board has it, waits: a List has
  no room for its name.
- **A row's mark,** for the owner's own last message: sending, delivered,
  read or failed, as under a message.
- **A title too wide for its place** is cut before its last " · ", and
  what follows stays whole where it has 8 characters or fewer: "Ridge Hut
  Sh... · 2B91". It is so for any app, in a row, in the header, in a
  banner and in the notification centre.
- **A greyed row,** for any List, is one whose content is there to be
  read but is quiet, such as a conversation whose network is off. It is
  not a disabled one: it opens, the focus stops on it, and its options
  work. The words say it too, in a heading over it or in the row
  ("Meshtastic · off"), since not every screen has a grey.
  On a screen of two colours the row is drawn as any other, but for the
  frame of its tag, which is dotted, as keys that do nothing are on the
  call screens.
- **A heading between rows,** for any List: a row that only names those
  under it. The focus, a tap and the options pass over it, and a Show
  that focuses one is refused (`invalid`). In a List with headings a page
  is as many rows as its height holds, and a heading is never the last
  thing on one. A List without any is laid out as before.
- **These parts of a row** are new fields, which by themselves raise no
  level (Versions, above), but they are announced with level 8 (below).
- **Find that the app answers,** for any List: for more rows than the
  system UI keeps, or for rows looked up as they are typed. A field takes
  the title's place, opened by Find, or open from the start where the app
  says so. What is typed is told live; the app answers with a Show of the
  same screen with other rows, and the typed text stays. Find held with W
  or S moves the focus, and Enter opens the row focused. Backspace
  on an empty field closes it, and so does Find held with Q, which keeps
  the text. Backspace held on never does: it deletes, and ends at the
  empty field ([RFC 0019](0019-system-ui.md)). In a field open from the
  start, both are Back, and so is the right softkey.
- **The quiet notice** is a block of a Conversation, in place of its
  composer, while the conversation's network cannot send: one notice for
  every quiet case, each with its own heading and up to 4 lines of text
  ([RFC 0029](0029-messages.md) has the reasons). Its key is the screen's
  middle action, such as Switch, or there is none. The focus starts on
  it; W goes up to the messages, which stay readable, and S comes back.
  While a message is focused, Enter and E open that message, and the
  middle softkey stays the notice's. When a notice gives way to the
  composer, or the composer to a notice, the draft is kept.
- **Later, for positions:** a status strip over a
  Conversation ("Sharing · every 10 min · till 18:00") and a card bubble
  (a position, with its distance and direction), each a new block, which
  takes a level when it is built.
- **The way a message goes,** where there is more than one: the
  composer's chip then has an arrow, and a tap on it is told to the app.
  A page that begins a message, an Editor, may have one line over its
  text for it: to whom, and by which network, with its icon. That line is
  one thing to press, and W from the text's first line goes onto it. What
  it offers then is the app's own sheet or list. A name too long for the
  line is cut, so that the network stays whole.
- **In a Detail,** an item may open another page of the app's: while it
  is focused, the middle softkey reads Open. A Detail without a chart may
  end in a note, one or two sentences at its foot. It is drawn only where
  the items leave room for all of it, so an app says nothing there alone.
- **Readout** is new to the catalogue: large monospaced lines, a hint, an
  optional row of keys for touch, letter keys typing digits. A running
  time is a typed value the system UI counts itself from its start, and
  redraws as the visual design's rules for e-paper allow; the app sends
  no update every second.
- **A level** is a Detail's item drawn as a bar and changed in place:
  under its label a bar of up to 20 steps, its number at the right.
  Focused, A and D step it down and up, a key held one step; a tap on the
  bar's left half steps it down, on its right half up. Each step is drawn
  at once, in the key's redraw, and sent at once as `value changed`, with
  the item's id and the new value; nothing past 0 or the top. The app need
  not answer. It may correct the level with an Update of the item
  (below); an Update is drawn as given, so one that answers an older step
  would undo the steps since, and the app sends the level as it stands
  after every step it has read. Enter on it is the screen's primary
  action, as on any item; a level without an id is only shown. The first
  device has no volume buttons, so, by the owner's choice, an app's
  volume is a level in the app (the Radio app's, set through Audio,
  [RFC 0032](0032-audio.md)).
- **Grid** is new to the catalogue too: rows by columns of square cells,
  up to 8 by 8, each up to 4 characters in a style (empty, plain, bold,
  inverted), under a status line, for a board's game (Twofold, a number
  puzzle) or a table of short values. The cells are the app's; the system
  UI moves nothing on its own. W, A, S and D, or a swipe, is a move, sent
  to the app, a key held one move; the app answers each with an Update of
  the grid, at most one unanswered, and a move made meanwhile is sent once
  that comes. The app owes that answer (below, Failures), until it opens
  a sheet or another screen, which ends it, as on a Board; a move still
  waiting is dropped when a Board's are (below). Only the cells that
  changed are redrawn, so a move costs one partial refresh. A tap on a
  cell sends it, and the app need not answer; an option's letter typed on
  the board chooses it. Not on a sheet.
- **A headline** is new to the catalogue: a block at the top of a
  Detail, above its items, for the one thing the screen is about (the
  weather now, the song playing, the battery). It holds an icon of the
  system's set at 44 px, a large value (text, or a typed value: a
  measure, a number with its unit, a time, a duration; below, Languages
  and formats), a bold line under it, and up to 3 lines of text. One per
  Detail; it takes no focus and sends nothing. An Update replaces all of
  it in place: the focus, an open menu or sheet, how far the screen is
  scrolled and the chart's window stay, and only what changed is drawn
  again. So a new forecast does not disturb an owner who is reading or
  choosing. Its height is the same whatever it holds, so nothing under
  it moves. A Detail shown without a headline takes none in an Update
  (`invalid`): it gets one with a new Show.
- **A chart** is new too: a block of a Detail's own, a line, bars or
  both, over time, for a forecast's hours, the battery's history, data
  used. It has an id, takes the focus as an item does, and is replaced
  in place as an item is (Update). It sits first among the items, right
  under the headline if there is one. One chart per Detail, so the
  screen stays within one message (below, Whole screens, then changes).
  - **What it holds:** up to 48 points from a start time at a fixed
    step, of which a window shows at once. The window's length, the
    step, how often the axis is labelled and the window shown first are
    the app's fields (a forecast's 48 hours, shown 24 at a time; opened
    from tomorrow's row, at the second). Its line and its bars are each
    one kind of typed value (a measure, a number with its unit, a size:
    below, Languages and formats), so the system UI writes their scale
    in the owner's units.
  - **What it draws:** the axis labelled with times, the days the window
    spans named above it, a dotted line where a day starts and a dot at
    now, and the app's few words at its top right (where the data comes
    from). Under it come up to 3 notes for the window shown, each a
    label over a value, drawn as the Detail's items are. At most two
    windows have notes, so 6 in all: what fits one message beside 12
    items and a headline (below). A window without notes shows none.
  - **Whose clock:** every time and day it writes is in the phone's
    clock, unless the app gives another place's, for a forecast there: a
    zone by its IANA name ("Asia/Kathmandu"), whose summer time then
    starts and ends among the points as it does there
    ([RFC 0028](0028-time.md) has the table); or, where the app does not
    know the zone, an offset from UTC, the same for every point. A day
    starts at midnight there, and with a point a day, the points are
    that calendar's days. Now is an instant, so its dot does not move. A
    time in the headline or the tag stays in the phone's clock. A zone
    the phone does not know, or an offset no zone has, is refused
    (`invalid`). The system UI does not write whose clock it is: an app
    that gives another place's says so in its own words ("Times at
    Sample Ridge"), at the chart's top right or in a note, or the owner
    reads them as the phone's.
  - **Its keys:** focused, A and D, or a tap on its left or right half,
    move the window back or on by its length, never past the first or
    the last. The system UI swaps the points and the notes at once, in
    the key's redraw, and sends `value changed` with the chart's id and
    the window's number; the app need not answer. The window's number
    shows in the header's page place ("1/2"). Enter on it is the
    screen's primary action, as on any item. Once the owner has moved
    the window, an Update of the chart keeps the one shown, by its
    number, or shows the last if the new data has fewer. A new Show
    forgets the owner's move, and starts at the window the app names:
    so an app can still move the window itself.
- **The header's tag** is a new block, the header's: text at its right,
  or a typed time the system UI formats, such as a forecast's 13:40,
  on any app screen, given with Show and changed with Update. The words
  beside the time ("as of") are the app's own, given as text with the
  time. It shares its place with the page number: on a screen with
  pages, "tag · page". It replaces the Readout's own tag, a few words in
  the same place, of the same 16 bytes. The Readout's field stays in the
  interface and is still read, so the apps that use it work unchanged:
  it is drawn as the header's tag as long as the header has none,
  whether none was given or an Update emptied it.
- **Icons** are the system's set, named by the app (RFC 0019). The set
  grows: weather conditions (14, by day and night where they differ),
  and a 44 px size of every icon, for a headline. A name the system UI
  does not know draws nothing, and icons raise no catalogue level:
  Welcome gives the set's number, which each addition raises, and an app
  checks it before it names a newer icon.
- **A Board** is new to the catalogue: rows by columns of squares, up to
  8 by 8, for any game of pieces on squares (chess, draughts, reversi, a
  puzzle). It holds no rules: they are the app's, and the system UI
  knows none. Not a Grid, whose steering keys are the app's moves.
  - **What it draws:** the squares, plain or every other one shaded; the
    shade is the system UI's, chosen for the kind of screen (dots on
    e-paper, a grey on an LCD). On any square, a picture of a set (below,
    Pictures), named by a letter per square, and the app's marks: a box,
    corner triangles, corner brackets, a double frame, a dashed frame.
    Each mark is drawn in whole pixels inside its own square, in a part
    of the square of its own, so several can share a square; where a
    mark crosses a picture's ink, it is drawn in paper. One-character
    labels sit at the left of the rows and inside the bottom row. The
    app sends the board turned, labels too, for the other side's view.
  - **The line under the board:** the app's text at its left and at its
    right, and an icon of the system's set; the whole line inverted
    while the other side is to play. The header's tag (above) says the
    move and the side ("7 · white").
  - **The cursor is the system UI's,** as a Month's day in focus is:
    drawn and moved at once, in the key's redraw, so no key is lost, and
    told to the app, which may answer with an Update (the line's words).
    Only its newest place is told: one not sent yet gives way to the
    next, and none waits with the squares chosen (below). W, A, S and D
    move it, a held key repeating. While a typed line (below) takes the
    keys, Find held with W, A, S or D moves it, as Find steers in any
    field. Arrow keys, a navigation's or a trackball move it where the
    device has them. Enter or E chooses its square, as a tap on the
    square does (below).
  - **Space hides the cursor and shows it again,** on any Board, with a
    line or without, as Shift and Space does: once however long it is
    held, and the app is told as of a step, no square while it is
    hidden. A Board with a line opens with it hidden, the line taking
    the keys. A tap hides it too, and Space or the next steering key
    shows it on the square tapped. While it is hidden, Enter is the
    app's action, as the middle softkey is, and so is E where no line
    takes the keys; with text in the line, Enter submits that. So on a
    device with two function keys and no touch, the action is reached
    with Space, then Enter.
  - **Without an action of the app's,** the middle softkey reads
    "Select" and chooses the cursor's square, as Enter does. The label
    goes while the cursor is hidden, when neither does anything.
  - **Squares chosen, and drags:** a square chosen, by a tap or with the
    cursor, is sent as chosen. While the app marks a square picked up
    (the double frame, on one square at most), any other square chosen,
    either way, is sent as one move, from the square picked up to it, as
    a drag is. So a move from one square to another always arrives as a
    move, each jump of a run in draughts too. A move of one square, a
    piece placed in reversi, arrives as a square chosen.
  - **One at a time, in order:** one square chosen, move or drag is sent
    at a time, a square chosen with the cursor counting as a tap. Each
    carries a serial, and the app answers it with an Update (the same
    board when nothing changed) or a Show that names that serial. Only
    that answer lets the next go: an Update that names none (after a
    `cursor moved`, or for the other side's move) is drawn, and lets
    nothing go. The next waits in order for the answer, and is then read
    against the board as it stands, so an event always belongs to the
    board the app last sent. None is merged. Up to 8 wait beside the one
    sent; past that, a square chosen or a drag does nothing until the
    app answers. The app owes each answer (below, Failures). One that
    takes time to think, such as a chess engine, answers the owner's
    move at once, and sends its own later, in an Update that names no
    serial.
  - **Those waiting are dropped** once the board they were chosen for is
    no longer in view: when the app opens a sheet (a promotion's Choice)
    or shows another screen, and when "Waiting for *app*…" shows, after
    3 s without the answer. A Text of the line still waiting (below) is
    dropped too. A sheet or another screen also ends the answer owed,
    whether it names the serial or not: the other side may resign while
    a tap is on its way. So does a Show of the Board that names none,
    such as the one that answers Shown. Those waiting are dropped also
    when the app sends a Board of other rows or columns, whose squares
    they are not; that alone does not end the answer owed.
  - **The right softkey** reads the app's label ("Cancel") and still
    sends Back, which a Board may answer with an Update (a piece put
    down; below, Typing, keys and back). While the line holds text, it
    reads Clear.
  - **An Update** redraws only what changed: squares, marks, labels, the
    line, the tag. So a move is one partial refresh, with everything it
    changed. A Board adds no refresh field of its own, and none for a
    full refresh: when its ghosts are cleared is the system UI's; an
    Update's now and quiet are as on any screen (below, E-paper).
- **A Board's typed line,** for any game with a notation (chess's
  "Nf3", reversi's "f5"): the app names the characters the line takes.
  The line ignores the keyboard's language, as number, date, time and
  PIN fields do: each letter key types its Latin letter. Unlike those
  fields and a Readout, a letter key never types the digit printed on
  it; a digit or "-" is typed as in any text field (with Alt on the
  first device's keyboard, where they are printed on letter keys). The
  chord that opens the notification centre stays the system's: the line
  never takes the character it would type. Each key is drawn in the
  line at once and sent at once, as a Text marked live, at most one
  unanswered, so the app's answer (the candidates marked, the line's
  words), which names the Text's serial as a chosen square's answer
  does, comes with the key. A key typed before that answer is drawn
  too, and sent once it comes, as the line's whole text by then: so at
  most one Text waits, the newest. Enter or the middle softkey submits
  the line; a submitted Text waits for that answer too, in place of a
  live one waiting. Backspace deletes; Alt and Backspace, tapped,
  clears the line, and held goes Home, as on a Readout's line. While a
  Board has a line, letters choose no option; with the cursor hidden,
  the line has the keys, and W, A, S, D, Q and E type. The options open
  with the options softkey, or Alt and Enter, and their letters work
  inside the open menu.
  - **The app takes a text off the line** (`clear`) once it has played
    it, by the serial it was told under, also after a sheet it asked
    something in first (what to promote to). What was typed since stays,
    and is sent next; a text the owner has cut into since goes whole, as
    what stands there mends a move already played. A text the app cannot
    play stays, for the owner to mend.
  - **A Show of the same screen keeps the line.** After another screen of
    the app's, or after Home, it is empty, and no event says so: the app
    forgets what was typed when it answers Shown.
- **Pictures** for a Board come from the app. It names its picture sets
  in its manifest ([RFC 0008](0008-runtime.md)): each a name, one file
  in the app's folder, a strip of square cells, a letter for each cell,
  and the cell's size in pixels. Each
  pixel is clear, paper or ink, so a light piece can stand on a shaded
  square. The system UI reads the file itself, when a Board names the
  set: nothing crosses the app's connection, so Boards do not wait for
  shared memory (below, Waiting), and WebAssembly apps can use them too.
  The system keeps no picture sets of its own. A built-in native app's
  files are in `/usr/lib/apps/<id>`, read-only
  ([RFC 0010](0010-file-layout.md)).
  - **On another screen,** the system UI scales the pixel art by whole
    numbers only: the largest of 1×, 2× and 3× that fits, centred. A
    canvas, when it comes, draws the same sets by the same rule.
  - **On a colour screen, paper and ink take the theme's colours,** so a
    dark theme turns a light piece dark. A set whose colours have a
    meaning (White's pieces and Black's) is marked in the manifest *keep
    these colours*: a Board that draws it stays light, its squares and
    marks too, while the rest of the screen goes dark. On e-paper the
    mark changes nothing.
  - **The manifest** grows by about 0.1 KB for each set. The system UI
    reads one as long as the format allows: 2.7 KB with 8 hosts and the
    reasons as lists, before the picture sets.
- **A plain Confirm,** one without answers of its own, that deletes
  something or does what cannot be undone is confirmed by its left
  softkey alone: that key, a tap on it, or Alt and Enter. Enter and E do
  nothing, and the middle softkey is empty. So an Enter pressed for
  something else deletes nothing. (As built so far, Enter and E confirm
  too, and Alt and Enter does not; both change.)
  - **Every other plain Confirm is answered the same way,** whatever it
    asks and whichever app asks it: an Enter pressed for something else
    agrees to nothing either.
- **A Confirm with Back alone** tells something and asks nothing, such as
  that a contact has 4 nodes already: its right softkey reads Back, the
  other two are empty. Enter and E close it as Back does, since there is
  nothing to agree to. The app is told that it was cancelled.
- **A Confirm with answers,** for any app: a sheet with a heading, a
  body and up to three answers (a game's invitation: Accept, Decline,
  Later; a calendar's). Each answer has the letter the app gives it,
  under the rule for command letters (below), so never a letter the key
  map steers with: A and D steer, so an invitation's are Y, N and L, as
  the system's permission sheets answer Allow with Y and Don't allow
  with N. It is drawn in those sheets' layout
  ([RFC 0019](0019-system-ui.md)) and sends the answer chosen; Back
  cancels it, as on any sheet. The system UI writes the app's name in
  the sheet's heading, and the app cannot remove it, so the sheet is
  told apart from the system's own. One answer is focused as it opens,
  the first or the one the app names: unlike a permission's sheet, it
  asks only for the app that sent it.
  - **New, it takes no key and no tap,** Back neither, until the screen
    has shown it for 0.5 s, as a permission's sheet does: a move being
    typed, or the Backspace that mends it, would otherwise answer an
    invitation nobody has seen. The same sheet shown again, no text,
    answer or focus of it changed, is not new and is left as it is, so
    an app that repeats it does not keep its answers from being given. A
    Show of the screen beneath closes it, as any sheet, so one shown
    after that is new; an Update of that screen leaves it open.
  - **The answers come with the Board's catalogue level,** though they
    are new fields: an older system UI would skip them and draw a plain
    Confirm, which may lose an answer. So an app sends them only to a
    system UI that announces that level (Versions, above), and they are
    built with the Board or before it.
- **Catalogue levels:** List, Detail, Confirm, Empty and Busy came with
  level 1; Conversation with 2; Form, Choice, Date, Time and Number with
  3; Editor, Readout and Month with 4; Grid with 5; the headline, the
  chart and the header's tag with 6. A headline's Update and a chart's
  clock join level 6 rather than take one of their own, since no release
  has it yet. The Board, a Confirm's answers and a Form of 13 to 16 rows
  came with 7. Day is not built yet, so it has no level. A Detail's
  level, the item Update and `submitted` are new fields, so they raise
  no level (Versions, above); a Confirm's answers are too, but come with
  the Board's (above). The levels follow the order in which the parts
  are built: a new template or block takes the next level when its code
  is merged, parts built together share one, and the numbers here follow
  the code. What the mesh's screens need is level 8, all of it: a row's
  tag and mark, greyed rows, headings, Find that the app answers, options
  that differ by row, the quiet notice, the line over an Editor's text, a
  Detail's note, a Confirm with Back alone. Welcome says 8 only once the
  last of them is drawn. An app from elsewhere that finds a lower number
  says in the header's tag why a thread is quiet, since the notice would
  be missing. A typed measure is a new
  member of a value, so by the rule it raises no level, and an older
  system UI draws such a value empty (Open questions).
- **Waiting:** Calendar's week, images in apps (the image block, detail
  with an image), and the canvas. A picture is larger than a message
  (below), so they come with shared memory (RFC 0005). A Board's
  pictures do not wait: the system UI reads them from the app's files.

### Whole screens, then changes

- **Show** sends a whole screen when it is new or replaced; **Update**
  sends only what changed. The system UI draws only what differs.
- **An item of a Detail is changed in place** by an Update of that item,
  named by its id (never 0), without a whole Show: the focus stays where
  it is, and a level the same as drawn draws nothing. So are its
  headline, which needs no id, as a Detail has one, and its chart.
- **A message stays at most 4 KB** ([RFC 0023](0023-service-library.md)). A row is about 150 bytes
  within the limits the visual design sets (title, detail, value, icon,
  time), so twenty rows fit one message.
- **A List is full.** With the parts above a row is up to 159 bytes, and
  the largest List's Show comes to 4,063 of the 4,080 bytes a message's
  body may take. One more field in each row, a yes or no even,
  does not fit twenty rows. The largest Detail's Show comes to 4,017
  bytes, a Conversation's to about 3,980. All three are worked out by
  hand from the fields; the build checks them (RFC 0023).
- **A headline is at most about 0.3 KB, a chart about 1.3 KB** (48
  points of a line and of bars, 6 notes), so a Detail of 12 items, a
  headline and a chart comes to about 3.1 KB, and its Show to about
  3.9 KB of the 4,080 bytes a message's body may take. A second chart
  would not fit, hence one per Detail. A typed measure takes no more
  room than a row's text value, so twenty rows still fit. A Board is at
  most about 480 bytes, a chess screen about 200 to 300, so it changes
  neither the largest Show nor the largest Update. These sizes come
  from a draft of the `.proto`; the build checks each message's largest
  encoding against the limit (RFC 0023).
- **Rows are pulled:** the system UI asks for a page of 20 (`page
  needed`) and the app answers with Rows, naming the screen and the first
  row, so an answer for a screen that is gone is dropped. The system UI
  keeps up to 200 loaded rows per screen for paging and Find, fetches the
  next page ahead, and past 200 sends `find` to the app.
- **Anything over one message goes in chunks:** a long text block (a
  note) is written and read back in chunks of up to 3 KB, up to 32 KB per
  block. An Editor's text travels apart from Show and the events, so that
  every event stays small: the Show names only the text's size and the
  app writes the text down with Text; the Editor tells of the owner's text
  with `edited` (its size and a serial), and the app reads it with
  ReadText by that serial, the system UI keeping that copy until the next
  `edited` or until the app is done. `edited` comes after a pause in
  typing (2 s, at most every 10 s), on Done, and before the Editor is
  left, covered or hidden, or the app is stopped. An Editor the app marks
  live tells of it as it is typed, at most every 0.5 s, for a page that
  counts what was typed (the digits of a node's key). An intent's or
  action's data larger than an event holds comes as its first chunk and
  total size, and the app reads the rest with Read. RFC 0008's 4 KB for
  an intent's data stays, and can grow later; until Read is built, an
  intent holds 512 bytes (below, Moving between apps).
- **A Conversation keeps at most 30 bubbles:** older pages keep coming
  (`page needed`, older) and the newest held are dropped for them; moving
  past the newest held asks for the newest back (`page needed`, newer),
  which the app answers with a Show of the thread. **Every page asked is
  answered**, with Bubbles: the page, or an empty one carrying whether
  older ones remain, when the app has none, is already reading, or cannot
  read. A page that no longer fits where it was asked is answered empty
  too, so the system UI's ask never stays open.

### Typing, keys and back

- **Typed text** reaches the app when it is committed (Enter, leaving the
  field). A field the app marks **live** also sends its text as it is
  echoed (a Text marked live, never submitted), every 0.5 s, for the
  dialler's matching contacts or Find in notes; never at every key,
  except on a Board's line (above, Templates): there each key is sent
  at once, at most one unanswered, so the app's answer comes in the
  key's own redraw.
- **The Text event says whether the text was submitted:** by Enter, the
  middle softkey, or Find and E; on a Readout, by its enter key or a tap
  on a row too. A Form's text row left (Back, the focus moved, a sheet or
  Options over it) is committed too, so that nothing typed is lost, but
  not submitted. So an app that acts on Enter alone, a search, searches
  only on a submitted text, and Back keeps the words typed without
  searching: the owner rejected a search on Back.
- **Back is asked of the app first.** The system UI sends Back; the app
  answers with Show (its screen before), a Confirm sheet (a note with
  changes, a message half written), or Close (its first screen); on a
  Board, also with an Update of the board that does not name the square,
  move or Text still owed an answer, if there is one (a piece put down).
  Back has no serial of its own, so any such board answers it, one the
  app sent for another reason too: an app that sends boards is not hung.
  What was told and is still unanswered stays owed. An answer inside the
  key window (below, E-paper) is drawn in the same redraw; a later one
  costs a second; none is a hang (below, Failures).
- **Home is always the system's:** the key map's way Home (on a keyboard,
  Alt and Backspace held) never asks the app; the app becomes *behind*.
- **A key that closed one of the system's screens** does nothing more
  until it is let go. Else a Back held down would repeat into the app
  beneath, which would take it for presses of the owner's own
  (`by_hand`).
- **The primary action is the app's** (the middle softkey; with two
  function keys, the steering's E and Enter, RFC 0019): it gives the
  label, enables or disables it ("Send" with no text), and handles it.
  The apps' guidelines give its usual role in each template (open, send,
  set, done).
- **Command letters are the app's:** its developer gives each option its
  letter while designing the app, and the system UI handles the key. A
  letter the device's key map steers with (W, A, S, D, Q and E in the
  suggested map, RFC 0019), or one already used in the same menu, is
  shown without its letter and logged, so the option is still reached by
  moving to it; the SDK's simulator flags such a letter while the app is
  designed ([RFC 0021](0021-sdk.md)). On a Board with a typed line,
  letters type, and choose an option only inside the open menu (above,
  Templates).
- **A canvas** gets the keys and touches on it, as RFC 0019 and
  [RFC 0027](0027-input.md) say.

### Permissions

An app's permissions are asked on the system's own sheets. What a sheet
says, when it comes and what its keys do is in
[RFC 0019](0019-system-ui.md) (Permission sheets); the app's part is two
messages:

- **Ask** names one permission of the app's manifest (RFC 0008), just
  before the app first needs it. The reply comes at once: *allowed* or
  *denied*, as the owner answered before, with nothing shown; or *not
  answered*, and whether a sheet is coming. None is coming for an app
  that is not open (kept warm, or in a scheduled run): it has no screen
  to ask on. Nor is one after the owner closed the sheet with Back,
  until they next open the app.
- **The owner opens an app** each time they bring it to the screen from
  Home, Menu, Recent apps or a notification, whether it starts then or
  was kept warm. An app that another app opens (an intent) was not opened
  by them. After a Back, the app's first Ask from then on brings the
  sheet again; another Ask in the same visit does not. The app may Ask at
  each need: the reply says whether a sheet is coming.
- **Permission** brings the owner's answer to the sheet: allowed,
  denied, or not answered when they closed it with Back. It also comes
  when the owner changes the answer in Settings while the app runs.
- **Only *allowed* allows:** on anything else the app works without the
  permission.
- **Refused:** a permission the manifest does not name, or an Ask from a
  connection that is no app's (`denied`), and an Ask that names none
  (`invalid`).
- **Native apps share one helper for it,** which takes nothing as
  allowed until the system UI has said so in this run, and follows
  Permission from then on. A WebAssembly app's calls are held by the
  runtime and asked for through Packages
  ([RFC 0009](0009-packages.md)), on the same sheets.
- **Posting notifications** needs no Ask: an app's first post asks
  ([RFC 0020](0020-notifications.md)).

### A shake for a key

Before a key that is meant to last is made, the owner can be asked to
shake the phone, and the movement joins the system's random numbers
([RFC 0023](0023-service-library.md), Crypto). The screen is the
system's own; how it goes is in [RFC 0039](0039-mesh.md) (What the owner
sees). An app has two messages for it:

- **Shake** asks for the screen. The first app to send it is Messages,
  for New identity.
- **The app picks what the key is for** from a list of the system's: a
  mesh identity, a new key, a new password. The screen says it in the
  system's words, in the owner's language. No app writes on a screen of
  the system's.
- **Any open app may,** and no permission is asked: the app learns
  nothing of the movement, and Back always leaves the screen.
- **Only after a person's own key or tap in that app,** as for a send
  (below, Sends nobody pressed for). One press counts for about 10 s, and
  brings one shake (as built). A Shake without one is refused (`denied`).
  Under a call the screen waits to be seen, but no longer than the press
  counts: then it ends as cancelled (as built).
- **The reply comes at once:** the screen is coming; or it is not shown,
  as on a device without a motion sensor that works, and the app has its
  key made.
- **Shaken** says how it ended: done, or skipped, and the app has its
  key made; or cancelled, and it makes none.

### Moving between apps

- **The system UI dispatches intents** (RFC 0008): it alone can start a
  native app, show the choice of app and place its screen. Packages gives
  it the apps' handlers, the owner's defaults are settings, and the
  runtime hands it WebAssembly apps' intents.
- **The chain:** an intent from app A puts app B's screen on top; when B
  closes, A is on top again, started with its resume token if it was
  stopped. A chain holds 3 apps; a fourth drops the oldest, and back from
  the first then goes Home.
- **An app is in a chain once,** since an app is one program. Asked for
  while it is in the chain already, it is not started again: it is told
  what is asked now, and an answer it still waited for comes empty.
  - **The chain is cut back to it:** the apps above it leave, and it
    shows what is asked on top of its own screens, so Back goes on
    through them. Say a node in Messages leads to its contact in Phone,
    and from there a message in Messages again: Back then shows the node,
    where the owner was, and not the contact.
- **What is asked comes as an event,** Called: after Shown in an app kept
  warm, after Welcome, with the reason *intent*, in one started for it. An
  app with something typed in it first keeps that, as on Back, and then
  does what is asked: nothing asked is dropped.
- **Results** come to the caller as an event too, after Shown, or, if it
  had to be started again, after its Welcome, which has the reason
  *result* and its resume token. An empty one says that nothing came of
  it.
- **At most 512 bytes** of data go with an intent or its answer at first,
  in that one event. None of the kinds below needs more.
- **Refused** is an intent from an app that is not the open one, one of a
  kind its manifest does not say it sends, and one that no app handles.
  So is one without a person's own key or tap in that app in the last 10 s,
  as for a page of Settings: no app brings another up by itself. The app
  it opens waits for the owner's own press before it sends, calls or
  saves.
- **What an intent says is not taken on trust.** The app opened takes ids
  from it, and no names: it reads a contact's name from Contacts and a
  node's from the mesh layer, and checks there whatever else it is told.
  So no app can write words of its own onto another's page.
- **One app handles each kind for now.** The choice between two (RFC
  0008) is built with the second app that handles one.
- **Opening an app from Menu or Home** starts a new chain; the app open
  before is kept warm or stopped (above, The life cycle).
- **Recent apps** lists recent chains, each brought back by starting its
  top app with its resume token; the apps beneath start when back reaches
  them.
- **Kinds the first apps handle:** `tel:` (Phone), `sms:` and sharing
  `text/plain` (Messages), picking a contact (Contacts), viewing a time
  (Calendar), viewing a file by its type (Files, then whoever handles
  it); `geo:` with Maps, later.
- **A file picked in Files,** for any app: the verb `pick`, the type
  `x-pnut/file`, and the endings wanted. Files opens, shows only such
  files, and answers with the path of the one chosen, or with nothing. A
  path is for native apps, which open any file themselves. A WebAssembly
  app would need the file lent with the answer;
  [RFC 0011](0011-storage.md) lends one with the intent only, so that
  comes with the runtime.
  - **The system UI may send `pick`** for one of its own pages, such as
    the one that adds a channel by a link (RFC 0039): the app that picks
    comes on top as for an app, its answer goes to that page, and Back
    from it shows the page again. No other kind is the system UI's to
    send.
- **Kinds for a person,** since a number alone cannot say a contact or a
  LoRa node. Their type is `x-pnut/person`, and their data is one small
  message: a contact's id, a number, a mesh and a node's id there, each
  where it is known.

  | Verb | The app opened | Given | Answers with |
  |---|---|---|---|
  | `add` | Phone and Contacts: Add to contacts | a number or a node | the contact, or nothing |
  | `view` | Phone and Contacts: a contact's page | a contact | — |
  | `compare` | Phone and Contacts: two keys to compare, or the contact's page where the mesh layer does not name that node (RFC 0039) | a contact, and the other node's mesh and id | — |
  | `write` | Messages: a message to them | a contact, a number or a node | — |

### A page of Settings, from an app

An app may need something that is set in Settings: a mesh without a
region, LoRa turned off. It names one of the system's pages, and that
page comes over the app, as the notification centre does; Back returns to
the app. Settings is no app, so this is no intent, and no chain.

| Page | Opens | Pressed by the app's own key |
|---|---|---|
| LoRa, for a mesh | Settings › LoRa | turns that mesh on. Where something is missing, the region or the identity, the page comes and goes on from there |
| A mesh's region | the presets; choosing one returns too | — |
| A mesh's settings | its page | — |
| One of its channels | that channel's page | — |
| The app's own | its permissions and notifications | — |
| Airplane mode | no page yet | asks "Turn off airplane mode?", and turns it off |

- **Any app may have any of these pages opened,** LoRa's too, with no
  permission: a page only shows, and what is changed there the owner
  changes.
- **Only the open app, on a person's own key or tap in it:** within about
  10 s of one, as for a Shake. Any other time it is refused (`denied`), so
  no app brings a page up by itself.
- **Pressed** is for a key of the app's that says what it does, such as
  Turn on in a quiet thread: the owner gets that, and not a page to do it
  on.
  - **For LoRa it chooses the mesh for the owner,** so it needs
    `mesh.manage` (RFC 0039), which the system UI and Messages have and no
    sheet asks for. No other app turns LoRa on.
  - **For airplane mode it is every app's:** the owner answers on the
    system's own sheet.
- **A page that the device or the build does not have** is refused as
  such, and the app shows its screen again without that key.
- **The app is told only that its wish was taken.** What came of it, it
  sees on the topics, as everybody does.

### When an app is not open

- **The service that owns an event posts its notification** on the app's
  behalf, since it knows which app handles it: Messages for a new message
  ([RFC 0029](0029-messages.md) already posts one per conversation);
  Time for alarms, reminders and a calendar event's alerts, from wake
  timers an app registers with their channel, title and action (Time's
  timers come in a later RFC; [RFC 0028](0028-time.md) leaves them out,
  but for a service's quiet alarm); Telephony for a missed call. The
  notification is the app's (its icon, its channel, the owner's answer
  for it, RFC 0020), and its actions start the app with a reason, but for
  one the service marked as its own: a press on that goes to the service
  (RFC 0020). So none of the first apps needs to stay in the background.
- **The mesh layer posts for mesh data** ([RFC 0039](0039-mesh.md)):
  data that arrives for an app, from a contact the app deals with or as
  a contact's invitation, at most one in 30 days, waits in the app's
  inbox, and the layer posts the app's notification on the app's
  channel, with the readable text: one per contact and app, or per
  thread. Opening it starts the app, which takes the data. So an app on
  the mesh need not stay in the background either.
- **Staying in the background** (RFC 0008) is for later apps that must
  listen, such as an installed mesh provider.
- **Mesh readings:** what mesh stations broadcast (weather, for one)
  reaches apps through the mesh layer's node table (RFC 0039), with
  [RFC 0034](0034-radio.md)'s radio: listen only.
- **Scheduled runs** (RFC 0008) apply to native apps too, later: the
  system UI starts the app *called* with the reason *scheduled run*,
  timed with the device's other wake-ups; it does its work (Weather
  fetches a forecast and updates its widget), and says it is done or is
  stopped at the deadline. A run that asks for a link already up is
  skipped while there is none, so it never wakes the modem. The fetch
  helper answers its fetches within the run's 10 s only if the app gives
  each a deadline under 10 s, and a name lookup under way may outlive
  it (RFC 0023).
- **Widgets, glances and status icons** (RFC 0019) take their content
  from a common store, `/var/lib/surfaces/<app id>/<name>`: one record
  for each surface the app declared, in the same blocks as a screen, an
  encoded message without its header that fits one message (4 KB, RFC
  0023), written beside the old one and renamed over it, as
  [RFC 0011](0011-storage.md)'s whole files are. The app writes it, in
  any state, or a service does on its behalf (Messages, the count of
  unread conversations); then the writer publishes an update event on
  the `surfaces` topic ([RFC 0005](0005-communication.md)), naming the
  app and the record. The event is only a nudge: the topic has many
  writers, so a missed event cannot be told, and on every event, and at
  its own start, the system UI reads again each record it shows (a few,
  small). It redraws them by the e-paper rules (below). The store is the
  content: an app need not run for its widget to show, and Home is whole
  after a restart. A declared surface with no record yet shows the app's
  icon and name, and the app is not started to fill it. Writers write
  only when what is shown changes: a time is a typed value the system UI
  formats, so "in 5 minutes" or a countdown is never rewritten. A
  WebAssembly app gives its records through a host function, and the
  runtime writes and publishes them, for the app's own id only.
- **Later, with the widgets' records:** a widget's record may name an
  icon of the set, drawn in place of the app's (a forecast's condition);
  and a widget may give a line for the sleep screen, of the app's own
  text, 24 bytes at most, for declared widgets only and off until the
  owner adds it.

### Sends nobody pressed for

An app sends on a person's key or tap (above). On a mesh, the system
sends by itself in two classes only, each shown and each stopped by the
owner: upkeep while a mesh is on (receipts, tries, adverts, relaying),
and schedules armed by hand (a position shared, the missed check-in;
RFC 0039). For mesh data, an app may do the like in two cases, each
armed by a person's key (RFC 0039):

- **A schedule armed by hand:** an app with mesh data and the permission
  for location in the background ([RFC 0035](0035-location.md)) arms a
  schedule that sends the position, through the mesh layer (Maps' "Share
  my position too"); the layer runs it and shows the sharing icon
  ([RFC 0019](0019-system-ui.md)), and the owner stops it where it was
  armed.
- **An exchange armed by hand:** starting or accepting something with
  one contact by hand (a game) lets the app, until it ends, ask that
  contact for its state when the two sides disagree, and answer that
  contact's own such request, with no key pressed: Chess asks for the
  move list when a position check fails, and answers the other phone's,
  within the app's hourly cap. Nothing else goes without a key.

A send that failed is sent again only by hand: Messages' options for a
message, an app's own action (Chess's Try again). Nothing keeps a failed
send to try again later, but for the missed check-in, which was armed by
hand: when the channel is busy, the mesh layer tries it again for about
10 minutes, and goes on with it after a restart (RFC 0039).

### Languages and formats

- **The system UI formats** typed values in the owner's language and
  region: a time (as a clock, a short date, relative, a date and time), a
  number (with decimals and a unit from a small list), a duration, a
  size. An app sends text only where no type fits.
- **The time in a row** is as short as it can be: today the clock, for the
  six days before it the weekday, then the day and the month ("25 Dec")
  for the last twelve months, over New Year too, and only for what is
  older the year alone.
- **A typed measure** is a temperature, a speed, a length or a pressure,
  sent in metric units with its decimals (which unit for each:
  [RFC 0017](0017-i18n.md)'s Open questions), wherever a template shows
  a value: a row's, an item's, a Form's value row, a headline's, a
  chart's scale. The system UI shows it in the owner's units, which
  belong to the region (RFC 0017), with the decimal sign of the language
  and region. An app may name the unit for a value, for a setting of its
  own (the units in Weather's settings); that changes only its screens,
  at once, while the owner's units change with the region.
- **A measure or a number in an app's own text** ("Feels 1° · wind
  5 m/s", a headline's line) is the app's to write, since the system UI
  sees only text there. Welcome gives the owner's units, for a
  temperature, a speed, a length and a pressure, and the decimal sign of
  the language and region, so the app writes its numbers as the system
  UI writes them. They change only with the language or the region,
  which restarts the device (below), so an app's next Welcome gives the
  new ones. An older system UI gives neither: the app then writes metric
  units and a ".". What a length is, and whether a unit can be set apart
  from the region, are in RFC 0017's Open questions.
- **An app translates its own strings** ([RFC 0017](0017-i18n.md)), with
  libc's gettext in its own domain, catalogues at
  `/usr/share/locale/<language>/LC_MESSAGES/<app id>.mo` for built-in
  apps; plurals with `ngettext`. Strings with substitutions ("3 of 4")
  must be translated before they are filled in, which only the app can
  do. The system UI translates its own: softkeys, pickers, its screens;
  and what it shows of an app's manifest (RFC 0008), so that an app's
  name is in the owner's language wherever the system writes it: Menu,
  Settings, permission questions, notifications. So are the kinds of
  notifications it sends (its channels, RFC 0020), for any app that
  brings translations. For WebAssembly apps the runtime translates, as
  RFC 0017 says.
- **A sentence of the system's with an app's name** is written so that it
  is right for any name. In Polish it begins with "Aplikacja" ("app"),
  then the name: a name may be a plural, and the verb would have to
  follow it.
- **A change of language or region restarts the device:** Settings asks
  to confirm, then saves the change and restarts at once; cancelled,
  nothing changes. The device never runs with a change saved but not in
  effect, and no program, the system UI included, watches for it.

### What the system UI enforces

Whatever the caller, the system UI checks:

- **Only the open app** may Show or Update. An app behind, called or in
  the background may post notifications and update its widgets, nothing
  on screen.
- **The templates and intents an app declares:** the manifest (RFC 0008)
  lists the templates an app shows, the kinds of intent it sends, its
  widgets, glances and status icons, and the picture sets its Boards
  draw; Packages gives the lists to the system UI, which refuses the
  others and draws no record the app did not declare.
- **The header's icon** is the app's; the screens of layers 4 and 5 are
  never an app's.
- **An app's screens are never drawn while the device is locked.**
- **A password field's text** goes only to the app the screen belongs
  to, is shown as dots, is wiped in the system UI once submitted, and is
  marked sensitive, so it is redacted wherever a message is logged
  ([RFC 0026](0026-log.md)).
- **Identity** is `Who`'s, or the runtime's `app` field on the runtime's
  own connection only.

For native apps these checks guard against mistakes, not intent: native
apps are trusted ([RFC 0002](0002-build-mode.md)). WebAssembly apps are
held to them by the runtime too.

### E-paper

The system UI gathers the keys of one action into one redraw (RFC 0019),
in a key's window of 0.5 s; updates an app sends on its own are gathered
too:

- an Update that arrives while a key's window is open joins its redraw:
  it is the answer to the owner's key;
- an Update nobody's key caused opens a window of 1 s, and the app's
  screen is redrawn at most every 2 s; one marked **now** is drawn at
  once (a timer reaching zero), one marked **quiet** waits for the next redraw
  anything causes (a counter);
- **an app answers within 200 ms** an event that needs a new screen, so
  it is drawn in the key's own redraw; this is the apps' contract;
- switching apps and returning Home take the full refresh the visual
  design waits for, as does any change of screen when one is due (after
  5 partial ones, on every screen); on a screen changed in place (a
  Board, a Grid, a Readout, Month, a canvas), a due one also comes with
  the answer to the owner's next own action. Which actions count, and
  when it waits, is [RFC 0019](0019-system-ui.md)'s (Clearing ghosts on
  e-paper). An app never asks for one;
- **a changed widget, glance or status icon** is drawn only where it is
  on screen, as an Update nobody's key caused: gathered for 1 s, at most
  every 2 s; a status icon is quiet.

### Failures

| Failure | What the system UI does |
|---|---|
| **An answer owed is late** (a first screen, a page of rows or bubbles, a row's options, back; a square chosen, a move, a drag or a Text of the line on a Board; a move on a Grid) | after the key's window, it draws what it has; after 3 s, a screen of the system UI's own: "Waiting for *app*…" with Cancel, which closes the app; after 10 s, in its place: "*app* isn't responding", with Wait (another 10 s) or Close. Either goes once the answer comes. Full screens, not sheets: the app's screen may not exist yet, and a hung app's screen is not the owner's to act on |
| **There is no memory for a Show** | the Show is refused, and the screen before it stays, whatever its template; the app may show it again, or something smaller. On a Board, pictures there is no memory for are left out, and tried again with the app's next board |
| **Events cannot be sent** for 3 s (the app stopped reading), or Open never comes after a start (10 s) | closes the connection, asks Service states to stop the app, and takes its screen off (RFC 0004: a client that stays behind is disconnected) |
| **The connection closes** (the app exited or crashed) | the app leaves the chain at once; the app before it, or Home, shows; logged with the app's id; no dialog. An app that crashes 3 times in a row is disabled, as RFC 0008 says, until the owner turns it on again |
| **The app exits before it opens** (its task gone on the services topic before Open) | the Busy goes at once; counted as a crash, as for a connection that closes |
| **The system UI itself restarts** (the manager restarts it) | Home; an app that reconnects has its Open answered with Stop |

### WebAssembly apps

- **One interface:** the system UI's interface is one `.proto`; the
  generator writes the C client for native apps and the runtime's
  bindings ([RFC 0023](0023-service-library.md)).
- **The runtime forwards an app's messages as bytes,** with the app's id
  in the header's `app` field, never decoding them, so fields its build
  does not know are not lost; events for an app wait in the runtime's
  queue for that app (RFC 0008).
- **The system UI starts and stops WebAssembly apps** by asking the
  runtime, as it asks Service states for native apps: one policy for
  both.
- **Welcome reports both levels:** the catalogue level and the runtime's
  host API level.

### Testing

- **The interface:** a fake app sends Show and Update through libpnut's
  Linux side, every template is drawn to an image kept with the tests,
  and the events are read back.
- **An app's logic:** against a fake system UI and fake services, without
  drawing.
- **An app's screens:** the fake system UI records what the app sends,
  the real renderer draws it, and the images go in the app's pull
  requests.
- **End to end:** in the simulator with the real manager
  ([RFC 0022](0022-build.md)); on the device, the same scripts.

### The manager

Two general additions to nxinit in the fork (RFC 0006):

- **A service option for no restart on exit,** which keeps the service
  startable: an app that exits is closed, not restarted. (Today a service
  that exits on its own is restarted, and a `oneshot` one is removed.)
- **Service names up to 63 bytes,** so reverse-DNS ids fit; Service
  states' `Who` answers grow with them.

Adding and removing services (`add`, `remove`) stay as RFC 0006 plans
them, for installed native apps.

### Starting values

| What | Value |
|---|---|
| A message | 4 KB (RFC 0023) |
| A resume token | 512 bytes |
| Apps whose resume token is kept | 4 |
| Rows per page; rows kept per screen | 20; 200 |
| A text block; a chunk | 32 KB; 3 KB |
| A Conversation's bubbles kept | 30 |
| An Editor's text told after a pause; at most | 2 s; every 10 s |
| A live Editor's text told, at most | every 0.5 s |
| A Form's rows, at most | 16; 12 below catalogue level 7 |
| A level's steps, at most | 20 |
| A Grid's rows and columns; a cell's text, at most | 8 by 8; 4 characters |
| A Board's rows and columns, at most | 8 by 8 |
| Squares chosen and drags waiting on a Board, beside the one sent, at most | 8 |
| A picture's scaling on another screen | 1×, 2× or 3× |
| A Confirm's answers, at most | 3 |
| A new Confirm with answers takes no key | until drawn, and 0.5 s more |
| A headline per Detail; its lines of text | 1; 3 |
| A chart per Detail; its points; its notes | 1; 48; 3 per window, in at most two windows, so 6 in all |
| A chart's own clock: a zone's name; an offset | 39 bytes; UTC−12 to UTC+14, in whole quarters of an hour |
| The header's tag | 16 bytes of text, a time, or both |
| A row's tag | 3 plain letters or digits |
| A quiet notice's heading; its text | 64 bytes; 192 bytes, on up to 4 lines |
| A Detail's note | 128 bytes |
| The line over an Editor's text: to whom; by which network | 32 bytes; 16 bytes |
| What is typed into a Find the app answers, told at most | every 0.5 s |
| Icon sizes | 11 to 20 px, and 44 px |
| A sleep-screen line, later | 24 bytes |
| Apps in a chain | 3 |
| An intent's data; its answer | 512 bytes each at first; 4 KB once Read is built (RFC 0008) |
| Kinds of intent an app handles; sends | 6; 6 |
| Apps kept warm | 1 |
| A person's own key or tap counts for a Shake, or for a page of Settings | about 10 s |
| A key's window; a live field's echo | 0.5 s; 0.5 s, and a Board's line at each key, one unanswered |
| Nothing drawn after opening an app | 0.7 s |
| An app's answer inside a key's window | 200 ms |
| Updates nobody's key caused | gathered for 1 s, drawn at most every 2 s |
| Waiting; not responding | 3 s; 10 s |
| Open after a start | 10 s |
| Events that cannot be sent, before an app is closed | 3 s |
| Stopping | 3 s (RFC 0008) |
| Crashes in a row before an app is disabled | 3 |
| Connections to the system UI | 8 (RFC 0023): the running apps and the runtime |

### The order of the work

1. **The interface and the first templates:** the `.proto`, the system
   UI serving List, Detail, Confirm, Empty and Busy, the identity rule,
   the fake app drawing templates to images; the manager's two additions
   in the fork.
2. **The life cycle, and Messages:** Menu starts an app, Welcome, Stop,
   resume tokens, the e-paper gathering, the failure rules; Messages'
   inbox and conversations on the device.
3. **Form, Choice, Date, Time, Number;** Phone and Contacts (the Contacts
   service first).
4. **Intents and the chain;** Recent apps.
5. **Notifications on apps' behalf,** widgets from the common store;
   Calendar, Reminders, Clock.
6. **Readout, long text, Month and Day;** Notes, Weather (with
   placeholder data until it has a source), Calculator, Files.
7. **The runtime's path,** when the runtime is built; images and the
   canvas after it.
8. **The headline, the chart, the header's tag, typed measures** and the
   weather icons, first for Weather, which runs on level 5's templates
   before them (Versions, above). Later: scheduled runs for native apps,
   an icon in a widget's record and the sleep-screen line.
9. **The Board, its picture sets and typed line, and a Confirm's
   answers,** first for Chess, a native built-in app; before them,
   background jobs in the library (RFC 0023) and clearing ghosts on
   screens changed in place (RFC 0019).
10. **The parts the mesh's screens need** (RFC 0039), for any app: a
    row's tag and mark, greyed rows, headings, Find that the app answers,
    options that differ by row, the quiet notice, the way a message goes,
    a Detail's note. First for Messages and Phone. Later the status strip
    and the card bubble, with positions.

### Changes to other RFCs

Once this RFC is accepted, a follow-up changes:

- **RFC 0019:** the system UI keeps the stack of apps, and each app its
  own screens; apps give their command letters; a change of language or
  region restarts the device; system screens only through their
  services; the Home chord in the keys table; widgets, glances and
  status icons take their content from the common store, not through
  the interface.
- **RFC 0008:** an intent's or action's data may come in chunks; the
  manifest lists the templates an app shows, the kinds of intent it
  sends, and its glances and status icons beside its widgets; a host
  function gives a widget's, glance's or status icon's record; native
  apps follow this RFC's life cycle.
- **RFC 0006:** the no-restart option and names up to 63 bytes.
- **RFC 0010:** `/var/lib/surfaces`, the common store of widgets,
  glances and status icons, on internal flash.
- **RFC 0009:** Packages hands apps' intents, actions and the owner's
  defaults to the system UI, which dispatches them, not to the runtime;
  removing an app deletes its folder in `/var/lib/surfaces`.
- **RFC 0017:** a change of language or region restarts the device;
  built-in native apps' catalogues live in `/usr/share/locale` under the
  app's id.
- **RFC 0020:** a service may post a notification on an app's behalf, as
  the app's.
- **RFC 0024:** the apps' memory budget as two values, internal memory
  for the running native apps together and external memory for each.
- **RFC 0028:** wake timers registered by apps, with the notification
  Time posts for them, when Time's timers are designed.

This RFC's amendment of 2026-12-22 (headlines, charts, typed measures,
the fetch helper) changed other RFCs at once, in place, not as a
follow-up: RFC 0008, 0015, 0017, 0019, 0023 and 0035, each where its
part belongs; and RFC 0009, where native apps, still with full rights,
ask on the system's permission sheets.

Its second amendment of 2026-12-22 (the Board, picture sets, a Board's
typed line, a Confirm's answers) changed five more at once, in place:
RFC 0008, the manifest's picture sets; RFC 0009, their files in the
package; RFC 0010, the read-only folder of a built-in native app's
files; RFC 0019, clearing ghosts on screens changed in place, and a
Board's keys; RFC 0023, background jobs.

Its third amendment of 2026-12-22 came with the mesh layer
([RFC 0039](0039-mesh.md)): a row's tag, greyed rows, the quiet notice,
the mesh layer posting for mesh data, and sends nobody pressed for. The
other RFCs RFC 0039 changes are named there.

Its amendment of 2026-12-23 (permissions asked with Ask, a headline
replaced in place, a chart in another place's time, pictures that keep
their colours, the Board as built) changed others at once, in place:
RFC 0008, 0009, 0015, 0017, 0019, 0020, 0023, 0027, 0032, 0034, 0035,
0038 and 0039, each where its part belongs.

Its amendment of 2026-12-27 (no choice of links for an app, a Form's
rows, an Editor told as it is typed) came with what building the
simulated radio, the transports and the contacts' nodes settled: RFC
0015, 0019, 0022, 0023, 0027, 0029, 0038 and 0039, in place.

Its amendment of 2026-12-29 (a shake for any app's key, an app's name in
the owner's language) came with what the mesh layer and MeshCore's
provider need before they are built: RFC 0007, 0019, 0023, 0025, 0028,
0029, 0034, 0036, 0038 and 0039, in place.

Its amendment of 2027-01-01 (what the shake's screen says for an app's
key, and when an app may ask for it; the kinds of notifications in the
owner's language) came with the answers to what building the mesh layer
and the shake's screen left open: RFC 0020, 0029, 0034, 0036 and 0039, in
place.

Its second amendment of that day (the parts of a List, a Detail, a
Conversation and an Editor that the mesh's screens need, a Confirm that
Enter does not answer, the first intents) came with the design of the
mesh's screens: RFC 0008, 0017, 0019, 0020, 0029, 0034, 0038 and 0039, in
place.

## Rules it follows

- **Layers** ([RFC 0004](0004-layers.md)): apps are above the system UI,
  so an app calls it and is told by events; the system UI never calls an
  app.
- **One owner:** the system UI owns the screen and every input; apps
  describe, the system UI draws (RFC 0019).
- **Trust** (RFC 0002): native apps are trusted; the system UI's checks
  catch their mistakes, and hold WebAssembly apps.
- **It bends RFC 0019,** and RFC 0017 with it, in three places: the stack of screens becomes a
  stack of apps, each keeping its own screens; command letters are the
  app's, not the system UI's; and a change of language or region
  restarts the device instead of taking effect at once.

## Alternatives

- **The system UI also a client of each app.** Replies from the app, but
  a second connection per app, and the system UI calling up the layers.
- **Shared memory for screens.** Pointless for messages of a few hundred
  bytes; kept for pictures and the canvas.
- **The system UI keeping each app's screens.** Back is immediate,
  without asking the app, but the system UI holds every screen's
  description and the app is not asked about back.
- **One screen per app, no stack.** Simplest, but every back is the app's
  work anyway, and the shape of a screen's history is lost.
- **Back pops at once, unless a screen is marked to ask first.** One
  redraw per back without a round trip, but two rules for back.
- **A held Back going on into the app** beneath a system screen, as built.
  Out of several screens with one press, but the app is left, or drops
  something, by a press that was meant for the screen above it.
- **Enter and E confirming a Confirm that deletes,** as first built.
  Nothing to learn, but one Enter too many deletes a conversation.
- **Only what deletes or cannot be undone kept from Enter,** every other
  Confirm answered by it, as the boards' own rule reads. One key quicker
  there, but the app has to say which Confirm is which, in a field of its
  own, and the owner meets two rules for one sheet.
- **The system UI assigning command letters** from the app's suggestions.
  Never a clash, but the same command's letter could differ between
  menus.
- **One app at a time,** leaving an app stops it: the least memory, but
  every return pays a start. **Keeping every app** that was started: no
  room for it.
- **Apps posting their own notifications** from the background: the
  first apps would all stay loaded.
- **Text without `submitted`,** leaving a field told as Enter is: an app
  cannot tell them apart, and a search runs on Back too.
- **The whole template at every change; or only changes, from the
  first.** Simpler for apps, or less sent; whole screens then changes
  takes both, and the system UI draws only what differs anyway.
- **The system UI translating apps' strings.** Possible, but strings
  with substitutions must be translated before they are filled in.
- **The year alone for every row before New Year,** as built. Right for
  most of a year, but in January it says nothing of last month.
- **An app's name alone at the head of a Polish sentence too.** Shorter,
  but with a plural name, such as Messages' or Reminders', the verb would
  be wrong.
- **An event when the language changes, or restarting only the apps.**
  No restart of the device, but every program, or every app, must handle
  the change correctly, for a change made rarely.
- **Bringing the chain back after the system UI restarts.** The owner
  keeps their place, but Home is simpler and a restart is rare.
- **Back after a circle of apps going to the one that asked last,** the
  contact in the example, and from there Home. It shows first what came
  just before, but the node, where the owner began, is lost.
- **`tel:` and `sms:` links for a contact or a node too.** No new kinds,
  but a link holds a number, and a contact with a node alone has none.
- **An intent's 4 KB from the first.** No limit to lift later, but the
  chunks have to be built before the first kind works, and no kind needs
  them yet.
- **A short list of the card's files,** drawn by each page that wants one.
  No other app to open, but each would look through the card itself, and
  show less of it than Files does.
- **The runtime decoding and re-encoding apps' messages.** Twice the
  work, and fields it does not know are lost.
- **Widgets given through the connection, kept by the system UI.** No
  shared files, but the app or a service must reach the system UI for
  each change, and the system UI must save what it was given.
- **A page of Settings as a kind of intent.** One call fewer, but Settings
  is no app: it has no place in a chain and gives no answer, and no
  intent does anything for the owner by itself.
- **LoRa's pages for apps with `mesh.manage` alone.** No other app could
  lead the owner there, but that guards nothing, since a page changes
  nothing by itself, and an app for the mesh could not help with a
  missing region.
- **A chart on the canvas.** Any drawing, but the canvas waits for shared
  memory (above), and each app would draw its own axes and handle the
  keys. A chart block costs part of one message and no drawing in the
  app; if the canvas comes, a chart may move to it.
- **A headline changed only by a new Show.** Nothing new, but a Show
  closes an open menu and may move the focus: a forecast that arrives
  while the owner chooses would make Enter open the wrong row.
- **Only an offset for a chart's clock.** No name to know, but on the
  days a place changes its clock, the hours after the change would be
  wrong; so a zone's name comes first, and the offset is for when it is
  not known.
- **The system UI writing whose clock a chart is in.** No app could
  forget it, but a zone is named after one large city, and only the app
  knows what its place is called.
- **A headline above a List.** A List's page is fixed at six rows, so a
  block above it would change the size of every page; a Detail scrolls
  items of any height.
- **Every row's options sent with the screen.** Nothing to ask the app
  for, but a List's message is full, and most rows' options are never
  opened.
- **One list of options for the screen and its rows.** Nothing new, but in
  a thread the same letter means the conversation in one and the message
  in the other (I for its details, X to delete it).
- **Letters of any script in a row's tag.** A network could be named in
  its own, but 3 of them may take 12 bytes, in each of twenty rows.
- **A greyed row in half its dots,** on a screen of two colours. Seen at
  once, but hard to read, and the row is there to be read. **Or told by
  the heading over it alone:** nothing to draw, but a row at the top of
  the next page would look like any other. The dotted frame is small, and
  a row without a tag has only the words. The dotted frame is also what a
  disabled control has; the row differs in that the focus stops on it.
- **Find over the loaded rows alone.** Nothing for an app to answer, but
  it finds nothing past the 200th row.
- **Backspace never closing a Find,** as in every other field that is
  typed in. One rule, but who opened the field by mistake would have to
  know a chord to leave it.
- **Every title cut at its end.** One rule fewer, but a long name would
  push out the digits that tell whose it is, and an app cannot cut it
  itself, since it does not know the width.
- **New icons raising the catalogue level.** One number to check, but a
  level would no longer say which templates and blocks there are.
- **A level for each of the parts the mesh's screens need.** An app could
  use the first before the last is built, but the system's own apps come
  with the same firmware and check none, and no other app exists yet.
- **A board game on the Grid.** No new template, but the Grid sends
  each steering key to the app as a move, keeps only the last one made
  meanwhile, and takes a drag for a swipe; a Board's cursor is the
  system UI's, and its taps and drags wait in order, none merged.
- **Picture sets of the system's,** built in as the icons are. Nothing
  for an app to ship, but the system would carry pictures for games it
  does not run; an app ships its own.
- **Every set in the theme's colours,** none kept. One rule, but in a
  dark theme White's pieces look black.
- **A dark board with the sides kept right.** Nothing light on a dark
  screen, but the system would have to know which picture is whose.
- **Back on a Board with a serial of its own,** which the answer names.
  Exact, but an app that sends boards all the time would still be taken
  for hung if it forgot it once.
- **A Board's typed line kept over Home.** Nothing typed again, but the
  text would come back beside a board that may have changed.
- **A set for each screen size,** in place of whole-number scaling.
  Sharper on a screen of another size, but more for an app to draw and
  for its manifest to hold. It can join later without changing apps.
- **A Board's line echoed every 0.5 s,** as other live fields are. No
  message per key, but typing slowly costs two refreshes per key: the
  letter, then the app's candidates 1 to 2 s later.
- **An invitation as a prompt a service raises over any screen,** as
  the permission sheets are. It would reach the owner in any app, but it
  would serve one kind of invitation; an app's sheet with answers
  serves a calendar's invitations too. The invitation comes as a
  notification, which opens the app, on its own sheet.
- **The shake asked for through the mesh layer,** which would say that
  somebody wants an identity, for the system UI to hear. Nothing new for
  apps, but the layer would have to remember a wish and what became of
  it, and no other app could ask.
- **The app writing what the shake's screen says** of its own key. It
  could say more exactly what the key is for, but an app would then write
  on a screen of the system's.
- **A Shake at any time while the app is open,** since Back always leaves
  the screen. One rule fewer, but an app could put the screen up by
  itself.
- **A press that counts for a Shake however long ago it was.** No time to
  measure, but the screen could come minutes after the press, or after a
  call that covered the app.
- **An app kept warm not counted as opened again,** after Back on a
  permission's sheet, but only one that is started again. A short visit
  to another app would not bring the question back, but when it comes
  would depend on what stayed in memory, which the owner cannot see.

## Costs and risks

- **Memory:** a native app's task, its descriptors and about 1 KB each
  way per local socket (4 to 8 KB of internal memory) cannot go to
  external memory. On the current e-paper device, about 44 KB of internal
  memory is free in normal use and 16 KB with Wi-Fi and mobile data up
  (measured 2026-09-26 to 2026-09-28): two apps at once is the most to
  plan for. The budget's
  values are measured before they are set.
- **Back crosses programs** every time; a slow app costs a second partial
  refresh, and a hung one shows "Waiting for *app*…".
- **Returning to a stopped app** pays a start: a task, a connection, the
  first screen; to be measured.
- **Native apps are trusted:** the checks do not stop one written to
  misbehave.
- **Widgets write to internal flash:** each change of a record is a
  file replaced; writers keep to changes of what is shown, and a time
  is formatted by the system UI, not rewritten.
- **The manager's two additions** live in the fork, as every other nxinit
  change does ([RFC 0003](0003-repositories.md)).
- **A Detail with a headline and a chart** comes near a message's limit
  (about 3.9 KB of 4 KB): a block added to the Detail later must fit what
  is left, or take its room from these.
- **The 44 px icons take flash:** about 10 KB for the whole set,
  measured on the built set.
- **A typed measure on an older system UI** shows as an empty value, with
  no sign to the app (Open questions).
- **A zone's name from elsewhere** may be an old one that the phone's
  table does not have: the chart is refused, so an app asks the library
  first, and gives the offset instead.
- **Whole-number scaling** leaves a margin where a square is not a whole
  multiple of a picture's cell.
- **A Board's line sends a message at each key,** and the app answers
  each; one unanswered at a time keeps it bounded.
- **Picture sets make manifests longer:** about 0.1 KB for each set,
  which the system UI reads into memory whole each time it needs one.
- **A List's Show is full:** 17 bytes of a message are left. What a row
  has to say next takes its room from what it says now, or a page asks
  for fewer rows.
- **Options that differ by row** wait for the app. One that is slow costs
  a second redraw, and the owner sees nothing for a moment after the key:
  an app keeps in memory what they need.
- **Sends armed by hand** go out while nobody presses a key: each is
  shown and stopped where it was armed, and an exchange is bounded by
  the app's hourly cap.
- **Reasons as lists make them longer too:** about 0.13 KB for each
  permission with 3 of them, and up to 0.5 KB for the internet's 8 hosts.
  The longest a manifest can be is 2.7 KB, measured on the built format;
  the longest of today's apps is under 0.3 KB.

## Open questions

- **The memory budget's values** for native apps: measured on the device,
  then decided.
- **How an app tells that the system UI formats typed measures:** by the
  rule, a new member of a value raises no level, and an older system UI
  draws the value empty. Options: they come with the headline's level,
  which the app checks; a number of their own in Welcome, as the icons
  have; or the rule stands, and an app that cannot tell sends text.
