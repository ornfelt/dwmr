<p align="center"><img src="dwmr.png" alt="dwmr"></p>

# dwmr - dynamic window manager

dwmr is a port of [dwm](https://dwm.suckless.org) (6.8) to Rust. It is a
function-for-function replica of dwm.c/drw.c with the same behaviour, the
same monocle and floating layouts, the same tags, bar, key and mouse
bindings, plus the gap-aware tiled layouts of dwm's vanitygaps patch and one
addition: the configuration is read from a file at
startup instead of being compiled in.

## Requirements

- Rust (cargo) and a C toolchain for linking
- Xlib, Xft, Xinerama, XRes and fontconfig headers (Debian: `libx11-dev libxft-dev
  libxinerama-dev libxres-dev libfontconfig-dev`, plus `pkg-config`)

## Installation

    make                    # cargo build --release
    sudo make install       # /usr/local/bin/dwmr and the man page
    make install-config     # copy the default config to ~/.config/dwmr/config.toml

`make install PREFIX=$HOME/.local` installs without root. `cargo install
--path .` works too but puts the binary in `~/.cargo/bin`.

## Running

Add this to `~/.xinitrc` (as the last, foreground command) and run `startx`:

    exec dwmr

`dwmr -v` prints the version.

## Configuration

dwmr reads `$XDG_CONFIG_HOME/dwmr/config.toml`, i.e. `~/.config/dwmr/config.toml`.
The file mirrors dwm's config.def.h section by section: appearance, colors,
tags, rules, layouts, the modifier key, commands, keys and buttons. Every key
is optional and falls back to the built-in default, which is dwm's default
configuration. A file that fails to parse is reported on stderr and ignored,
so the window manager always starts. `config/config.toml` is my own
configuration (my dwm config.h, commented the same way); keys it leaves out
keep the built-in defaults.

### X resources

After the file, dwmr reads the X resources of the display (what `xrdb` loads
from `~/.Xresources`) and applies these, if present, on top of the config
values, like dwm's xresources patch does on top of config.h:

| resource                                                               | sets                                                     |
|------------------------------------------------------------------------|----------------------------------------------------------|
| `dwm.color0`                                                           | norm border, norm bg, sel fg (a `#RRGGBB` color)         |
| `dwm.foreground`                                                       | sel border, norm fg, sel bg (a `#RRGGBB` color)          |
| `dwm.borderpx`, `dwm.snap`, `dwm.gappih`, `dwm.gappiv`, `dwm.gappoh`, `dwm.gappov`, `dwm.nmaster` | integers                     |
| `dwm.showbar`, `dwm.topbar`, `dwm.resizehints`, `dwm.swallowfloating`, `dwm.smartgaps` | integers, 0 is false            |
| `dwm.mfact`                                                            | a float                                                  |

The selected foreground and background are inverted on purpose, so the
selected tag shows reversed. A value that does not parse is ignored. The
resources are read once at startup.

A few notes on the format:

- Masks can be written like in C: `"1 << 8"`, `"~0"`, `"0x1ff"`, `"1 | 2"`.
- Keys are keysym names without the `XK_` prefix (`"Return"`, `"space"`,
  `"comma"`, `"p"`). Modifiers are `MODKEY`, `ShiftMask`, `ControlMask`,
  `Mod1Mask`..`Mod5Mask`, joined with `|`.
- `{ tagkeys = "1", tag = 0 }` in `keys` expands like dwm's `TAGKEYS` macro,
  but to my bindings: `MODKEY` views the tag, `+Control` tags the window,
  `+Shift` tags it and views the tag (`tagview`), `+Control+Shift` toggles
  the view.
- Two monitors split the tags: the odd tags (1, 3, 5, ...) live on the first
  monitor and the even tags on the second, which starts on tag 2. `view`
  focuses the tag's monitor first, `tag` and `tagview` move the window over
  when the tag belongs to the other monitor, `sendmonview` only gives a
  window tags of the target monitor's parity, and a monitor plugged in takes
  over the windows that have only even tags. A mask with any odd tag, like
  all tags, counts as odd. Pressing the key of the current tag returns to the
  previous tag only with one monitor.
- Functions: spawn, togglebar, focusstack, focusurgent, pushstack, incnmaster,
  setmfact, setcfact, zoom, view, killclient, setlayout, cyclelayout,
  layoutmenu, togglefloating, togglefullscr, togglesticky, togglescratch, tag,
  tagview, focusmon, focusnthmon, tagmon, tagmonview, tagnthmonview,
  togglebars, toggleview, toggletag, shifttag, shiftview, shiftviewclients,
  defaultgaps, incrgaps, togglegaps, togglebgaps, sigstatusbar, quit,
  toggletitle, toggleshorttitle, movemouse, resizemouse.
  Layouts: spiral, tile, bstack, dwindle, deck, monocle, centeredmaster,
  centeredfloatingmaster, none.
- `tagmonview` sends the focused window to the previous/next monitor like
  `tagmon`, then focuses it there and warps the pointer to that monitor.
  `focusnthmon` and `tagnthmonview` do the same as `focusmon` and
  `tagmonview` for monitor number `{ i = n }` (0 is the first; a number past
  the end means the last). `togglebars` toggles the bar on every monitor at
  once, `togglebar` only on the focused one.
- `cyclelayout` sets the layout `{ i = n }` places after the current one in
  `layouts`, wrapping around (dwm's cyclelayouts patch). `layoutmenu` runs a
  command, `{ v = "layoutmenucmd" }`, that prints the index in `layouts` of
  the layout to set, with the current layout's index in
  `LAYOUT_MENU_CURRENT`, and waits for it like for a menu (dwm's layoutmenu
  patch). cyclelayout is bound to the mouse wheel on the layout symbol,
  layoutmenu to a click on it and to Mod-r; my layoutmenucmd is
  `layout_menu.sh`, a rofi grid with an ascii preview of each layout.
- With `layoutalltags = true` (the default) setlayout sets the layout of every tag
  and monitor; with false each tag keeps its own and a monitor shows the one of
  its first viewed tag. `togglelayoutalltags` (Mod-Shift-r) switches between
  the two at runtime; switching back to all tags gives every tag the current
  layout.
- `scratchpads` is a list of `{ name, cmd }` (dwm's scratchpads patch). Each
  scratchpad owns a tag bit above the normal tags, written `"SPTAG(0)"`,
  `"SPTAG(1)"`, ... in a rule's `tags`; the tags and the scratchpads together
  are limited to 31. `togglescratch` with `{ ui = n }` shows or hides the
  window on scratchpad `n`, spawning its `cmd` when there is none yet. A
  floating scratchpad window is centred each time it is shown. The bar shows
  only the normal tags.
- `focusstack` and `pushstack` take a stack position (dwm's stacker patch):
  `{ i = "INC(+1)" }` is relative to the focused window, `{ i = 0 }` is the
  top of the stack, `{ i = -1 }` the bottom, another integer an absolute
  position. `pushstack` moves the focused window to that position.
- `shifttag`, `shiftview` and `shiftviewclients` (dwm's shift-tools patch)
  take `{ i = n }`: the viewed normal tags are circularly shifted by `n`
  positions (left for positive, right for negative, wrapping at the number
  of tags). `shifttag` moves the focused window there, `shiftview` views it
  and `shiftviewclients` keeps shifting until it reaches a tag that has a
  window, ignoring windows on scratchpad tags. Bound by default to
  Mod1-Shift-y/o, the mouse wheel on the tag bar and Mod1-(Shift-)Tab; the
  latter replaces dwm's Mod1-Tab "view previous tags".
- The status text (the root window name, up to 1023 bytes) is shown on every
  monitor and may contain dwm's status2d colour codes, `^...^`, which are
  not drawn: the text starts in `statuscolors.col1`; `^3^`..`^6^` switch to
  `col3`..`col6`, `^c#rrggbb^` to any colour and `^2^` to the weather colour
  chosen from the temperature after it (+20 and above `col21`, below +20
  `col22`, negative `col23`, no sign `col24`). `^B^` switches to the bigger
  `statusbigfonts` (`[]` for none) until `^N^`, e.g. for a block's icon.
  Other codes (`^r`, `^b`, `^d`, `^f`) are ignored; an unterminated `^` ends
  the text.
- Clickable status blocks (dwm's statuscmd patch): a status bar like
  dwmblocksr or dwmblocks puts its block's signal as a byte (1..31) before
  each block. These bytes are not drawn. A click on the status text runs the
  button's function with that block's signal remembered, and `sigstatusbar`
  sends it to the program named `statusbar` (default `"dwmblocksr"`, found
  by process name) as SIGRTMIN+signal with the `arg.i` as value; the program
  then runs the block's command with `BLOCK_BUTTON` set to it. By default
  Button1..3 on the status text send 1..3.
- `autostart` is a command (an argv list) that dwmr runs once at startup,
  after the existing windows have been taken over, without waiting for it.
  The default `["sh", "-c", "killall -q dwmblocksr; dwmblocksr &"]`
  (re)starts the status bar, so `dwmblocksr` needs no separate autostart.
  `autostart = []` runs nothing; `statusbar = ""` disables the clicks.
- `arg = { v = "termcmd" }` refers to an entry of `commands`;
  `arg = { v = "layouts[2]" }` to an entry of `layouts`. In `dmenucmd` the
  argument after `-m` is replaced with the selected monitor (dwm's dmenumon).
- The tiled layouts (spiral, tile, bstack, dwindle, deck, centeredmaster,
  centeredfloatingmaster) leave gaps between windows (`gappih`, `gappiv`) and
  at the screen edge (`gappoh`, `gappov`), 20 pixels each by default, at most
  1000 (dwm's cfacts-vanitygaps patch: windows in an area share it by their
  weight, 1.0 unless `setcfact` with `{ f = n }` changes the focused one's by
  `n`, within 0.25 to 4.0; `{ f = 0.0 }` resets it). `smartgaps = true` drops
  the outer gaps for a single window. A single Firefox window (class starting
  with "firefox", any case) gets no outer gaps unless `browsergaps = true`.
  `incrgaps` with `{ i = n }` changes all gaps of the selected monitor by `n`,
  `defaultgaps` resets them, `togglegaps` turns gaps off and on and
  `togglebgaps` toggles `browsergaps`. Bound to Mod1-plus/minus (3 px),
  Mod1-Shift-plus/minus (1 px), Mod1-x, Mod1-z and Mod1-Control-z, and
  Mod1-Button2/4/5 on a window (defaultgaps, +1, -1), which replaces dwm's
  Mod1-Button2 togglefloating. The default layout is spiral; Mod1-t/f/m still
  select tile, floating and monocle.
- Setting only `modkey` rebinds the default keys and buttons to it.
- The bar shows the title of the focused window after the layout symbol.
  `showtitle = false` leaves it out and `toggletitle` (Mod-Control-w) switches
  it at runtime. The title has no click area (dwm's notitle patch);
  `ClkWinTitle` is not a valid click.
- With `shorttitle = true` (the default) a title longer than
  `titlehead + titletail + 18` characters is shortened to its start, " … " and
  its end. The start is cut at the space closest to `titlehead` (60)
  characters, within -5..+10; the end starts at an app name separator
  (" - ", " – ", " — ", " | ") or else at the space closest to `titletail` (20)
  characters from the end, within -5..+5. With no space in range a part is cut
  at exactly that many characters. `toggleshorttitle` (Mod-Control-Shift-w)
  switches it at runtime.
- Only selected or occupied tags are drawn, without the small occupancy
  squares (dwm's hide_vacant_tags patch). A window on every tag does not
  count as occupying them. Clicks on the tag bar follow the same layout.
- The only tiled window on a monitor, and every window in the monocle layout,
  is drawn without a border (dwm's noborder patch).
- Focus follows mouse clicks only, not pointer movement (dwm's focusonclick
  patch). `focusonwheel = false` (the default) lets the scroll wheel work on
  an unfocused window without focusing it.
- The tags are EWMH desktops (like dwm's ewmhtags patch), so pagers, status
  bars and tools such as `xdotool` and `wmctrl` see them. The root window holds
  `_NET_NUMBER_OF_DESKTOPS`, `_NET_DESKTOP_NAMES`, `_NET_DESKTOP_VIEWPORT` and
  `_NET_CURRENT_DESKTOP` (the lowest tag the selected monitor shows). Every
  window holds `_NET_WM_DESKTOP`: its lowest tag, `0xFFFFFFFF` when it is sticky
  or on every tag, none when only a scratchpad's. A `_NET_CURRENT_DESKTOP`
  request (`xdotool set_desktop 2`) shows that tag, a `_NET_WM_DESKTOP` request
  (`xdotool set_desktop_for_window <win> 2`) moves the window there. EWMH has
  one desktop per window and one current desktop, so dwmr also sets
  `_DWM_TAGS` on every window (its tag mask, bit 0 = tag 1) and
  `_DWM_VIEWED_TAGS` on the root (the tags any monitor shows):
  `xprop -root _DWM_VIEWED_TAGS`, `xprop _DWM_TAGS` and a click.
- A `_NET_ACTIVE_WINDOW` request from a pager or tool (source indication 2,
  as `xdotool windowactivate <win>` sends) shows the window's lowest tag if it
  is hidden and focuses the window (dwm's focusonnetactive patch); one from an
  application asking for its own window only marks it urgent, as in dwm.
- A sticky window is visible on every tag of its monitor (dwm's sticky
  patch). `_NET_WM_STATE_STICKY` is supported, so a client can set the state
  itself, and `_NET_WM_STATE` lists both the fullscreen and the sticky state.
- A window toggled back to floating returns to the position and size it last
  floated with (dwm's savefloats patch). A window that never floated, or whose
  saved position is on another monitor, is centred on its monitor instead
  (dwm's togglefloatingcenter patch).
- A window started from a terminal takes the terminal's place, and the
  terminal comes back when the window closes (dwm's swallow patch). A rule
  marks a window as a terminal with `isterminal = true`; `noswallow = true`
  keeps a window from swallowing its terminal. Floating windows only swallow
  with `swallowfloating = true`. The terminal is found through the window's
  PID (from the X-Resource extension) and its parents in `/proc`.
- Every colour gets an opaque alpha byte, so the borders of 32-bit (ARGB)
  windows do not turn transparent under a compositor like picom. This is not
  dwm's alpha patch: the bar and the windows keep the default visual.

## Layout of the source

- `src/dwm.rs` - dwm.c: the `Dwm` struct holds what dwm keeps in globals.
  Clients live in a slab and monitors in a `Vec`; the `next`/`snext` lists
  are indices, so a stale reference can never be a memory error.
- `src/drw.rs` - drw.c, the bar drawing and font fallback code.
- `src/config.rs` - config.def.h as `Config::default()` plus the TOML loader.
- `src/util.rs` - util.c. `src/fontconfig.rs` - the fontconfig FFI drw needs.
  `src/xres.rs` - the X-Resource (libXRes) FFI the swallow patch needs.
- `examples/transient.rs` - transient.c, a test client
  (`cargo run --example transient`).

Xinerama support is the `xinerama` cargo feature (on by default), like
`XINERAMAFLAGS` in dwm's config.mk: `cargo build --release --no-default-features`
builds without it.

`cargo test` checks the config parser, including that `config/config.toml`
parses and holds my config.h.

## License

MIT/X Consortium License, see LICENSE. dwm is (c) its authors; see LICENSE
for the full list.
