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

## 1981 Arcade Features

- **Authentic 13-Row Playfield**: Start bank → 5 alternating highway lanes (yellow buggies, bulldozers, cyber sedans, fast F1 race cars, long semi-trucks) → center median → 5 river lanes (trio turtles, short logs, long logs, pair turtles, medium logs & crocodiles) → 5 lily-pad home bays.
- **Full Hazard & Bonus Roster**:
  - **Diving turtles** paced by the active lane's ROM speed byte with ripple warnings before submerging
  - **River crocodiles** (alternating log/croc on Levels 2–4, permanent on Level 5+; safe armored back, snapping jaws) and **home-bay gators** on even levels
  - **Snakes** (Level 3+ on the median or long logs with exact ROM `level×8 + 128` spawn probability, `75/25` log/median split, up to two simultaneously on Level 6+, head-only lethal hitbox)
  - **River otters** across all 5 river lanes (logs and turtle groups) using the exact ROM `level×8 + 128` spawn curve, emerging behind platform tails and diving underneath (Level 3+)
  - **Bonus Flies** (`+200`) in empty bays on odd levels and **Lady Frog** (`+200`) spawning every second Row 8 log wrap — carry her home on your back!
- **Exact 1981 Z80 ROM Engine**: `9`-frame (`0.15s`) arcade hop timing, `16.0`-tile (`256px`) seamless wrap cylinder with exact uneven 5-stage convoy gaps (`0x226A–0x230E`), 10-step dynamic ROM speed schedule (`0x186B–0x18D8`, including surging Row 4 racers), `+10` per new road/river row (`0` on median & home bay), `+50` home bay, `+10` per remaining tick on the 60-step (`32s`) countdown bar, `+1,000` level-clear bonus, and a single uncapped extra frog at `20,000` points.
- **Zero External Dependencies**: Single offline `index.html` using Game Vibes' local Three.js runtime (`../three.min.js`) and synthesized Web Audio arcade SFX.

## Controls

| Key | Action |
| --- | --- |
| `↑ ↓ ← →` / `W A S D` | Hop one space / lane (with arcade input buffering) |
| `Space` / `Enter` | Start / play again |
| `Esc` / `P` | Pause / resume (or return to Game Vibes from title/game over) |
| `Q` (while paused) | Return to Game Vibes |
| `M` | Mute / unmute sound |
| `?` | Controls & rules overlay |

## License

[MIT](LICENSE)
