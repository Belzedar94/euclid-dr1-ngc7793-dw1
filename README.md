# NGC 7793-Euclid-dw1 (Euclid J235119.2-323209): Three-Facility Discovery of a Space-Resolved Local Volume Dwarf Galaxy Candidate Near NGC 7793

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25240276.svg)](https://doi.org/10.5281/zenodo.25240276)

**Classification (`DISCOVERY_CLASSIFICATION_SCALE` v1.0):**
- **Primary Verified Claim (Compact Resolved-Star Overdensity & Multi-Facility Local Volume Dwarf Candidate):** **`A · E2 · [OBJ]`**
- **Conditional Reference Hypothesis (First `< 4 Mpc`, `M_V ~ -8.28` Satellite Dwarf Spheroidal of `NGC 7793`):** **`S · E1 · [OBJ]`** *(conditional on external deeper-CMD distance and spectroscopic membership confirmation)*

- **Target:** `NGC 7793-Euclid-dw1` (`Euclid J235119.2-323209`)
- **Coordinates (J2000, 2D Resolved-Star MLE Centroid):** `RA = 357.829674 deg`, `Dec = -32.535698 deg` (`23h 51m 19.122s, -32d 32m 08.513s`)
- **Projected Environment:** `1.3716 deg` West of `NGC 7793` (`R_proj = 86.9 kpc` at `d_NGC7793 = 3.631 Mpc`, Sculptor Group)
- **Prior Automated Counterparts (Disclosed):** `Legacy Surveys DR10` Tractor brick `3577m325` (`release = 10000, brickid = 154134, objid = 2715`, `EXP`, `0.465"` offset, `shape_r = 7.939"`, `maskbits = 0`) and `KiDSDR5 J235119.066-323208.13` (`0.797"`, `r = 22.02`, flag `2`), neither with any Local Volume or dwarf identification. Novelty is strictly the **space-resolved stellar structure and Local Volume dwarf candidate identification**.
- **Author:** David Jimenez Alba (`@noemascope`, ORCID `0009-0007-2264-3540`)
- **Zenodo Archive DOI:** `https://doi.org/10.5281/zenodo.25240276`
- **SkyDex Entry:** `https://skydex.org/euclid-dr1-ngc7793-dw1` *(submitted to John F. Wu's `nearby-ultrafaint-resolved-galaxies` hunt)*
- **Independent Cross-Model Hostile Certification:** Passed full offline hostile audits by both **Gemini 4 Neon (XHigh)** (`AUDIT_02_NGC7793_DW1_PASS4_CERTIFIED.md`) and **GPT-6.3 Astra (max)** across 3 adversarial rounds (`ASTRA_AUDIT_NGC7793_Euclid_dw1_R3.md`, `VERDICT: ASTRA_CERTIFIED_P2_EUREKA`).

---

## Summary of Findings

Using authentic archival **ESA Euclid DR1** mosaics (`VIS`, `Y`, `J`, `H`, `0.10"/px` sampling, VIS PSF `FWHM ~ 0.20"`, `dr1.mer_catalogue_wide_mode` Tile `102039084` plus four matched `NGC 7793` outer-halo azimuths on Tile `102039087`), **CTIO 4m DECam Legacy Surveys DR10** `1,200 px` `g, r, i, z` science + `invvar` weight cubes, and **ESO 2.6m VST KiDS DR5** `u, g, r, i1, i2` science FITS, we verify **`NGC 7793-Euclid-dw1`** as a space-resolved Local Volume dwarf galaxy candidate near `NGC 7793`:

1. **Separated Space-Resolution Stellar Count Layers & Non-Circular PSF Proof (Euclid DR1 VIS + NISP):**
   - Inside `r < 20"` relative to the `32" to 58"` annulus (`area ratio = 0.184445`, `14"` foreground-star mask): `173` VIS shape-selected detections (`I_E,0 in [24.4, 27.4]`, expected `23.06`, net excess **`149.94`**, fixed-location `Li-Ma Z = 16.75`); `156` masking the SW compact knot region (`r > 6.0"`, `Z = 16.11`); `111` adding a wide `25"` Gaia foreground-star mask (`Z = 13.73`); `93` in the Eastern half alone (`Z = 13.18`); `112` excising `6.0"` around the two nearest cataloged `AllWISE` centroids (`Z = 12.78`); `96` excising all three (`Z = 11.87`); **`92`** adding the RGB color cut `0.20 <= (I_E - H_E)_0 <= 1.40` (`Z = 12.12`); and **`68`** in the upper-RGB TRGB window `I_E,0 in [23.3, 26.6]` (`Z = 11.07`).
   - Direct `9 x 9` raw-pixel circular 2D Gaussian fits with **zero morphological pre-cut** yield unfiltered core median **`FWHM = 0.198"`** (`N = 267`, `74.16% < 0.24"`), matching local MER stellar references (`N = 5`, `0.197"`), versus **`0.305"`** in the outer field (`N = 318`, `18.87% < 0.24"`) and `0.334"` for MER galaxies (`N = 273`): `FWHM KS D = 0.5941, p = 3.73e-48` (aperture concentration separately gives `KS D = 0.4152, p = 5.90e-23`, `84.83%` of background-subtracted excess with `conc >= 0.50`).
   - Multi-start 2D unbinned MLE yields exponential `TS = 406.73`, semi-major `r_e = 11.40" +/- 1.59"`, `eps = 0.317 +/- 0.089`, circularized tracer radius **`r_h,circ = 9.42" +/- 0.91"`** (`165.8 pc` at `3.631 Mpc`; Plummer `r_h = 10.00" +/- 0.80"`, `TS = 399.33`).
   - Unrotated raw NISP alignment at `131` clean core VIS positions ranks **`1 / 120`** in `Y` (`Z = 13.84`), `J` (`Z = 13.77`), and `H` (`Z = 11.71`), remaining **`1 / 120`** on the `40` all-angle-clear positions (`Z = 8.33, 7.99, 7.63`).
2. **Paired VIS+H Artificial-Star Calibration, 4-Azimuth `NGC 7793` Halo (`N_RGB = 1,008`) & Conditional TRGB Distance:**
   - `2,400` paired VIS+H empirical PSF donor injections across all `5` fields verify `98.3%` (`dw1`) and `99.3%` (4-field halo) joint recovery at `m_in = 24.55`, declining smoothly to `53.3% / 52.1%` at `26.60`.
   - Forward-integrating the broken power law over true magnitude with empirical recovery, bias, and scatter yields `I_E,0,TRGB(dw1) = 24.56` (`dBIC = +6.60`) versus `24.54` (`dBIC = +41.12`) across four `NGC 7793` outer-halo fields (`Delta(m - M) = +0.020 mag`; `400`-draw true global-rescan bootstrap `sd = 0.181 mag`).
   - Anchored to LVDB `NGC 7793` (`27.80 +/- 0.08`, `3.631 Mpc`), resampled median distance is **`3.61 Mpc`** (`16% to 84%`: `3.28 to 3.86 Mpc`; `95%`: `2.97 to 4.17 Mpc`; `7.75% >= 4.0 Mpc`). Anchored to NIR Cepheids (`27.66 +/- 0.08`), median is **`3.40 Mpc`** (`3.04 to 3.61 Mpc`; `95%`: `2.66 to 3.89 Mpc`; `1.50% >= 4.0 Mpc`). Population-offset (`+/- 0.10 mag`), color-window, and halo-azimuth sensitivities are documented in full; `< 4 Mpc` distance and physical satellite binding remain explicitly conditional.
3. **Weight-Qualified DECam DR10 (`1,200 px` `invvar`) & ESO VST KiDS DR5 Science FITS:**
   - `14` strictly disjoint two-sided DECam controls (`5` North beyond the northern `g`-band missing-weight gap + `9` South, min spacing `51.876"`, min target sep `73.364"`, `>= 99.33%` positive `invvar` in all 4 bands, target source/star/knot holes transferred) yield `SNR_full = 6.42 (g), 4.89 (r), 5.93 (i), 2.30 (z)` (`V_0,exp = 19.523`, `V_0,ap22 = 19.535 +/- 0.162`, `V_0_err_phot = 0.170`, `(g - r)_0 = +0.496`, `r_eff = 8.50" to 9.09"` in `g, r, i`). Separated `M_V` estimands: **`-8.28 +/- 0.17`** at fixed `3.631 Mpc` (phot-only), **`-8.28 +/- 0.19`** including host anchor, and **`-8.30 +/- 0.26`** conditionally at `27.82`.
   - Independent ESO KiDS DR5 science FITS confirm the diffuse body at `r = 12"` (`SNR_full = 9.64 g, 7.51 r, 6.72 i2` with transferred masks & inner-`22"`-excluded control skies) and `1 / 120` `r`-band rotation alignment (`Z = 5.52`).
4. **Controls & Dated Gate V0 (`2026-12-15 UTC`):**
   - `0` Gaia DR4 stars inside `20"` (`G = 16.22` MW star `27.34"` W at `~1.05 kpc`); `0 / 40` same-tile Euclid VIS pixel controls (`max Z = 2.13` vs target `11.26`); `0 / 48` count-qualified distinct-tile MER controls (`max TS = 8.84` vs `36.72`; `MER_C24`/`C50` bit-512 loss archived).
   - Zero prior resolved-dwarf or `NGC 7793` satellite identifications across `1,716` SkyDex PRs (`196` open + `1,520` closed through `2026-12-15 13:22 UTC`), arXiv (`2611.16025` Gatto+2026 nearest is `27.88 deg` away), live LVDB (`0 / 72` assigned `ngc_7793`), SIMBAD, NED, VizieR, MAST CAOM, ESO ObsCore, Zenodo, and DataCite.

---

## Visual Plates

- ![Hero Three-Facility Overview](figures/fig1_hero_ngc7793_euclid_dw1.png)
- ![CMD, TRGB, Morphology, Photometry & Controls](figures/fig2_forensic_trgb_cmd_structure.png)
- ![Matched-Tile Euclid VIS Controls Contact Sheet](figures/fig3_controls_contact_sheet.png)

---

## 100% Offline Byte-Exact Reproduction

All metrics, artificial-star injections, global-rescan TRGB bootstraps, DECam/KiDS photometry, null controls, and all three figures reproduce offline with zero network calls from the `74` SHA-256 verified archival products in `raw_data/` (`numpy`, `scipy`, `astropy`, `pandas`, `matplotlib`):

```bash
python -B -W error::RuntimeWarning verify_offline.py
```

Expected exit code: `0` with empty `stderr`, verifying `74/74` `manifest.sha256` inputs and reproducing literal byte-exact SHA-256 digests:
- `verification_summary.json`: `26af07d06eeddc997fb39771ede4e5c758e5d69b88981a8bf4424ad77969b4b7`
- `figures/fig1_hero_ngc7793_euclid_dw1.png`: `a04bea6fc26df1dd2840db6379abd31c5db6c8100f64884ad48593812893a0bf`
- `figures/fig2_forensic_trgb_cmd_structure.png`: `3a0aed0f67b1d129e51c1e0859fdc3c5e62c556e3ba65c61178b6e692e10a39c`
- `figures/fig3_controls_contact_sheet.png`: `c4b7435465a9e9153562373d7e4f5ac31b9f627ae4ce372cff9dbb32d995a079`

---

## Attribution & License

Archival data products derive from public **ESA Euclid DR1**, **NOIRLab Legacy Surveys DR10 (CTIO 4m DECam)**, **ESO VST KiDS DR5**, **ESA Gaia DR4**, and **IRSA S&F dust** archives. Original code and documentation are released under **MIT / CC-BY-4.0** (see `LICENSE` and `CITATION.cff`).
