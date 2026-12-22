# WebApps

Small, self-contained utilities, each a single HTML file with no server, no build step and no network access.
Open a file in a browser, or better, run it as its own app window in Microsoft Edge (see [Running as an app window](#running-as-an-app-window)).

| File | What it is |
|---|---|
| `railwayclock.html` | Analog railway-station clock with 14 clock faces, a tear-off calendar / month view with calendar weeks, light and dark themes |
| `tasks.html` | To-do list with dates, colours, drag-and-drop ordering, a completed section, undo, and JSON export/import |
| `scratchpad.html` | Plain-text scratchpad with coloured tabs for scribbling and copy/paste, autosaved |
| `e.html` | The *e* expression evaluator (0.02718281) as a window: input line, result line and history, with the same syntax, functions and output as the command-line tool |
| `whatmask.html` | IPv4 and IPv6 subnet calculator in the spirit of *whatmask*: masks in any notation, network ranges, address type, bit view |
| `spellme.html` | Spells text with spelling alphabets (NATO/ICAO, German, French, Italian, Spanish) for reading out loud, in the spirit of *natospell* |
| `natori.html` | The phase of the moon, drawn, with the next phases, and the ASCII moon of `natori.c`, the IOCCC 2000 entry it is named after |
| `whiteboard.html` | Whiteboard for quick sketches and small network diagrams on a grid: boxes, network shapes, connectors that follow the shapes, text and freehand; copy as PNG to paste into Teams or Webex, save as SVG or JSON |

All apps keep their settings and data in the browser's `localStorage`, remember their window size and position, and have their own taskbar icon.

---

## railwayclock.html

An analog clock in the style of station clocks from different countries, with a calendar beside it.

### Features

- **14 clock faces** with their own bezel, markers, numerals, hands and second-hand behaviour:
  Swiss · SBB (stop-to-go second hand), Deutsche Bahn, British Rail, Japanese station, New York · Grand Central,
  French station, Danish · Jacobsen "Station", Czech · Pragotron, Soviet station, London · Waterloo,
  American · Simplex, Dutch station · NS, Austrian station · ÖBB, Italian station · FS.
  The second hand ticks, sweeps or stops-and-goes depending on the face.
  The two opal-glass faces (Grand Central, Waterloo) glow in dark mode.
- **Calendar card** with two views, both the same size so switching does not shift anything:
  - *Day*: month, large day number and weekday.
  - *Month*: Monday-first month grid with ISO 8601 calendar weeks (German *KW*), today highlighted, Sundays in red.
- **Theme**: follow system, light or dark (one button cycles through them).
  In *follow system* mode it switches live when the operating system changes theme.
- **Taskbar icon**: a small analog clock that shows the current time, updated every minute (also while minimised).
- **Window**: on first start in an app window it sizes itself to wrap the content with a 12 px margin;
  afterwards it reopens at the size and position you left it.
- **Scaling**: the content shrinks with the window and is capped at ¼ of the screen width and ⅓ of the screen height.
  Tall, narrow windows switch to a stacked layout.
- Month and weekday names follow the browser language. Calendar weeks always use the ISO rule.

### Controls

| Action | Mouse | Key |
|---|---|---|
| Next clock face | cycle button (↻) or a dot | `C` or `→` |
| Previous clock face | a dot | `←` |
| Theme: system → light → dark | half-circle / sun / moon button | `T` |
| Day ↔ month view | calendar button or click the calendar card | `M` |

### Stored settings (`localStorage`)

| Key | Content |
|---|---|
| `railwayclock-app.v1.prefs` | settings (JSON): `face` (index of the selected clock face), `theme` (`auto`, `light` or `dark`), `cal` (`day` or `month`) |
| `railwayclock-app.v1.window` | window size and position (JSON) |

Theme and calendar view changes made in one window are picked up by other open windows of the same file.
The clock face stays per window; a newly opened window starts with the face chosen last.

---

## tasks.html

A quick to-do list that opens straight into typing.

### Features

- **Add** a task by typing and pressing `Enter`. `Shift`+`Enter` adds a new line: the first line is the title, further lines become notes.
  Links (`http://…`, `https://…`) become clickable.
- **Dates** with a small picker: *Due*, *Start* or *On*, quick choices (Today, Tomorrow, Weekend, Next week) or any date.
  Chips show relative dates ("today", "tomorrow", weekday names); overdue *Due* tasks are shown in red.
  Relative dates refresh when the day changes.
- **Colours**: mark a task with red, orange, yellow, green, blue or purple from the palette button (in the input field, or on a task when you hover it).
  A coloured task gets a softly tinted card with a matching border and check circle. The first swatch (dashed) removes the colour.
- **Order**: *Manual* (drag the grip ⋮⋮ to rearrange) or *By date* (undated tasks last). The button in the header switches between them.
- **Edit** with the pencil button or a double-click; `Enter` saves, `Esc` cancels. Emptying the text deletes the task.
- **Complete** with the round check button. Completed tasks go to a collapsible *Completed* section that can be cleared.
- **Undo** for delete and *Clear completed* (toast button or `Ctrl`+`Z`). Tasks added in the meantime are kept.
- **Export / import** all tasks as JSON from the ⋯ menu. Import adds tasks that are not already present (matched by id).
- **Theme**: follow system, light or dark.
- **Header** shows today's date, the number of open tasks, tasks due today and overdue tasks; the window title shows the open count.
- **Window** remembers its size and position (default 480 × 760).

### Keyboard

| Key | Action |
|---|---|
| `/` or `N` | jump to the input field |
| `Enter` / `Shift`+`Enter` | add task / new line |
| `Esc` | close the date or colour picker or the menu, leave the input field, cancel editing |
| `Ctrl`+`Z` | undo the last delete / clear |

### Stored data (`localStorage`)

| Key | Content |
|---|---|
| `tasks-app.v1.tasks` | the tasks (JSON array; each with text, done, date, date kind, colour) |
| `tasks-app.v1.prefs` | theme, sort mode, whether *Completed* is expanded |
| `tasks-app.v1.window` | window size and position (JSON) |

Data stays in this browser profile only. Use **Export** for backups or to move tasks to another machine.

---

## scratchpad.html

A plain-text scratchpad with tabs, for jotting things down and moving text in and out by copy and paste.

### Features

- **Tabs**: `+` (or `Alt`+`N`, or double-click the empty tab strip) opens a new tab next to the current one.
  A tab without a name shows its first line in italics; double-click a tab to give it a name (empty name = back to first line).
  Drag tabs to reorder them. Close with ×, middle-click or `Alt`+`W`; closing a tab that has text can be undone.
- **Colours**: the same six colours as tasks.html. Right-click a tab, or use the colour button in the status bar.
  A coloured tab gets a coloured top edge, and its page and status bar a soft tint.
- **Plain text** only, so whatever you paste in comes out again without formatting.
  Each tab keeps its own undo history (`Ctrl`+`Z`), cursor and scroll position.
- **Status bar**: *Copy all*, *Paste* at the cursor, *Clear* (undoable), and line / word / character counts (plus selection size).
- `Tab` inserts a tab character; with several lines selected, `Tab` / `Shift`+`Tab` indents / outdents them.
- **Autosave** a moment after you stop typing, and when the window is hidden or closed.
- ⋯ menu: monospace font, line wrapping, *Save tab as .txt* (Windows line endings), export / import all tabs as JSON.
- Drop a text file onto the page to open it in a new tab.
- Several windows of the file stay in sync; if the same tab is open in both, the text typed last is kept.
- The status bar shows *NOT SAVED* when the browser storage is full or unavailable.
- **Theme**: follow system, light or dark. **Window** remembers its size and position (default 720 × 640).

### Keyboard

| Key | Action |
|---|---|
| `Alt`+`N` | new tab |
| `Alt`+`W` | close tab |
| `Alt`+`1` … `Alt`+`8` / `Alt`+`9` | go to tab 1–8 / last tab |
| `Alt`+`PgDn` / `Alt`+`PgUp` | next / previous tab |
| `Ctrl`+`Shift`+`C` | copy the whole tab |
| `Ctrl`+`S` | save now (it autosaves anyway) |
| `Esc` | close the colour picker or menu |

On the Mac, `Alt` is the Option key.

### Stored data (`localStorage`)

| Key | Content |
|---|---|
| `scratchpad-app.v1.tabs` | the tabs (JSON: title, colour, text, cursor and scroll position) and which tab is active |
| `scratchpad-app.v1.prefs` | theme, monospace, line wrapping |
| `scratchpad-app.v1.window` | window size and position (JSON) |

`localStorage` holds roughly 5 MB per browser profile, shared by all `file://` pages, which is plenty for text
but not for pasting in whole books. Use **Export** for backups.

---

## e.html

The *e* command-line expression evaluator, version 0.02718281, as a window with an input line, a result line and a history.

### Features

- **Same engine as the command-line tool**: a JavaScript port of `e.c` 0.02718281 with the same grammar, operators,
  functions, constants, size suffixes, error messages and output format
  (15 significant digits, whole numbers up to 2^64 in full, scientific notation for very large and very small results).
  It passes all 746 checks of the tool's unit tests (`test_e.c`). The man page `e.1` describes the language.
- **Result as you type**: the result line under the input shows the value (or the values of several `;`-separated statements) while you type.
  `Enter` keeps the line in the history and clears the input.
  An error shows e's message; on `Enter` the input turns red and the column of the error is marked under the character.
- **Command-line options** work at the start of a line, exactly as on the command line:
  `-x -b -o` (hex, binary, octal), `-s` (scientific), `-p N` (decimal places), `-g[C]` (group digits), `-d` (degrees),
  `-t` (shows the exit status), and `-h` (opens the help). Example: `-x and(0xdeadbeef,0xffff)`, `-p2 59.90/1.19`.
- **Option buttons** below the title set the same options for every line:
  *Dec / Hex / Bin / Oct*, *Deg*, *Sci*, digit grouping (*1,000*), and decimal places (`−` *auto dp* `+`; click the label to switch between *auto* and 2).
  Options at the start of a line override the buttons for that line.
- **Variables and `ans`** are kept between lines (on the command line they last for one run).
  Variables appear as chips above the input: click one to insert its name, × to remove it (undoable).
  `ans` is the last result kept in the history.
- **History** of the last 500 lines, newest at the bottom:
  click a line to edit it again, click a result to copy it, `↑` / `↓` to step through earlier lines.
- **Help** (`?` button or `F1`): operators, numbers, constants, line options and all 49 functions,
  each with a worked example whose result is computed by the engine.
  Click a function name to insert `name(`, or its example to try it.
- ⋯ menu: *Copy last result*, *Save history as text…* (each line as `e '…'` followed by its result),
  *Clear variables* and *Clear history* (both undoable).
- Typing anywhere in the window goes to the input line.
- **Theme**: follow system, light or dark. **Window** remembers its size and position (default 520 × 680).

Differences from the C build in the last digit: the browser's `sin`, `cbrt`, `atan` and so on can differ from the C library in
the last bit, which occasionally shows in the 15th digit, as it also does between glibc and macOS.
The gamma function (non-integer `!`, `gamma`, `ncr` and `npr` of non-integers) is computed in 192-bit arithmetic and correctly rounded,
and whole-number factorials are exact before rounding, so these can differ from (and be more accurate than) a C build whose `tgamma` is not correctly rounded.

### Keyboard

| Key | Action |
|---|---|
| `Enter` | keep the line in the history |
| `↑` / `↓` | earlier / later lines from the history |
| `Esc` | clear the input; close the help or menu |
| `F1` | open / close the help |
| `Ctrl`+`Z` | undo removing a variable or clearing (outside the input line) |

### Stored data (`localStorage`)

| Key | Content |
|---|---|
| `e-app.v1.history` | the history (JSON: expression, line options, results, warning, time), at most 500 lines |
| `e-app.v1.state` | variables and `ans` |
| `e-app.v1.prefs` | theme, output base, degrees, scientific, decimal places, digit grouping |
| `e-app.v1.window` | window size and position (JSON) |

---

## whatmask.html

An IPv4 and IPv6 subnet calculator in the spirit of the *whatmask* command-line tool.
The result updates as you type.

### Input

| Input | Shows |
|---|---|
| `24`, `/24` | IPv4 mask equivalents (0 to 32) |
| `255.255.240.0` | IPv4 mask equivalents (netmask) |
| `0xfffff000` | IPv4 mask equivalents (hex netmask) |
| `0.0.15.255` | IPv4 mask equivalents (wildcard bits) |
| `192.168.1.10/24`, `192.168.1.10 255.255.255.0`, `192.168.1.10/0.0.0.255` | IPv4 network information; the mask may be in any of the notations above |
| `192.168.1.10` | IPv4 network information as a single host (/32) |
| `/64`, `48` (33 to 128) | IPv6 prefix length |
| `2001:db8::1/64`, `[2001:db8::]/48`, `fe80::1%eth0`, `::ffff:192.168.1.1/120` | IPv6 network information; without a prefix it is shown as /128 |

The input field is blue while the input is not (yet) understood, and turns green as soon as it is.
A green label then says what was recognised, for example *IPv4 · mask as wildcard bits*.
`0.0.0.0` and `255.255.255.255` are read as netmasks (/0 and /32).

### Results

- **IPv4 mask**: CIDR, netmask, netmask in hex, wildcard bits, mask in binary, usable and total addresses.
- **IPv4 network**: the whatmask fields in whatmask's order (IP entered, CIDR, netmask, netmask in hex, wildcard bits,
  network and broadcast address, usable addresses, first and last usable address), then the address type
  (private RFC 1918, loopback, link-local, CGNAT, documentation, multicast …), the historic class,
  and the IP and mask in binary with the network part coloured.
  A /31 has 2 usable addresses (point-to-point, RFC 3021) and no broadcast address; a /32 is a single host.
- **IPv6 prefix length**: prefix mask, number of addresses and number of /64 subnets.
- **IPv6 network**: the address in short (RFC 5952) and expanded form, prefix length and mask, network, first and last address,
  number of addresses and of /64 subnets, address type (global unicast, ULA, link-local, multicast, documentation,
  IPv4-mapped with the embedded IPv4 address …), and all 128 bits in four lines with the network part coloured.
- Click any value to copy it. ⋯ *Copy as text* copies the result as a whatmask-style text block.
- **Recent**: `Enter` keeps the current input in a list of the last 8, shown as chips under the input.
- **Prefix reference card** (table button or `F1`): all IPv4 prefixes with netmask, wildcard and usable addresses,
  and common IPv6 prefix lengths with their typical use. Click a row to apply that prefix to the address you typed.
- The last input is restored when the window is reopened.
- **Theme**: follow system, light or dark. **Window** remembers its size and position (default 560 × 760).

### Keyboard

| Key | Action |
|---|---|
| `Enter` | keep the input in the recent list |
| `Esc` | clear the input; close the reference card or menu |
| `F1` | open / close the prefix reference card |

### Stored data (`localStorage`)

| Key | Content |
|---|---|
| `whatmask-app.v1.recent` | the last 8 inputs kept with `Enter` |
| `whatmask-app.v1.input` | the current input |
| `whatmask-app.v1.prefs` | theme, last tab of the reference card |
| `whatmask-app.v1.window` | window size and position (JSON) |

---

## spellme.html

Spells text with spelling alphabets, for reading it out loud to someone, for example a name, a licence key or a password.
It works like the *natospell* script (one line per alphabet), with more languages. The result updates as you type.

### Features

- **Languages**: NATO (English) is always shown. German is on by default; German, French, Italian and Spanish can be
  added or removed with the coloured buttons (EN blue, DE yellow, FR violet, IT green, ES red).
- **Word lists**:

  | Button | Word list |
  |---|---|
  | EN | ICAO / NATO radiotelephony alphabet: Alfa, Bravo, Charlie … Juliett … X-ray … Zulu |
  | DE | DIN 5009:1983: Anton, Berta, Cäsar … with Ä Ärger, Ö Ökonom, Ü Übermut, ß Eszett, Ch Charlotte, Sch Schule |
  | FR | French telephone alphabet: Anatole, Berthe, Célestin … with É Émile |
  | IT | Italian telephone alphabet, mostly city names: Ancona, Bologna, Como … |
  | ES | Spanish spelling alphabet: Antonio, Barcelona, Carmen … with Ñ Ñoño |

  Only the German list is an official standard. The French, Italian and Spanish lists are the ones in common use;
  sources differ for a few letters (e.g. Italian P: Palermo or Padova), and the most common choice is used.
  Spanish spells "ch" and "ll" as two letters, as Spanish spelling has done since 2010.
- **Characters without a word** (digits, punctuation, and letters a list has no word for, such as Ä in English) are passed
  through unchanged, in the same colour as the words, as natospell does.
- **Match case** (on by default): a lower-case letter gives a lower-case word, a capital a CAPITAL word (`h` → `hotel`, `H` → `HOTEL`),
  so upper and lower case can be told apart when reading out a password. Off: the words are shown as written in the list.
- **Letter by letter** (off by default): one cell per character with its word in each language, for reading out slowly.
  *Ch* and *Sch* in German are one cell.
- **Ch and Sch with *Match case***: one word can only show one case, so *Charlotte* and *Schule* are used for `ch`, `CH`, `sch` and `SCH`;
  mixed case is spelled letter by letter (`Ch` → `CÄSAR heinrich`).
- **Spaces** are shown as ␣ (tabs as ⇥), as they count in a password. This differs from natospell, which drops them.
- **Reference card** (table button or `F1`): the full table of the languages that are switched on, like the *natocode* table.
- **Privacy**: nothing you type is saved. The text is gone when the window closes.
  An optional recent list (⋯ menu, *Keep a recent list*, off by default) keeps texts you confirm with `Enter`;
  switching it off deletes them, and *Clear recent* empties it.
- There is deliberately no copy function: the page is for reading out, not for pasting the spelled form somewhere.
- **Theme**: follow system, light or dark. **Window** remembers its size and position (default 660 × 640).

### Keyboard

| Key | Action |
|---|---|
| `Enter` | keep the text in the recent list (only when the recent list is switched on) |
| `Esc` | clear the input; close the reference card or menu |
| `F1` | open / close the reference card |

### Stored data (`localStorage`)

| Key | Content |
|---|---|
| `spellme-app.v1.prefs` | theme, languages switched on, match case, letter by letter, whether the recent list is on |
| `spellme-app.v1.recent` | the last 8 texts kept with `Enter`, only while the recent list is switched on |
| `spellme-app.v1.window` | window size and position (JSON) |

---

## natori.html

The phase of the moon, a small toy named after and in tribute to `natori.c`,
the winning entry *Best small program* of the 15th International Obfuscated C Code Contest (IOCCC 2000) by NATORI Shin,
which prints the current phase of the moon as ASCII art.

### Features

- **Moon**: the moon of the current moment, drawn on a night sky, with the phase name (new moon, waxing crescent, first quarter …),
  how much of the disc is lit, waxing or waning, and the age since the last new moon.
- **natori.c view**: the switch at the top right shows the picture `natori.c` prints, calculated with its own formula and
  identical to the C program's output character for character (checked against the compiled program at 2000 different times).
  Being natori's simpler formula, it can differ slightly from the drawn moon.
- **Next phases**: next new moon, first quarter, full moon and last quarter with local date, time and countdown.
  Click one to show the moon at that moment.
  The calculation uses the main periodic terms for the sun and moon from Jean Meeus, *Astronomical Algorithms*;
  phase times are within 2 minutes of the *ephem* library from 1990 to 2060.
- **Other days**: `←` / `→` step a day back or forward, *Now* returns to the present.
- **Taskbar icon**: shows the moon's current phase and updates while the window is open.
- ⋯ menu: northern or southern hemisphere view (mirrors the drawn moon; the natori.c picture keeps its original northern view).
- No location is used: the phase is the same everywhere; rise and set times and whether the moon is above the horizon are not shown.
- **Theme**: follow system, light or dark. **Window** remembers its size and position (default 520 × 800).

### Keyboard

| Key | Action |
|---|---|
| `←` / `→` | previous / next day |
| `T` or `Home` | back to now |
| `A` | switch between the drawn moon and the natori.c picture |
| `M` | drawn moon |

### Stored settings (`localStorage`)

| Key | Content |
|---|---|
| `natori-app.v1.prefs` | theme, view (moon or natori.c), hemisphere |
| `natori-app.v1.window` | window size and position (JSON) |

---

## whiteboard.html

A whiteboard for quick sketches, mainly small network and topology diagrams, made to be pasted into Teams or Webex
instead of using their own whiteboards. It is meant for a quick drawing, not as a replacement for Visio.
A drawing is kept as a list of shapes, not as a picture, so a typical sketch takes only a few KB.

### Tools

| Tool | Key | Use |
|---|---|---|
| Select | `V` | click to select, drag to move, `Shift`+click to add, drag on empty space to select an area, double-click to write |
| Pan | `H` | drag the board; also `Space`+drag or the middle mouse button |
| Pen | `P` | freehand drawing |
| Line / Arrow | `L` / `A` | drag from one shape to another to connect them; `Shift` for 45° steps |
| Rectangle / Ellipse | `R` / `O` | drag to draw, click for a default size; `Shift` for a square or circle |
| Network shape | `N` | click to place, then type its name; drag to set the size |
| Text | `T` | click to write; click text or a shape to edit its text |
| Eraser | `E` | click or drag across things to remove them |
| Grid | `G` | grid and snapping on or off |

### Features

- **Grid and snapping**: grid of 10, 20 or 40, drawn as lines or dots (⋯ menu). Hold `Alt` while dragging to place something off the grid.
  The grid is never exported.
- **Connectors**: a line or arrow drawn from one shape to another stays attached when the shapes are moved.
  It stops at the visible outline of the shape (round shapes are treated as round), and below a network shape's name when it leaves downwards.
  Lines are straight or at right angles (*elbow*), with arrow heads at no end, one end or both, solid, dashed or dotted.
  Double-click a line to give it a label, for example a subnet. Dragging a line away from its shapes detaches it.
- **Network shapes**: router, switch, firewall, server, PC, cloud / internet, database and wireless AP, with the name below.
  They always keep their proportions: only the corner handles resize them.
- **Boxes and ellipses** with text inside. A box label can sit in a corner, in the middle of a side or in the centre (3 × 3 picker in the panel).
  A box drawn around existing items goes behind them, so it works as a zone or group frame;
  clicks inside an empty box still reach the items in it.
- **Style panel** on the left: 8 colours (*ink* is black on the light theme and white on the dark one), 3 stroke widths,
  solid / dashed / dotted lines, fill none / light / solid (fills are opaque, so a filled shape hides what is behind it),
  4 fonts (Sans, Serif, Mono, Hand) in 4 sizes, corners, label position, arrow heads, line route, network shape.
  With items selected it changes them; with a drawing tool active it sets the style of the next item.
- **Editing**: move, resize, copy / cut / paste (also between windows of the page), duplicate, bring to front / send to back, delete,
  undo and redo. Pasting plain text puts it on the board as a text block; pictures cannot be pasted.
- **Boards**: several boards, switched from the menu at the top left; new, rename, delete (undoable).
- **Several windows** can have the same board open: changes from both are kept. If both change the same item, the last one saved wins.
- **Export** (the whole board, or only the selected items) from the share button:
  - *Copy as PNG* (`Ctrl`+`Shift`+`C`) and *Save as PNG*, with a white, dark or transparent background at 1×, 2× or 3×.
  - *Copy as SVG* and *Save as SVG* (`Ctrl`+`S`). A saved SVG contains the drawing itself and can be opened here again and edited.
  - *Save as JSON*: the shapes, one per line, easy to read or to generate with a script.
  - *As text*: the drawing redrawn with box-drawing characters or plain ASCII, to copy or save as .txt.
    Each grid square of 20 becomes 2 characters wide and 1 line high, so drawings on the 20 grid come out best.
    Network shapes become boxes with their name; filled boxes hide what is behind them.
    The preview uses the first installed monospace font whose line characters are as wide as its letters
    (some copies of Consolas, such as the one Microsoft Office installs on the Mac, lack them).
- **Open** (`Ctrl`+`O` or drop the file on the window): an SVG or JSON file saved here opens as a new board.
  SVG files from other programs contain no drawing data and are refused.
- **Zoom** with `Ctrl`+wheel, scroll with the wheel. The view of each board is remembered.
- **Theme**: follow system, light or dark. **Window** remembers its size and position (default 1100 × 760).

### Keyboard

| Key | Action |
|---|---|
| `V` `H` `P` `L` `A` `R` `O` `N` `T` `E` | tools (see above) |
| `G` | grid and snapping on / off |
| `Enter` / `Esc` | finish text (`Shift`+`Enter` for a new line); `Enter` on a selected item edits its text |
| `Esc` | clear the selection, then back to the Select tool |
| `Del` | delete the selection |
| arrow keys / `Shift`+arrow keys | move the selection by one / five grid steps |
| `[` / `]` | send to back / bring to front |
| `Ctrl`+`Z` / `Ctrl`+`Y` | undo / redo |
| `Ctrl`+`C` / `X` / `V`, `Ctrl`+`D` | copy / cut / paste, duplicate |
| `Ctrl`+`A` | select all |
| `Ctrl`+`Shift`+`C` | copy as PNG |
| `Ctrl`+`S` / `Ctrl`+`O` | save as SVG / open |
| `Ctrl`+`0` / `Shift`+`1` / `Ctrl`+`+` `−` | zoom 100 % / fit the drawing / zoom in and out |
| `F1` | keyboard shortcuts |

### Stored data (`localStorage`)

| Key | Content |
|---|---|
| `whiteboard-app.v1.boards` | the boards (JSON: name, shapes, view position and zoom) and which board is open |
| `whiteboard-app.v1.prefs` | theme, grid, export settings, the style for new items |
| `whiteboard-app.v1.window` | window size and position (JSON) |

The ⋯ menu shows how many boards and items are stored and how much space they take. Save boards as SVG or JSON for backups.

---

## Running as an app window

All files are meant to run in an Edge window without address bar and tabs, which gives each its own taskbar entry and icon.

**Windows** (shortcut target or PowerShell):

```powershell
& "${env:ProgramFiles(x86)}\Microsoft\Edge\Application\msedge.exe" --app="file:///C:/Tools/WebApps/railwayclock.html"
& "${env:ProgramFiles(x86)}\Microsoft\Edge\Application\msedge.exe" --app="file:///C:/Tools/WebApps/tasks.html"
& "${env:ProgramFiles(x86)}\Microsoft\Edge\Application\msedge.exe" --app="file:///C:/Tools/WebApps/scratchpad.html"
& "${env:ProgramFiles(x86)}\Microsoft\Edge\Application\msedge.exe" --app="file:///C:/Tools/WebApps/e.html"
& "${env:ProgramFiles(x86)}\Microsoft\Edge\Application\msedge.exe" --app="file:///C:/Tools/WebApps/whatmask.html"
& "${env:ProgramFiles(x86)}\Microsoft\Edge\Application\msedge.exe" --app="file:///C:/Tools/WebApps/spellme.html"
& "${env:ProgramFiles(x86)}\Microsoft\Edge\Application\msedge.exe" --app="file:///C:/Tools/WebApps/natori.html"
& "${env:ProgramFiles(x86)}\Microsoft\Edge\Application\msedge.exe" --app="file:///C:/Tools/WebApps/whiteboard.html"
```

**macOS**:

```sh
open -na "Microsoft Edge" --args --app="file://$HOME/WebApps/railwayclock.html"
open -na "Microsoft Edge" --args --app="file://$HOME/WebApps/tasks.html"
open -na "Microsoft Edge" --args --app="file://$HOME/WebApps/scratchpad.html"
open -na "Microsoft Edge" --args --app="file://$HOME/WebApps/e.html"
open -na "Microsoft Edge" --args --app="file://$HOME/WebApps/whatmask.html"
open -na "Microsoft Edge" --args --app="file://$HOME/WebApps/spellme.html"
open -na "Microsoft Edge" --args --app="file://$HOME/WebApps/natori.html"
open -na "Microsoft Edge" --args --app="file://$HOME/WebApps/whiteboard.html"
```

On macOS, keep the files in a folder that is not protected by the system, such as `~/WebApps`.
Desktop, Documents and Downloads are protected: launched this way, Edge shows *Access to the file was denied* (`ERR_ACCESS_DENIED`)
unless it has been given access under System Settings → Privacy & Security → Files and Folders → Microsoft Edge.
Write spaces in the path as `%20`. On macOS the app window appears under Edge's Dock icon rather than with an icon of its own.

Adjust the paths to where you keep the files. `--window-size` is often ignored for app windows, which is why the pages restore their size themselves.
Resizing and moving only work in an app or popup window; in a normal tab the pages leave the window alone.

Notes:

- Pages opened from `file://` share one `localStorage` per browser profile, so all keys are prefixed per app: `<app>-app.v1.<name>` (`railwayclock-app.v1.*`, `tasks-app.v1.*`, `scratchpad-app.v1.*`, `e-app.v1.*`, `whatmask-app.v1.*`, `spellme-app.v1.*`, `natori-app.v1.*`, `whiteboard-app.v1.*`).
- Each file carries a content security policy that stops the page from loading or sending anything over the network. Links you click still open normally.
- Clearing site data or browsing data for local files in Edge also deletes the tasks, the scratchpad tabs, the e history and variables, and the whiteboard boards. Export or save them first.

---

## Licence

The apps in this repository are licensed under the **GNU General Public License, version 2** (GPL-2); the full text is in [`LICENSE`](LICENSE).
The embedded Inter font in `railwayclock.html` keeps its own licence, the SIL Open Font License 1.1 (see below).

---

## Third-party material

### Font: Inter

`railwayclock.html` embeds a subset of the **Inter** typeface (variable weight axis 100–900, Latin characters only)
as a base64 WOFF2 font under the name "RC Inter", so that text looks and measures the same on every machine.
`tasks.html`, `scratchpad.html`, `e.html`, `whatmask.html`, `spellme.html`, `natori.html` and `whiteboard.html` use the system fonts (Segoe UI and Cascadia Mono on Windows,
the system font and SF Mono on macOS) and embed no font. The whiteboard's Serif and Hand fonts are Georgia and Segoe Print (on macOS, Bradley Hand or Chalkboard SE),
also taken from the system.

- Copyright 2016 The Inter Project Authors (https://github.com/rsms/inter)
- Licensed under the **SIL Open Font License, Version 1.1** (full text in the appendix below)
- Source used: npm package `@fontsource-variable/inter`, file `inter-latin-wght-normal.woff2`,
  subset with fontTools to Basic Latin, Latin-1 and a few punctuation characters (– — ‘ ’ “ ” „ • … ·).
- Inter declares no Reserved Font Name, so the modified (subset) copy may keep or change its name.
  The font is not sold on its own; it is bundled with the page as the license allows.

### e (expression evaluator)

`e.html` contains a JavaScript port of `e.c` 0.02718281. *e* was written by Apostolos Dimitromanolakis (version 0.02718, 2001)
and released under the **GNU General Public License, version 2**; later versions were changed by the current maintainer (2018),
Google Gemini (2026-09-22) and Claude (2026-11-16). As a derived work, the port in `e.html` is under the same license, GPL-2.
The license text is in the file [`LICENSE`](LICENSE) in this repository.

### whatmask

`whatmask.html` is modelled on the *whatmask* command-line tool by Joe Laffey (C, GPL) and its Ruby rewrite (gem `whatmask`):
the accepted mask notations, the field names and their order follow whatmask's output.
No code was taken from either; the calculations were written from scratch for this page.

### natospell and the spelling alphabets

`spellme.html` is modelled on the *natospell* Perl script (provided by Bertold Bez), which prints a string spelled in the
NATO and the German alphabet, and on its companion table *natocode*. The output format, the case rule and passing through
other characters follow natospell. No code was taken from it; the page was written from scratch.
The word lists are those of ICAO Annex 10 (NATO / ICAO), DIN 5009:1983 (German), and the French, Italian and Spanish
telephone alphabets in common use.

### natori.c (IOCCC 2000)

`natori.html` is named after and inspired by **natori.c** by NATORI Shin (Japan), winner of *Best small program* in the
15th International Obfuscated C Code Contest, 2000 (https://www.ioccc.org/2000/natori/).
The page reproduces the picture natori.c prints by applying the same formula (the length of a lunar month, 2551443 s,
a new moon in January 1970 as the starting point, and a 23 × 43 character grid); the C source itself is not included.
The drawn moon and the phase times are calculated separately, after Jean Meeus, *Astronomical Algorithms*.

### Whiteboard shapes

`whiteboard.html` takes its way of working (a snapping grid, boxes, right-angled connectors, text anywhere) from
text-diagram editors such as *ASCIIFlow* (https://asciiflow.com), but draws real graphics; no code was taken from it.
The network shapes (router, switch, firewall, server, PC, cloud, database, wireless AP) are generic symbols drawn from scratch
in SVG by the page's own code; they are not copied from any vendor's icon set.

### Clock-face designs and names

The clock faces are drawn from scratch in SVG by the page's own code. No images, logos or artwork were copied.
They are free interpretations of the general style of station clocks; they are not exact reproductions,
and some details (colours, proportions, hand shapes) are invented.

The names shown for the faces only describe which style a face is modelled on. Names such as SBB, Deutsche Bahn,
British Rail, NS, ÖBB, FS, Grand Central, Waterloo, Pragotron, Simplex and Arne Jacobsen / "Station"
belong to their respective owners, and some of the original clock designs are protected by trademark,
design or copyright (for example the SBB station clock by Hans Hilfiker, and Arne Jacobsen's "Station" clock face, now produced under licence by Rosendahl).
This project is not affiliated with, endorsed by or licensed by any of them.

The licence of the apps (GPL-2, see [Licence](#licence)) covers the code only. It grants no rights to these names or to the original clock designs.

---

## Appendix: SIL Open Font License 1.1 (Inter)

```
Copyright 2016 The Inter Project Authors (https://github.com/rsms/inter) Inter-Italic[opsz,wght].ttf: Copyright 2016 The Inter Project Authors (https://github.com/rsms/inter)

This Font Software is licensed under the SIL Open Font License, Version 1.1.
This license is copied below, and is also available with a FAQ at:
http://scripts.sil.org/OFL


-----------------------------------------------------------
SIL OPEN FONT LICENSE Version 1.1 - 26 February 2007
-----------------------------------------------------------

PREAMBLE
The goals of the Open Font License (OFL) are to stimulate worldwide
development of collaborative font projects, to support the font creation
efforts of academic and linguistic communities, and to provide a free and
open framework in which fonts may be shared and improved in partnership
with others.

The OFL allows the licensed fonts to be used, studied, modified and
redistributed freely as long as they are not sold by themselves. The
fonts, including any derivative works, can be bundled, embedded,
redistributed and/or sold with any software provided that any reserved
names are not used by derivative works. The fonts and derivatives,
however, cannot be released under any other type of license. The
requirement for fonts to remain under this license does not apply
to any document created using the fonts or their derivatives.

DEFINITIONS
"Font Software" refers to the set of files released by the Copyright
Holder(s) under this license and clearly marked as such. This may
include source files, build scripts and documentation.

"Reserved Font Name" refers to any names specified as such after the
copyright statement(s).

"Original Version" refers to the collection of Font Software components as
distributed by the Copyright Holder(s).

"Modified Version" refers to any derivative made by adding to, deleting,
or substituting -- in part or in whole -- any of the components of the
Original Version, by changing formats or by porting the Font Software to a
new environment.

"Author" refers to any designer, engineer, programmer, technical
writer or other person who contributed to the Font Software.

PERMISSION & CONDITIONS
Permission is hereby granted, free of charge, to any person obtaining
a copy of the Font Software, to use, study, copy, merge, embed, modify,
redistribute, and sell modified and unmodified copies of the Font
Software, subject to the following conditions:

1) Neither the Font Software nor any of its individual components,
in Original or Modified Versions, may be sold by itself.

2) Original or Modified Versions of the Font Software may be bundled,
redistributed and/or sold with any software, provided that each copy
contains the above copyright notice and this license. These can be
included either as stand-alone text files, human-readable headers or
in the appropriate machine-readable metadata fields within text or
binary files as long as those fields can be easily viewed by the user.

3) No Modified Version of the Font Software may use the Reserved Font
Name(s) unless explicit written permission is granted by the corresponding
Copyright Holder. This restriction only applies to the primary font name as
presented to the users.

4) The name(s) of the Copyright Holder(s) or the Author(s) of the Font
Software shall not be used to promote, endorse or advertise any
Modified Version, except to acknowledge the contribution(s) of the
Copyright Holder(s) and the Author(s) or with their explicit written
permission.

5) The Font Software, modified or unmodified, in part or in whole,
must be distributed entirely under this license, and must not be
distributed under any other license. The requirement for fonts to
remain under this license does not apply to any document created
using the Font Software.

TERMINATION
This license becomes null and void if any of the above conditions are
not met.

DISCLAIMER
THE FONT SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND,
EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO ANY WARRANTIES OF
MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT
OF COPYRIGHT, PATENT, TRADEMARK, OR OTHER RIGHT. IN NO EVENT SHALL THE
COPYRIGHT HOLDER BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY,
INCLUDING ANY GENERAL, SPECIAL, INDIRECT, INCIDENTAL, OR CONSEQUENTIAL
DAMAGES, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING
FROM, OUT OF THE USE OR INABILITY TO USE THE FONT SOFTWARE OR FROM
OTHER DEALINGS IN THE FONT SOFTWARE.
```
