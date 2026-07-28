# rais_AutoShot

An Auto Shot cast/swing timer bar for hunters on World of Warcraft **1.12.1 (vanilla)** clients (`## Interface: 11200`), built for Nostalrius-era private servers.

## What it does

- Draws a timer bar for your ranged attack cycle:
  - **Red fill** — the ~0.65s Auto Shot cast (aim) phase, growing.
  - **White fill** — the remaining swing time until the next shot, shrinking (based on `UnitRangedDamage`).
- Detects when moving during the cast phase interrupts Auto Shot and resets the bar.
- Shows a proper cast bar for **Aimed Shot**, including cast-time reduction from haste buffs (Rapid Fire, Quick Shots, etc.).
- Optional **ready bar** (off by default): while in combat with an attackable target, the bar fills green when the target is in Auto Shot range, yellow when out of range or inside the ~10 yd dead zone.

## Installation

1. Copy the `rais_AutoShot` folder into `Interface/AddOns/` so you have `Interface/AddOns/rais_AutoShot/rais_AutoShot.toc`.
2. Restart the game client (a `/reload` is not enough for a newly added addon).

## Usage

The bar works out of the box. Configure it with `/ras` (or `/rautoshot`):

| Command | Effect |
|---|---|
| `/ras pos` | Show the current position |
| `/ras x <n>` | Set x offset in pixels from screen center (negative = left) |
| `/ras y <n>` | Set y offset in pixels from screen center (negative = down) |
| `/ras unlock` | Keep the bar visible while you position it |
| `/ras lock` | Lock the bar in place |
| `/ras reset` | Restore the default position |
| `/ras border` | Toggle the white outer border (default on) |
| `/ras ready` | Toggle the green/yellow ready bar (default off) |

Settings are saved per character (`rais_AutoShotDB`).

## Notes on how it works

The 1.12 API has no ranged-swing events, so the addon infers the Auto Shot cycle from indirect signals: `START_AUTOREPEAT_SPELL` / `STOP_AUTOREPEAT_SPELL` for toggling, and `ITEM_LOCK_CHANGED` for the actual shot firing — a deliberate workaround for a Nostalrius bug where `SPELLCAST_STOP` does not fire ([tracker report](https://report.nostalrius.org/plugins/tracker/?aid=310)). A spell-cooldown check disambiguates real shots from GCD-triggering casts, and player position is polled to detect movement interrupting the cast phase.

## Credits

Original addon by **raisnilt**.
