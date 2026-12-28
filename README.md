# The Remainder — Omarchy Theme

An atmospheric dark [Omarchy](https://omarchy.org/) theme built from the artwork and color palette of the graphic novel ***The Remainder*** — combining cosmic midnight slate-teal surfaces, incandescent solar amber-gold accents, a 3-stop Meridian active border gradient (`Amber → Amethyst → Electric Cyan`), 14 text-free 4K wallpapers, and animated theme intros.

![The Remainder Desktop Preview](preview.png)

## Install

```bash
omarchy theme install https://github.com/craigderington/omarchy-the-remainder-theme.git
```

Omarchy automatically installs the theme as **`The Remainder`** (`the-remainder`) and generates matching colors for Hyprland, the Omarchy shell (bar, menus, notifications, lock screen), terminals, Neovim, VS Code, `btop`, Obsidian, Chromium, keyboard backlight, and boot splash from [`colors.toml`](colors.toml).

## Palette

| Role | Hex | Inspiration |
|---|---|---|
| Background | `#0e151f` | Cosmic midnight slate-teal |
| Dark / Darker BG | `#0a1017` / `#06090e` | Deep outer-system void |
| Selection | `#1d3d4f` | Veyran ocean teal |
| Foreground | `#eee8dc` | Warm starlight ivory (15.0:1 contrast) |
| Accent | `#f5a638` | Incandescent solar amber-gold |
| Active Border | `#f5a638 → #c87cf5 → #3ad8d6` (`45°`) | Solar Amber → Meridian Amethyst → Suun Cyan |
| Red / Orange / Yellow | `#f26b5e` / `#f2944e` / `#f5c252` | Sunset coral, thruster flame, solar gold |
| Green / Cyan / Blue / Magenta | `#5ed19a` / `#3ad8d6` / `#64a8f0` / `#c87cf5` | Thren emerald, Suun beam, Veyran sea, Meridian amethyst |

## Included Wallpapers (`backgrounds/`)

All 14 scenes ship at **3840×2160 (4K UHD)**, plus smooth 2560×1440 H.264 animated intros in `backgrounds/intros/` for the top 3 hero scenes (`01`, `02`, `03`):

1. `01-seventeen-universes.jpg` — Orbital ring habitat & gas giant *(+ animated intro)*
2. `02-the-meridian.jpg` — The Meridian Hall *(+ animated intro)*
3. `03-suun-signal.jpg` — Abyssal Spire & electric cyan beam *(+ animated intro)*
4. `04-forest-of-light.jpg` — Bioluminescent crystalline forest
5. `05-coastal-conservatory.jpg` — Twilight cliffside glass conservatory
6. `06-veyra-station.jpg` — Stormy Veyra Coastal Field Station
7. `07-commonwealth-station.jpg` — Outer System rotating ring & spire
8. `08-cosmic-marbles.jpg` — The two galaxy marbles
9. `09-milky-way-observatory.jpg` — Cliffside radio telescope under the Milky Way
10. `10-sky-went-out.jpg` — San Francisco twilight & eclipsing sky
11. `11-nemea-migration.jpg` — Nemea: The First Migration
12. `12-station-biolab.jpg` — Orbital station biolab & docking bay
13. `13-house-of-the-absent.jpg` — The House of the Absent
14. `14-anna-garden.jpg` — Golden-hour glasshouse cottage

![All 14 Scenes Preview](preview-ultrawide.jpg)

## Quick Controls

- **Cycle scenes**: `Super + Ctrl + Space` or `omarchy theme bg next`
- **Visual wallpaper gallery**: Double-click any empty desktop area
- **Toggle animated intros**: `omarchy theme bg intro enable` / `omarchy theme bg intro disable`
