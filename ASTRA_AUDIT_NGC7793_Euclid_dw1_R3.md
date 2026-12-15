VERDICT: ASTRA_CERTIFIED_P2_EUREKA

# NGC 7793-Euclid-dw1 | Round 3 independent referee report

**Primary: A · E2 · [OBJ]** | **Conditional Reference Hypothesis: S · E1 · [OBJ]**

**15 December 2026 UTC | Wave 5, front 5 | Freeze #313.** All five [Round 2 findings](ASTRA_AUDIT_NGC7793_Euclid_dw1_R2.md) are closed for the primary claim. I agree with the limited grades in [Pass 4](../AUDIT_02_NGC7793_DW1_PASS4_CERTIFIED.md). This is one candidate.

**What passes.** At J2000 (357.829674°, −32.535698°), Euclid resolves a compact excess of predominantly point-like sources with a red-giant-compatible subset. DECam and KiDS independently recover coincident diffuse light. Together these warrant identification as a Local Volume dwarf candidate. Prior automated light detections are real.

**What stays open.** The assertion that this is a previously unrecognized dwarf spheroidal within 4 Mpc and bound to NGC 7793 remains a hypothesis. A sample of 68 objects enters the tip fit. Its interpretation depends on the stellar population and the halo comparison. This audit grants no hunt victory, public priority, external verification or physical membership.

I reviewed the [submission](../../05_lg_ufd/p2_ngc7793_dw1/EVIDENCE_SUMMARY.md), [program](../../05_lg_ufd/p2_ngc7793_dw1/verify_offline.py) and [machine-readable results](../../05_lg_ufd/p2_ngc7793_dw1/verification_summary.json). I knew the coordinate, proposed grades and estimates. I used separate code and earlier independent audit routines for the science measurements. Only the replay invoked the submitted program. The runtime identifies itself as OpenAI Codex. The requested Astra report label carries no independent attestation of model variant or routing.

## Reproducibility | Pass

I hashed all 81 files before replay and verified them again after the science checks. The 74 raw paths and hashes exactly match the manifest and Round 2. Manifest SHA-256 is `0e908e0245412eabb781d7a4e94cc9f5f824f6e67b9b3df6212a416af3d3c41d`. I verified the full copy, removed its JSON and three PNGs, then ran `.venv\Scripts\python.exe -B -W error::RuntimeWarning verify_offline.py` from the copy using the project interpreter. To limit storage, 53 identical inputs linked to sealed prior audit files. No links pointed to the submission. A [Python audit hook](ngc7793_dw1_review/r3/hook/sitecustomize.py) guarded raw writes and socket I/O.

Exit 0, empty stderr, no blocked attempts, one local hostname lookup. The program directly imports no network client. All 20 text files have zero U+2013 or U+2014 characters. No bytecode or cache directories appeared in either bundle. All 81 replay files matched. [Replay record](ngc7793_dw1_review/r3/replay.json) and [harness](ngc7793_dw1_review/r3/replay3.py).

| Regenerated file | SHA-256 shared by original, cold run and documented #313 |
|---|---|
| verification_summary.json | `26af07d06eeddc997fb39771ede4e5c758e5d69b88981a8bf4424ad77969b4b7` |
| fig1_hero_ngc7793_euclid_dw1.png | `a04bea6fc26df1dd2840db6379abd31c5db6c8100f64884ad48593812893a0bf` |
| fig2_forensic_trgb_cmd_structure.png | `3a0aed0f67b1d129e51c1e0859fdc3c5e62c556e3ba65c61178b6e692e10a39c` |
| fig3_controls_contact_sheet.png | `c4b7435465a9e9153562373d7e4f5ac31b9f627ae4ce372cff9dbb32d995a079` |

The #313 comparison uses the full digests recorded in Pass 4 and the submission. I did not independently authenticate a third distribution or a coordinator message.

## B1 | Priority and prior light closed within the dated search

**No competing resolved-dwarf or satellite claim surfaced.** I extended the [1,715-PR baseline](ngc7793_dw1_review/r2/prs.csv) from 12:27 UTC on 15 December. I queried both [open](https://github.com/macrogrants/skydex/pulls?q=is%3Apr+is%3Aopen+sort%3Aupdated-desc) and [closed](https://github.com/macrogrants/skydex/pulls?q=is%3Apr+is%3Aclosed+sort%3Aupdated-desc) queues by descending update time until each crossed the checkpoint. GitHub search, the API and page counts agreed. The sole change was [PR #1718](https://github.com/macrogrants/skydex/pull/1718). Its ten-file diff covers technosignature nulls. The resulting 1,716 PRs comprise 196 open and 1,520 closed at 13:20:37 UTC. A [final check](ngc7793_dw1_review/r3/cutoff3.log) of the latest arXiv revisions and 50 PRs per state at 13:22:54 to 13:22:56 UTC confirmed this delta.

The [arXiv API](https://export.arxiv.org/api/query?search_query=all%3A%22NGC%207793%22) initially returned 347 distinct versioned records across four queries. Rerunning the eight Round 2 searches returned the same 365 versioned records and unchanged title, abstract and date fields. An additional revision search sorted by latest update reached back past the checkpoint with its first 100 records. The latest was dated December 14. These sets overlap. See [first pass](ngc7793_dw1_review/r3/priority.log), [repeat queries](ngc7793_dw1_review/r3/close3.py), [closing results](ngc7793_dw1_review/r3/close3.log) and [URL, date and response hashes](ngc7793_dw1_review/r3/delta.jsonl). Other registries retain their earlier dated coverage. Unindexed work, metadata omissions and announcement delays remain possible.

The [independent catalog comparison](ngc7793_dw1_review/r3/catalogs.log) finds all 414 Tractor objects within 150″ of the target in the archived brick and four additional rows, 2920, 2058, 2672 and 3355. The reported 150.24″ to 151.01″ uses the CSV separation column. The [great-circle check](ngc7793_dw1_review/r3/cross3.log) gives 150.240″ to 151.018″, with identical membership. The EXP component 10000/154134/2715 is 0.465″ away with shape radius 7.939″. The bright detections match PSF rows 2798 and 2653 at 0.151″ and 0.082″. KiDSDR5 J235119.066-323208.13 is 0.797″ away. The novelty claim now concerns the resolved structure and candidate identification.

## B2 | Counts, morphology and alignment closed

I re-extracted the five Euclid fields from FITS and recomputed the masked areas and detection statistics using [independent photometry](ngc7793_dw1_review/r3/pixels.py) and [shape fits](ngc7793_dw1_review/r3/shape3.py). The nearest Gaia star is 27.340″ away at G = 16.22. The 182 shape selections include 173 in the VIS magnitude range. The latter have 125 off-source counts, area ratio 0.184445, 23.056 expected and 149.944 net, with local Li-Ma Z = 16.746. The VIS counts are 156 outside the SW mask, 111 with the additional 25″ stellar exclusion and 93 for the SW-masked east half. Requiring RGB-compatible color gives 92 in the VIS window. The tip window gives 68.

The [AllWISE positions](ngc7793_dw1_review/live/wise.csv) lie 1.68875″, 11.72332″ and 12.11394″ from the fit. Excluding 6″ around J235119.03-323209.8 and J235118.45-323216.6 gives **112 on, 18.758 expected, Z = 12.779**. Adding J235119.51-323157.4 gives **96 on, 16.524 expected, Z = 11.867**. No assumption about their infrared origin is necessary.

For 267 core and 318 field detections before morphology cuts, [my 9 by 9 raw VIS fits](ngc7793_dw1_review/r3/shape3.log) give median FWHM 0.19785″ and 0.30473″, versus 0.19653″ for five stellar references and 0.33410″ for the galaxy sample. Width KS D = 0.5941, p = 3.73 × 10⁻⁴⁸. Aperture concentration separately gives D = 0.4152, p = 5.90 × 10⁻²³ and 84.83% of the net excess above the concentration threshold. Ellipticity has p = 0.559. The small stellar reference set and shared pixels limit interpretation. Individual membership does not follow.

The [rotation tests](ngc7793_dw1_review/r3/rotation3.csv) reproduce rank 1/120 in Y, J, H and KiDS r for the same 40 geometrically clear positions. The respective standardized contrasts are 8.33, 7.99, 7.63 and 2.87. Requiring clearance after pixel rounding leaves 39 in KiDS, still first. For 131 positions KiDS ranks first with remasking and second without. Rotations share the images.

## B3 | Coverage, fluxes and uncertainties closed

The 22″ target aperture contains 22,172 pixels. Missing positive weights in g, r, i, z number 1,282, 0, 0 and 73. The joint coverage is 93.889%. The central g gap is +17.685″ through +77.945″ with isolated rows at +17.161″ and +78.469″. I tested [all 14 integer-shifted apertures](ngc7793_dw1_review/r3/ground14.csv), five north and nine south. Minimum center separations are 51.876″ between controls and 73.364″ from the target. No pixels overlap. Each control has at least 99.33% joint coverage, and zero unusable pixels contributed.

| Full sky-scatter S/N | g | r | i | z |
|---|---:|---:|---:|---:|
| Source mask transferred, local weights | 6.42 | 4.89 | 5.93 | 2.30 |
| Also transfer target weight exclusions | 6.68 | 4.56 | 5.39 | 2.20 |
| Same 11,739 pixels across all 15 | 6.73 | 4.00 | 5.16 | 2.54 |

[Independent ground-based photometry](ngc7793_dw1_review/r3/ground.log) gives exponential radii 8.58″, 8.50″, 9.09″ and 9.57″. With E(B−V) = 0.0104 and V₀ = 0.4216g₀ + 0.5784r₀ − 0.0038, aperture and profile V₀ are 19.535 and 19.523. Carrying sample sky covariance (ρ = 0.247), the finite-control correction, aperture difference and adopted 0.05 mag floor gives σ = 0.170. Absolute magnitudes are −8.28 ± 0.17 at fixed 3.631 Mpc, −8.28 ± 0.19 with host-anchor uncertainty and −8.30 ± 0.26 conditional on modulus 27.82. Population uncertainty remains separate.

The five KiDS science arrays match my earlier downloads over the common 900 by 900 pixels. At 12″, transferring the stellar and knot masks and excluding the inner 22″ from control skies gives **0.82, 9.64, 7.51, 3.14, 6.72** for u, g, r, i1, i2. The sky annuli overlap. These are descriptive contrasts. The weak u and DECam z measurements carry little weight.

## B4 | Joint recovery and forward fit closed for the conditional distance

[My independent injection code](ngc7793_dw1_review/r3/inject3.py) used real paired VIS and H stamps from 7, 7, 8, 6 and 3 donors in target, north, northeast, southwest and west respectively. I repeated the specified seed schedule, 60 trials per magnitude, eight magnitudes per field and both input colors, 0.60 and 0.95. I filtered the modified images again, located maxima, recentered and applied the VIS morphology, signal, forced-H and color cuts. The [2,400 trial records](ngc7793_dw1_review/r3/injections.csv.gz) yield 1,815 joint recoveries. Every count, completeness, bias and scatter entry in the [40 field bins](ngc7793_dw1_review/r3/inject3.log) matches at stored precision.

| Injected VIS | Joint target | Joint weighted halo | Target bias / scatter | Halo bias / scatter |
|---|---:|---:|---:|---:|
| 24.55 | 59/60, 98.33% | 99.32% | +0.013 / 0.031 mag | +0.010 / 0.026 mag |
| 26.60 | 32/60, 53.33% | 52.06% | +0.002 / 0.153 mag | −0.014 / 0.162 mag |

The four halo fields are 6.90′, 7.22′, 7.18′ and 8.11′ from the LVDB center. Their symmetric sample counts are 207, 234, 323 and 244. I formed the [forward likelihood](ngc7793_dw1_review/r3/fit3.py) independently by integrating the luminosity function against the recovery-weighted error distribution in true magnitude, then normalizing over measured magnitude. I evaluated all 141 tips from 24.0 to 25.4 and 45 jumps for each of the [400 resamples](ngc7793_dw1_review/r3/resamples.csv) with no local initialization. The [fit results](ngc7793_dw1_review/r3/fit3.log) reproduce 24.56 vs 24.54, ΔBIC +6.60 vs +41.12 and differential modulus +0.020 mag, bootstrap SD 0.18093. Removing the SW region or adding the 11.12% local-field mixture leaves 24.56, with ΔBIC +4.85 and +5.40 respectively.

| Anchor with 0.08 mag uncertainty | Median | 16th to 84th | 2.5th to 97.5th | Draws ≥4 Mpc |
|---|---:|---:|---:|---:|
| 27.80 | 3.61 Mpc | 3.28 to 3.86 | 2.97 to 4.17 | 31/400 |
| 27.66 | 3.40 Mpc | 3.04 to 3.61 | 2.66 to 3.89 | 6/400 |

**Attempts to break the fit.** Two accepted faint injections landed over 1.5 pixels from donor phase. Removing them leaves both tips unchanged. Excluding all sites with pre-existing maxima gives 24.56/24.53. A finer 0.0025 mag midpoint integral and interpolated observed likelihood give 24.55/24.53 and 32/400 above the boundary. Removing each halo field in turn gives combined tips 24.53 to 24.55. The [stress tests](ngc7793_dw1_review/r3/stress3.log) support an edge away from the completeness decline.

**Why the distance stays conditional.** Individual halo tips span 24.52 to 24.99 with SD 0.222 mag. The west field has ΔBIC −1.19. Filtered zero points give 24.55/24.57. The narrower color window gives 24.56/24.85 and recomputing its recovery curve gives 24.56/24.87. The measured upper-branch median color difference is 0.188 mag. Weighted and unweighted derivative estimates give 24.52/24.52 and 24.58/24.98. Sharp two- and four-parameter fits give 13.50% and 4.50% above the boundary. Applying −0.10 or +0.10 mag population offsets to the main anchor gives 10 or 82 of 400. These are conditional resampling fractions. They do not measure membership probability. The response curves, finite donor library, simple background and shared field calibration remain sources of uncertainty.

## B5 | Controls, plates and calibration closed

My [40 VIS control scores](ngc7793_dw1_review/r3/vis_scores.csv) give parity N = 174 and Z = 11.26 versus maximum 2.13, distinct from the 173 science selections. My [MER fits](ngc7793_dw1_review/r3/mer_scores.csv) give TS = 36.72 and Z = 5.17 versus maxima 8.84 and 2.75 in 48 qualifying controls. Bit 512 affects 7,705/7,705 and 10,342/11,512 rows in C24 and C50, leaving 0 and 19 clean sources. The ranks 1/41 and 1/49 are correlated fixed-location diagnostics. They cannot establish a survey-wide false-alarm rate.

I visually inspected each full-size original PNG and checked the plotted quantities. I saw no material clipping, label collision or misleading omission.

- [Plate 1](../../05_lg_ufd/p2_ngc7793_dw1/figures/fig1_hero_ngc7793_euclid_dw1.png), 2376 × 2304. The VIS SW circle is 6.0″ or 60 VIS pixels. WCS scales and orientation agree. The missing-g band is marked. I counted 19,454 of 75,076 displayed pixel centers, 25.912%. The 200 pc bar is 11.36″ at 3.63 Mpc.
- [Plate 2](../../05_lg_ufd/p2_ngc7793_dw1/figures/fig2_forensic_trgb_cmd_structure.png), 2988 × 1908. I get CMD counts 133/182, 105/137 and 1,926/2,289 for target, background and halo. The 93 plotted histogram entries, 68 fitted entries, halo scale 62/917, background factor 0.1844, KS p = 0.324 and low/high width folds 1/1 and 11/25 agree. The title distinguishes weight and finite-pixel masks. The magnitude is distance-dependent.
- [Plate 3](../../05_lg_ufd/p2_ngc7793_dw1/figures/fig3_controls_contact_sheet.png), 2790 × 1422. Its hash changed since Round 2. The four-field result is now 24.54. The northern image, common stretch, first four examples per family, BLANK_03 star disclosure and parity caption remain clear.

[Separate spatial fits](ngc7793_dw1_review/r3/spatial.log) give an exponential semi-major radius 11.39″, circularized 9.41″ and Plummer 9.99″. With finer footprint sampling, the exponential TS remains 405.94 and 381.70 after SW masking. At 3.631 Mpc the reported circularized radius corresponds to 166 pc. Mask robustness, the stellar width distribution and independent optical light weigh against scattered light, a detector ghost, cirrus or a compact background group as a complete explanation. A foreground aggregate or unusual cluster population still merits testing. A toy Gaussian luminosity function loses only 6.19 in twice log likelihood with my paired response. This comparison alone cannot establish a galaxy.

## Scope of the signature

Under [scale v1.0, Rules 1 to 4](../../../../DISCOVERY_CLASSIFICATION_SCALE.md), the quantified candidate fits the individual A anchor #1451. Instrumental corroboration, rival tests, matched controls and reproducibility support E2. If bound, it would extend the host's faint reference by about 3.43 mag against PGC 704814, whose LVDB host is blank, or 4.06 mag against assigned ESO 349-031. This would change the host census, analogous in reference value to #1328. That conditional change warrants S at E1. No exceptional population result supports S+.

External recovery of the same observable or qualifying adoption would support E3 for that observable. A deeper calibrated color-magnitude diagram, stellar membership spectroscopy and a quantitative host versus interloper test are needed for physical validation. A secure distance beyond 4 Mpc would defeat the hunt hypothesis while leaving the measured excess intact.

## Evidence and custody

The [Round 3 directory](ngc7793_dw1_review/r3/) contains scripts, numerical results and dated public query captures. To reproduce the independent science in an isolated copy preserving relative paths, run `pixels.py`, `structure.mer()` and `structure.spatial()`, then `catalogs.py`, `ground.py`, `shape3.py`, `inject3.py`, `fit3.py`, `cross3.py` and `stress3.py` with the project interpreter, bytecode disabled and one BLAS thread. Earlier sealed captures supply the external comparison data. [Integrity checker](ngc7793_dw1_review/r3/seal3.py) and [Round 3 manifest](ngc7793_dw1_review/r3/audit3.sha256) bind this report and the earlier seals. I verified all 543 Round 1 and 130 Round 2 entries.

**Storage exception.** Staging the cold copy briefly reached an estimated 502,265,647 bytes before further compression, about 2.27 MB over the requested decimal limit. The temporary tree was removed. The retained combined review directory is under 393 MB. The submission is unchanged. Nothing was published, filed or sent to other people.
