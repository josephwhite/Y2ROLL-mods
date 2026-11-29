# josephwhite-player_skins

[`README.md`](../../josephwhite-player_skins/README.md)

## Key constraints

- Player is per-level instance; skin re-applies on every level load. Material is a shared resource — `set_shader_param()` persists across levels.
- Config changes apply on the NEXT level load — saving does not restyle the current level; restart the level to preview.
- Invalid path / unsupported format → silently falls back to default texture.
- Mod manager renders `type: "string"` as LineEdit (keyboard required); controller-only users edit `settings.json` directly.
- `Invisible` mode = `player.visible = false` toggle (`Spatial.visible` exists in Godot 3.6; hides mesh + particles, physics unaffected); every non-Invisible mode re-asserts `player.visible = true` before material work, so restore survives early returns.
