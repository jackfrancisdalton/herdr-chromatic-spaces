# Herdr Chromatic Spaces

Give every Herdr Space its own persistent colour and emoji — coloured dots in the
sidebar, agents grouped by Space, and an optional chrome tint that shifts with
every Space switch.

https://github.com/user-attachments/assets/3d87dc3d-2317-404d-8b13-8a2bb62bf0a0

Herdr's semantic status colours (`red`, `green`, `yellow`, `peach`) and its
`text` / `subtext0` slots are **never written**. A blue Website Space still shows
a red blocked Agent.

---

## Install

### From GitHub

```sh
herdr plugin install jackfrancisdalton/herdr-chromatic-spaces
```

### From a zip

No build step, no dependencies — Python standard library only, so unzipping is
the install.

```sh
unzip herdr-chromatic-spaces.zip -d ~/herdr-plugins/
herdr plugin link ~/herdr-plugins/herdr-chromatic-spaces
```

Keep the folder where it is; `plugin link` points at it rather than copying it.

### Then run install

The plugin is in Herdr's action list straight away, but needs a one-time setup to
write its sidebar tokens into `config.toml`, install the agent view, assign
identities to every existing Space, and bind the picker key:

```sh
herdr plugin action invoke jackfrancisdalton.chromatic-spaces.install
```

That also binds **`prefix+i`** — `ctrl+b` then `i` with Herdr's defaults — to
open the colour picker for the focused Space. If you already have a binding for
this action the plugin leaves your choice alone and says so.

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

Skipping `uninstall` would leave sidebar tokens and theme overrides in
`config.toml`. The action restores the file to its exact pre-plugin state,
including deleting any table the plugin created.

### Requirements

| | |
|---|---|
| Herdr | 0.8.0 or newer — the version every call was verified against |
| Python | 3.6 or newer at `/usr/bin/python3` |
| Platforms | macOS and Linux. Not Windows: it uses `fcntl` and a unix socket |

---

## What you get

**Spaces sidebar** — a coloured dot sits between the state icon and the Space
name. Existing branch/git rows are preserved:

```
●  ● Website          <- blue dot
   main
●  ● API              <- purple dot
   feature/auth
```

**Agents sidebar** — each Agent carries its parent Space's dot, with Herdr's
state icon still first, so status and workflow read independently:

```
●  ● Claude   Website · 1
●  ● Codex    API · 2
```

**Agent grouping** — a plugin-owned Agent view sorted by
`workspace → tab → pane` order, so same-Space Agents are always contiguous.
Detection, status, notifications and attention counts are untouched.

**Space switch tint** (optional) — `accent` becomes the Space colour, and
`panel_bg` / `surface_dim` / `surface0` / `surface1` are your theme's dark base
blended toward it.

---

## The palette

Twelve pastel hues drawn from Catppuccin, Tokyo Night, One Dark, Rosé Pine,
Everforest and Dracula, ordered by hue so the picker reads as a colour wheel:

| | | | |
|---|---|---|---|
| `rose` `#eba0ac` | `peach` `#fab387` | `amber` `#e5c07b` | `sage` `#a6d189` |
| `aqua` `#7fd6c1` | `cyan` `#8be9fd` | `steel` `#8ca0b3` | `azure` `#7aa2f7` |
| `lavender` `#b4befe` | `mauve` `#cba6f7` | `orchid` `#e0a3e8` | `blush` `#f5c2e7` |

Pastels are **safer** here, not just prettier. Every one sits at least 110
perceptual units from gruvbox's status red/green/yellow — so a Space colour is
materially harder to mistake for an Agent state. A test enforces that margin.

Allocation maximises perceptual distance from the colours already in use,
weighting adjacent Spaces double. `doctor` warns about any live pair closer than
80, and `repalette` reassigns.

---

## Tint intensity

Three presets control how strongly the Space colour shows in Herdr's chrome:

| Preset | Surfaces | Borders/separators | Reads as |
|---|---|---|---|
| `subtle` | 8–20% | untinted | a whisper; accent only on borders/highlights |
| `medium` *(default)* | 14–36% | tinted | clearly in a coloured environment |
| `bold` | 22–52% | tinted | unmistakable, still a dark professional UI |

```sh
herdr plugin action invoke jackfrancisdalton.chromatic-spaces.intensity-subtle
herdr plugin action invoke jackfrancisdalton.chromatic-spaces.intensity-medium
herdr plugin action invoke jackfrancisdalton.chromatic-spaces.intensity-bold
herdr plugin action invoke jackfrancisdalton.chromatic-spaces.preview-tint
```

`preview-tint` prints real truecolor swatches of all three intensities for the
focused Space, so you can compare by eye before committing.

Push past `bold` with explicit per-token overrides in `settings.json` (clamped
at 0.75, every generated key is still backed up and restorable):

```json
{ "intensity": "bold", "blend": { "surface1": 0.62, "panel_bg": 0.3 } }
```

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
| `theme-restore` | Restore the exact pre-plugin theme values |
| `show-all-agents` / `show-current-space-agents` | All Spaces, or only the focused one |
| `open-agent-board` | Collapsible per-Space Agent Board popup |
| `bind-picker-key` / `unbind-picker-key` | Add/remove the picker keybinding |
| `doctor` | Full diagnostic |
| `uninstall` | Undo every config/metadata/view change |

Colours accept a palette name (`rose`, `peach`, `amber`, `sage`, `aqua`, `cyan`,
`steel`, `azure`, `lavender`, `mauve`, `orchid`, `blush`) or any `#rrggbb` /
`#rgb` hex. A custom hex is used exactly for the chrome tint; its sidebar dot
borrows the nearest palette slot. `doctor` reports the slot in use.

### Picker keybinding

`install` binds the picker to **`prefix+i`** by appending a marked
`[[keys.command]]` block to `config.toml`. It is plugin-managed, so `uninstall`
removes it — nothing to hand-edit. To bind a different key:

```sh
herdr plugin action invoke jackfrancisdalton.chromatic-spaces.unbind-picker-key
herdr plugin action invoke jackfrancisdalton.chromatic-spaces.bind-picker-key
```

If the key doesn't respond after binding, reload with `prefix+shift+r`.

---

## Settings

Optional `settings.json` in the plugin config dir
(`herdr plugin config-dir jackfrancisdalton.chromatic-spaces`):

```json
{
  "marker": "■",
  "intensity": "medium",
  "theme_base": "auto",
  "blend": {},
  "tint_overlays": null,
  "announce": false,
  "window_title": true,
  "window_title_suffix": " — Herdr"
}
```

`marker` — the glyph drawn in the Space's colour. Any single-width character
works; `"◆"`, `"■"` and `"▊"` are popular alternatives. Applies immediately on
the next reconcile or focus change.

`theme_base` — the dark colour Space colours are blended into. `auto` derives it
from `theme.name` (gruvbox `#282828`, tokyo-night `#1a1b26`, catppuccin
`#1e1e2e`, …) and falls back to `#1e1f22`. Set an explicit `#rrggbb` to tune.

`tint_overlays` — `null` follows the intensity preset (off for `subtle`, on for
`medium`/`bold`). Force with `true`/`false` if your theme uses overlay slots for
dim state text.

State lives at
`~/.local/state/herdr/plugins/jackfrancisdalton.chromatic-spaces/` — nothing
durable is stored in the plugin source directory.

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

## Config safety

`config.toml` is edited **surgically**, never regenerated:

1. The file is parsed line-oriented — comments, ordering, blank lines and
   unrelated tables survive byte-for-byte.
2. Only keys the plugin owns are rewritten.
3. The candidate file is validated by **`herdr config check` itself** before
   anything is written — baseline-aware, so a pre-existing warning in your config
   doesn't block the plugin.
4. The write is `temp file + rename` (atomic).
5. A full timestamped backup is kept in the state dir (last 10).

Restoration distinguishes **"key was absent"** from **"key was present with
value X"**, so removing the plugin puts the file back exactly — including
deleting a `[theme.custom]` table the plugin created.

**Manual edits are respected.** If you change a key the plugin owns, it warns
and refuses to overwrite:

```
WARN theme keys were modified outside the plugin; not overwriting.
     theme.custom.accent (expected '#a970ff', found '#123456').
     Re-run with --force to take them over.
```

---

## Known limitations

These are real constraints of the Herdr 0.8.0 plugin API, not oversights.

1. **No native collapsible group headers.** The plugin uses native Space ordering
   and repeats the Space emoji on each Agent row. For true collapsing, use
   `open-agent-board` — a read-only popup with real per-Space collapsing.

2. **No per-Space token colour in the sidebar.** Sidebar token styling is static
   config; one `rows` array serves every Space. The emoji is the per-row identity
   marker; the active Space's tint is the colour cue.

3. **`config.toml` is global across sessions.** If two Herdr sessions run at
   once, concurrent `workspace.focused` hooks will fight over the same theme keys.
   Use the tint with a single active session; `doctor` warns when more than one
   session is running.

4. **No theme introspection API.** The dark blend base is looked up from
   `theme.name`. If you use a theme not in the built-in table, set `theme_base`
   explicitly in `settings.json`.

5. **macOS/Linux only.** Uses `/usr/bin/python3` (stdlib only, no packages) and a
   unix socket. On Linux, adjust the interpreter path in `herdr-plugin.toml` if
   `/usr/bin/python3` is absent.

---

## Development

```sh
python3 -m unittest discover -s tests -t tests
```

118 tests, standard library only. Coverage includes state serialisation, identity
stability across rename, default allocation, colour blending, config patching
against seven real-world config fixtures, byte-exact restoration, idempotent
reconciliation, and that duplicate focus events cause no extra config reload.
Config fixtures are validated by the real `herdr config check` binary.

```
herdr-chromatic-spaces/
├── herdr-plugin.toml       manifest: startup, 6 events, 13 actions, 2 panes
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
├── tests/
└── docs/herdr-api-findings.md
```

---

## Licence

MIT — see [LICENSE](LICENSE).
