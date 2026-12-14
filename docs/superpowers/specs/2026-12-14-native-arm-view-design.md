# Native Multi-Specimen AIRM View in AMS Studio — Design

**Date:** 2026-12-14  
**Repo:** `egorsann/ams-studio`  
**Status:** Approved by user (Option 1: clean AIRM-only net)

## Goal
Replace the single-specimen `arm-studio --stereo-png` PNG snapshot in AMS Studio's split **ARM view** with a native, interactive stereonet showing **all AIRM specimens at once**, with **two-way synced selection** between the AMS and AIRM stereonets (and the rest of AMS Studio).

## Approaches Considered
1. **Chosen — Self-contained `ams_core::airm` + native `plots::stereonet` in `ams-studio`:** Port the dependency-free JR6/Rema6 parser, least-squares tensor fitter, and companion file discovery into `ams-core`, then render and pick the AIRM stereonet natively in `paint_arm_half`. Keeps CI (`cargo test --locked` on `ams-studio` alone) green, drops external subprocess/PNG polling latency, and shares `Doc`'s geographic reorientation, `Theme`, and stereonet interaction.
2. **Local `path` dependency on `arm-core`:** Fails GitHub Actions CI (`egorsann/ams-studio` checks out alone without `../arm-studio`).
3. **Extending `arm-studio --stereo-png`:** Cannot provide interactive zoom/pan, hover tooltips, or rubber-band two-way specimen selection.

## Architecture & Behavior
1. **AIRM Data Model (`crates/ams-core/src/airm.rs`):**
   - Parse `.jr6`/`.jra` fixed-column (and free-format fallback) lines (`Jr6Row`).
   - Identify anisotropy runs (`anisotropy_specimens`: valid Rema6 `U1..U18`, `P1..P15`, `A1..A12`, `B1..B6`, `C1..C6`, `D1..D3` labels, ≥6 distinct positions, median off-angle <40°).
   - Fit symmetric remanence tensor `m = K h` via normal equations (`RemTensor`: `k[3]`, `vecs[3]`, `misfit`, `measurements`, `p()`, `pj()`, `t()`, `l()`, `f()`).
   - Discover companion `.jr6`/`.jra` files from the active `Doc` path (same folder + up to 4 ancestor folders, prioritizing files matching the core's trailing digits; deduplicated), plus support opening an explicit `.jr6`/`.jra` file manually via **Open AIRM…** when auto-discovery finds none or user wants to override.
   - Match each AIRM specimen name to `Doc.specs` (`match_spec_index`: trim outer non-alphanumeric, uppercase, exact or `<core>_` prefix/suffix match).

2. **Coordinate & Theme Parity:**
   - Both stereonets share `CoordSys` (`Specimen` vs `Geographic` — plus `Paleo`/`Tectonic` via `Orientation`) and `Theme`.
   - Matched AIRM specimens reuse `Doc`'s exact per-specimen rotation matrix (`georot`, `RecOrient`, or global `Orientation` just like `Doc::derive`) so geographic directions match AMS identically.
   - Unmatched AIRM-only specimens fall back to their `.jr6` orientation (`az`, `dip`, `bed`, `fold`) when in `Geographic` (or `Paleo`/`Tectonic` using the document's `Orientation` delta, or specimen frame in `Specimen`).

3. **Native ARM Stereonet Rendering (`crates/ams-studio/src/app/arm_ui.rs` / `app.rs`):**
   - Sub-header: `AIRM (n=<count>)` (showing source filename / status + small **Open AIRM…** button when needed).
   - Calls `plots::stereonet` inside an isolated ID scope (`arm_stereo`) with an independent `arm_st_view: NetView` (Ctrl+scroll zoom, middle-drag pan, `Esc` resets zoom after selection clears).
   - Draws all fitted AIRM tensors (`K1` red square, `K2` green triangle, `K3` blue circle), respecting `show_k`, `marker` size, `st_caption`, `st_legend`, and `Theme`.
   - When **exactly 1 AIRM specimen** is selected, overlays its individual `U1..U18` measured remanence directions as small dots (like `arm-studio` single-specimen mode), and prints its `P`, `Pj`, `T`, and `Misfit %` concisely in the sub-header/hover.

4. **Two-Way Synced Selection:**
   - **AMS → ARM:** Any selection in `doc.selected` (from the AMS stereonet, XY/polar/histogram plots, specimen list, or core viewer) marks all matching AIRM tensors `selected = true` on the ARM net.
   - **ARM → AMS:** Clicking, Ctrl+clicking (`toggle`), or rubber-band dragging (`band`, respecting `Ctrl`=K1, `Alt`=K2, `Shift`=K3) on the ARM net resolves selected AIRM indices to matched `Doc` indices and applies `apply_pick` / `apply_toggle` on `doc.selected`.
   - **AIRM-only fallback:** Unmatched AIRM specimens clicked/banded on the ARM net are stored in `arm_only_picked: Vec<usize>` (and cleared on external `doc.selected` changes or `Esc`) so clicking them still highlights them cleanly without failing silently.

5. **Verification:**
   - Unit tests in `ams-core/src/airm.rs` (JR6 parsing, Rema6 position mapping, tensor fit, core-digit matching, candidate discovery).
   - `--selftest` coverage in `app/selftest.rs` (toggle on/off, loading AIRM into the native view, AMS→ARM selection sync, ARM→AMS click & band sync, popped-out Stereo window).
   - Off-screen Xvfb screenshots inspecting light/dark, `Specimen`/`Geographic`, single-specimen `U1..U18` dots, and multi-specimen selection sync.
