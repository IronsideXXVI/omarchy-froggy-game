# Froggy

Classic 1981 arcade **Frogger** rebuilt in 3D for **Omarchy Game Vibes** — faithful mechanics, hazards, and scoring wrapped in a live-themed Omarchy arcade diorama.

![Froggy in Tokyo Night](preview/tokyo-night.png)

## Install on Omarchy

### From the Omarchy Menu
Open **Install → Gaming → Game Vibes** and paste:
```text
https://github.com/IronsideXXVI/omarchy-froggy-game
```

### From the Terminal
```bash
omarchy games vibes install https://github.com/IronsideXXVI/omarchy-froggy-game
```

Once installed, Froggy appears alongside the built-in titles in **Game Vibes** (`Super + Space` → *Game Vibes*) and stays up to date automatically with `omarchy games vibes update`.

![Froggy in Game Vibes](preview/game-vibes.png)

## Live Omarchy Theme Adaptation

Every surface, character, vehicle, HUD element, and bloom setting adapts live to whichever Omarchy theme you have active — dark or light.

![Froggy in Catppuccin Latte](preview/catppuccin-latte.png)

## Features

- **Classic 13-Row Playfield**: Start bank → 5 alternating highway lanes (yellow buggies, bulldozers, cyber sedans, fast F1 race cars, long semi-trucks) → center median → 5 river lanes (trio turtles, short logs, long logs, pair turtles, medium logs & crocodiles) → 5 lily-pad home bays.
- **Full Hazard & Bonus Roster**:
  - **Diving turtles**: one group per turtle lane dives on a crisp 40-frame cycle (submerged for 10 frames out of 40, safe while surfaced or resurfacing)
  - **River crocodiles** (starting Level 2; two from Level 5+): standable back and closed-mouth head, with a lethal snapping mouth during open-jaw frames; **home-bay crocs** emerge on Level 2+ (safe until fully emerged)
  - **Snakes** (Level 3+): patrol the center median and switch to riding the long log (`logB1`) on off-screen wraps
  - **River otters** (Level 3+): swim right through open water gaps on log lanes and dive away on log contact
  - **Bonus Flies** (`+200`) in empty home bays and **Lady Frog** (`+200`) hopping along the short log — carry her home on your back (`+400` combined!)
- **Faithful `happyhopper.org` (`frogger.swf`) Mechanics**: Crisp 4-frame (`0.167s`) hops with zero post-hop lockout, forgiving `±14px` (`28px` wide) home-bay landing windows matching the 46px bay openings, level-based speed & traffic progression across Levels 1–6+ (constant speeds within every level), `50s` per-frog countdown with `TIME <t>` / `+200` / `+400` / `LEVEL UP` / `TIME OVER` arcade tags, `+10` per new row, `+50` home bay (`+10` row + `+40` bay), `+1,000` level clear, and an extra life every `10,000` points.
- **Zero External Dependencies**: Single offline `index.html` using Game Vibes' local Three.js runtime (`../three.min.js`) and synthesized Web Audio arcade SFX.

## Controls

| Key | Action |
| --- | --- |
| `↑ ↓ ← →` / `W A S D` | Hop one space / lane |
| `Space` / `Enter` | Start / play again |
| `Esc` / `P` | Pause / resume (or return to Game Vibes from title/game over) |
| `Q` (while paused) | Return to Game Vibes |
| `M` | Mute / unmute sound |
| `?` | Controls & rules overlay |

## License

[MIT](LICENSE)
