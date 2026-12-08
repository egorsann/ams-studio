# SWIR 5-Zone Alteration Classification in AMS Studio Panes

**Date:** 2026-11-30
**Status:** Approved

## Intent

Let the user toggle the non-magnetic SWIR 5-zone alteration classification (from `Python_doc/ams_phyllic_veins_swir_pipeline.py` / `output/phyllic_veins_swir_zones/`) directly inside AMS Studio panes that display individual cubes, hidden in the collapsed options submenu like `Curve fit` / `Gaussian mixture`, with the full classification criteria and live specimen cutoffs/counts in the plot's circled `(i)`.

## Scope & Constraints

- **Panes:** Stereonet (`i = 0`), Scatter, Line, and Polar (`k = 2 && c.polar`). Omitted on Histogram, Bar, and Box plots (they aggregate across cubes).
- **Submenu:** Rename the XY collapsed header from `Curve fit` to `Curve fit & classification` (and show it whenever `Scatter`, `Line`, or `Polar` is active). Add a collapsed `Classification` header in the Stereonet options popup (`default_open` when active).
- **Non-magnetic & read-only:** Uses only `ER26PB_spectral_features.csv` (already loaded via `Hyper`) and stored `ALTERATION_INTERVALS` (`self.alt`), never modifying raw files or writing real specimen IDs into repo tests.
- **Formatting rules:** Counts in UI labels and `(i)` notes use `(n=...)`, never bare `(3)`.

## Approach

Implement the pure 5-zone classification rules in `ams-core::alteration` and extract per-cube multi-face SWIR medians from `Hyper` in `crates/ams-studio/src/hyper.rs`, cached per specimen/file in `App`. When toggled on for a pane, cubes are coloured with the 5 pipeline colours (Unaltered rock `#2166ac`, Least altered `#1b9e77`, Illite-rich `#e6ab02`, Muscovite-rich `#e6550d`, Pyrite + quartz core `#862e9c`), a compact 5-zone legend with `(n=...)` counts draws when Legend is enabled, and the bottom-right circled `(i)` shows the priority decision rules, live specimen cutoffs (`bg_D1900`, `bg_W2200`, `ism_cut`, `w22_la`, `d22_la`), baseline source (background vs all-cube fallback), and zone counts.

*Why not pre-computed CSVs or a new `ColorCfg` mode:* CSVs would go stale or require manual re-runs, and a `ColorCfg` dropdown wouldn't sit in the collapsed `Curve fit & classification` submenu or combine cleanly with `Bent power law`.

## Persistence

- Plot panes: `PaneCfg.swir5: bool` appended as field 18 in `plots.txt` (backward compatible with 11/12/14/15/16/17-field lines).
- Stereonet: `st_swir5: bool` saved/loaded as `st_swir5=0|1` in `state.txt`, and included in `ResetSnap` / `reset_all_panes` / `undo_reset_panes`.
