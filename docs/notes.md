# Notes - Smokes and Alcohol Psy Relief

## Balance preset (1.3.0, numbers approved by Expand, 2026-12-24)

| Value (MCM id) | Easy | Normal | Hard | Slider |
|---|---|---|---|---|
| Smokes: psy restore, % of the item amount (`smoke_restore`) | 130 | 100 | 70 | 0-200 |
| Alcohol: psy restore, % of the item amount (`alcohol_restore`) | 130 | 100 | 70 | 0-200 |
| Extra psy restore at full drunkenness, % (`drunk_restore`) | 100 | 75 | 50 | 0-300 |
| Psy loss given back at full drunkenness, % (`drunk_protection`) | 70 | 50 | 30 | 0-90 |

Fixed (ltx), the same in every preset: amount per item, auto-detected items 7%, metal flask 60 s.
Presets never move: master switch, auto-detect, drunk effects, tooltip, debug log.

What it means in play (calculated, not measured; % psy health; PSR = Psy Stress Remake on Harsh / Steady):

| | Easy | Normal | Hard |
|---|---|---|---|
| One Marlboro | 9.1 | 7 | 4.9 |
| The same minus PSR's daytime drain over 208 s (6.0) | +3.1 | +1.0 | -1.1 |
| Best Soviet cigarette minus the same drain | +9.6 | +6.0 | +2.4 |
| Two bottles of Nemiroff, before drain | 100 | 68 | 42 |
| Loss given back at the peak of one bottle (alcohol 0.55) | 38 | 27 | 16 |

Hard on PSR Brutal (drain 7.5 over the same time): Marlboro -2.6, best Soviet cigarette +0.9. On Nightmare (11.3)
every cigarette loses, so PSR's own Hard preset should stay near Brutal.
