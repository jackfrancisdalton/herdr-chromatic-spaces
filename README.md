# Herdr Chromatic Spaces

A Herdr plugin that gives every Space a persistent **colour** identity,
shown as a coloured dot in the sidebar, propagated to the Agents that live in that
Space, with Agents grouped by Space and Herdr's own chrome optionally tinted when
you switch Space.

A Space's identity is **one colour**. The sidebar dot and the chrome tint are both
derived from it — there is nothing else to choose.

Verified against **herdr 0.8.0 (protocol 19)** on macOS.

The plugin keeps two visual systems strictly separate:

| Question | Signal |
|---|---|
| **Which workflow is this?** | coloured dot + accent/tint |
| **What needs attention?** | Herdr's own green/yellow/red Agent status |

Herdr's semantic status colours (`red`, `green`, `yellow`, `peach`) and its
`text` / `subtext0` slots are **never written**. A blue Website Space still shows
a red blocked Agent.

---

## Install

### From a zip

What a colleague needs. No build step, no dependencies — it is Python standard
library only, so unzipping is the install.

```sh
unzip herdr-chromatic-spaces.zip -d ~/herdr-plugins/
herdr plugin link ~/herdr-plugins/herdr-chromatic-spaces
```

Keep the folder where it is; `plugin link` points at it rather than copying it.

### From GitHub

```sh
herdr plugin install jackfrancisdalton/herdr-chromatic-spaces
```

### Then run install

The plugin is in Herdr's action list straight away, but it needs a one-time setup
to write its sidebar tokens into `config.toml`, install the agent view, assign
identities to every existing Space, and bind the picker key:

```sh
herdr plugin action invoke jackfrancisdalton.chromatic-spaces.install
```

That also binds **`prefix+i`** — `ctrl+b` then `i` with Herdr's defaults — to
open the colour picker for the focused Space. Nothing is written to your
`config.toml` unless you ask; if you already have a binding for this action the
plugin leaves your choice alone and says so.

To enable the optional chrome tint:

```sh
herdr plugin action invoke jackfrancisdalton.chromatic-spaces.tint-enable
```

Check everything is working:

```sh
herdr plugin action invoke jackfrancisdalton.chromatic-spaces.doctor
```

### Updating

Run the same install command again — Herdr replaces the managed copy in place:

```sh
herdr plugin install jackfrancisdalton/herdr-chromatic-spaces
```

Your identities, settings and theme backups are preserved.

### Uninstalling

Run `uninstall` first to restore your config, then remove the plugin:

```sh
herdr plugin action invoke jackfrancisdalton.chromatic-spaces.uninstall
herdr plugin uninstall jackfrancisdalton.chromatic-spaces
```

Skipping `uninstall` is not recommended — it would leave sidebar tokens and theme
overrides in `config.toml`. The action restores the file to its exact pre-plugin
state, including deleting any table the plugin created.

### Requirements

| | |
|---|---|
| Herdr | 0.8.0 or newer — the version every call was verified against |
| Python | 3.6 or newer at `/usr/bin/python3` |
| Platforms | macOS and Linux. Not Windows: it uses `fcntl` and a unix socket |

---

## What you get

**Spaces sidebar** — the Space dot sits between the state icon and the name, and
existing branch/git rows are preserved (the second dot below is the Space colour;
the first glyph stays Herdr's state icon):

```
●  ● Website          <- blue dot
   main
●  ● API              <- purple dot
   feature/auth
```

**Agents sidebar** — each Agent carries its parent Space's dot, with Herdr's state
icon still first, so status and workflow read independently:

```
●  ● Claude   Website · 1
●  ● Codex    API · 2
```

### The palette

Twelve pastel hues in the register dev tooling actually uses, drawn from
Catppuccin, Tokyo Night, One Dark, Rosé Pine, Everforest and Dracula, ordered by
hue so the picker reads as a colour wheel:

| | | | |
|---|---|---|---|
| `rose` `#eba0ac` | `peach` `#fab387` | `amber` `#e5c07b` | `sage` `#a6d189` |
| `aqua` `#7fd6c1` | `cyan` `#8be9fd` | `steel` `#8ca0b3` | `azure` `#7aa2f7` |
| `lavender` `#b4befe` | `mauve` `#cba6f7` | `orchid` `#e0a3e8` | `blush` `#f5c2e7` |

Pastels are **safer** here, not just prettier. Every one sits at least 110
perceptual units from gruvbox's status red/green/yellow, where the earlier
saturated palette came as close as 80 — so a Space colour is materially harder to
mistake for an Agent state. A test enforces that margin.

The trade-off is that twelve pastels are inherently less separable than eight
saturated ones, since they share a narrow luminance band: the closest pair
(`mauve`/`orchid`) is only 42 apart. Two mechanisms handle that rather than
compromising the palette:

* **Allocation maximises perceptual distance** from the colours already in use,
  weighting adjacent Spaces double. Six fresh Spaces get rose, cyan, blush, azure,
  sage and mauve — no close pairs at all. Near-duplicates only appear once you
  genuinely have a dozen Spaces.
* **`doctor` warns** about any live pair closer than 80, and `repalette` reassigns.

```bash
main.py repalette --dry-run     # preview
main.py repalette               # snap every Space onto the current palette
```

Run `repalette` after changing `identity.PALETTE`: a colour that is no longer a
palette member has no pre-styled slot of its own, so its dot would borrow a
neighbour's and could collide. It reallocates any collision it creates.

### Light colours cannot wash the chrome out

Pastels are light (luminance 150–215, ~40 higher than the old palette), so an
uncapped blend at `bold` would lift `surface1` into light-theme territory. Each
surface therefore has a luminance ceiling — `panel_bg` 62, `surface_dim` 72,
`surface0` 84, `surface1` 102 — and because luminance is linear in the blend
amount, the maximum safe amount is **solved exactly** rather than clamped by trial.

A useful side effect: at `bold` every one of the twelve reaches its ceiling, so all
Spaces get equally deep chrome and differ only in hue.

### How the colour actually gets on screen

Herdr's sidebar token styling is **static config** — `{ token = "...", fg = "..." }`
— and one `rows` array serves every Space, so a token cannot take its colour from a
metadata value. The plugin therefore gives **each palette slot its own pre-styled
token** (`$sd_blue`, `$sd_cyan`, …), puts all of them in the row with their fixed
`fg`, and at runtime publishes the marker glyph on **only the slot matching that
Space**. One coloured dot renders per row.

That is the "statically configured metadata tokens represent palette slots"
approach, and it is the only way to get a genuine per-Space colour in the sidebar.
The cost is a verbose `rows` array (8 slot tokens) and a palette fixed at install
time — changing the palette means re-running `install`.

**Agent grouping** — a plugin-owned Herdr Agent view sorted
`workspace_order → tab_order → pane_order`, so same-Space Agents are contiguous.
Detection, status, notifications and attention counts are untouched.

**Space switch tint** (optional) — `accent` becomes the Space colour, and
`panel_bg` / `surface_dim` / `surface0` / `surface1` (plus `overlay0` / `overlay1`
for borders and separators) are your theme's dark base blended toward it.

### Tint intensity

`accent` is vivid but **sparse** — Herdr uses it for "highlights, borders, and
navigation UI", so with a single unsplit pane there is very little of it on screen.
The surfaces are what make a Space's colour continuously visible, because the
sidebar is always there. Hence three presets:

| Preset | Surfaces | Borders/separators | Reads as |
|---|---|---|---|
| `subtle` | 8–20% | untinted | a whisper; accent only on borders/highlights |
| `medium` *(default)* | 14–36% | tinted | clearly in a coloured environment |
| `bold` | 22–52% | tinted | unmistakable, still a dark professional UI |

```bash
/usr/bin/python3 src/main.py intensity bold      # or medium / subtle
/usr/bin/python3 src/main.py preview             # ANSI swatches of all three
```

Also available as actions: **Space Tint: Subtle / Medium / Bold** and
**Preview Tint Intensities**. `preview` prints real truecolor blocks for the
focused Space, so you can compare by eye before committing.

Push past `bold` with explicit per-token overrides in `settings.json` (clamped at
0.75, and every generated key is still backed up and restorable):

```json
{ "intensity": "bold", "blend": { "surface1": 0.62, "panel_bg": 0.3 } }
```

### Other ways to make the Space obvious

* **A bolder marker.** The dot is metadata text, so it can be any glyph:
  `dot ●`, `ring ◉`, `square ■`, `bar ▊`, `wide ▊▊`, `block █`.
  `main.py marker bar` — a coloured bar reads far louder than a dot, and it
  repeats on every Agent row belonging to that Space.
* **Outer window title.** On by default: `● Notify — Herdr`.
* **A toast on every Space change.** `main.py announce on`. This needs Herdr's own
  `ui.toast.delivery` set to `"herdr"` in `config.toml`; the plugin tells you so
  and **will not change that setting for you**, since it also governs your agent
  notifications.

What Herdr 0.8.0 cannot do, so the plugin does not fake it: colour the workspace
*name* per Space (token styling is static config), recolour `text`/`subtext0`
without hurting readability, use `red`/`green`/`yellow`/`peach` (semantic status),
or paint terminal content inside a pane — applications there keep rendering their
own output.

---

## Actions

| Action | Purpose |
|---|---|
| `install` | Merge sidebar tokens + bind `prefix+i` + install Agent view + assign identities |
| `set-identity` | Open the colour picker popup for the current Space |
| `auto-assign` | Give every Space without an identity a default colour |
| `tint-enable` / `tint-disable` | Turn the chrome tint on/off |
| `intensity-subtle` / `-medium` / `-bold` | How strongly the Space colour shows |
| `preview-tint` | Print swatches of all three intensities |
| `repalette` (CLI) | Snap every Space onto the current palette |
| `theme-restore` | Restore the exact pre-plugin theme values |
| `show-all-agents` / `show-current-space-agents` | All Spaces, or only the focused one |
| `open-agent-board` | Collapsible per-Space Agent Board popup |
| `bind-picker-key` / `unbind-picker-key` | Add/remove the picker keybinding |
| `doctor` | Full diagnostic |
| `uninstall` | Undo every config/metadata/view change |

Extra CLI-only subcommands (`/usr/bin/python3 src/main.py …`):
`apply-identity --workspace wG --colour purple`, `list`, `reconcile`,
`sidebar-install`, `sidebar-remove`, `view-clear`, `state`, `board --once`.

Colours accept a palette name — `rose`, `peach`, `amber`, `sage`, `aqua`, `cyan`,
`steel`, `azure`, `lavender`, `mauve`, `orchid`, `blush` — or any `#rrggbb` / `#rgb`
hex. A custom hex is used **exactly**
for the chrome tint; its sidebar dot borrows the nearest palette slot, because only
palette slots have a pre-styled token of their own. `list` shows every Space's
colour and slot, and `doctor` reports the slot in use.

### Picker keybinding

`install` binds the picker to **`prefix+i`** (i.e. `ctrl+b` then `i` with the
default prefix) by appending a marked `[[keys.command]]` block to `config.toml`.
It is plugin-managed, so `uninstall` removes it again — nothing to hand-edit.

```bash
herdr plugin action invoke jackfrancisdalton.chromatic-spaces.bind-picker-key      # default prefix+i
herdr plugin action invoke jackfrancisdalton.chromatic-spaces.unbind-picker-key
/usr/bin/python3 src/main.py keybind-install --key prefix+shift+i    # a different key
```

If you had already bound this action to a key yourself, the plugin leaves your
choice alone and says so. `doctor` reports the current binding.

A keybinding change is picked up by `server.reload_config`, which the plugin
calls; if the key doesn't respond, reload from the client with
`prefix+shift+r`.

---

## Config safety

`config.toml` is edited **surgically**, never regenerated:

1. the file is parsed line-oriented, so comments, ordering, blank lines and
   unrelated tables survive byte-for-byte;
2. only keys the plugin owns are rewritten;
3. the candidate file is validated by **`herdr config check` itself** before
   anything is written — and validation is *baseline-aware*, so a pre-existing
   warning in your config doesn't block the plugin, while any diagnostic the
   plugin would introduce does;
4. the write is `temp file + rename` (atomic);
5. a full timestamped copy is kept in the state dir (last 10).

Restoration distinguishes **"key was absent"** from **"key was present with
value X"**, so removing the plugin puts the file back exactly — including
deleting a `[theme.custom]` table the plugin created.

**Manual edits are respected.** The plugin records the last value it wrote for
each key. If you change one of those keys yourself, the plugin warns and refuses
to overwrite it:

```
WARN theme keys were modified outside the plugin; not overwriting.
     theme.custom.accent (expected '#a970ff', found '#123456').
     Re-run with --force to take them over.
```

Keys the plugin may write: `theme.custom.{accent,panel_bg,surface_dim,surface0,surface1}`,
`ui.accent`, `ui.sidebar.spaces.rows`, `ui.sidebar.agents.rows`, any existing
`ui.sidebar.agents.rows_by_agent.*` entry (see below), and one marked
`[[keys.command]]` block for the picker keybinding. Optionally
`theme.custom.overlay0/overlay1` if you enable `tint_overlays`.

### Why `rows_by_agent` is patched

`ui.sidebar.agents.rows_by_agent.<agent>` **fully replaces** `rows` for a
matching agent. A config with an existing `claude` entry would show the emoji for
every agent *except* Claude if only `rows` were patched. The plugin therefore
patches `rows` **and every `rows_by_agent` entry that already exists**. It never
creates new `rows_by_agent` entries — plain `rows` covers Codex, Gemini and
everything else, so the feature stays agent-agnostic.

---

## Settings

Optional `settings.json` in the plugin config dir
(`herdr plugin config-dir jackfrancisdalton.chromatic-spaces`):

```json
{
  "marker": "●",
  "intensity": "medium",
  "theme_base": "auto",
  "blend": {},
  "tint_overlays": null,
  "announce": false,
  "window_title": true,
  "window_title_suffix": " — Herdr"
}
```

`marker` is the glyph drawn in the Space's colour. Change it if it reads too close
to Herdr's state icon — `"◆"`, `"■"` and `"▊"` all work, as does any single-width
character. It applies immediately (metadata only, no config change) on the next
reconcile or focus change.

`theme_base` is the dark colour the Space colour is blended into. `auto` looks it
up from `theme.name` (gruvbox `#282828`, tokyo-night `#1a1b26`, catppuccin
`#1e1e2e`, …) and falls back to `#1e1f22`. Set an explicit `#rrggbb` to tune.
Raise the `blend` fractions for a stronger tint; lower them for subtler.

`tint_overlays` is `null` by default, meaning it follows the intensity preset
(off for `subtle`, on for `medium`/`bold`). Force it with `true`/`false` if a theme
uses those slots for dim state text.

State lives in `HERDR_PLUGIN_STATE_DIR`
(`~/.local/state/herdr/plugins/jackfrancisdalton.chromatic-spaces/`): `state.json` holds the
identity map keyed by **workspace ID**, the theme backup, and the last values
written. Nothing durable is stored in the plugin source directory.

---

## Persistence and lifecycle

Herdr's workspace/pane metadata is **runtime-only and does not survive a server
restart**, so the plugin's `state.json` — not Herdr — is the database of record.
The `[[startup]]` hook re-runs `reconcile` after session restore, which:

1. loads persistent identities;
2. assigns defaults to any unknown Space;
3. republishes all workspace metadata;
4. republishes all Agent pane metadata;
5. reapplies the Agent view;
6. reapplies the focused Space's tint if enabled.

This is idempotent — running it repeatedly changes nothing.

Identity is keyed on the **workspace ID** (`w4`), so renaming `Website` to
`Marketing Site` leaves the emoji and colour untouched. Closing a Space keeps its
identity, so a restored Space looks the same.

Event hooks: `workspace.focused`, `workspace.created`, `workspace.renamed`,
`workspace.closed`, `pane.moved`, `pane.agent_detected`.

`pane.created` and `pane.closed` are deliberately **not** hooked: no agent exists
yet at creation (`pane.agent_detected` covers it), and Herdr drops pane metadata
with the pane. Hooking them would spawn a process per pane churn for no gain.

---

## Efficiency

`workspace.focused` can fire often, so:

* every hook re-reads the **authoritative** focused workspace instead of trusting
  its (possibly stale) event payload;
* all mutations serialise on one `flock`;
* if the resulting theme values are already active, the hook exits silently — no
  write, no reload, no log line.

Measured on a representative session:

| Scenario | Config writes / reloads |
|---|---|
| 6× focus of the already-focused Space | **0** |
| Burst of 10 focus changes ending where it started | **0** |
| 8 focus changes across 8 different Spaces | **7** (one per genuine change) |

---

## Pairs with Turbo Palette

[Turbo Palette](https://github.com/jackfrancisdalton/herdr-turbo-palette) is a
fuzzy-finder that jumps to any Space, tab, agent or pane by name. It reads the
same `space_colour` workspace metadata this plugin publishes, so **the colours
agree** — a Space marked cyan here shows as cyan in the palette.

Neither plugin needs the other:

- **On its own**, Turbo Palette assigns colours from a built-in set of twelve
  hues — deliberately *the same twelve* Chromatic Spaces uses, so it looks
  consistent either way.
- **Together**, any Space you've given an identity keeps it in the palette; any
  Space without one gets a colour from the built-in set.

`style.space_colours` in Turbo Palette controls how much it defers — `auto`
(the default, correct both ways), `identity` (only colours the sidebar shows),
or `builtin` (always its own).

---

## Known limitations

These are real constraints of the Herdr 0.8.0 plugin API, not oversights.

1. **No native collapsible group headers.** There is no plugin API to inject
   group headers or collapse controls into the built-in Agents sidebar. Instead
   the plugin uses native Space ordering and repeats the Space emoji on each
   Agent row. If you want true collapsing, use the optional **Agent Board**
   (`open-agent-board`) — a read-only popup with real per-Space collapsing that
   sits *alongside*, and does not replace, Herdr's Agent detection or status.

2. **No per-Space token colour in the sidebar.** Sidebar token styling
   (`{ token = "workspace", fg = "…" }`) is *static config*, and one `rows` array
   serves every Space, so a per-Space foreground colour is impossible. The emoji
   is the per-row identity marker; the active Space's theme tint is the colour
   cue. A `space_colour` token is published as metadata for other tools, but
   Herdr cannot colour a row from it.

3. **`config.toml` is global across sessions.** Named sessions have their own
   `session.json`, socket and logs, but **no per-session config**. If two Herdr
   sessions run at once, each one's `workspace.focused` hook writes the same
   theme keys and they will fight. Use the dynamic tint with a single active
   session; `doctor` warns when more than one session is running.

4. **No theme introspection API.** Nothing returns the active theme's computed
   colours, so the dark blend base is looked up from `theme.name` and is
   overridable via `settings.theme_base`. If you use a theme not in the table,
   set it explicitly.

5. **No `agent.view.get`.** View ownership cannot be read back, so `doctor`
   reports what the plugin believes it installed. `view-clear` only clears the
   view when the plugin's own state says it owns one.

6. **`theme.auto_switch`** can swap the base theme underneath the derived
   surfaces. `doctor` warns if it is enabled.

7. **`ui.agent_panel_sort`.** Herdr defaults this to `"priority"` (attention queue).
   The plugin installs a Space-ordered Agent view, but if the Agents panel still
   shows an attention queue, set `ui.agent_panel_sort = "spaces"`. The plugin
   does **not** change this setting for you — it's your explicit choice — and
   `doctor` flags it.

8. **The palette is fixed at install time, and nearly at the cap.** Rows allow at
   most 16 tokens, and 12 slots plus `state_icon`, `workspace` and `tab` is **15** —
   one spare. Adding a 13th colour, or another token to the Agents row, will make
   `_check_limits` refuse (loudly, rather than silently truncating). Changing
   `identity.PALETTE` means re-running `sidebar-install` and `repalette`.

9. **Empty slot tokens.** Seven of the eight slot tokens carry no value for any
   given Space. Herdr skips valueless custom tokens (the same way an optional
   `$jj_status` token behaves), so no gaps should appear — but this is the one
   behaviour that could only be confirmed visually, not from the API. If you see
   stray spacing before a Space name, say so and the palette can be trimmed.

10. **macOS/Linux only**, and it uses `/usr/bin/python3` (stdlib only, no
   packages). On Linux, adjust the interpreter path in `herdr-plugin.toml` if
   `/usr/bin/python3` is absent.

---

## Layout

```
herdr-chromatic-spaces/
├── herdr-plugin.toml       manifest: startup, 6 events, 11 actions, 2 panes
├── src/
│   ├── main.py             subcommand dispatch for every manifest command
│   ├── ctx.py              env/paths, settings, logging, flock, atomic write
│   ├── rpc.py              NDJSON socket client for the Herdr API
│   ├── state.py            durable state in HERDR_PLUGIN_STATE_DIR
│   ├── identity.py         palette, emoji pool, default allocation
│   ├── theme.py            colour blending + per-theme dark bases
│   ├── config_patch.py     backup/restore, conflict detection, row merging
│   ├── toml_edit.py        surgical comment-preserving TOML editing
│   ├── metadata.py         workspace/pane metadata publication + reconcile
│   ├── agent_view.py       native Agent projection
│   ├── picker.py           curses identity picker (popup pane)
│   └── board.py            optional collapsible Agent Board (popup pane)
├── tests/                  87 tests, stdlib unittest
└── docs/herdr-api-findings.md
```

## Tests

```bash
python3 tests/test_toml_edit.py    # 28
python3 tests/test_plugin.py       # 59
```

Coverage includes state serialization, identity stability across rename, default
allocation, pane identity inheritance and re-parenting, colour blending, config
patching against **seven** different real-world config fixtures, byte-exact
restoration, preservation of unrelated config and comments, idempotent sidebar
installation, idempotent metadata reconciliation, the Agent view definition,
conflict detection and `--force`, and that duplicate focus events cause no extra
reload. Config fixtures are validated by the real `herdr config check` binary.
