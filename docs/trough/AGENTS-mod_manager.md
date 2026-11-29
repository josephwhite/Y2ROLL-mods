# josephwhite-mod_manager

[`README.md`](./josephwhite-mod_manager/README.md)

## Architecture

**Entry point:** `mod_main.gd` connects to `tree.node_added`, detects when the OptionsMenu (`initialize()` method + parent named `"MainMenu"`) appears, then calls `_inject_mod_manager_button`. Guard: `node.get_parent().name == "MainMenu"` (PauseMenu's OptionsMenu also has `initialize()` — injecting there segfaulted).

**Injection flow:**
1. Add "MODS" separator label + "Mod Manager" toggle button to `%Buttons`
2. Wire focus/sfx/description effects same way game does for its own buttons
3. Instance the panel scene (`mod_manager_panel.tscn`), add it to MainMenu

**Injection flow (single path):**
- `mod_main.gd` — active path. Uses `node_added` signal + `call_deferred`
- The installed script extension is `extensions/options_menu_fix.gd` (`_get_button` override only). The former `options_menu_extension.gd` backup path was deleted — it was never installed and duplicated the same injection.

**Panel** (`scenes/mod_manager_panel.gd`):
- Two views: mod list (enabled/disabled) and config/info view
- Back button navigates config→list or closes. Dirty config prompts discard (`"back"`); a pending mod toggle prompts restart (`"restart"`) with Quit/Later across `ConfirmHost` (its own VBox above the footer, so it stays visible in both views). Esc routes through `_on_back_pressed`, so it honors both prompts.
- **Mod toggles are boot-time only** — `ModLoaderUserProfile.enable_mod/disable_mod` only flips `is_active` in the profile JSON + `ModData`; loaded mods keep running until the next launch. The panel snapshots profile state on the FIRST open (not per open) and diffs against it (`_recompute_restart_required`), so the warning survives close/reopen. Quit path calls `ap_disconnect()` on the root `Archipelago` node (duck-typed, no AP dependency) before `get_tree().quit()`. Live unload (`ModLoaderModManager.disable_mod`/`reload_mods`) is deliberately NOT used — GML warns it breaks mods, enabling needs a reload, and AP's injected root node/UI have no `_disable`.
- Status label never claims config needs a restart — Mod Manager hot-writes `settings.json` on Save (`_on_save_config`, `File.WRITE`); mods pick it up at the next Campaign Menu entry (`_refresh_config`/AP tag sync). The restart notice only appears while a mod toggle differs from the boot snapshot.
- Info view shows name/version/author/description at top, config controls below
- Focus neighbor chain wired from back button to first enabled CheckBox

**Layout rules (keep):**
- Game viewport 320x240, stretch_shrink=3; fonts: title=12, button=18, author-name=10, options-title=14. `ui_font_scale` (%) scales ALL panel fonts via `_recalc_ui_fonts()` + `_apply_ui_fonts()` (after each populate).
- `h-scrollbar = overflow reveal mechanism` — ScrollContainer only shows the bar when a child `rect_min_size` exceeds the viewport. Config string LineEdits use `expand_to_text_length = true` — do NOT toggle off (long values clip invisibly).
- Repopulate views by `remove_child()` + `free()` (never `queue_free()`), and never `free()` a button inside its own `pressed` handler (use `Object.CONNECT_DEFERRED` for confirm/cancel) — details: BUGS.md.
- `_current_view` must stay in sync with the visible view (`_show_list_view()`/`_show_config_view()` set it first).
- Color modal is a plain-VBox PopupPanel (no ScrollContainer), sized via `popup_centered(get_combined_minimum_size())` floored at `Vector2(170, 150)`.
- **Stale focus index: reader-proofed** — `options_menu.focused_menu_index` persists stale across opens (no `setget`; all write-side clamping is dead, details: BUGS.md). `mod_main.gd` connects the options node's `visibility_changed` (`_on_options_visibility` → `_clamp_focused_index`): on open it clamps the index to `%Buttons` child count via `Object.set()` — fires synchronously before the compiled nav walk. Pad-free, zero layout impact. Clamping alone is **not** enough: `menu_index` is read AFTER `add_child` (the old pre-add count pointed at the `MODS` separator one slot up) and `options_menu_fix.gd` `_get_button` skips indexes with no `FOCUS_ALL` child (walks outward) instead of returning null to the compiled nav — a null there is the native-crash vector.

## Config schema

Properties in `manifest.json` `extra.godot.config_schema`:
- `type`: `boolean`, `number`, `integer`, `string`, or `object`
- `title`: display label
- `default`: initial value
- `enum`: cycle values (for string type)
- `minimum`, `maximum`, `multipleOf`: slider bounds (for number/integer type; integer defaults to 0–100, number to 0–1)
- `exclusiveMinimum`, `exclusiveMaximum`: exclusive slider bounds — min clamps to `exclusiveMinimum + step`, max to `exclusiveMaximum - step`
- `format`: `"color"` for string type → color picker with alpha
- `hidden`: `true` omits the property from the config UI. Hidden values are carried through on Save (`_on_save_config` merges current data), never dropped.

UI rendering: boolean→CheckBox, number→HSlider, integer→HSlider (int step), string+enum→cycle Button, string format:"color"→Button + custom PopupPanel (R 0–255, G 0–255, B 0–255, A 0–100 sliders + hex LineEdit, saves `#rrggbbaa`), string→LineEdit

Mod-manager own config: `ui_font_scale` (integer % slider) + `mod_name_column_width` (integer px slider) — loaded into `_display_settings`, applied at populate time. `mod_name_column_width` = floor on the mod-list name label (`autowrap = true`, `rect_min_size.x`); if set above panel width the row overflows → h-scroll appears.

**Hex reorder** — this mod saves `RRGGBBAA` (alpha last) while Godot 3 emits `AARRGGBB`; reorder via `substr(2, 6) + substr(0, 2)`. 6-digit RGB strings pass straight through.
