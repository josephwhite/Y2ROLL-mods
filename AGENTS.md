# Agent Development Guide

A file for [guiding coding agents](https://agents.md/).

## Individual Mods
- [`josephwhite-ArchipelagoRandomizer`](docs\trough\AGENTS-ArchipelagoRandomizer.md): Archipelago Multiworld Randomizer integration
- [`josephwhite-mod_manager`](docs\trough\AGENTS-mod_manager.md): GUI mod and config manager in Options menu
- [`josephwhite-player_skins`](docs\trough\AGENTS-player_skins.md): Custom marble color/texture

## Session & Repo Guidelines

- Never commit/push/open PRs/open issues.
- Maintain `commit.txt` as a final-state changelog:
    - First line is always a 2-8 word title for the summary of changes or the most important change
    - One [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/#specification) bullet per committed change, in final overview form. 
    - No intermediate/journey states and iteration history.

## Build & Verify

```ps1
# Install mods (2 mod directories specified)
python patch_pck.py --pck "<path-to-y2roll.pck>" --modloader-dir "<path-to-gml-addons>" --mod-dir "<path-to-mod-dir>" --mod-dir "<path-to-another-mod-dir>"
# Restore Y2ROLL 
python patch_pck.py --restore --pck "<path-to-y2roll.pck>"
```

Verify after launch.
- Clean log = no `SCRIPT ERROR` lines.
- `DONE: Loaded all meta data`.

 Direct `Start-Process y2roll.exe` stalls. Launch via Steam.

Log locations (`user://` = Godot app data dir):
- Windows: `%APPDATA%\Godot\app_userdata\Y2ROLL\logs\godot.log`
- Linux: `~/.local/share/godot/app_userdata/Y2ROLL/logs/godot.log`

## Tools

- `pwsh`
- [`pre-commit`](pre-commit-config.yaml)

### Commands
#### pre-commit
```bash
# Setup pre-commit
pip install pre-commit
pre-commit install
pre-commit install-hooks # pre-build the gdtoolkit 3.6.0 env

# Run pre-commit
pre-commit run
```
#### Packaging mods to zip
```ps1
.\build.ps1
```
## Critical Constraints

- Godot 3 export build never loads from the unpacked tree. All mod files must be injected into the PCK via `patch_pck.py`.
- **Config bypass** — GML config bugs (see BUGS.md) are bypassed by reading/writing `settings.json` directly via `File` API (`user://configs/<mod_id>/settings.json`). Keep config schemas flat (nested objects unsupported → dot-path naming).
- **ScrollContainer must have exactly one child** — switch views by reparenting, not `visible` (Godot 3 sizes scroll range from ALL children's min-size, no visibility check).
- **Compiled menus: reader-proof only** — runtime menus are `.gdc` bytecode. State like `options_menu.focused_menu_index` persists stale across in-session opens and has no `setget` — child setters, `Object.set()`, and shadow re-arms never intercept base internals (all proven dead). Fix reads, not writes. `.gdc` method overrides can silently never dispatch (`_set_submenu_menu_open` override, observed 2026-09-22) — prefer connecting a signal the game already emits: clamp `focused_menu_index` on `visibility_changed` (fires during `set_visible`, before the compiled nav walk). Never pad `%Buttons` with fabricated items — the compiled nav probes consecutive indexes and needs a real item with a `FOCUS_ALL` child per index (bare Controls → `Could not find valid focus target` + native crash). Overlay panels must grab focus on open (`focus_mode = ALL`) or Esc hits the menu behind them.

## References

### Godot
- [Godot 3.6 Docs](https://docs.godotengine.org/en/3.6)
### Godot Addons/Libs/Tools
- [GodotAP (3.6 downpatch)](https://github.com/josephwhite/GodotAP/tree/downpatch-3.6.0)
- [GDScript Toolkit](https://github.com/Scony/godot-gdscript-toolkit/tree/3.x)
    - [gdlint Docs](https://github.com/Scony/godot-gdscript-toolkit/wiki/3.-Linter) (linter only; no formatter is run)
### Y2ROLL
- [Dev tool for creating custom Y2ROLL levels](https://codeberg.org/MenacingMecha/y2r-level-compiler)
- [APWORLD for Y2ROLL Archipelago Mod](https://github.com/josephwhite/Archipelago/tree/y2roll/worlds/y2roll)
