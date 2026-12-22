## josephwhite-ArchipelagoRandomizer

**12-21-2026 - v0.0.8**

Client
- New Trap Alias
    - Rainbow Trap → Saturation Trap
	- Black and White Trap → Grayscale Trap
	- Despair Trap → Grayscale Trap
	- Gray Scale Trap → Grayscale Trap
	- Happy Trap → Smile Trap
	- GPS Trap → Minimap Trap
	- Zoom Trap → Minimap Trap
- Upgraded GodotAP.

Apworld
- Fix starting levels from being in the itempool

**11-29-2026 - v0.0.7**

Both
- Added KnockbackLink.

Client
- Upgraded GodotAP.

Apworld
- Changed TrapWeights from OptionDict to OptionCounter to support webhost.

**10-19-2026 - v0.0.6**

Both
- New Items
    - Timer Refill: Refills timer when in a level.
    - No Fade: Prevent light surfaces from fading over time.

Client
- Bumped websocket buffer size to help prevent large datapackages from stalling/fail server connections.
- New Trap Alias
    - Yap Trap → Taunt Trap
- Fixed a bug where the gem counter was not resetting after a death.
- Disabled Steam achievements.
- Upgraded GodotAP.

Apworld
- Allow Universal Tracker use.
- Updated setup guide for bundled mods zip file.
- Update game info page.

**10-11-2026 - v0.0.5**

- Raised `"minimum_ap_version` in manifest to 0.6.8.

**10-10-2026 - v0.0.4 (First Public Release)**

- Options
    - Unlock Modes
        - World
        - Level
    - Additional locations
        - Gems
        - Gold Medals
    - Traps
        - Greyscale Trap
        - Saturation Trap
        - Minimap Trap
        - Smile Trap
        - Taunt Trap
    - Level Blacklist Option
    - DeathLink
    - TrapLink
