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
  - **Diving turtles** with ripple warnings before submerging
  - **River crocodiles** (safe armored back, snapping jaws) and **home-bay gators** (Level 2+)
  - **Median snakes** (Level 2+) and **log snakes** on long logs (Level 3+)
  - **River otters** that emerge behind log tails, pop up to threaten the trailing edge, and dive underneath (Level 3+)
  - **Bonus Flies** (`+200`) in empty bays and **Lady Frog** (`+200`) riding the long logs — carry her home on your back!
- **Exact Arcade Scoring & Progression**: `+10` per new forward row, `+50` per home bay, `+10` per remaining half-second on the 30-second countdown bar, `+1,000` level-clear bonus when all 5 bays are filled, extra life at `10,000` points (and every `20,000` after), and the classic 5-stage escalating speed loop.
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
