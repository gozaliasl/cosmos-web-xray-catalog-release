# COSMOS-Web X-ray Group Survey, Paper II: mock catalogue

The **mock catalogue** of **Paper II**: Gozaliasl et al., *The COSMOS-Web X-ray Group Survey (CW-XGS): II. A forward-modelled mock, selection function and stacks of groups to z ~ 3.8* (in preparation). For questions please contact G. Gozaliasl, ghassem.gozaliasl@aalto.fi.

The data of Paper I (the X-ray catalog and the luminosity function) are in the separate folder `../paperI/`; the mock is processed with the pipeline of Paper I.

The mock catalogue of Paper II: a forward-modelled mock of the COSMOS-Web X-ray group survey, which is used in Paper II to derive the selection function of the survey and to interpret the observed luminosity function and the stacks. The data of Paper I (above) are not repeated in Paper II.

## How the mock is made

- **Halos.** Halos with X-ray luminosities and stellar masses from the halo lightcone of the FLAMINGO L1000N1800 hydrodynamical run (fiducial subgrid physics). Only halos with M500c > 3e12 Msun are used.
- **Patches.** The footprint of the survey is copied 11 times on the tangent plane without overlap; each copy is a patch (`patch` = 0 to 10).
- **X-ray observations.** The halos, with a beta = 2/3 surface-brightness profile, are injected into a noise map built from the real Chandra and XMM-Newton mosaic, convolved with the effective point-spread function of the mosaic, and measured with the production pipeline of Paper I, including the PSF correction. One parameter, the overall scale of the simulated X-ray luminosities (f_L = 0.30), is calibrated on the fraction of detected groups and on the stack of all groups.
- **Optical groups.** The groups are those of an emulation of the optical group finder, with the photometric-redshift accuracy of the real catalog. The emulated finder is not the AMICO finder of the real catalog.

## Files

| file | rows | content |
|---|---|---|
| `mock_truth_halos.csv` / `.fits` | 21,141 | the injected halos: the ground truth of the mock (all patches) |
| `mock_measured_groups.csv` / `.fits` | 18,537 | the groups of the emulated finder, measured with the pipeline of Paper I, with the properties of the matched halo |

## Columns of `mock_truth_halos`

| column | description | unit |
|---|---|---|
| `patch`, `halo_index` | patch of the footprint and index of the halo | |
| `ra`, `dec` | position | deg |
| `z` | redshift | |
| `M500c`, `M200c` | halo masses | Msun |
| `R500c_kpc` | R500c | kpc |
| `Mstar500` | stellar mass of the halo from the simulation | Msun |
| `L_X_05_2_rest_erg_s` | rest-frame 0.5-2 keV luminosity | erg s^-1 |
| `L_X_01_24_R500_true_erg_s` | true rest-frame 0.1-2.4 keV luminosity within R500 | erg s^-1 |
| `T_keV` | temperature | keV |
| `flux500`, `rate500` | flux and count rate within R500 | erg cm^-2 s^-1, counts s^-1 |
| `rate300_true` | count rate within 300 kpc | counts s^-1 |
| `r500_arcsec`, `rc_arcsec` | R500 and core radius of the beta model | arcsec |
| `found_by_emulated_finder` | True if the emulated finder found the halo | boolean |

## Columns of `mock_measured_groups`

The measurements follow the definitions of the catalog of Paper I (see `../paperI/README.md`): detection in the 300 kpc aperture, luminosity in the R500-based aperture, PSF correction included.

| column | description | unit |
|---|---|---|
| `patch`, `Group_ID` | patch and identifier of the group in the emulated catalog (`Group_ID` is unique within a patch) | |
| `RA`, `DEC`, `Redshift` | position and redshift of the group | deg, |
| `finder_SN`, `optical_richness` | significance and richness of the emulated optical finder | |
| `Is_Detected` | True if SNR >= 2 | boolean |
| `SNR` | detection significance in the 300 kpc aperture | |
| `Net_Counts`, `Net_Error`, `Background` | net signal, its error and the background of the measurement, in units of the mosaic (MOS1-equivalent count rate) | counts s^-1 |
| `Flux_erg_cm2_s`, `Flux_Error` | observed-frame 0.5-2 keV flux in the aperture, and error | erg cm^-2 s^-1 |
| `Luminosity_0p1_2p4_erg_s`, `Luminosity_0p1_2p4_Error` | rest-frame 0.1-2.4 keV luminosity in the R500-based aperture, and error | erg s^-1 |
| `Luminosity_300kpc_0p1_2p4_erg_s` | rest-frame 0.1-2.4 keV luminosity in the 300 kpc aperture | erg s^-1 |
| `Temperature_keV` | temperature derived from the luminosity | keV |
| `Aperture_kpc` | radius of the aperture used for the flux and luminosity | kpc |
| `PSF_Factor_300kpc`, `PSF_Factor_R500`, `PSF_Chandra_Fraction` | PSF correction factors and Chandra share of the exposure (the correction is already applied) | |
| `Upper_Limit_Flux_erg_cm2_s` | 95% upper limit on the flux in the 300 kpc aperture | erg cm^-2 s^-1 |
| `truth_M500c`, `truth_M200c`, `truth_L_X_01_24_R500_erg_s`, `truth_z`, `truth_R500c_kpc` | properties of the matched halo (empty if the group has no matched halo) | Msun, Msun, erg s^-1, , kpc |
| `truth_row_in_patch` | row of the matched halo in the internal halo table of the patch (-1 if there is none); the properties of the matched halo are given in the `truth_*` columns | |

Of the 18,537 groups, 10,191 are matched to a halo; several groups can be matched to the same halo (7,892 halos are matched), and 5,594 groups are detected (SNR >= 2).

## Not included

The mock maps, the galaxy and optical-group tables of the simulation, and the code are not part of this release.

## Citation

If you use the mock catalogue, please cite Paper II (Gozaliasl et al., in preparation) and Paper I (Gozaliasl et al., submitted).
