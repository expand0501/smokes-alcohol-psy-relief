# Smokes and Alcohol Psy Relief: history

Version notes, build progress, test runs and regression plans, moved from `CLAUDE.md` on 2026-12-08.
New entries: a dated section at the end. Read only when a task needs the past.

## Tests
- 1.0.3 fixes the baseline alcohol getter, the first drunk interval, merged dose carryover, and the older MCM
  controls. LuaJIT 2.0 checks with mocked engine callbacks passed. Expand confirmed the build in game on 2026-12-06.
  See `tests.md`.
- 2026-12-05: 1.0.2 live link passed 6/6 scenarios and 75 checks with zero skips in MO2 profile `Claude Test`,
  save `claude_test`, isolated, `AnomalyDX11AVX.exe` (Quark 1.5.2, modded exes 2026.11.21). Run
  `20261205-023416`: basics, stack, state, auto, drunk, saveload. Report: `reports/autotest-20261205-023416.txt`.
- 1.0.2 corrects stacked-dose timing and disabled-save loading, excludes medical items from alcohol auto-detection,
  and clarifies the net-change rule in the MCM hints. See `tests.md` for the regression checks.
- 1.0.1 built 2026-11-26 (`dist\current\Smokes_and_Alcohol_Psy_Relief_by_Expand_1.0.1.zip`): `yadylin = none`, smokes
  `boost_radiation_restore = 0`. Expand confirmed it tested in game (2026-11-26); committed, tagged `v1.0.1`, pushed,
  GitHub Release published 2026-11-26. Runner check `yadylin_none` (basics) expects it; rerun `basics,auto,smoke_dose`
  in `Claude Test` when convenient.
- In-game suite `run.ps1 -Suite sapr` (written 2026-11-26): plan, scenarios and what stays manual in
  `tests.md`. It tests the installed zip unchanged (upvalues), so no test hooks in the mod.
- 2026-11-26 `basics` run 1 (0.4.2, `Claude Test`, `reports\autotest-20261126-165054.txt`): 21 PASS / 4 FAIL, all 4 runner
  bugs, fixed in the runner. Finding: after `!boost_radiation_restore` the 9 smokes still **have** the key in game
  (verified by the run). Cause (verified in code): smokes inherit `[booster]` (defines.ltx: `boost_radiation_restore = 0.0`)
  and DLTX's `MergeSections` puts the parent's value back for a deleted key (xray-monolith `Xr_ini.cpp`, "In Parent+Base
  check, push Parent KV pair"). Harmless: `CActorCondition::ApplyBooster` applies a booster only when its value > 0, so
  smokes get no radiation booster (verified in game 2026-11-26, see the full run below). The ltx/readme wording "key is
  removed" is not exact; a future version could write `boost_radiation_restore = 0` instead (same effect, says what happens).
- 2026-11-26 full run (0.4.2 = 1.0.0 code, profile `Claude Test`, save `claude_test`, `reports\autotest-20261126-205847.txt`,
  13 scenarios in one launch): **12 PASS, 1 FAIL** (`auto`). Logged: the 9 smokes have `boost_radiation_restore = 0.0`
  (inherited, see above), a real cigarette applies no radiation booster (types {1}), vodka does (types {2}): the DLTX
  removal works in effect (verified in game). Drunk formula matched to 4 decimals (loss 0.0248, gain 0.0491, dose
  0.0746 vs 0.0748). Restore times in this profile: cigarettes 208 s, cigar 216 s, vodka 70 s, beer 60 s.
  "Run automatically" only, not tested by Expand (tooltip looks etc.: `tests.md`).
- **Bug (verified; fixed in src 2026-11-26 with `yadylin = none`, Expand's choice, not built / not run yet): Yadylin, a
  medicine, restores 7% psy health as auto-detected alcohol.** Its final config:
  `kind = i_medical`, `eat_alcohol = 0.45` (G.A.M.M.A. Medications Balance / drinks and radiation item rebalancing),
  `use_sound = interface\inv_drink_flask` (vanilla items_drugs.ltx). The rule "eat_alcohol > 0 and (kind = i_drink or a
  use_sound with `drink`)" matches it through the sound; the note under "How it works" that yadylin has no kind is
  wrong. Same in base GAMMA (inference: vanilla sound + base GAMMA's Medications Balance). Fix idea (new version,
  Expand decides): in `detect_kind` return nil for `kind = i_medical` (or: alcohol only with `kind = i_drink`, or no
  kind and a drink sound); and/or `yadylin = none` in `[psy_relief_items]`. The runner's `auto_skips` check then passes.

## 1.2.0 balance
2026-12-22. Calculated from the code, not measured in game. % psy health; sips 6 s apart; Psy Stress Remake (PSR) on Harsh / Steady.

- Engine alcohol decays 0.00052 per game second = 0.0031 per real second: one sip (0.195) lasts about a minute, a bottle (peak 0.55) three.
- PSR daytime drain 1.73 % per real minute, twice that at night.
- Two bottles of Nemiroff, strength and drunk restore on the same preset, Light..Strong: 41 / 62 / 88 / 140 / 204 before,
  30 / 47 / 68 / 100 / 151 now. At Medium: Putinka 73 -> 65, Stolichnaya 108 -> 86.
- One Marlboro over 208 s ("drinks and radiation item rebalancing") minus daytime drain: Medium -1.0 -> +1.0; new presets
  -1.8 / -0.4 / +1.0 / +3.1 / +5.2. Medium on PSR Brutal -0.5, Nightmare -4.3.
- Two packs at Medium, before drain: Marlboro 42, best Soviet cigarettes 72. Smokes have no blur, so they stay below vodka.
