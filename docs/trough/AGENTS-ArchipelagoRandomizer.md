# josephwhite-ArchipelagoRandomizer

Archipelago integration mod for Y2ROLL.

## Architecture

**Entry point:** `mod_main.gd` connects to `tree.node_added` in `_ready()`, dispatches to handlers based on node type. Config read from `settings.json` via `_load_custom_config()` helper.

**GodotAP embed**:
- Vendored from [repo](https://github.com/josephwhite/GodotAP/commits/downpatch-3.6.0/)
    - Current commit pinned: `4c0bc11`
- **Do NOT hand-patch the vendored `godot_ap/`** — it is a byte copy of upstream so future pulls apply cleanly. Re-sync from a real SHA and re-verify hashes on every pull.
    - No local edits here. Report bugs/feature asks to upstream or change vendor source.
- **Bootstrap** — `call_deferred("_bootstrap_ap")` adds an `archipelago.tscn` instance as a **direct root child** named `"Archipelago"` (mod nodes live under `ModLoader`, so `self.add_child` fails `Util._get_ap()`'s root lookup). Deferred because sync `root.add_child` in `_ready()` hits root's blocked state (node.cpp:1328) and silently drops the node. Logs `is_inside_tree()` success/failure.
- **casus gate**
    - `casus.DISABLE_BITWISE_OPERATIONS = true` at bootstrap. **Required — without it the three stock bit-op fallbacks in `util.gd` crash the custom build.**
- **Links** — `DeathLink` / `TrapLink` / `KnockbackLink` tags are synced in `_sync_ap_tags()`. KnockbackLink is receive-only: enable from slot data `knockback_link` (or `knockbacklink_control = "Force on"`), then apply `conn.knockbacklink`'s `Vector3` as a one-shot `apply_central_impulse` on the tracked player. GodotAP handles payload validation and per-session self-skip; do not parse `bounce` manually.
- **ECFG registration** — `patch_pck.py` registers GML + GodotAP global `class_name`s in `project.binary`. If AP is absent, stale AP registrations AND stale AP mod files from an earlier patch are stripped. No collisions with the game's classes.
- **Injection exclusions** — `patch_pck.py` `is_mod_file_excluded()` skips `.import`/`.imported`, `godot_ap/ui/themes/`, `godot_ap/ui/refresh*.png`, `.git`/`.import` dirs (raw PNGs/themes not runtime-loadable in the PCK).
- **Boot smoke test** — AP `_ready()` calls `_create_socket()` → `WebSocketClient.new()`. Clean boot log = module present; a `SCRIPT ERROR` on that line = WebSocketClient missing from export (hard blocker for networking). Expected TLS `-29184` ERR_PRINT only on live connect (wss→ws fallback, normal).

**Connect menu** (`menus/ap_connect_menu.tscn` + `.gd`, injected by `_inject_ap_button`):
- Button-triggered — `AP` Button appended to CampaignMenu `Items/BottomBar` (`focus_mode = FOCUS_NONE`; click-only v1). Panel instanced as last child of CampaignMenu; duplicate guarded via `has_node("APConnectPanel")`.
- **CampaignMenu focus model** — single-Control focus UI (`set_is_menu_open()` → `self.grab_focus()`). Panel root must set `focus_mode = ALL` + grab focus on open, else Esc closes the campaign menu behind the overlay. `hide` → parent `grab_focus()`; `visibility_changed` auto-hides panel. Esc while a LineEdit has focus: first Esc releases it, second closes.
- Views — disconnected: 4 fields + Connect/Disconnect/Back, status from `connect_step`, errors from `connectionrefused`. Connected (button reads `AP✓`): fields hidden, Disconnect enabled.
- All LineEdits `text_entered` → `_on_connect_pressed`. Disconnected idle StatusLabel shows "Enter server details, then press CONNECT." hint.

### Key facts

**Background Viewport** is named `BackgroundContainer` (ViewportContainer) and `BackgroundViewport` (Viewport, unique_name). Background scenes loaded via `BackgroundHelper.get_scene_path(theme)`.

- **Moon nodes** exist in 3 backgrounds:
    - `purple_mountains.tscn` (MoonOrigin/Moon)
    - `night_city.tscn` (MoonOrigin/Moon)
    - `starry_space.tscn` (direct child)

**Floor materials** — use `n64_lit.shader` with `checker_marble.webp` albedo. Shader has `uv_pan_velocity` uniform in `vertex()`. `BackgroundHelper.override_level_geometry_materials_for_theme()` swaps materials per theme.

**SpatialMaterial** does NOT support `set_shader_param()`. Use `.albedo_color` directly.

**KillPlane** — `player_fell_out` signal available. Hook it when detected in `_on_node_added`.

## Config

Config read from `user://configs/josephwhite-ArchipelagoRandomizer/settings.json` (bypasses GML default.json regeneration bug).
