# COSMOS-Web X-ray Group Survey, Paper I: data release

Data of **Paper I**: Gozaliasl et al., *The COSMOS-Web X-ray Group Survey (CW-XGS): I. Catalogue and X-ray luminosity function of galaxy groups and Hickson compact groups to z ~ 3.8* (submitted). The paper is under review, so values may still change; for the latest version please contact G. Gozaliasl, ghassem.gozaliasl@aalto.fi.

The mock catalogue of Paper II is in the separate folder `../paperII_mock/`.

The X-ray measurements of the AMICO groups of the COSMOS-Web catalog (CW-All; Toni et al. 2025): 1,678 groups, of which 499 are individually detected (SNR >= 2.0). Group IDs, positions and redshifts are those of the parent catalog.

## Files

| file | rows | content |
|---|---|---|
| `CW-All_xray_catalog_detected.csv` / `.fits` | 499 | the individually detected groups: the main columns of Table A.1 of the paper and the additional columns listed below |
| `CW-All_xray_all_groups.csv` / `.fits` | 1678 | every measured group: counts, apertures and the upper limits of the non-detections |
| `xlf/CW-All_xlf_binned_points.csv` | 38 | binned X-ray luminosity function of CW-All in four redshift bins |
| `xlf/CW-All_xlf_schechter_fits.csv` | 16 | Schechter fits of the luminosity function in the four redshift bins |

The two catalogue files share `Group_ID`.

## How the measurements are made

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
| `selection_ratio_true_over_obs` | ratio of the true to the observed XLF of the forward-modelled mock of Paper II in the bin (empty where the mock has no groups) |
| `phi_selcorr`, `phi_selcorr_err` | completeness-corrected XLF multiplied by that ratio (selection correction of Paper II), and error |

### `CW-All_xlf_schechter_fits.csv`

Schechter fits, Phi(L) dlogL = ln(10) Phi* (L/L*)^(alpha+1) exp(-L/L*) dlogL, with Phi* in Mpc^-3 dex^-1 and L* in erg s^-1. One row per redshift bin and method.

| column | description |
|---|---|
| `z_lo`, `z_hi` | redshift bin |
| `method` | `free alpha, binned, completeness, MCMC median`: all three parameters free, posterior medians and 16th-84th percentiles of an MCMC fit to the completeness-corrected XLF. `fixed alpha=-1, binned 1/Vmax, raw` and `... completeness`: slope fixed at -1, fit to the XLF without and with the completeness correction; the errors on L* are the 16th-84th percentile range of a bootstrap over the group list. `fixed alpha=-1, binned, completeness + mock selection correction (Paper II)`: slope fixed at -1, fit to the selection-corrected XLF; errors from the fit |
| `alpha`, `alpha_lo`, `alpha_hi` | faint-end slope and its 16th and 84th percentiles (empty if fixed) |
| `log_phi_star`, `log_phi_star_lo`, `log_phi_star_hi` | log10 of Phi*, and its 16th and 84th percentiles (given for the free-slope fits) |
| `log_L_star`, `log_L_star_lo`, `log_L_star_hi` | log10 of L*, and its 16th and 84th percentiles |
| `n_groups` | number of detected groups in the fit |
| `note` | how the errors were obtained |

## Not included

Stacking products, membership and richness information, and dynamical masses are not part of this release.

## Citation

If you use these data, please cite Gozaliasl et al. (submitted) and Toni et al. (2025) for the parent group catalog.
