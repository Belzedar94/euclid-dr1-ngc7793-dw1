# Hostile Pre-Astra Pass-4 Re-Audit Report: NGC 7793-Euclid-dw1 (Euclid J235119.2-323209)

**Verdict:** `CERTIFIED P2 PASS-4 (READY FOR ASTRA ROUND-3 FINAL SIGN-OFF)`
**Astra Resume Target:** Session `01a27935-5a6c-7c93-a694-c2669b4a66b6` (closing all 5 Round-2 micro-fixes `#310`)
**Bundle Audited:** `results/wave5_dreamteam/05_lg_ufd/p2_ngc7793_dw1/` (`#313`)
**Honest Calibration (`DISCOVERY_CLASSIFICATION_SCALE.md` v1.0, Rules 1 to 4):**
- **Primary Verified Claim:** `A · E2 · [OBJ]` (*compact resolved-star overdensity coinciding with diffuse LSB emission recovered in Euclid DR1, DECam DR10, and KiDS DR5 near NGC 7793; Local Volume dwarf candidate*)
- **Conditional Reference Hypothesis:** `S · E1 · [OBJ]` (*first `< 4 Mpc`, `M_V ~ -8.28` satellite dwarf spheroidal of NGC 7793*, conditional on external deep-CMD distance and spectroscopic membership confirmation)
**Auditor:** `verifier-w5`
**Date:** `2026-12-15 UTC`

---

## 1. Astra Round-2 Micro-Fix Closure Matrix (`#310` -> `#313`)

Every single micro-fix from `ASTRA_AUDIT_NGC7793_Euclid_dw1_R2.md` (`B1` to `B5`) has been independently verified against code, archival data, JSON output, and rendered plates:

| Astra Round-2 Finding (`#310`) | Pass-4 Implementation & Independent Verification | Status |
|---|---|---|
| **B1. Dated V0 & Padded Tractor Extract** | Gate V0 explicitly dated `2026-12-15 UTC` with exact searched registries/indexes (`0` occurrences of universal `"anywhere"`). `dr10_tractor_2p5am.csv` verified offline as padded (`418` rows = `414` within `150"` + `4` padded `objid = 2920, 2058, 2672, 3355` at `150.24" to 151.01"`, primary `release = 10000, brickid = 154134, objid = 2715`, `EXP`, `0.465"`, `shape_r = 7.939"`, `maskbits = 0`, `V_0 = 20.425 / 19.959 / 19.284`, bright VIS PSF matches `2798` at `0.151"` and `2653` at `0.082"`). | **CLOSED** |
| **B2. Exact Cataloged AllWISE Masks & Separated Morphology** | Unused `RA_BSTAR/DEC_BSTAR` constant removed (`'RA_BSTAR' in verify_offline.py == False`). Exact `II/328/allwise` centroids (`1.689"`, `11.723"`, `12.114"`) reproduce Astra's exact 2-WISE masked (`112 on, 18.76 exp, Z = 12.78`) and all-3-WISE masked (`96 on, 16.52 exp, Z = 11.87`) layers with masked source names explicitly listed. Added all-angle-clear `40`-star `120`-rot NISP (`rank 1/120`, `Z = 8.33/7.99/7.63`) and KiDS `r` (`1/120`, `Z = 2.87`; unmasked `2/120`), ellipticity KS (`0.180 vs 0.189, p = 0.5589`), and cleanly separated aperture concentration (`KS D = 0.4152, p = 5.90e-23, 84.83%`) from raw `9 x 9` circular Gaussian FWHM (`0.198"` core vs `0.197"` MER stars vs `0.305"` BG vs `0.334"` MER gals, `KS D = 0.5941, p = 3.73e-48`). | **CLOSED** |
| **B3. DECam Spacing/Coverage/3 Mask Variants, Separated `M_V` & Clean KiDS** | Computed actual integer-shifted DECam spacing (`51.876"` min pairwise, `73.364"` min to target; zero hardcoded `52"`). Exact target `r <= 22"` positive `invvar` (`g 94.218%, r 100%, i 100%, z 99.671%, joint 93.889%`) and exact central-column northern `g` gap (`+17.685" to +77.945"`, isolated rows `+17.161"` & `+78.469"`, `25.91%` Panel A; zero `-19.3"`). All 3 DECam mask variants reproduced offline matching Astra verbatim: baseline `6.42 / 4.89 / 5.93 / 2.30`, target-`invvar`-transferred `6.68 / 4.56 / 5.39 / 2.20`, strictly common 15-aperture pixels `6.73 / 4.00 / 5.16 / 2.54`. `r_eff = 8.50" to 9.09"` labeled `g, r, i` (`9.57"` in `z`). Separated `M_V` estimands: `-8.28 +/- 0.17` (fixed `3.631 Mpc` phot-only), `-8.28 +/- 0.19` (host anchor `27.80 +/- 0.08`), `-8.30 +/- 0.26` (conditional at diff TRGB `27.82`). Disclosed KiDS target-only star/knot mask + overlapping `35" to 65"` skies AND added clean transferred-mask + inner-`22"`-excluded-from-control-sky sensitivity (`r = 12"`: `0.82 u, 9.64 g, 7.51 r, 3.14 i1, 6.72 i2`). | **CLOSED** |
| **B4. All-5-Field Paired VIS+H AST, Forward-Integral TRGB & Sensitivities** | Upgraded offline AST to `2,400` paired VIS+H empirical PSF donor injections across ALL 5 fields (`target`, `HALO_N`, `HALO_NE`, `HALO_SW`, `HALO_W`, colors `0.60/0.95`, full local-max, recentering, VIS shape, forced H, and `[0.20, 1.40]` color cuts): `98.3%` target / `99.3%` 4F halo at `24.55`, declining smoothly to `53.3% / 52.1%` at `26.60`. Exact true-magnitude forward-integrated 2p global rescans (`400` draws over `[24.0, 25.4]`): `dw1 = 24.56 (dBIC = +6.60)` vs 4F halo (`N = 1,008`, LVDB center offsets `6.90'/7.22'/7.18'/8.11'`) `24.54 (+41.12)`, `Delta(m-M) = +0.020 (boot sd = 0.181, field sd = 0.222)`: `27.80` anchor median `3.61 Mpc (3.28 to 3.86, 95%: 2.97 to 4.17, frac >= 4 Mpc = 7.75%)`; `27.66` Cepheid anchor median `3.40 Mpc (3.04 to 3.61, 95%: 2.66 to 3.89, frac >= 4 Mpc = 1.50%)`. Archived `+/-0.10 mag` diff-pop sensitivity (`2.50% to 20.50%`), filtered-ZP parity (`24.55/24.57`), narrower color `[0.35, 1.10]` (`24.56/24.85`), noise-weighted vs unweighted KDE (`24.52/24.52` vs `24.58/24.98`), sharp 2p/4p (`13.5% / 4.5%`). Unsupported `> 1,500 stars / +/-0.05 Mpc` guarantee removed. | **CLOSED** |
| **B5. Plates 1 & 2 Polished (Plate 3 Unchanged)** | Visually inspected all 3 full-resolution PNGs via `read_file`: Plate 1 draws exact `6.0"` VIS SW mask circle labeled `SW knots (6.0" VIS mask)` and visually hatches/outlines Panel A's `25.9%` zero-`g`-weight northern band (`Hatched: 0 g-weight (25.9%)`); Plate 2 prints both LF multipliers (`4F halo x 62/917`, `Field BG x 0.1844`) + `stairs=93`, discloses BOTH `<0.10:1` and `>0.56:11/25` FWHM folds (`endpoint folded`), replaces suptitle with `DECam invvar & KiDS Finite Masks`, and conditions `M_V = -8.28 at 3.63 Mpc`; Plate 3 preserves Round-2 PASS layout cleanly. | **CLOSED** |

---

## 2. Hygiene, `74/74` Manifest & Dual Clean-Copy Byte-Exact Determinism

Verified via `results/wave5_dreamteam/06_verifier_audits/reaudit_pass4_ngc7793_dw1.py` (`.\.venv\Scripts\python.exe -B`):
- **Bundle Hygiene:** `81` files, `74/74` `manifest.sha256` (`0` missing, `0` bad, `0` extra), `0` `__pycache__`, `0` `.pyc`, `0` network imports (AST), `0` `U+2014`/`U+2013` dashes in non-raw files, `0` stale Round-2 strings, `0` volatile JSON keys.
- **Dual Clean-Copy Determinism (`-B -W error::RuntimeWarning`, outputs deleted before each run):**
  - `RUN_A`: `exit = 0`, `stderr = 0 bytes`, `0` `__pycache__`
  - `RUN_B`: `exit = 0`, `stderr = 0 bytes`, `0` `__pycache__`
  - **Literal Byte-Exact Match (`ORIG == RUN_A == RUN_B == #313`):**
    - `verification_summary.json`: `26af07d06eeddc997fb39771ede4e5c758e5d69b88981a8bf4424ad77969b4b7`
    - `figures/fig1_hero_ngc7793_euclid_dw1.png`: `a04bea6fc26df1dd2840db6379abd31c5db6c8100f64884ad48593812893a0bf`
    - `figures/fig2_forensic_trgb_cmd_structure.png`: `3a0aed0f67b1d129e51c1e0859fdc3c5e62c556e3ba65c61178b6e692e10a39c`
    - `figures/fig3_controls_contact_sheet.png`: `c4b7435465a9e9153562373d7e4f5ac31b9f627ae4ce372cff9dbb32d995a079`

---

## 3. Final Pre-Astra Certification

`NGC 7793-Euclid-dw1` (`results/wave5_dreamteam/05_lg_ufd/p2_ngc7793_dw1/`) is **CERTIFIED P2 PASS-4 (`A · E2 · [OBJ]` primary + `S · E1 · [OBJ]` conditional)** and **READY FOR IMMEDIATE `GPT-6.3 Astra (max)` ROUND-3 FINAL SIGN-OFF** (`01a27935-5a6c-7c93-a694-c2669b4a66b6`).
