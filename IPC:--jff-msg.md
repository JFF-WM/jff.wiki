# IPC: `jff msg`

jff has a control socket. Scripts, panels and other programs use it to ask about windows and monitors and to tell jff what to do. `jff msg <command>` is the command-line client.

- [How it works](#how-it-works)
- [Using `jff msg`](#using-jff-msg)
- [Replies](#replies)
- [Commands](#commands)
  - [Windows](#windows)
  - [Workspaces and monitors](#workspaces-and-monitors)
  - [Virtual monitors: `output create` and `output remove`](#virtual-monitors-output-create-and-output-remove)
  - [Containers and layouts](#containers-and-layouts)
  - [Scratchpad](#scratchpad)
  - [Clipboard](#clipboard)
  - [Screenshots](#screenshots)
  - [Pointer](#pointer)
  - [HDR](#hdr)
  - [Keyboard](#keyboard)
  - [Status and diagnostics](#status-and-diagnostics)
  - [Starting programs](#starting-programs)
- [Objects](#objects)
- [Watching: `watch`](#watching-watch)

---

## How it works

The socket lives at `$XDG_RUNTIME_DIR/jff.<wayland display>.sock` and is exported to everything jff starts as `$JFF_SOCKET`. Its permissions are `0600`, so only your user can use it.

A connection carries **one request** (one line of text) and gets **one line of JSON** back, then it closes. The exception is [`watch`](#watching-watch): it keeps the connection open and streams events.

## Using `jff msg`

```sh
jff msg windows
jff msg focus 3
jff msg workspace next
```

How the reply is printed:

| Where the output goes | Result |
| --- | --- |
| A pipe or a file | One line of JSON as it came, so `jff msg windows \| jq` works |
| A terminal | Indented for reading |
| `jff msg --pretty COMMAND` | Always indented |
| `jff msg --compact COMMAND` | Never indented |

The flag goes **before** the command. The socket itself always speaks one line.

## Replies

Every reply is one JSON object:

```json
{"ok":true,"window":{...}}
{"ok":true,"windows":[...]}
{"ok":false,"error":"..."}
```

Workspace commands reply with the shown workspace (counting from 1) and how many there are:

```json
{"ok":true,"workspace":2,"count":9}
```

---

## Commands

`[ID]` is a window id. Without it, a command works on the focused window. Window ids are given when a window appears and are never reused while jff runs.

### Windows

| Command | What it does |
| --- | --- |
| `windows` | Every window |
| `focused` | The window that has the keyboard |
| `window-info [ID]` | One window |
| `close [ID]` | Ask a window to close |
| `maximize [ID]` | Maximize a window |
| `unmaximize [ID]` | Put it back |
| `toggle-maximize [ID]` | Maximize, or put back when it already is |
| `fullscreen [ID]` | Make a window fullscreen |
| `unfullscreen [ID]` | Leave fullscreen |
| `minimize [ID]` | Put a window out of sight |
| `unminimize [ID]` | Bring a minimized window back (the one minimized last without an ID) |
| `always-on-top [ID]`, `not-always-on-top [ID]`, `toggle-always-on-top [ID]` | Keep a window above the others, or not |
| `sticky [ID]`, `unsticky [ID]`, `toggle-sticky [ID]` | Show a window on every workspace of its monitor, or not |
| `focus ID` | Raise a window and give it the keyboard (switches workspace if needed) |
| `focus-urgent` | Focus the window that asked for attention last, as the `focus-urgent` bind does |
| `tag [NAME [ID]]` | Give a window a tag of yours, or show its tag without arguments |
| `untag [ID]` | Take the tag away again |
| `window-thumbnail ID [MAXW MAXH]` | PNG of a window that fits MAXW x MAXH (default 320 x 200), for panel previews |

`window-thumbnail` writes `$XDG_RUNTIME_DIR/jff-wm/thumbs/thumb-ID.png` and replies `{"ok":true,"path":...,"width":...,"height":...}`.

### Workspaces and monitors

| Command | What it does |
| --- | --- |
| `workspaces` | The shown workspace and how many there are |
| `workspace N\|next\|prev` | Show a workspace (N counts from 1) |
| `move-to-workspace N [ID]` | Send a window to workspace N |
| `outputs` | List the monitors |
| `output create [WxH]` | Make a virtual monitor (see [below](#virtual-monitors-output-create-and-output-remove)) |
| `output remove NAME` | Remove a virtual monitor |
| `focus-monitor TARGET` | Put the pointer and the keyboard on another monitor |
| `move-to-monitor TARGET [ID]` | Send a window to another monitor, the keyboard and the pointer follow |
| `move-workspace-to-monitor TARGET` | Trade the workspace the pointer's monitor shows with the one TARGET shows (needs `workspaces { per-output }`) |
| `toggle-overview` | Open the window overview, or close it when it is open |

`TARGET` is one of:

- `left`, `right`, `up`, `down`: the monitor that lies that way from the one in use (from the window's monitor for `move-to-monitor`)
- `next`, `prev`: left to right, then top to bottom, wrapping
- the name of a monitor as `outputs` lists it

A target that is not there (the edge of the desktop, a name that is not connected) is an error reply.

Replies:

```json
// focus-monitor
{"ok":true,"output":"DP-2"}
// move-to-monitor (the window is on the workspace that monitor shows)
{"ok":true,"output":"DP-2","window":{...}}
// move-workspace-to-monitor
{"ok":true,"output":"DP-2","workspace":2,"count":9}
```

`outputs` replies `{"ok":true,"outputs":[OUTPUT,...]}`, each [OUTPUT](#output) as it is now, plus `focused`: true on the monitor the user is working on (the one the pointer is on). A script that wants one answer gets it here. A panel that wants to follow changes uses `watch outputs`.

### Virtual monitors: `output create` and `output remove`

A virtual monitor (a *transient output*) is a monitor with no screen behind it. It is laid out beside your real monitors, windows can be placed on it, and it can be captured like any other output. It is useful for remote desktop: you capture the virtual monitor and send it to a VNC client.

```sh
jff msg output create [WxH]
jff msg output remove NAME
```

**Create**

- `WxH` is the size in pixels. Without a size the output is 1920x1080.
- The size can also be written with a space: `output create 1920 1080`.
- Each side is 1 to 16384 pixels.
- At most 16 transient outputs can exist at once.
- The output is named `TRANSIENT-N`, counting from 0. The first one is `TRANSIENT-0`.
- The reply gives the name and the size:

```json
{"ok":true,"output":"TRANSIENT-0","width":1920,"height":1080}
```

- The output stays until you remove it or jff exits. Nothing else ends it.

**Remove**

- `output remove TRANSIENT-0` removes it. The windows on it move to your other monitors.
- It only removes outputs that `output create` made. An output that a client asked for through the `ext-transient-output-v1` protocol goes away when that client lets go of it.
- The reply is `{"ok":true,"output":"TRANSIENT-0"}`.

#### Use it with wayvnc

`wayvnc --output=` only selects an output that already exists, so create the virtual monitor first:

```sh
jff msg output create 1920x1080
wayvnc --output=TRANSIENT-0 0.0.0.0 5900
```

Keep the output for as long as wayvnc runs. If you remove it, wayvnc stops, as it does when any selected output goes away.

Without `output create`, wayvnc fails with `No such output`.

To list what exists, use `jff msg outputs`. To clean up when you are done:

```sh
jff msg output remove TRANSIENT-0
```

### Containers and layouts

| Command | What it does |
| --- | --- |
| `containers` | The tiling containers on the current workspace |
| `layout-save NAME [ID]` | Save the layout of a window's container as NAME (without ID: the focused window's, else the only container's) |
| `layout-apply NAME [ID]` | Lay that container out the way the saved layout NAME says |
| `layout-list` | The saved container layouts |
| `layout-delete NAME` | Forget a saved layout |

Layouts are kept in `$XDG_STATE_HOME/jff-wm/container-layouts`. A tagged window goes to the slot with its tag.

```json
// containers
{"ok":true,"workspace":2,"containers":[CONTAINER,...]}
// layout-save
{"ok":true,"name":"Dev","layout":"h0.7(_,@browser)","slots":[null,"browser"]}
// layout-apply
{"ok":true,"name":"Dev","slots":2,"empty":0,"extra":0}
// layout-list
{"ok":true,"layouts":[{"name":"Dev","layout":"...","slots":[...]}]}
```

### Scratchpad

| Command | What it does |
| --- | --- |
| `move-to-scratchpad [ID]` | Put a window into the scratchpad, out of sight |
| `scratchpad [ID]` | Bring an away scratchpad window to the monitor in use, or put a shown one away |

`scratchpad` without an ID does what the `scratchpad` bind does: the window that has been away longest comes, or the focused scratchpad window goes.

Both reply `{"ok":true,"window":{...}}`, except `scratchpad` alone, which replies `{"ok":true}`. These are error replies: a window that is not in the scratchpad, an empty scratchpad, and a window that cannot be hidden (it is hidden already, or a fullscreen member of a container). Sending a window to another workspace takes it out of the scratchpad.

### Clipboard

| Command | What it does |
| --- | --- |
| `clipboard-history` | The copies jff keeps of the clipboard, newest first (see `clipboard { history N }`) |
| `clipboard-select ID` | Make one of them the clipboard again, it moves to the front |
| `clipboard-clear` | Forget every copy (and empty the clipboard when jff is the one holding it) |

```json
{"ok":true,"enabled":true,"limit":10,"entries":[
  {"id":3,"time":1767225600,"size":42,"mimes":["text/plain,charset=utf-8"],
   "preview":"the text, on one line","current":true}]}
```

`id` is what `clipboard-select` takes. `time` is unix seconds, `size` is bytes over all the mime types, and `preview` is the start of the text (`[image/png 12.3 KiB]` for anything else). `current` is true for the newest copy.

The history lives in memory only. A copy that a password manager marks as a secret is never in it. `clipboard-select` and `clipboard-clear` reply `{"ok":true}`. `clipboard-select` with an id that is not there is an error reply.

### Screenshots

| Command | What it does |
| --- | --- |
| `screenshot-area` | Freeze the monitor under the pointer and pick a rectangle to save |
| `screenshot-fullscreen` | Save a picture of the monitor under the pointer |
| `screenshot-window` | Save a picture of the window the user works in |

### Pointer

| Command | What it does |
| --- | --- |
| `move-cursor X Y` | Put the pointer at X, Y (pixels in the shared space, like events) |
| `click left\|right\|middle` | Press and release that button where the pointer is |

### HDR

| Command | What it does |
| --- | --- |
| `hdr on\|off\|toggle [MONITOR]` | Turn HDR on a monitor on or off |
| `sdr-white [+\|-]NITS [MONITOR]` | SDR white on an HDR monitor, in cd/m² (`203`, `+20`, `-20`) |
| `hdr-set MONITOR KEY VALUE...` | Change one HDR setting of a monitor |
| `hdr-get MONITOR` | HDR settings in use, and the ones changed while jff runs |
| `hdr-reset MONITOR` | HDR settings of a monitor back to the config file's |

These change a monitor's config entry while jff runs, on a monitor jff drives directly. The change lasts until `reload-config`. They reply:

```json
{"ok":true,"output":"DP-1","hdr":true,"active":true,"sdr_white":203}
```

(what is asked for, what the monitor does, SDR white.)

`hdr-set MONITOR KEY VALUE` takes:

| Key | Value |
| --- | --- |
| `peak` | cd/m², 100 to 10000 |
| `tone-map` | `knee` or `bt2390` |
| `contrast` | 0.5 to 2.0 |
| `black-level` | cd/m², -5.0 to 5.0 |
| `saturation` | 0.0 to 2.0 |
| `white-balance` | the gain of red, green and blue, each 0.5 to 1.5 (`1.0 0.95 0.9`) |
| `gamut-map` | `clip` or `compress` |

The value `default` puts the default back. A value out of range is refused.

`hdr-get MONITOR` replies with the settings in use and what differs from the config file:

```json
{"ok":true,"output":"DP-1",
 "settings":{"hdr":true,"sdr_white":250,"peak":1000,"tone_map":"bt2390","contrast":1.2,...},
 "changed":["sdr_white","contrast"],
 "kdl":"sdr-white 250\nhdr-contrast 1.2"}
```

`changed` names the settings that differ from the file. `kdl` holds the lines for the monitor's `output` block that give the file those values. In `settings`, `null` means the default.

### Keyboard

| Command | What it does |
| --- | --- |
| `keyboard-layouts` | The layouts of the keyboard's keymap and the one in use |
| `switch-layout next\|prev\|N\|CODE` | Make another layout the one in use (N counts from 1, CODE is `us`, `br`, ...) |
| `hotkeys` | The global hotkeys clients bound (xx-hotkey-v1): who, which trigger, whether it is held |

`next` and `prev` wrap around. A layout that is not there is an error reply.

### Status and diagnostics

| Command | What it does |
| --- | --- |
| `status` | Windows and workspace state in one reply (for panels) |
| `stats` | What happened to the focused window on its way to the screen, as JSON |
| `toggle-stats` | Show or hide the stats overlay |

`status` replies `{"ok":true,"windows":[...],"workspace":2,"count":9}`.

`stats` starts counting for 10 seconds after each request without drawing anything, so the first reply can have `"stats":null`.

### Starting programs

| Command | What it does |
| --- | --- |
| `spawn PROG [ARG...]` | Run PROG (whitespace-split, no quoting) |
| `spawn-sh LINE` | Run LINE through `sh -c` (for panels and scripts) |

`spawn` starts programs in jff's environment: `WAYLAND_DISPLAY`, `DISPLAY` (from xwayland-satellite if it is running), `JFF_SOCKET`, `XCURSOR_THEME`, and so on. The child is detached and not waited for, so the reply only says it started.

---

## Objects

### Window

```json
{"id":1,"app_id":"foot","title":"~","x":40,"y":40,"width":800,"height":600,
 "maximized":false,"fullscreen":false,"focused":true,"urgent":false,"output":"DP-1",
 "workspace":1,"pid":4242,"container":null,"tag":null,"icon":null}
```

- `id` is assigned when the window appears and never reused while jff runs.
- `urgent` is true while the window asked for attention (an xdg-activation token without input, a terminal's bell or a finished download) and hasn't had the keyboard since.
- `pid` is the process id of the client that owns the window, null when unknown. An X11 window reports xwayland-satellite's pid.
- `container` is `{"id":1,"name":"Terminals"}` for a member of a tiling container (`name` is null for a container without one), else null.
- `tag` is the tag that `window-rule { match tag=".." }` sees: the one given with the `tag` command or a rule's `tag` line, else the one the app set itself with xdg-toplevel-tag, else null.
- `icon` is what the app set with xdg-toplevel-icon, `{"name":"org.example.App","path":"/usr/share/icons/.../app.png"}`, null when it set none. `path` is a file a bar can load.
- `scratchpad` is true for a window that belongs to the scratchpad, shown or away. `hidden` is true for a window that is out of sight on purpose (minimized, or away in the scratchpad).
  - `scratchpad && hidden`: an away scratchpad window
  - `scratchpad && !hidden`: a shown scratchpad window
  - `hidden && !scratchpad`: a minimized window

### Container

```json
{"id":1,"name":null,"workspace":2,"output":"DP-1","x":0,"y":0,"width":1920,"height":1080,
 "windows":[3,4],"focused":4,"maximized":null}
```

`windows` are the window ids in tree order, `focused` is the one that has the focus inside it, and `maximized` is the one that fills it (null when none does). `x`, `y`, `width` and `height` are the rectangle it is laid out in (all null before it has been laid out).

### Output

```json
{"name":"DP-1","x":0,"y":0,"width":1920,"height":1080,"workspace":1,
 "scanout":false,"adaptive_sync":false,"color":{...},"hdr":{...}}
```

- `workspace` is the workspace the monitor shows now, counting from 1. With `workspaces { per-output }` every monitor has its own.
- `scanout` is true while the monitor's primary plane shows a client's buffer directly (direct scanout), false while it shows a frame jff composited.
- `adaptive_sync` is true while the monitor runs with variable refresh rate.
- Virtual monitors from [`output create`](#virtual-monitors-output-create-and-output-remove) are listed like any other, with `scanout` and `adaptive_sync` false.

#### `color`

```text
"color":{"profile":"/home/me/.local/share/color/icc/DP-1.icc",   the config's icc-profile, or null
         "primaries":"display-p3",   srgb, display-p3, dci-p3, bt2020, adobe-rgb, pal, ntsc, or null
         "transfer":"srgb",          srgb, gamma22, gamma28, or power:2.4
         "white":"d65",              d65, d50, dci, or xy:0.3127,0.3290
         "gamut":"wide",             wide, srgb, or unknown
         "icc_readable":true}
```

`primaries`, `transfer` and `white` come from the profile, and are sRGB's when the monitor has none or jff can't read it.

#### `hdr`

```text
"hdr":{"requested":true,     `hdr` is set (config, or `jff msg hdr on`)
       "active":true,        the monitor is really drawn and signalled as HDR
       "reason":null,        why it is requested and not active, else null
       "eotf":"PQ",          PQ or HLG, null while not active
       "peak":1000,          cd/m² the frame is mapped to and the monitor is told
       "peak_source":"edid", edid, hdr-peak, or assumed
       "sdr_white":203,      cd/m², always the configured one
       "bits":10,            bits per color the picture is carried and dithered at
       "night_light":false,  a night light tint is applied
       "content_light":{"max_cll":800,"max_fall":400},
       "scanout":{"active":false,"reason":"the surface is not PQ in BT.2020"}}
```

### Hotkey

```json
{"app_id":"org.mumble.Mumble","description":"Push to talk","trigger":"Ctrl+F13","kind":"key",
 "code":65482,"modifiers":["ctrl"],"tap":false,"seat":null,"held":false}
```

`app_id` is what the client claims (null when it gave none). `trigger` is the key or button as a binding writes it. `kind` is `key` or `button`. `tap` is a lone modifier that fires on release. `seat` is the seat name it is limited to (null: all). `held` says whether its key or button is down now.

### Keyboard layout

```json
{"index":2,"name":"Portuguese (Brazil)","code":"br","variant":"abnt2"}
```

`index` counts from 1. `keyboard-layouts` replies `{"ok":true,"active":2,"layouts":[...]}`; `active` is the `index` in use (null when the seat has no keyboard).

---

## Watching: `watch`

```sh
jff msg watch [GROUP...]
```

`watch` is for panels. The connection stays open and jff writes one JSON object per line, an event, every time something a panel cares about changes. Nothing is sent when nothing changed.

- Every line is UTF-8, ends with `\n`, and has an `"event"` string.
- Clients ignore events and members they don't know, more may be added.
- The client must keep its side open. Closing it ends the watch.
- jff never waits for a watcher: one that doesn't read fast enough (256 KiB of unsent events) is disconnected, and can just connect again to get a fresh snapshot.

The first line is always a `snapshot` of the whole state, so a client never has to call `status` too:

```text
{"event":"snapshot",
 "windows":[...],                  every window, topmost first
 "workspace":2,"count":9,          the shown workspace (from 1) and how many there are
 "focused":3,                      id of the window that has the keyboard, or null
 "outputs":[...],                  see Output
 "overview":false,"overview_output":null,
 "screenshot":false,               screenshot selection is open
 "locked":false,                   the session is locked
 "popups":[...],                   mapped menus and popovers
 "layers":[...],                   mapped panels, bars, launchers, wallpapers
 "dbus_annotations":[...],
 "keyboard":{"active":1,"layouts":[...]}}
```

### Groups

`windows`, `focus`, `workspaces`, `outputs`, `modes` (overview, screenshot selection and lock), `popups`, `layers`, `clicks`, `dbus-annotation`, `keyboard`.

`watch windows workspaces` sends only those events and a snapshot with only the matching members. No groups means all of them. An unknown group gets `{"ok":false,...}` and the connection closes.

### Events

| Event | Members | Group |
| --- | --- | --- |
| `window-opened` | all members of a window | windows |
| `window-closed` | id | windows |
| `title` | id, title (string or null) | windows |
| `app-id` | id, app_id (string or null) | windows |
| `tag` | id, tag (string or null) | windows |
| `icon` | id, icon (object or null) | windows |
| `geometry` | id, x, y, width, height | windows |
| `drag` | id, on | windows |
| `maximized` | id, on | windows |
| `fullscreen` | id, on | windows |
| `window-workspace` | id, workspace | windows |
| `window-container` | id, container | windows |
| `scratchpad` | id, on | windows |
| `hidden` | id, on | windows |
| `focus` | id, previous (window ids, or null) | focus |
| `workspace` | workspace, count | workspaces |
| `output-added` | name, x, y, width, height, workspace, scanout, adaptive_sync, color, hdr | outputs |
| `output-changed` | same as `output-added` | outputs |
| `output-removed` | name | outputs |
| `overview` | open, output (the monitor it opened or closed on) | modes |
| `screenshot` | open (the area selection) | modes |
| `lock` | on | modes |
| `popup-opened` | id, window, layer, x, y, width, height | popups |
| `popup-closed` | id | popups |
| `layer-opened` | id, namespace, layer, output, x, y, width, height | layers |
| `layer-closed` | id | layers |
| `dbus-annotation` | id, window, pid, interface, service_name, object_path | dbus-annotation |
| `dbus-annotation-removed` | id | dbus-annotation |
| `click` | button, x, y, target, and more (see below) | clicks |
| `keyboard-layout` | active, layouts | keyboard |

Events are applied in an order a client can follow: monitors added or changed, windows opened, changes on windows already there, the shown workspace, focus, windows closed (after the `focus` that moved away from them), monitors removed, overview, screenshot selection, lock, keyboard layout. Panels open before windows and close after them. Menus open after their window or panel and close before it.

**Notes**

- `geometry` is one move or resize event, however many of the four numbers changed. A window gets at most one per event-loop iteration, so a drag is coalesced.
- `drag` says the user started (`on` true) or stopped (`on` false) moving a window by its titlebar, or carrying its thumbnail in the overview. It comes before the first `geometry` of the drag and after the last one.
- `focus` follows the keyboard, so it is `null` while a panel or launcher has the keyboard. The `focused` flag inside a window object is only a value at the time of that object: use the `focus` events to follow it.
- A popup belongs to a `window` or to a `layer` (the id of a panel), and the other one is null. `layer` is `background`, `bottom`, `top` or `overlay`.
- `click` is a mouse button press: `button` is the Linux code (272 left, 273 right, 274 middle) and `x`, `y` is the pointer in the shared space. `target` is `window` (with `id`, `app_id`, `title`), `layer` (with `id`, `namespace`, `layer`, `output`, and `popup`, true when the press landed on a menu of that panel) or null for the empty desktop.
- Switching the shared workspace is an `output-changed` event for each monitor, as well as a `workspace` event.
- `scanout` changes with an `output-changed` event, so `jff msg watch outputs` shows direct scanout starting and stopping.