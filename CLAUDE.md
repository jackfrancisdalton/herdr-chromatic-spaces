# Contributing to this plugin

The README explains the plugin to a user; this explains it to whoever is changing
it. Read `docs/herdr-api-findings.md` before touching anything that talks to Herdr
— it records what was verified against the binary, and several findings cost real
effort to discover.

## What it is

Per-space emoji + colour identity for Herdr: coloured dot in the sidebar, agent-row
inheritance, space-grouped agent view, and optional chrome tint on space switch.
Plugin id `jackfrancisdalton.chromatic-spaces`, version 1.0.0.

## Non-negotiables

- **Python standard library only, 3.6+.** Every command uses `/usr/bin/python3`
  directly — no launcher, no packages, no `[[build]]` section.
- **Every mutation runs under `ctx.Lock`.** Multiple hooks can fire concurrently;
  the file lock serialises all state and config writes. Never bypass it.
- **Config edits go through `config_patch.py`.** It validates via `herdr config check`
  before writing, takes a backup, and detects external modifications. Never write
  `config.toml` directly.
- **`uninstall` must be reversible.** The plugin records the exact pre-plugin value
  of every key it touches (including "was absent"). Restoration must be byte-exact.

## Things that will bite you

Each of these was a real bug, not a hypothetical:

- **`workspace.focused` fires on every focus change, including repeat focuses.**
  The hook compares resulting theme values against what is already active and exits
  silently if nothing changed — no write, no reload. Remove that guard and the
  config reloads on every tab click.
- **Herdr metadata is runtime-only.** `session.snapshot` workspace/pane metadata
  does not survive a server restart. `state.json` is the database of record; the
  `[[startup]]` `reconcile` hook re-publishes everything from it after restore.
- **The sidebar `rows` array is static config.** One array serves every Space, so
  per-Space foreground colours are impossible. The plugin gives each palette slot
  its own pre-styled token (`$sd_blue`, etc.) and publishes only the matching
  slot's glyph at runtime. Changing the palette means re-running `sidebar-install`.
- **`rows_by_agent` fully replaces `rows` for matching agents.** If a user has a
  `rows_by_agent.claude` entry, patching only `rows` leaves Claude without the
  marker. The plugin patches `rows` and every pre-existing `rows_by_agent` entry,
  but never creates new ones.
- **Two sessions fight over `config.toml`.** Named sessions share one config file;
  concurrent `workspace.focused` hooks from two sessions will overwrite each other.
  `doctor` warns when more than one session is detected.
- **Luminance ceilings are solved exactly, not clamped.** At `bold` intensity every
  palette colour hits its ceiling — they differ only in hue, not depth. Change the
  blend fractions and re-derive the ceiling if you change the palette.

## Testing

```sh
python3 -m unittest discover -s tests -t tests     # 118 tests, stdlib only
```

Config fixtures are validated by the real `herdr config check` binary. The suite
covers state serialisation, identity stability across rename, default allocation,
colour blending, config patching against seven real-world config fixtures,
byte-exact restoration, and idempotent reconciliation.

## Verifying live

```sh
python3 src/main.py doctor
herdr plugin action invoke jackfrancisdalton.chromatic-spaces.doctor
```

To test the picker without touching your live config:

```sh
herdr plugin action invoke jackfrancisdalton.chromatic-spaces.set-identity
```

## Working in a live session

- **`~/.config/herdr/plugins/config/jackfrancisdalton.chromatic-spaces/settings.json`
  is the user's config.** Read it before assuming anything about state; do not
  delete it without asking.
- State lives in `~/.local/state/herdr/plugins/jackfrancisdalton.chromatic-spaces/`.
  Clear `usage.json` and the theme backup after testing to avoid polluting the
  user's undo history.
- Run `uninstall` before unlinking when testing the full lifecycle — unlinking
  without it leaves sidebar tokens and theme overrides in `config.toml`.

## Layout

`src/` is small modules with one job each: `main.py` dispatches, `ctx.py` holds
env/paths/settings/locking, `rpc.py` talks to the Herdr socket, `state.py` owns
the durable identity map, `identity.py` owns the palette and allocation,
`theme.py` handles colour blending, `config_patch.py` edits `config.toml`,
`toml_edit.py` is the surgical TOML writer, `metadata.py` publishes workspace/pane
metadata, `agent_view.py` manages the native agent projection, `picker.py` and
`board.py` are the two popup panes.
