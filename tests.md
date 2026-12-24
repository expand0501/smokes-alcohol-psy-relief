# In-game tests - Smokes and Alcohol Psy Relief

Suite `sapr`: runner `tools\autotest\mod\gamedata\scripts\zzz_claude_autotest_sapr.script` (flag `-claudesapr=`,
log `F:\Anomaly\appdata\logs\claude_autotest_sapr.log`). Written 2026-11-26.

## 1.3.0 (one balance preset; suite updated, not run yet)

- Offline: `tools\lua-test\mcm_balance_test.lua` runs the MCM page with MCM's own code (presets, checkbox, Default, Reset).
- `basics`: 17 menu entries, `defaults` / `presets` tables. `presets`: every preset, saved sliders ignored while
  "Custom balance" is off, custom sliders independent.
- By hand: pick Easy and Hard, Accept, compare the Marlboro tooltip (9.1% / 4.9%); tick "Custom balance": four sliders
  appear at once with the preset's values; names and hints in English and Russian.

## 1.2.0 (balance values; suite updated, not run yet)

- `basics`: item list with the new amounts, metal flask time 60 s instead of its boost_time, drunk restore presets
  25 / 50 / 75 / 100 / 150, default 75.
- By hand: metal flask tooltip shows "+7% over 60 s"; MCM preset names and hints in English and Russian.

## 1.0.3 regressions

- `basics`: verify that the engine reader agrees with the actor's alcohol level. Check both presets on MCM 1.7.1+
  and both sliders with the preset widget unavailable. On stock `G.A.M.M.A`, use the `MT-TEST_2026.5.5` executable.
- `drunk`: trigger the item-use path with positive alcohol and apply psy damage before the first tick. Verify that
  it receives the refund. Repeat with a sober dose already ticking and put the damage before the drink. Verify that
  it receives no refund.
- `state`: generate a merged slot above 1.0, then round-trip it through the real state callbacks. Verify the amount,
  duration, and accrued healing. Reject non-finite amounts and durations and discard non-finite accrued healing.
- Local LuaJIT 2.0 verification executed the shipped scripts with mocked engine and MCM APIs. Both alcohol readers,
  the missing-reader fallback, drink and MCM transitions, merged saves, malformed saves, and both MCM layouts passed.
  The in-game runner compiled in LuaJIT 2.0. Expand confirmed the build in game on 2026-12-06. The automated
  in-game scenarios for this version remain pending.

## 1.0.2 regressions

- `stack`: with drunkenness off, add a dose late in a tick. The first tick must advance it by its own elapsed time. At the 16-dose limit, verify the last dose advances at its old rate up to the merge and the new amount only advances after the merge.
- `state`: load a save with a dose while the master switch is off, run first update, then enable the mod. The saved dose must be discarded and must not restart. A normal load with the master switch on must still resume the saved dose.
- `auto`: compare the classification against the final item config. A medicine with a drink sound and positive alcohol must be excluded even without a list entry. Explicit list entries and the behavior with auto-detect off must still work.
- Check the drunkenness hints in English and Russian. In the `drunk` scenario, equal gains and losses in one interval should produce no net modifier. An item dose should still get its own drunkenness bonus.

## Results
- 2026-11-26 `basics` (`reports\autotest-20261126-165054.txt`): 21 PASS / 4 FAIL, all runner bugs (upvalue search
  root, `and false or` in Lua, radiation check too strict for a DLTX-deleted key that inherits 0.0), fixed.
- 2026-11-26 full run, 0.4.2 (= 1.0.0 code), profile `Claude Test`, save `claude_test`
  (`reports\autotest-20261126-205847.txt`, one launch, ~5 min of scenarios): **12 PASS, 1 FAIL**, 0 skipped.
  FAIL `auto` / `auto_skips`: Yadylin (`kind = i_medical`, drink sound, `eat_alcohol` 0.45) is detected as alcohol =
  **mod bug** (see `CLAUDE.md`). Smokes' `boost_radiation_restore` logged as 0.0 on all 9 (inherited from `[booster]`);
  cigarette applies no radiation booster, vodka does. Auto-detected in this profile: `vodka_script`, `yadylin`.
  After a fix: rerun `basics,auto`.

## How it tests
- The installed zip, unchanged (the mod has no test hooks). Its locals (settings, `doses`, `listed`, `auto_cache`,
  `ticking`, `psy_mod`, `stat_row`, `add_dose`, `clear_doses`...) are read and set through the upvalues of its public
  functions (`on_option_change`, `stat_value`, `on_game_start`), its `ui_item` wrappers and its registered callbacks
  (found in `axr_main`'s `intercepts` table, only functions whose source is `psy_relief.script`). `basics` checks every
  internal the suite needs is readable: a rename shows up there as one FAIL.
- Code of 0.4.2 = 1.0.0 (version label only), so the version check accepts both. Profile `Claude Test` has 0.4.2
  installed (2026-11-26).
- Real uses: item spawned, `db.actor:eat(item)` (engine -> `actor_on_item_use` -> the mod); `box_matches` spawned too.
- Psy health the mod gives = sum of its own `arszi_psy.change_psy_health` calls (runner wrapper, caller source
  `psy_relief.script`). While measuring, Psy Stress Remake's `manage_psy_health` (regen / stress) is a no-op in memory,
  so the measured psy rise must equal what the mod gave.
- Long restore times (smokes ~50-200 s) are cut by setting the active doses' `ms` (data only, same code path);
  the gradual rate is checked before that on the real time.
- Drunkenness set with `conditions():ChangeAlcohol` (monolith), psy losses / gains made by the runner through
  `arszi_psy.change_psy_health`. Expected values from the runner's own copy of the rules (item list, presets,
  `loss x min(0.9, protection x alcohol)`, `gain x restore x alcohol`, dose `x (1 + restore x alcohol)`).
- MCM values in memory; debug log on (mod default off).

## Scenarios (all in one launch, save `claude_test`)
| Scenario | What it proves |
|---|---|
| `basics` | loaded, version 1.0.2 (script header + both text files), internals and 6 callbacks found, defaults / presets / auto amounts = runner's copy, item list = ltx (kind, amount, time = boost_time), DLTX: 9 smokes with `boost_radiation_restore` missing or <= 0 (a deleted key inherits `[booster]`'s 0.0), vodka keeps it, psy via `arszi_psy`, alcohol API on, tooltip wrappers, MCM menu (17 entries, defaults, balance presets, preset widget), all eng strings, rus ids + cp1251, no tick while idle |
| `smoke_dose` | real cigarette: debug line (7.0%, boost_time, 1 dose), no radiation booster, gradual rate = 7% / boost_time, all 7% delivered, psy rose by that, tick off afterwards |
| `alcohol` | real vodka, drunk effects off: 7.0%, radiation booster kept, alcohol level rises, exactly 7% delivered, tick off although drunk |
| `stack` | cigarettes + cigar + Stolichnaya = 3 doses, 32% total; 18 doses -> 16 (last 3 merged); clear_doses |
| `presets` | Easy / Normal / Hard via `stat_value` and the drunk values, unknown preset -> Normal, saved sliders ignored without `custom_balance`, custom sliders independent, real Soviet cigarette on Hard (7%), real Stolichnaya on Easy (11.7%) |
| `drunk` | alcohol 0.5: tick starts from `on_option_change`; psy loss given back x0.5x0.5, gain raised x1.0x0.5; protection 90 at alcohol 1 (cap 0.9); slider 200 clamped to 0.9, 300 restore; dose x (1 + alcohol); sober -> tick off |
| `drunk_off` | switch off: no tick from alcohol, loss not given back, vodka gives exactly 7%; sliders 0/0 = off; negative sliders -> 0 |
| `disabled` | master switch off: no dose, nothing restored, stat value 0; on again: dose; off during a dose: cleared, restore stops |
| `auto` | every config section with use_sound / eat_alcohol / required_tool: mod's detection = runner's copy of the rule (kind, 7% / 7%, time); meds with alcohol (akvatab, tetanus, yadylin, medkit), weed, food never; real use of a detected unlisted item (line says auto-detected); option off: only listed items, cache reset |
| `tooltip` | stats row in `utils_ui.stats_table.booster` (index 3.5, icon, name, functor), no description line then; re-added after the table is replaced (sec and item tooltip); no table -> description line "+7%"; value per item, 0 for others; restore time in the unit only when it differs; option off |
| `state` | `load_state` with missing / malformed data or more than 16 doses; `save_state` round trip for merged amounts above 1.0; optional accrued healing `p`; `actor_on_net_destroy` clears doses and tick (direct callback calls) |
| `saveload` | dose active at save (overwrites save `claude_autotest`), after the load: "1 doses carried over", amount left, tick on, restore continues |
| `no_mcm` | every MCM value missing: mod defaults (debug off: no debug line), a dose still delivers 7% |

## Not automated (for Expand)
- Tooltip looks: the row's icon, alignment, value column not wrapped, Russian text (the game runs in English).
- The row after a real difficulty change in the GAMMA menu (`ish_item_stats` replacing the table is simulated).
- Real level change (doses cleared by `actor_on_net_destroy`: called directly in `state`), actor death during a dose
  (the tick's dead-actor branch), sleeping, a real psy attack while drunk (a runner-made psy loss is used).
- Profile `G.A.M.M.A` with G.A.M.M.A. Psy rework instead of Psy Stress Remake: same suite, own save, `-Isolated`.
- MCM preset widget moving the sliders (MCM UI).
