**Smokes and Alcohol Psy Relief by Expand 1.2.0**

For S.T.A.L.K.E.R. Anomaly G.A.M.M.A. Author: Expand

A smoke break or a drink calms the nerves; it doesn't flush radiation. Smokes now restore psy health instead of radiation. Alcohol keeps its radiation restore and also restores psy health, and being drunk makes you tougher against psy.

**How it works**
- Smokes (all cigarettes, the Cuban cigar, Russian and hand-rolling tobacco) no longer restore radiation. Their other stats (health, thirst, hunger, sleepiness, alcohol) stay as they are.
- Smokes and alcohol (all vodkas and beer) restore psy health gradually while the item's effect lasts (its boost time). Several items stack.
- Psy health per use at the Medium preset:
  - Marlboro 7%, Lucky Strike 8%, Russian brand 6%, Soviet cigarettes 10 / 11 / 12%, Cuban cigar 16%, Russian tobacco 11%, hand-rolling tobacco 10%.
  - Nemiroff 7%, Putinka 7%, Stolichnaya 9%, vodka in a metal flask 7% (always over 60 seconds), beer 6%.
- Best used with Psy Stress Remake, where calm psy regeneration is about 4% per in-game hour (10 real minutes) and stress drains psy health. G.A.M.M.A. alone (Psy rework) already regenerates about 17% per real minute, so there the restore from smokes and drinks matters little.
- Smokes and alcohol from other mods are detected automatically and restore 7% (smokes) / 7% (alcohol) per use at Medium. Weed (joint, marijuana) and meds with alcohol are not counted. Their radiation restore, if they have one, is not removed.
- Being drunk (one sip of vodka = about 20% drunk; it wears off over time):
  - every half second, a net psy gain gets a bonus or part of a net psy loss is refunded. Gains and losses within that interval can cancel each other. A lethal hit can still kill before the check.
  - item doses get their own restoration bonus.
  - At full drunkenness (less when only tipsy). Extra restore presets: Light +25%, Mild +50%, Medium +75%, Potent +100%, Strong +150%. Loss given back presets: Light 30%, Mild 40%, Medium 50%, Potent 60%, Strong 70%. Each preset moves its slider, which can then be fine-tuned (0 = that effect off).
  - Own on/off switch for the drunk effects.
- Tooltip: a "Psy health restoration" row in the item's stats block (next to effect time, satiety...) shows how much psy health one use restores.
- Restores still in progress are kept in the save and discarded on load if psy relief is disabled.
- No per-frame work: a twice-per-second check runs only while an item is restoring psy or you are drunk.

**Installer option: icons for Kos' GRIP**
Only if you use Kos' GRIP v1.6 (buff badges on item icons): cigarettes and tobacco show a psy badge instead of the radiation one, vodka and beer get a psy badge added. Icon art: edited copies of Kos' GRIP icons (Kos).

**MCM (Smokes and Alcohol Psy Relief tab)**
Enable, smokes strength (a Marlboro cigarette restores Light 4.2% / Mild 5.6% / Medium 7% / Potent 9.1% / Strong 11.2%), alcohol strength (a sip of Stolichnaya: 5.4 / 7.2 / 9 / 11.7 / 14.4%; other items in the same proportion), detect items from other mods, drunk psy effects on/off, drunk extra psy restore (preset + slider), drunk psy protection (preset + slider), tooltip line, debug log.

**Requirements and compatibility**
- Made for G.A.M.M.A. Psy health goes through arszi_psy.script (G.A.M.M.A. Psy rework or Psy Stress Remake); without it the engine's psy health is used.
- Drunk effects use the alcohol level from GAMMA's modded exes, including the 0.9.5 baseline and Quark. The startup log reports whether the engine provides an alcohol getter.
- MCM 1.7.1 and newer show presets for the two drunk-effect sliders. Older MCM versions show the sliders for manual adjustment.
- Any position in the load order. The radiation change uses DLTX (mod_system_zzz_psy_relief.ltx), no game file is replaced. It is applied after other DLTX files that change smokes, e.g. "drinks and radiation item rebalancing" (its longer smoke times are kept and used for the psy restore).
- Other mods can add, change or exclude items: see the comments in mod_system_zzz_psy_relief.ltx.
- Safe to add to and remove from an existing save. After removal smokes restore radiation again.

**Version history**
- 1.2.0: balance update. Smokes restore more psy health (Marlboro 5% -> 7%, Cuban cigar 12% -> 16%), vodka slightly less (Nemiroff 8% -> 7%, Stolichnaya 10% -> 9%), beer 5% -> 6%, detected smokes from other mods 5% -> 7%. Being drunk adds less psy restore: presets +25 / 50 / 75 / 100 / 150% (were +50 / 75 / 100 / 150 / 200%), default +75%, so two quick bottles of vodka are no longer a full heal at Medium. The metal flask restores psy over 60 seconds (in G.A.M.M.A. it took 30 minutes). Saved MCM values stay: to get the new drunk restore, select its preset again and press Accept.
- 1.1.0: installer (FOMOD) with an optional icon patch for Kos' GRIP (was the separate "Psy Relief GRIP Icons Patch"). No gameplay change.
- 1.0.3: Restore drunk effects on GAMMA 0.9.5's baseline engine, start tracking psy changes at the first drink, preserve merged doses through save/load, and show only working drunk controls on older MCM.
- 1.0.2: Stacked doses start at item use. Loading with psy relief disabled discards saved doses. Medicines
  tagged `i_medical` no longer auto-detect as alcohol. The drunkenness hints explain how net gains and losses are measured.
- 1.0.1: Yadylin (a medicine) no longer counts as alcohol and restores no psy health; smokes' radiation restore is set to 0 explicitly (same effect as before, more robust against other mods).
- 1.0.0: first public release (same as 0.4.2).
- 0.4.2: the psy health restore moved from the description into the item's stats block as its own row with the psy icon.
- 0.4.1: Russian MCM title renamed; MCM hints of the strength dropdowns show concrete psy health amounts per step, the drunk preset hints explain what the numbers mean.
- 0.4.0: on/off switch for the drunk effects; each drunk effect has a slider moved by its preset (values in the preset names); new extra restore steps +50 / 75 / 100 / 150 / 200%, protection 30 / 40 / 50 / 60 / 70%.
- 0.3.0: the two drunk sliders are replaced by one dropdown with five presets (Medium = the old defaults).
- 0.2.0: smokes and alcohol from other mods are detected automatically; being drunk boosts psy restore and gives psy protection (MCM sliders).
- 0.1.0: first test build.
