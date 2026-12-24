# Changelog - Smokes and Alcohol Psy Relief by Expand

- 1.3.0: one balance preset for the whole mod.
  - "Balance preset" (Easy / Normal / Hard) replaces the four presets. Smokes and alcohol restore 130 / 100 / 70% of the
    item amounts, extra psy restore when fully drunk +100 / 75 / 50%, psy loss given back 70 / 50 / 30%.
  - Normal = the old defaults (Medium), so nothing changes for players who kept them.
  - The sliders are hidden behind "Custom balance" (off). New sliders for smokes and alcohol, 0-200%.
  - Strengths and sliders changed earlier stop counting. With "Custom balance" on, the old drunk sliders count again;
    the smokes and alcohol sliders are new and start at 100%.
  - MCM older than 1.7.1 is no longer supported (GAMMA ships 1.7.1).
- 1.2.0: balance update.
  - Smokes restore more psy health at Medium: Marlboro 5 -> 7%, Lucky Strike 6 -> 8%, Russian brand 4 -> 6%, Soviet
    cigarettes 8 / 9 / 10 -> 10 / 11 / 12%, Cuban cigar 12 -> 16%, Russian tobacco 9 -> 11%, hand-rolling tobacco
    8 -> 10%, detected smokes from other mods 5 -> 7%.
  - Alcohol: Nemiroff 8 -> 7%, Stolichnaya 10 -> 9%, metal flask 8 -> 7%, beer 5 -> 6%. Putinka stays at 7%.
  - The metal flask restores psy over a fixed 60 seconds. In base G.A.M.M.A. its effect lasts 30 minutes, and the
    psy restore was spread over all of it.
  - Drunk extra psy restore: presets +25 / 50 / 75 / 100 / 150% (were +50 / 75 / 100 / 150 / 200%), default +75%.
    Two quick bottles of vodka are no longer a full heal at Medium.
  - Saved MCM values stay. To get the new drunk restore, select its preset again and press Accept.
  - Readme: corrected the note on natural psy regeneration (with and without Psy Stress Remake).
- 1.1.0: installer (FOMOD) with an optional icon patch for Kos' GRIP (was "Psy Relief GRIP Icons Patch" 0.1.0).
  No gameplay change. Not tested in game.
- 1.0.3: Restore drunk effects on GAMMA 0.9.5's baseline engine. Measure psy changes from the start of drunkenness,
  preserve merged doses through save/load, and show only working drunk controls on older MCM.
  Expand confirmed the build in game on 2026-12-06.
- 1.0.2: Stacked doses start at item use. Loading with psy relief disabled discards saved doses. Medicines
  tagged `i_medical` no longer auto-detect as alcohol. The drunkenness hints explain how net gains and losses are measured.
  In-game verification (2026-12-05): 6/6 scenarios, 75 checks, zero skips, 1.0.2 live link in `Claude Test`,
  save `claude_test`, isolated, `AnomalyDX11AVX.exe` (Quark 1.5.2). Run `20261205-023416`.
- 1.0.1: Yadylin no longer restores psy health (a medicine with alcohol and a drink sound, which the auto-detection
  took for alcohol): listed as `none` in `[psy_relief_items]`. Smokes get `boost_radiation_restore = 0` instead of
  the DLTX key removal `!boost_radiation_restore`: same in game (no radiation restore; a deleted key falls back to
  the parent's 0.0), but it also wins if a mod changes the parent section.
- 1.0.0: first public release. No code changes since 0.4.2; the version label only.
- 0.4.2: the psy restore is now a row in the item info's consumable stats block ("Psy health restoration" /
  «Восст. пси-здоровья», psy icon, after health/radiation restore) instead of a description line. The restore
  time is shown only when it differs from the item's effect time. UIs without a stats table keep the description line.
- 0.4.1: Russian MCM title «Курево и выпивка помогают психике» (was «Курево и алкоголь от пси»). Hints of
  the smokes/alcohol strength dropdowns list concrete amounts per step (Marlboro 3 / 4 / 5 / 6.5 / 8%,
  Stolichnaya sip 6 / 8 / 10 / 13 / 16%) instead of "% of Medium"; drunk preset hints explain the numbers
  with an example (one sip of vodka = about 20% drunk). Text only.
- 0.4.0: drunk effects get an on/off switch. Extra psy restore and psy protection each have a preset that
  moves its slider (MCM 1.7.1+ preset widget; plain list on older MCM), values shown in the preset names:
  restore +50 / +75 / +100 / +150 / +200%, protection 30 / 40 / 50 / 60 / 70% (Light..Strong, Medium default).
  Sliders: restore 0-300%, protection 0-90%.
- 0.3.0: drunk psy restore and protection: one MCM dropdown with five presets instead of two sliders.
  Light +60% / 30%, Mild +80% / 40%, Medium +100% / 50% (the 0.2.0 defaults), Potent +130% / 65%,
  Strong +160% / 80% (restore bonus / loss given back, at full drunkenness). No Off step.
- 0.2.0: smokes and alcohol from other mods are detected from their config (smoke sound or matches needed;
  alcohol = drink with eat_alcohol > 0; weed with its own psy booster and meds are skipped) and restore 5% / 7% at
  Medium (`[psy_relief_auto]`), MCM switch. Item list accepts kind `none` to exclude an item. Being drunk raises
  every psy gain (up to +100% at full drunkenness) and gives back part of every psy loss (up to 50%), two MCM
  sliders. Check interval 0.5 s, only while a dose is active or the actor is drunk.
- 0.1.0: first test build. Smokes lose their radiation restore (DLTX) and restore psy health; alcohol keeps its
  radiation restore and also restores psy health. Gradual restore over the item's boost time, doses stack and are
  kept in the save. Separate 5-step strength presets for smokes and alcohol, tooltip line, debug log.
