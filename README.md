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
  - **Diving turtles**: one group per turtle lane dives on the ROM's fixed cycle (2.1s on the 3-turtle lane, 4.3s on the 2-turtle lane), looking just like its neighbours until it tucks in, sinks awash and vanishes
  - **River crocodiles** (alternating log/croc on Levels 2–4, permanent on Level 5+; standable back, and a front 28px that always kills, whatever the jaws do) and **home-bay gators** on even levels
  - **Snakes** (Level 3+, on the median or a long log, run on the ROM's own slot routine: the 8-bit `level×8 + 128` spawn roll, a log snake only when a long log sits at the left edge, the ROM bug that runs Levels 3–5 at double speed, two slots from Level 6, and only the 16px in front of the head bites)
  - **River otters** (Level 3+) on all 5 river rows, run on the ROM's own routine: they appear at the left edge, swim 1px per 8 frames against the lane, and bite 4–20px ahead of them
  - **Bonus Flies** (`+200`) in empty bays on odd levels and **Lady Frog** (`+200`) spawning every second Row 8 log wrap and riding her log until you take her — carry her home on your back!
- **Exact 1981 Z80 ROM Engine**: `8`-frame (`0.133s`) arcade hop, the arcade's half-tile offset between the walking grid and the home bays (ride the river to line up with a bay: the ROM's 8-pixel entry window, `$75–$7C` for the centre bay), `16.0`-tile (`256px`) seamless wrap cylinder with exact uneven 5-stage convoy gaps (`0x226A–0x230E`), ROM lane speeds that step through the `0x186B` table every ~85s of play (rows 0–8, as the ROM runs them; level clears and deaths never change speed), all timed on the board's real `60.606Hz` clock, `+10` per new road/river row (`0` on median & home bay), `+50` home bay, `+10` per remaining tick on the 60-step (`32s`) countdown bar, `+1,000` level-clear bonus, a single uncapped extra frog at `20,000` points, 3 frogs with the 2 in reserve on the HUD, the ROM's death lengths (`79` frames drowning, `95` otherwise), and its level-clear (`335` frames) and new-frog (`45` frames) pauses.
- **Zero External Dependencies**: Single offline `index.html` using Game Vibes' local Three.js runtime (`../three.min.js`) and synthesized Web Audio arcade SFX.

## Controls

| Key | Action |
| --- | --- |
| `↑ ↓ ← →` / `W A S D` | Hop one space / lane (no input buffering, as in the arcade: a press mid-hop is ignored) |
| `Space` / `Enter` | Start / play again |
| `Esc` / `P` | Pause / resume (or return to Game Vibes from title/game over) |
| `Q` (while paused) | Return to Game Vibes |
| `M` | Mute / unmute sound |
| `?` | Controls & rules overlay |

## License

[MIT](LICENSE)
