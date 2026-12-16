# COSMOS-Web X-ray Group Survey, Paper I: data release

Data of **Paper I**: Gozaliasl et al., *The COSMOS-Web X-ray Group Survey (CW-XGS): I. Catalogue and X-ray luminosity function of galaxy groups and Hickson compact groups to z ~ 3.8* (submitted). The paper is under review, so values may still change; for the latest version please contact G. Gozaliasl, ghassem.gozaliasl@aalto.fi.

Two CW-All catalogues are released from the R500 measurement. [Version 2](v2/CW-All_xray_catalog.tbl) is the aperture count rate. [Version 2 with the point-spread-function factor](v2_psf/CW-All_xray_catalog.tbl) is the same measurement after that factor, with the R500 iteration repeated. Each has a FITS file of the same name. For a clean sample keep `flag` = 1. For any flux, also read `Overlap_Class`, `Flux_Systematic_Factor`, `Flux_Reliable` and `R500_Converged`. In the point-spread-function table, `PSF_Factor` is the last column and is already included in `flux` and `Lx`.

Group identifiers, positions and redshifts are those of the AMICO COSMOS-Web catalogue (CW-All; Toni et al. 2025), which contains 1,678 groups. CW-HCG is not in this release.

## Version 2

### Measurement and pipeline

The mosaic is the combined Chandra and XMM-Newton COSMOS image in the observed 0.5–2 keV band, in count rate. The X-ray background was subtracted when that mosaic was built, so the pixel values are already net count rates. Pixels with no exposure are left out. The group flux is the sum of those net rates inside the aperture. The background level in the fit is held at zero, which means no second background is taken from a ring around the group. On this map that ring still contains group emission, especially at low redshift where the aperture is large, so a further subtraction would remove part of the group.

1. The starting aperture is R500 of a group with M200 = 3.8×10^13 solar masses, the median mass of the COSMOS groups in Gozaliasl et al. (2019), placed at the redshift of the group. M500 = M200 / 1.4, and R500 follows from 500 times the critical density, which carries E(z). The angular size uses the angular-diameter distance and is limited to 5–120 arcsec at the start.
2. The count rate inside the aperture is converted with 5.41×10^−12 erg cm^−2 per MOS1-equivalent count s^−1 (Finoguenov et al. 2007). The flux `flux` is the observed-frame 0.5–2 keV flux. The luminosity `Lx` is the rest-frame 0.5–2 keV luminosity, L = 4π D_L^2 F K(T, z), with the Finoguenov K-correction.
3. The halo mass is the Leauthaud et al. (2010) M–L_X relation, rescaled from H0 = 72 to H0 = 67.4. The aperture is then set to the R500 of that mass. The loop stops when the radius changes by less than 5%, or after 8 steps. Each step moves halfway in logarithmic radius. The radius stays between half the starting value and 300 arcsec. A group with a non-positive count rate in the starting aperture keeps that aperture.
4. Apertures that overlap, meaning the separation is smaller than the sum of the two radii, are solved together. Each group is a beta = 2/3 profile with a core radius of 0.15 times its aperture, set to zero beyond 2.5 apertures, and normalized so the profile sums to 1 inside its own aperture. An isolated aperture keeps the direct sum. The flux in this file is that aperture rate times the conversion factor. The point-spread-function factor is applied in the separate table described below.
5. A group is detected when `signif_flux` ≥ 2. This file contains those detections only.

Cosmology: flat ΛCDM, H0 = 67.4 km s^−1 Mpc^−1, Ω_m = 0.315. Errors are 1σ and come from the error map. `M200c_er` propagates the luminosity error. It leaves out the intrinsic scatter of the mass–luminosity relation, about 0.3 dex in mass. `kt` is the temperature implied by the Leauthaud et al. (2010) luminosity–temperature relation. `R200_deg` is the R200 of the luminosity mass divided by the angular-diameter distance. An empty cell is an undefined value.

### Columns

The first columns follow the layout of Gozaliasl et al. (2019). The flags are the last columns.

| column | description | unit |
|---|---|---|
| `ID` | group identifier in the CW-All catalogue | |
| `ra`, `dec` | group position | deg |
| `redshift` | redshift | |
| `flag` | 1: robust detection. 2: detection that fails at least one robustness cut. See below | |
| `M200c`, `M200c_er` | M200 from the luminosity, and the propagated luminosity error | Msun |
| `Lx`, `Lx_er` | rest-frame 0.5–2 keV luminosity inside the aperture, and error | erg s^−1 |
| `R200_deg` | R200 of that mass, as an angle | deg |
| `kt`, `kt_er` | temperature from the luminosity–temperature relation, and error | keV |
| `flux`, `flux_er` | observed-frame 0.5–2 keV flux inside the aperture, and error | erg cm^−2 s^−1 |
| `signif_flux` | detection significance | |
| `Overlap_Class` | `isolated`, `wing`, `outer` or `deep` | |
| `Neighbour_Separation_R500` | separation of the nearest overlapping neighbour, in units of this aperture | |
| `Neighbour_Flux_Ratio` | flux of that neighbour divided by the flux of this group | |
| `Flux_Systematic_Factor` | guide to the flux uncertainty: 1.10, 1.20 or 2.0 | |
| `Flux_Reliable` | 1, or 0 for one deep-overlap case described below | |
| `Is_Suspected_False_Positive` | true when the signal-to-noise ratio is below 2 | |
| `R500_Converged` | 1 when the aperture radius settled; 0 otherwise | |

### Flags

`flag` = 1 requires all of the following: `signif_flux` ≥ 3, `R500_Converged` = 1, `Is_Suspected_False_Positive` false, and `Flux_Reliable` = 1. There are 141 such groups. The other 305 detections have `flag` = 2.

`Overlap_Class` is set by the nearest neighbour whose circle meets this aperture (separation smaller than the sum of the two radii):

| class | where the neighbour centre lies | `Flux_Systematic_Factor` | detections |
|---|---|---|---|
| `isolated` | no overlapping neighbour | 1.10 | 4 |
| `wing` | outside this aperture | 1.10 | 100 |
| `outer` | between 0.5 and 1 times this aperture radius | 1.20 | 174 |
| `deep` | inside 0.5 times this aperture radius | 2.0 | 168 |

`Flux_Systematic_Factor` comes from tests on simulated groups and is a guide to how far an individual flux can move. It is not applied to `flux`, `Lx` or their errors. The deep class is the one with the widest individual-flux uncertainty.

`Flux_Reliable` is 0 only for a deep overlap whose neighbour is at least four times brighter than this group. The group stays in the catalogue. None of the 446 detections in this file has `Flux_Reliable` = 0.

`Is_Suspected_False_Positive` is true when the signal-to-noise ratio is below 2. Detection uses `signif_flux`, so a listed group can still carry this flag. 212 detections do.

`R500_Converged` is 0 when the group kept the starting aperture, or when the radius was still changing after 8 steps. The flux is the measurement in the aperture that was used. 67 detections have `R500_Converged` = 0.

`Neighbour_Separation_R500` and `Neighbour_Flux_Ratio` refer to that same nearest neighbour. Both are empty for an isolated group.

## Version 2 with the point-spread-function factor

[`v2_psf/CW-All_xray_catalog.tbl`](v2_psf/CW-All_xray_catalog.tbl) and its FITS file contain the 434 CW-All groups detected after the point-spread-function factor. The columns and the flag definitions are those of version 2, with `PSF_Factor` added as the last column.

`PSF_Factor` is the light inside the aperture of a beta = 2/3 profile with a 50 kpc core, divided by the same light after the Chandra+XMM point-spread function at that position. The count rate is multiplied by this factor before the flux, the luminosity and the mass are computed, and the R500 iteration is run again. The published `flux` and `Lx` already include it.

On these 434 groups the median factor is 1.11 (16th–84th percentile 1.06–1.20). It is 1.03 below z = 0.2, where the aperture is much larger than the point-spread function, and 1.22 above z = 2. `flag` = 1 for 152 groups and `flag` = 2 for 282. The overlap classes are isolated 3, wing 98, outer 158 and deep 175. None has `Flux_Reliable` = 0. `Is_Suspected_False_Positive` is true for 201 groups, and `R500_Converged` is 0 for 49.

## Version 1

Version 1 is the measurement in the submitted paper: 1,678 groups, of which 499 are individually detected (SNR ≥ 2.0).

### Files

| file | rows | content |
|---|---|---|
| `CW-All_xray_catalog_detected.csv` / `.fits` | 499 | the individually detected groups: the main columns of Table A.1 of the paper and the additional columns listed below |
| `CW-All_xray_all_groups.csv` / `.fits` | 1678 | every measured group: counts, apertures and the upper limits of the non-detections |
| `xlf/CW-All_xlf_binned_points.csv` | 38 | binned X-ray luminosity function of CW-All in four redshift bins |
| `xlf/CW-All_xlf_schechter_fits.csv` | 16 | Schechter fits of the luminosity function in the four redshift bins |

The two catalogue files share `Group_ID`.

### How the version 1 measurements are made

- **Detection.** Net counts are measured in a fixed 300 kpc aperture at the position of each group (background: annulus of 450-750 kpc); a group is detected if `SNR` >= 2.0.
- **Flux and luminosity.** For the detected groups the counts are re-extracted in an aperture scaled to R500 (`Aperture_kpc`), with a background annulus of 2-3 R500. Fluxes (observed-frame 0.5-2 keV, unabsorbed) and luminosities include the correction for the point-spread function of the mosaic. The luminosity used throughout the paper is the rest-frame 0.1-2.4 keV luminosity within this aperture (`Luminosity_0p1_2p4_erg_s`).
- **Within R200.** The 300 kpc flux is extrapolated to R200 with a beta model, following Finoguenov et al. (2007, 2009) and Gozaliasl et al. (2019); no counts are re-extracted.
- **Temperature, mass and radii are not measurements.** `Temperature_keV` is derived from the luminosity with the L_X-T relation of the COSMOS group catalogs, and the halo mass `M200_Leauthaud_Msun` from the 0.1-2.4 keV luminosity with the M-L_X relation of Leauthaud et al. (2010). `R500_Leauthaud_kpc` and `R200_Leauthaud_kpc` follow from the mass. The mass errors are the propagated luminosity errors only; they do not include the intrinsic scatter of the relation (about 0.3 dex in mass) or the calibration uncertainty. Masses are extrapolated below about 2e13 Msun, the lower end of the calibration.
- **Cosmology.** Flat LCDM, H0 = 67.4 km/s/Mpc, Omega_m = 0.315.
- **Empty values.** Three detected groups have negative net counts in the R500 aperture; their luminosity, temperature, mass and radius columns are empty.
- Errors are 1 sigma. Positions are in degrees.

## Columns of `CW-All_xray_catalog_detected`

### Main columns

| column | description | unit |
|---|---|---|
| `Group_ID` | group identifier of the AMICO catalog (Toni et al. 2025) | |
| `RA`, `DEC` | group position used for the X-ray analysis | deg |
| `Redshift` | redshift used for the X-ray analysis | |
| `SNR` | detection significance in the 300 kpc aperture | |
| `SNR_R500` | significance of the counts in the R500-based aperture | |
| `Aperture_kpc` | radius of the aperture used for the flux and luminosity | kpc |
| `Flux_erg_cm2_s`, `Flux_Error` | observed-frame, unabsorbed 0.5-2 keV flux in that aperture, and error | erg cm^-2 s^-1 |
| `Luminosity_0p1_2p4_erg_s`, `Luminosity_0p1_2p4_Error` | rest-frame 0.1-2.4 keV luminosity in that aperture, and error | erg s^-1 |
| `Temperature_keV`, `Temperature_Error` | temperature derived from the luminosity, and error | keV |
| `M200_Leauthaud_Msun`, `M200_Leauthaud_Error` | halo mass derived from the luminosity, and the propagated luminosity error | Msun |
| `M500_Leauthaud_Msun` | corresponding M500 | Msun |
| `R500_Leauthaud_kpc`, `R200_Leauthaud_kpc` | overdensity radii corresponding to the mass | kpc |
| `Is_Projected_Contaminated` | C flag: a foreground X-ray-detected group is projected on a group at z >= 1.5 (definition in the paper) | boolean |
| `Projection_Affected` | P flag: the predicted contamination exceeds 25% of the net counts, or the corrected SNR is below 2. It marks detections whose luminosity may include foreground emission; it does not mean the group is not real | boolean |
| `Is_Suspected_False_Positive` | F flag: suspected false positive (definition in the paper) | boolean |

### Additional columns

| column | description | unit |
|---|---|---|
| `Luminosity_erg_s`, `Luminosity_Error` | rest-frame, K-corrected 0.5-2 keV luminosity in the R500-based aperture, and error | erg s^-1 |
| `Kcor` | factor from the observed-frame 0.5-2 keV flux to the rest-frame 0.1-2.4 keV luminosity, L = 4 pi D_L^2 F K | |
| `Ez` | dimensionless Hubble parameter E(z) at the group redshift | |
| `Lc_erg_s` | `Luminosity_0p1_2p4_erg_s` / E(z) | erg s^-1 |
| `Ap2R500` | aperture radius divided by R500 | |
| `R200_deg` | R200 divided by the angular-diameter distance | deg |
| `Luminosity_300kpc_erg_s`, `Luminosity_300kpc_Error` | rest-frame 0.5-2 keV luminosity in the fixed 300 kpc aperture, and error | erg s^-1 |
| `Luminosity_300kpc_0p1_2p4_erg_s`, `Luminosity_300kpc_0p1_2p4_Error` | rest-frame 0.1-2.4 keV luminosity in the 300 kpc aperture, and error | erg s^-1 |
| `Flux_R200_erg_cm2_s`, `Flux_R200_Error` | flux within R200 from the beta-model extrapolation of the 300 kpc flux, and error | erg cm^-2 s^-1 |
| `Luminosity_R200_erg_s`, `Luminosity_R200_Error` | luminosity within R200 from the same extrapolation, and error | erg s^-1 |
| `C_beta_R200` | beta-model extrapolation factor from the 300 kpc aperture to R200 | |
| `PSF_Factor_300kpc`, `PSF_Factor_R500` | factor by which the net counts of the 300 kpc aperture and of the final aperture are multiplied for the PSF correction (already applied to all fluxes and luminosities) | |
| `PSF_Chandra_Fraction` | Chandra share of the exposure in the aperture, which sets the effective PSF | |
| `Projection_N_Overlap` | number of overlapping foreground groups | |
| `Projection_X_Min` | distance x to the nearest X-ray-detected foreground group, in units of the sum of its R500 and the aperture (empty if there is none) | |
| `Projection_Contam_Fraction` | predicted contamination, as a fraction of the net counts | |
| `SNR_Projection_Corrected` | SNR if the full predicted contamination were removed | |

## Columns of `CW-All_xray_all_groups`

| column | description | unit |
|---|---|---|
| `Group_ID`, `RA`, `DEC`, `Redshift` | as above | |
| `Aperture_kpc_300kpc` | radius of the first-pass aperture | kpc |
| `Source_Counts`, `Background`, `Net_Counts`, `Net_Error` | source, background and net signal of the first-pass aperture and the error of the net signal, in the units of the mosaic (MOS1-equivalent count rate, counts s^-1) | counts s^-1 |
| `SNR` | `Net_Counts` / `Net_Error` | |
| `Is_Detected` | True if `SNR` >= 2.0 | boolean |
| `Upper_Limit_Counts`, `Upper_Limit_Flux_erg_cm2_s`, `Upper_Limit_Luminosity` | 95% Gaussian upper limits, max(0, net + 1.645 sigma), in the 300 kpc aperture. They are meaningful for the non-detections | counts s^-1, erg cm^-2 s^-1, erg s^-1 |
| `Is_Low_Upper_Limit` | True if the upper-limit flux is below the first quartile of the fluxes of the detected groups; such upper limits are less secure (see the paper) | boolean |

## X-ray luminosity function (`xlf/`)

The X-ray luminosity function (XLF) of the individually detected CW-All groups in the four redshift bins of the paper (0.05-0.7, 0.7-1.3, 1.3-2.2, 2.2-3.8). Luminosities are the rest-frame 0.1-2.4 keV luminosities within the R500-based aperture. The sample is the set of detections whose first-pass (300 kpc) flux exceeds F_lim = 5e-16 erg cm^-2 s^-1. The XLF is estimated with the 1/V_max method. Number densities are in Mpc^-3 dex^-1.

### `CW-All_xlf_binned_points.csv`

One row per redshift bin and luminosity bin (bins of 1/3 dex; bins without detections have zero values).

| column | description |
|---|---|
| `z_lo`, `z_hi` | redshift bin |
| `logL_01_24_R500` | centre of the luminosity bin, log10(L / erg s^-1) |
| `n_groups` | number of detected groups in the bin |
| `phi_raw`, `phi_raw_err` | XLF without any completeness correction, and error |
| `phi_completeness`, `phi_completeness_err` | XLF with the detection completeness from injection-recovery tests, and error |
| `selection_ratio_true_over_obs` | ratio of the true to the observed XLF from an internal mock in the bin (empty where that mock has no groups). The mock is not part of this release |
| `phi_selcorr`, `phi_selcorr_err` | completeness-corrected XLF multiplied by that ratio, and error |

### `CW-All_xlf_schechter_fits.csv`

Schechter fits, Phi(L) dlogL = ln(10) Phi* (L/L*)^(alpha+1) exp(-L/L*) dlogL, with Phi* in Mpc^-3 dex^-1 and L* in erg s^-1. One row per redshift bin and method.

| column | description |
|---|---|
| `z_lo`, `z_hi` | redshift bin |
| `method` | `free alpha, binned, completeness, MCMC median`: all three parameters free, posterior medians and 16th-84th percentiles of an MCMC fit to the completeness-corrected XLF. `fixed alpha=-1, binned 1/Vmax, raw` and `... completeness`: slope fixed at -1, fit to the XLF without and with the completeness correction; the errors on L* are the 16th-84th percentile range of a bootstrap over the group list. `fixed alpha=-1, binned, completeness + mock selection correction (Paper II)`: slope fixed at -1, fit to the selection-corrected XLF; errors from the fit. The mock used for that correction is not part of this release |
| `alpha`, `alpha_lo`, `alpha_hi` | faint-end slope and its 16th and 84th percentiles (empty if fixed) |
| `log_phi_star`, `log_phi_star_lo`, `log_phi_star_hi` | log10 of Phi*, and its 16th and 84th percentiles (given for the free-slope fits) |
| `log_L_star`, `log_L_star_lo`, `log_L_star_hi` | log10 of L*, and its 16th and 84th percentiles |
| `n_groups` | number of detected groups in the fit |
| `note` | how the errors were obtained |

## Not included

Stacking products, membership and richness information, dynamical masses, the CW-HCG catalogue and the Paper II mock are not part of this release.

## Citation

If you use these data, please cite Gozaliasl et al. (submitted) and Toni et al. (2025) for the parent group catalog.
