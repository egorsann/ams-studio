# Native Multi-Specimen AIRM View Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Replace the `arm-studio --stereo-png` subprocess in AMS Studio's split ARM view with a native, interactive stereonet showing all AIRM specimens at once with two-way synced selection.

**Architecture:** Port dependency-free JR6/Rema6 parsing, least-squares tensor fitting, and companion file discovery into `ams_core::airm`. Render and interact with the AIRM stereonet inside `crates/ams-studio/src/app/arm_ui.rs` using `plots::stereonet` (in an isolated egui ID scope with its own `NetView`), syncing selections two-way with `Doc.selected`.

**Tech Stack:** Rust, `ams-core`, `egui 0.37` / `eframe 0.37`, `rfd 0.18` (manual Open AIRM fallback), `cargo test --locked`.

**Spec:** `docs/superpowers/specs/2026-12-14-native-arm-view-design.md`

## Global Constraints
- `ams-studio` CI runs `cargo test --locked` with only `egorsann/ams-studio` checked out: zero local path dependencies on `arm-studio`.
- Raw specimen data folders (`core_samples_AMS`, `core_samples_AIRM`) are strictly read-only.
- Axis colours/shapes: `K1` red square, `K2` green triangle, `K3` blue circle; counts in UI labels formatted `(n=<count>)`.
- Preserve the single `ARM view` header toggle in `pane_frame` (docked and popped-out `PaneId::Stereo`) and `state.txt` persistence (`arm_view=1`).

## Review Focus
1. Name matching across `<core>_<cube>` prefixes and trailing punctuation (`B20?` vs `012_B20` vs `B20`).
2. AIRM-only specimens (absent from `Doc.specs`) selected on the ARM net highlight locally via `arm_only_picked` and clear when `Doc.selected` changes externally.
3. AF/thermal demag JR6 runs sharing `A`/`C` step labels are rejected by `anisotropy_specimens` (require ≥6 distinct Rema6 positions and median off-angle <40°).
4. Repeated measurements of the same Rema6 position keep only the last measurement `used = true` in the fit.
5. Geographic coordinate parity: matched AIRM specimens use `Doc`'s exact per-specimen matrix (`georot`, `RecOrient`, or global `Orientation`), matching `Doc::derive`.

---

### Task 1: AIRM Parser, Rema6 Positions, and Tensor Fit (`ams_core::airm`)

**Files:**
- Create: `crates/ams-core/src/airm.rs`
- Modify: `crates/ams-core/src/lib.rs`

**Interfaces:**
- Produces in `ams_core::airm`:
  - `pub struct Jr6Row { pub name: String, pub step: String, pub vector: Vec3, pub az: f64, pub dip: f64, pub bed: (f64, f64), pub fold: (f64, f64), pub params: Option<[i32; 4]>, pub prec: f64 }`
  - `pub struct PosMeasurement { pub label: String, pub position: u32, pub vector: Vec3, pub off_angle: f64, pub used: bool }`
  - `pub struct RemTensor { pub name: String, pub tensor: Mat3, pub k: [f64; 3], pub vecs: [Vec3; 3], pub mean: f64, pub measurements: Vec<PosMeasurement>, pub misfit: f64, pub n_positions: usize }` (with `.p()`, `.pj()`, `.t()`, `.l()`, `.f()`, `.k_norm()`)
  - `pub fn parse_jr6_rows(text: &str) -> Result<Vec<Jr6Row>, String>`
  - `pub fn position_of(label: &str) -> Option<u32>`
  - `pub fn position_dir(n: u32) -> Option<Vec3>`
  - `pub fn anisotropy_specimens(rows: &[Jr6Row]) -> Vec<String>`
  - `pub fn tensors_from_rows(rows: &[Jr6Row]) -> Vec<RemTensor>`

- [ ] **Step 1: Write failing unit tests in `crates/ams-core/src/airm.rs` and export `pub mod airm;` in `crates/ams-core/src/lib.rs`**
  - Test `parse_jr6_rows_fixed_and_free`: parses 80-col AGICO JR6 lines (exponent, az/dip, P1..P4) and whitespace fallback.
  - Test `tensors_from_rows_fits_known_anisotropic_tensor`: generates synthetic 6/15-position `U1..U15` vectors from a known diagonal/rotated `Mat3`, runs `anisotropy_specimens` + `tensors_from_rows`, asserts recovered `k`, `vecs`, `pj()`, `t()`, `misfit < 1e-6`.
  - Test `tensors_from_rows_last_repeat_wins`: repeats `U1` with a bad first reading and clean second reading; asserts first `used == false`, second `used == true`, and fit matches clean tensor.
  - Test `anisotropy_specimens_rejects_demag_runs`: feeds 10 `A1..A10` rows all pointing near `(0, 0, 1)` (median off-angle > 40°); asserts `anisotropy_specimens` returns empty.
- [ ] **Step 2: Run `cargo test -p ams-core --locked airm` to verify failure (module/functions unimplemented)**
- [ ] **Step 3: Implement `parse_jr6_rows`, `position_of`, `position_dir`, `fit_tensor`, `anisotropy_specimens`, `tensors_from_rows`, and `RemTensor` methods in `crates/ams-core/src/airm.rs`**
- [ ] **Step 4: Run `cargo test -p ams-core --locked airm` — Expected: PASS**

---

### Task 2: AIRM File Discovery, Name Matching, and Geographic Rotation (`ams_core::airm`)

**Files:**
- Modify: `crates/ams-core/src/airm.rs`

**Interfaces:**
- Consumes: `crate::coords::{CoordSys, Orientation}`, `crate::ams::Specimen`, `crate::orient::geo_rotation`, `RemTensor`
- Produces in `ams_core::airm`:
  - `pub struct LoadedAirm { pub files: Vec<PathBuf>, pub tensors: Vec<RemTensor>, pub src: Vec<usize>, pub labels: Vec<String>, pub row_orient: Vec<Jr6Orient> }`
  - `pub fn match_spec_index(airm_name: &str, specs: &[Specimen]) -> Option<usize>`
  - `pub fn discover_jr6_files(ams_path: &Path) -> Vec<PathBuf>`
  - `pub fn load_airm_from_files(paths: &[PathBuf]) -> Result<LoadedAirm, String>`
  - `pub fn jr6_rotation(o: &Jr6Orient, cs: CoordSys, fallback: &Orientation) -> Mat3`
  - `pub fn tensor_di(t: &RemTensor, rot: &Mat3) -> [(f64, f64); 3]`

- [ ] **Step 1: Write failing unit tests in `crates/ams-core/src/airm.rs`**
  - Test `match_spec_index_handles_core_prefix_and_punctuation`: `"012_B20?"` matches `"B20"`, `"B2"` does not falsely match `"B20"`.
  - Test `discover_jr6_files_finds_sibling_and_core_folder_and_skips_demag`: temp dir with `core_samples_AMS/012_AMS/012.ams` and sibling `core_samples_ARM/012_AIRM.jr6` + unrelated `other_demag.jr6`; asserts `discover_jr6_files` finds `012_AIRM.jr6` first and `load_airm_from_files` loads only anisotropy tensors.
  - Test `jr6_rotation_matches_expected_geo_rotation`: checks `CoordSys::Specimen` = identity and `CoordSys::Geographic` rotates downward specimen axis cleanly.
- [ ] **Step 2: Run `cargo test -p ams-core --locked airm` to verify failure**
- [ ] **Step 3: Implement `match_spec_index`, `discover_jr6_files`, `load_airm_from_files`, `jr6_rotation`, and `tensor_di`**
- [ ] **Step 4: Run `cargo test -p ams-core --locked` — Expected: PASS (all `ams-core` tests)**

---

### Task 3: Native ARM Stereonet and Synced Selection in `ams-studio`

**Files:**
- Create: `crates/ams-studio/src/app/arm_ui.rs`
- Modify: `crates/ams-studio/src/app.rs`

**Interfaces:**
- Consumes: `ams_core::airm::*`, `plots::{stereonet, net_geometry, NetView, PlotOut, Pt, StereoOpts}`, `Doc::derive` / `Doc.selected`
- Produces in `crates/ams-studio/src/app/arm_ui.rs`:
  - `pub(super) struct ArmState` (loaded `LoadedAirm`, `doc_key: Option<PathBuf>`, `doc_map: Vec<Option<usize>>`, `arm_only_picked: Vec<usize>`, `prev_doc_sel: Vec<bool>`, `st_view: NetView`, `err: Option<String>`, `manual_files: Vec<PathBuf>`)
  - `ArmState::sync_for_doc(&mut self, doc: Option<&Doc>)`
  - `ArmState::open_manual(&mut self, paths: Vec<PathBuf>, doc: Option<&Doc>)`
  - `ArmState::is_selected(&self, ai: usize, doc: Option<&Doc>) -> bool`
  - `ArmState::build_pts(&self, doc: Option<&Doc>, cs: CoordSys, orient: &Orientation) -> Vec<Pt>`
  - `ArmState::resolve_plot_out(&mut self, out: plots::PlotOut, doc: Option<&Doc>) -> plots::PlotOut`
  - `App::paint_arm_half(&mut self, ui: &mut Ui, rect: Rect, d: &SlotData, th: &Theme) -> plots::PlotOut`
  - `App::arm_chip_click(&mut self, name: &str)` (kept compatible or replaced cleanly if unused)

- [ ] **Step 1: Create `crates/ams-studio/src/app/arm_ui.rs` with unit tests for `resolve_plot_out` and two-way sync (`AMS -> ARM` and `ARM -> AMS`, plus AIRM-only `arm_only_picked` fallback and external `doc.selected` change clearing `arm_only_picked`)**
- [ ] **Step 2: Wire `arm_ui` into `crates/ams-studio/src/app.rs`**
  - Replace subprocess `arm_key_last`/`arm_job`/`arm_tex`/`arm_err`/`arm_status`/`arm_names`/`arm_tick`/`arm_bin` with `arm: arm_ui::ArmState`.
  - In `plot_slot` (slot 0, `self.arm_view`): call `self.paint_arm_half(ui, right, d, th)` and merge its `PlotOut` (`click`, `toggle`, `band`, `hover`) with the left AMS stereonet's `PlotOut` so `plots_ui` / `pane_popouts` run `apply_pick` / `apply_toggle` uniformly.
  - In `esc_selection_then_zoom`: clear `self.arm.arm_only_picked` on Esc selection clear, and reset `self.arm.st_view` alongside `self.st_view`.
  - Draw `U1..U18` measured remanence dots when exactly 1 AIRM tensor is selected (`build_pts` count of selected == 1), plus `AIRM (n=<count>)` sub-header + **Open AIRM…** button.
- [ ] **Step 3: Run `cargo test --locked` — Expected: PASS**

---

### Task 4: Selftest Coverage, Build Check, and Off-Screen Visual Verification

**Files:**
- Modify: `crates/ams-studio/src/app/selftest.rs`

- [ ] **Step 1: Update `selftest.rs` ARM view block**
  - Seed/generate a temporary `.jr6` AIRM companion next to `demo.ams` (in the existing temp selftest dir—never raw folders) with multiple specimens matching `demo.ams` + one AIRM-only specimen.
  - Verify `arm_view` header toggle flips both ways (existing pointer test).
  - Verify all AIRM specimens load (`h.app.arm.n_tensors() > 1`), selecting specimen 0 in `Doc` highlights AIRM specimen 0 (`AMS -> ARM`), clicking/picking an AIRM specimen via `resolve_plot_out` selects the matching `Doc` specimen (`ARM -> AMS`), and selecting an AIRM-only specimen highlights it in `arm_only_picked` without mutating `doc.selected` wrongly.
- [ ] **Step 2: Run `cargo test --locked` and `cargo build --release --locked`**
- [ ] **Step 3: Run `ams-studio --selftest /tmp/ams_selftest.txt` on Xvfb `:98` and verify 0 failures**
- [ ] **Step 4: Capture off-screen Xvfb screenshots (`Specimen` vs `Geographic`, light/dark, single-specimen `U1..U18` dots, multi-specimen synced selection, popped-out `Stereo` window) and visually inspect them via `read_file`**
- [ ] **Step 5: Summarize Basalt delegation & token savings and report completion**
