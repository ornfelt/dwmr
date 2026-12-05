# dwmr upstream sync ledger

Maintained by the `dwmr-upstream-sync` skill. A hint, not the source of truth - the code is.

Source: the user's dwm fork, `~/.config/dwm` `master` (<https://github.com/ornfelt/dwm>).
Baseline: `723a850` - Status bar font Propo, start dwmblocks with sb-start (2026-10-31), dwmr `ffeda55`.
Everything up to and including the baseline was ported before this ledger existed.
High-water mark: `1f871ba` `update upstream sync ledger` (every row up to and including this one is decided)
dwm HEAD when last checked: `1f871ba` `update upstream sync ledger` (2026-12-05)
Remaining: `0` (`pending` and `asked` rows)

Statuses: `pending` (not looked at yet), `ported` (the change carried over 1:1 to the matching
dwmr code), `adapted` (ported, but reshaped for dwmr), `partial` (part ported, part skipped - the
notes say which), `skipped` (not ported - the notes start with the reason), `asked` (waiting on
an answer from the user, nothing written).

Origin: `own` (the user's own dwm commit), `suckless` (a suckless dwm commit landed in the fork by
`dwm-upstream-sync`), `merge` (a merge commit).

Kind: `code`, `config`, `docs`, `build`, `housekeeping` (see the skill's file map).

Handling: `as-is` (the dwm change translated 1:1 to Rust per the dwmr-dev skill, a skip for a
standard reason included), `needed` (changed, or skipped, because dwmr differs from dwm),
`requested` (changed, or skipped, because the user asked). Anything but `as-is` has an entry
under Special handling.

Skip reasons: `housekeeping`, `already in dwmr`, `not applicable (rust)`, `not applicable (build)`,
`no counterpart`, `deviation`, `declined`, `merge, changes nothing`.

| # | Date | dwm commit | Origin | Kind | Subject | Status | Handling | dwmr commit | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 2026-11-06 | `cd7786d` | own | code | Window title in the bar after the layout symbol, mod-ctrl-w toggles it | ported | as-is | `d29cfe8` | Ported by hand before this ledger had rows (found by subject, no trailer): drawbar draws the selected window's title while `showtitle` is set, `toggletitle` key/func, propertynotify redraws; config key `showtitle`, dwmr.1/README. |
| 2 | 2026-11-08 | `b02c775` | own | code | Shorten long window titles in the bar, mod-ctrl-shift-w toggles it | ported | as-is | `b7ef526` | Ported by hand before this ledger had rows (found by subject, no trailer): `util::shortentitle()`, config keys `shorttitle`/`titlehead`/`titletail` (validated 1..=255), func `toggleshorttitle`; drawbar reuses a buffer. |
| 3 | 2026-11-15 | `746b6a7` | own | code | focusonnetactive: a _NET_ACTIVE_WINDOW request from a pager or tool shows the window's tag and focuses it | ported | as-is | `5a0382e` | Ported by hand before this ledger had rows (found by subject, no trailer; dwm's commit names dwmr 5a0382e): clientmessage `_NET_ACTIVE_WINDOW` with source 2 views and focuses, else urgency hint; dwmr.1/README. |
| 4 | 2026-12-02 | `03770bc` | own | housekeeping | update skill file for syncing upstream: one commit line per tip of the high-water mark | skipped | as-is | - | housekeeping: dwm's own `dwm-upstream-sync` skill file (dwmr's skill got the same rule in a5d8c07). |
| 5 | 2026-12-05 | `2d84224` | own | housekeeping | update upstream sync ledger | skipped | as-is | - | housekeeping: dwm's sync ledger. |
| 6 | 2026-12-05 | `96c200b` | suckless | code | check and restrict size hint values | ported | as-is | `6f70878` | updatesizehints: base/inc/max/min clamped to >= 0, aspect only with positive min_aspect.x and max_aspect.y. In dwmr a crash: a base_width near INT_MIN overflowed `*w -= cl.basew` in applysizehints (debug panic, verified in Xvfb with the commit's repro). |
| 7 | 2026-12-05 | `0884371` | own | housekeeping | update upstream sync ledger | skipped | as-is | - | housekeeping: dwm's sync ledger. |
| 8 | 2026-12-05 | `5137958` | suckless | code | ignore malformed ConfigureNotify with width or height <= 0 | ported | as-is | `39f8e09` | configurenotify: return early for a root ConfigureNotify with width or height <= 0. In dwmr a crash too without Xinerama (bar resized to width 0 -> fatal BadValue), verified in Xvfb with the commit's repro. |
| 9 | 2026-12-05 | `e6739b5` | own | housekeeping | update upstream sync ledger | skipped | as-is | - | housekeeping: dwm's sync ledger. |
| 10 | 2026-12-05 | `26b2d3a` | suckless | code | properly NUL terminate ltsymbol | skipped | as-is | - | not applicable (rust): `ltsymbol` is a `String` with no terminator; arrangemon and createmon already cut it with `truncate_utf8(.., LTSYMBOL_SIZE - 1)`. |
| 11 | 2026-12-05 | `1bec41a` | own | housekeeping | update upstream sync ledger | skipped | as-is | - | housekeeping: dwm's sync ledger. |
| 12 | 2026-12-05 | `92becfc` | suckless | code | fix a possible memory leak if a list is empty for XmbTextPropertyToTextList | ported | as-is | `f434e4f` | gettextprop: `XFreeStringList` whenever `XmbTextPropertyToTextList` succeeds (list non-NULL), copy only when `n > 0`. Applicable: the list is Xlib memory, dwmr leaked it like dwm. |
| 13 | 2026-12-05 | `b920675` | own | housekeeping | update upstream sync ledger | skipped | as-is | - | housekeeping: dwm's sync ledger. |
| 14 | 2026-12-05 | `fc13f34` | suckless | code | check return value of XGetModifierMapping | skipped | as-is | - | already in dwmr (updatenumlockmask): it returns when `XGetModifierMapping` gives NULL (`modmap.is_null()`) since the port. |
| 15 | 2026-12-05 | `9317eb9` | own | housekeeping | update upstream sync ledger | skipped | as-is | - | housekeeping: dwm's sync ledger. |
| 16 | 2026-12-05 | `e225308` | suckless | code | print an error if fork failed (resource / process limits) | ported | as-is | `a410f22` | spawn: `fork()` returning -1 prints `dwmr: fork failed: <errno>` and returns (errno formatted like `util::die`); verified in Xvfb with RLIMIT_NPROC lowered. |
| 17 | 2026-12-05 | `bda91c5` | own | housekeeping | update upstream sync ledger | skipped | as-is | - | housekeeping: dwm's sync ledger. |
| 18 | 2026-12-05 | `8bb73be` | suckless | code | support spawning dmenu with more than 10 monitors | skipped | as-is | - | already in dwmr (spawn): the argument after `-m` in `dmenucmd` is replaced with `selmon.num.to_string()`, no fixed `dmenumon` buffer, so any monitor number fits; config.def.h/config.h's `dmenumon[8]` has no counterpart (`commands.dmenucmd` keeps its `"0"` placeholder). |
| 19 | 2026-12-05 | `c4a5ec2` | own | housekeeping | update upstream sync ledger | skipped | as-is | - | housekeeping: dwm's sync ledger. |
| 20 | 2026-12-05 | `583a078` | suckless | code | setlayout: NUL terminate ltsymbol | skipped | as-is | - | not applicable (rust): setlayout's `ltsymbol` is a `String` cut with `truncate_utf8(.., LTSYMBOL_SIZE - 1)`; there is no terminator to set. |
| 21 | 2026-12-05 | `8f71e48` | own | housekeeping | update upstream sync ledger | skipped | as-is | - | housekeeping: dwm's sync ledger. |
| 22 | 2026-12-05 | `cf3e00e` | suckless | code | replace strncpy with snprintf() | skipped | as-is | - | not applicable (rust): arrangemon/createmon/setlayout already truncate with `truncate_utf8`, gettextprop's `copy_text` is `snprintf`-like (`truncate_utf8(size - 1)`, no padding) and the text is cleared up front like dwm's `text[0] = '\0'`; no behaviour change to carry. |
| 23 | 2026-12-05 | `1f871ba` | own | housekeeping | update upstream sync ledger | skipped | as-is | - | housekeeping: dwm's sync ledger. |

## Special handling

None yet.

## Flagged for dwm

None yet.

## Open questions

None yet.
