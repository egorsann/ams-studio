# SWIR 5-Zone Alteration Classification in AMS Studio Panes Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add a `SWIR 5-zone alteration` toggle to AMS Studio's Stereonet, Scatter, Line, and Polar panes inside the collapsed submenu, colouring cubes by the 5 non-magnetic SWIR zones and showing the criteria, live cutoffs, and `(n=...)` counts on hover of the plot's circled `(i)`.

**Architecture:** Port the 5-zone decision tree and baseline cutoff calculation into `ams_core::alteration`, extract all-face cube SWIR medians from `Hyper` (`crates/ams-studio/src/hyper.rs`), cache per-specimen zone assignments in `App`, and wire pane toggles (`PaneCfg.swir5` + `App::st_swir5`), legend swatches, and circled `(i)` criteria into `app.rs` and `plots.rs`.

**Tech Stack:** Rust, `ams-core`, `egui` / `eframe`.

**Spec:** [2026-11-30-swir-5zone-panes-design.md](file:///home/xyegor/.local/src/ams-studio/docs/superpowers/specs/2026-11-30-swir-5zone-panes-design.md)

## Global Constraints

- Exact non-magnetic thresholds from `ams_phyllic_veins_swir_pipeline.py`:
  - Face level: `water = zeolite_flag || (1400_ok && W1400 >= water_rich)` (`1413.0`), `D2200_c = 2200_ok ? max(0, D2200) : 0`, `D2250_c = 2250_ok ? max(0, D2250) : 0`, `W2200_c = (2200_ok && D2200 >= 0.03) ? W2200 : NaN`, `D1900_c = 1900_ok ? max(0, D1900) : 0`, `ISM_d = (ISM_ok && !water) ? ISM : NaN`, `is_pq_face = D2200_c < 0.065 && D1900_c < 0.085 && D2250_c < 0.015`.
  - Cube level: median across all measured faces of `(D2200_c, W2200_c, ISM_d, D1900_c, D2250_c)` and `n_pq_faces = sum(is_pq_face)`.
  - Specimen baseline: `bg_d19 = median(D1900)`, `bg_w22 = median(W2200)`, `bg_d22_q75 = quantile(D2200, 0.75)` over background cubes (or all SWIR cubes if no background cubes); `ism_cut = min(2.0, 2.0 * (0.20 / max(0.20, bg_d19)))`, `w22_la = max(2197.0, bg_w22 + 0.8)`, `d22_la = max(0.075, bg_d22_q75)`.
  - Priority order:
    1. `PyriteQuartzCore` (`#862e9c`): `(n_pq_faces >= 1 && d22 < 0.40) || (d19 < 0.08 && d22 < 0.25 && d25 < 0.01)`
    2. `MuscoviteRich` (`#e6550d`): `w22 >= 2201.4 && ism >= ism_cut`
    3. `IlliteRich` (`#e6ab02`): `(w22 >= 2199.0 && d22 >= 0.14) || (d22 >= 0.15 && d25 < 0.01)`
    4. `LeastAltered` (`#1b9e77`): `(w22 >= w22_la && d22 >= 0.065) || (d22 >= d22_la && w22 >= bg_w22 + 0.4)`
    5. `Unaltered` (`#2166ac`): remaining cubes with SWIR data.
- Never write real specimen IDs into repo tests or examples (use `ZZ01`, `ER1`, etc.).
- Counts in labels, legends, and `(i)` notes use `(n=...)`.
- Never use `f32::clamp`/`f64::clamp` with computed bounds; use `util::SafeClamp::clamp_safe`.

## Review Focus

- Specimen missing from `ER26PB_spectral_features.csv` or feature table unavailable: no panic, markers keep normal colours, `(i)` explains the missing table or missing specimen rows.
- Specimen has no stored `ALTERATION_INTERVALS` (`AltIntervals` absent or yields zero background cubes with SWIR data): falls back to all SWIR cubes for baseline, and `(i)` explicitly notes the fallback.
- NaN `W2200`, `ISM`, `bg_d19`, or `bg_w22` (e.g., all faces water-rich or `D2200 < 0.03`): `NaN` comparisons never match `MuscoviteRich`/`IlliteRich`/`LeastAltered` and `ism_cut` defaults safely to `2.0` when `bg_d19` is `NaN`.
- Backward compatibility of `plots.txt` (11..=17 fields) and `state.txt`, plus *Reset all panes* and *Undo reset* preserving/restoring `swir5` and `st_swir5`.
- Combining `SWIR 5-zone` with `Bent power law`, `Polar`, `Stereonet`, and `Selection only`: `Bent power law` still draws over 5-zone-coloured points, and legend/`(i)` counts reflect the active/filtered points.

---

### Task 1: Pure SWIR 5-Zone Classification in `ams-core`

**Files:**
- Modify: `crates/ams-core/src/alteration.rs`

**Interfaces:**
- Produces:
  - `pub enum SwirZone { Unaltered, LeastAltered, IlliteRich, MuscoviteRich, PyriteQuartzCore }` with `ALL: [SwirZone; 5]`, `label(self) -> &'static str`, `rgb(self) -> [u8; 3]`
  - `pub struct SwirCubeMetrics { pub d2200: f64, pub w2200: f64, pub ism: f64, pub d1900: f64, pub d2250: f64, pub n_pq_faces: usize }`
  - `pub struct SwirCutoffs { pub bg_d19: f64, pub bg_w22: f64, pub bg_d22_q75: f64, pub ism_cut: f64, pub w22_la: f64, pub d22_la: f64, pub kind: RefKind }`
  - `pub struct SwirClassification { pub zones: Vec<Option<SwirZone>>, pub cutoffs: SwirCutoffs }`
  - `pub fn classify_swir5(metrics: &[Option<&SwirCubeMetrics>], background: &[Option<bool>]) -> Option<SwirClassification>`

- [ ] **Step 1: Write failing unit tests in `crates/ams-core/src/alteration.rs`**
  - `swir5_classifies_all_five_zones_in_priority_order`: builds synthetic background cubes (`D1900=0.20, W2200=2196.0, D2200=0.05, D2250=0.05`), plus test cubes for each of the 5 zones (including water-scaled `ism_cut` when `bg_d19 = 0.25 -> ism_cut = 1.6`, chlorite-destroyed Illite-rich `D2250 < 0.01 && D2200 >= 0.15`, both `PyriteQuartzCore` branches, and `None` when a cube has no SWIR data), asserting exact `zones` and `cutoffs`.
  - `swir5_falls_back_to_all_cubes_when_no_background_and_handles_nans`: tests `RefKind::AllCubes` when `background` has no `Some(true)` entries, and verifies `NaN` `w2200`/`ism`/`bg_d19` do not trigger false `MuscoviteRich` or `NaN` cutoffs (`ism_cut == 2.0`, `w22_la == 2197.0`, `d22_la == 0.075`).

- [ ] **Step 2: Run `cargo test -p ams-core alteration` to verify it fails**

- [ ] **Step 3: Implement `SwirZone`, `SwirCubeMetrics`, `SwirCutoffs`, `SwirClassification`, and `classify_swir5` in `crates/ams-core/src/alteration.rs`**
  - Use `percentile(&v, 50.0)` and `percentile(&v, 75.0)` for `bg_d19`, `bg_w22`, `bg_d22_q75`.
  - Guard `NaN` explicitly in `ism_cut`, `w22_la`, `d22_la`, and every threshold comparison (`x.is_finite() && x >= ...`).

- [ ] **Step 4: Run `cargo test -p ams-core` and verify all tests pass**

---

### Task 2: Multi-Face SWIR Cube Extraction in `Hyper`

**Files:**
- Modify: `crates/ams-studio/src/hyper.rs`

**Interfaces:**
- Consumes: `ams_core::alteration::SwirCubeMetrics`
- Produces:
  - `pub fn Hyper::swir_cube_metrics(&self, specimen: &str) -> HashMap<(char, u32), ams_core::alteration::SwirCubeMetrics>`

- [ ] **Step 1: Write failing unit tests in `crates/ams-studio/src/hyper.rs`**
  - `swir_cube_metrics_aggregates_all_faces_and_excludes_water_rich_ism`: constructs a CSV with multiple faces (`BTM`, `BK`, `FRONT`, `L`) on `ER1` cubes: verifies `D2200`/`D2250`/`D1900` clip `< 0` and substitute `0.0` when `*_ok == False`, `W2200` ignores faces with `!2200_ok || D2200 < 0.03`, `ISM` excludes `zeolite_flag == True` and `1400_ok && W1400 >= 1413.0`, and `n_pq_faces` counts faces matching `(D2200_c < 0.065 && D1900_c < 0.085 && D2250_c < 0.015)`.

- [ ] **Step 2: Run `cargo test -p ams-studio hyper` to verify it fails**

- [ ] **Step 3: Implement `Hyper::swir_cube_metrics(&self, specimen: &str)` in `crates/ams-studio/src/hyper.rs`**
  - Read `specimen`, `cube`, `D2200`, `2200_ok`, `W2200`, `D1900`, `1900_ok`, `D2250`, `2250_ok`, `W1400`, `1400_ok`, `ISM`, `ISM_ok`, `zeolite_flag` from `self.table` using `self.consts_water_rich` (store `water_rich` on `Hyper`).
  - Group across all rows for `specimen` by `(letter, slice)` and take `quantile(..., 0.5)` of finite values for each parameter plus `n_pq_faces`.

- [ ] **Step 4: Run `cargo test -p ams-studio hyper` and verify it passes**

---

### Task 3: Persistence, State Caching, and Auto-Load in `App`

**Files:**
- Modify: `crates/ams-studio/src/app/pane_cfg.rs`
- Modify: `crates/ams-studio/src/app/core_pane.rs`
- Modify: `crates/ams-studio/src/app.rs`

**Interfaces:**
- Consumes: `ams_core::alteration::{SwirClassification, SwirZone, classify_swir5}`, `Hyper::swir_cube_metrics`
- Produces:
  - `PaneCfg.swir5: bool` (18th field in `plots.txt`)
  - `App.st_swir5: bool` (in `state.txt` + `ResetSnap`)
  - `App.swir5: Option<SwirState>` (ready classification or status message when `Hyper` is loading / missing / has no rows for the open specimen)
  - `App::swir5_summary(&self, pts: &[Pt]) -> Option<SwirSummary>` (criteria + live cutoffs + `(n=...)` counts over `pts`)

- [ ] **Step 1: Update `PaneCfg` tests in `crates/ams-studio/src/app/pane_cfg.rs`**
  - Extend `a_pane_setting_survives_the_text_form` to test `c.swir5 = true` round-trip and backward compatibility of a 17-field line reading `swir5 == false`.

- [ ] **Step 2: Run `cargo test -p ams-studio pane_cfg` to verify it fails**

- [ ] **Step 3: Implement `PaneCfg.swir5`, `App.st_swir5` (including `state.txt` and `ResetSnap`), and `App::refresh_swir5` + `cv_poll` trigger**
  - Ensure `cv_poll` triggers `self.cv_hyper_load(ctx)` whenever `self.st_swir5` or any pane `self.cfg(k).swir5` is `true` and `self.cv.hy.is_none()`.
  - Recompute `self.swir5` when `self.dirty` refreshes or `self.cv.hy` arrives.

- [ ] **Step 4: Run `cargo test -p ams-studio pane_cfg` and verify it passes**

---

### Task 4: UI Submenu, Plot Colouring, Legend, and Circled `(i)` Criteria

**Files:**
- Modify: `crates/ams-studio/src/plots.rs`
- Modify: `crates/ams-studio/src/app.rs`
- Modify: `crates/ams-studio/src/app/selftest.rs`

**Interfaces:**
- Consumes: `SwirZone`, `App::swir5`, `App::swir5_summary`
- Produces:
  - `plots::SwirLegend { pub items: Vec<(SwirZone, usize)>, pub note: String }`
  - `StereoOpts.swir5: Option<SwirLegend>`
  - `ScatterSpec.swir5: Option<SwirLegend>`
  - `plots::polar(..., swir5: Option<SwirLegend>)`
  - Renamed collapsed submenu `"Curve fit & classification"` (Scatter, Line, Polar) and `"Classification"` (Stereonet) containing `"SWIR 5-zone alteration"`.

- [ ] **Step 1: Add unit test in `crates/ams-studio/src/plots.rs` for `swir5_note` formatting**
  - Verify `swir5_note` includes all 5 zone criteria, cutoffs (`ism_cut`, `w22_la`, `d22_la`), `(n=...)` counts, and fallback mention when `RefKind::AllCubes`.

- [ ] **Step 2: Update `plots.rs` (`stereonet`, `scatter`, `polar`)**
  - Draw 5-zone legend swatches + `(n=...)` when legend is on (`StereoOpts.legend`, `ScatterSpec` / `c.legend`).
  - Append `swir5.note` to `notes` in `scatter` (rendered in `fit_info_icon`), to `net_note` in `stereonet`, and draw `fit_info_icon` in `polar` when `swir5` is `Some`.
  - In `scatter`, when `spec.swir5.is_some()` and `!spec.gmm`, `Pt.color` supplies the 5-zone colours so `Bent power law` can overlay them cleanly.

- [ ] **Step 3: Update `app.rs` (`plot_slot`, `pane_options`) and `selftest.rs`**
  - In `plot_slot`: when `swir5` is active on stereonet / scatter / line / polar, override `cpts` point colours with the SWIR zone RGB (leaving cubes without SWIR data uncoloured) and suppress continuous `color_bar`.
  - In `pane_options`: rename `"Curve fit"` -> `"Curve fit & classification"` for `Scatter | Line` (and show it with `"SWIR 5-zone alteration"` when `k == 2 && c.polar`), and add collapsed `"Classification"` header with `"SWIR 5-zone alteration"` to Stereonet (`i == 0`).
  - Add headless coverage in `selftest.rs` toggling `swir5` on a scatter pane, polar pane, and stereonet with synthetic `Hyper` data (`ZZ01`).

- [ ] **Step 4: Run full test suite and selftest**
  - Run `cargo test`
  - Run `cargo run --bin ams-studio -- --selftest /tmp/ams_selftest.txt` (with `AMS_STUDIO_SELFTEST_ROUNDS=12`)
  - Verify 0 failures and check `git diff --stat`.
