# COSMOS-Web X-ray Group Survey (CW-XGS): data release

This repository holds the data of **Paper I**: Gozaliasl et al., *The COSMOS-Web X-ray Group Survey (CW-XGS): I. Catalogue and X-ray luminosity function of galaxy groups and Hickson compact groups to z ~ 3.8* (submitted).

The current CW-All catalogues are in [`paperI/`](paperI). Both measure each group inside an R500 aperture and divide counts between overlapping groups with a joint beta model. Read the flags before using a flux or a luminosity. The measurement, the pipeline and every flag are described in [`paperI/README.md`](paperI/README.md).

| file | rows | content |
|---|---|---|
| [`paperI/v2/CW-All_xray_catalog.tbl`](paperI/v2/CW-All_xray_catalog.tbl) | 446 | version 2: the aperture measurement |
| [`paperI/v2/CW-All_xray_catalog.fits`](paperI/v2/CW-All_xray_catalog.fits) | 446 | the same table in FITS |
| [`paperI/v2_psf/CW-All_xray_catalog.tbl`](paperI/v2_psf/CW-All_xray_catalog.tbl) | 434 | version 2 with the aperture point-spread-function factor |
| [`paperI/v2_psf/CW-All_xray_catalog.fits`](paperI/v2_psf/CW-All_xray_catalog.fits) | 434 | the same table in FITS |

The point-spread-function factor puts back group light that the Chandra+XMM point-spread function scatters outside the aperture. On the detected groups its median is 1.11. It is about 1.03 below z = 0.2 and about 1.22 above z = 2. `PSF_Factor` is the last column of the `v2_psf` table, and the flux and luminosity in that table already include it.

The earlier measurement, the one in the submitted paper, remains in [`paperI/`](paperI) as version 1, together with its X-ray luminosity function. Version 2 `Lx` is the rest-frame 0.5–2 keV luminosity. Version 1 `Luminosity_0p1_2p4_erg_s` is the rest-frame 0.1–2.4 keV luminosity.

The paper is under review, so values may still change. For the latest version please contact G. Gozaliasl, ghassem.gozaliasl@aalto.fi.

## Citation

If you use the catalogue or the luminosity function, please cite Paper I and Toni et al. (2025) for the parent group catalogue.
