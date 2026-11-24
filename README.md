# ECCOV4r5_WMT
This repository contains Python code to conduct the analysis and produce the figures in "Sensitivity of Southern Ocean surface transformation rates to Antarctic sea ice variability."

ECCO Version 4, release 5 (V4r5) is available [here](https://github.com/MITgcm-contrib/llc_hires/tree/master/llc_90/ecco_v4r5). We run V4r5 to obtain monthly outputs from January 1992 to November 2024 at 1 degree resolution to obtain the following fields: oceFWflx, SIatmFW, oceQnet, THETA, SALT.

Scripts in this repository:
- **v4r5_wmt_func.py**: WMT helper functions
- **ECCO_WMT_paper_annual.ipynb**: Figs. 1b, 2a-b, 3a-d, S1b-c, S2, S3
- **ECCO_WMT_paper_annual_sigma0.ipynb**: Figs. S3, S4
- **ECCO_WMT_paper_correlationcalc.ipynb**: Fig. S5, also loads data necessary to make Figs. 4a-d, S6a
  - This needs to be run 3x: once per $\sigma_2$ range (sea ice formation, melt, whole SIZ) to produce the necessary .npz files (slopes_rs_formation.npz, slopes_rs_melt.npz, slopes_rs_wholeSIZ.npz) to produce Figs. 4a-d, S6a in ECCO_WMT_paper_monthly.ipynb
- **ECCO_WMT_paper_monthly.ipynb**: Figs. 4a-h, S6a-c
- **ECCO_IS2_fb.ipynb**: Fig. S1a

Other files/figures:
- **ECCO_GRID_v4r5.nc**: V4r5 grid details (in netCDF file format).
- **ecco_v4r5_1deg_areas.pkl**: V4r5 1 degree grid cell areas.
- **basin_mask_regridded_ecco_v4r5_1deg.nc**: Basin mask used to filter for the Southern Ocean ("SO") and the global ocean ("TOT").
- **slopes_rs_wholeSIZ.npz**: Contains monthly $A'$, $F_b'$, and SIE and their correlations in the whole sea ice zone used in this study ($\sigma_2 = [1035.60, 1037.25]$ $\text{kg m}^{-3}$). Created in ECCO_WMT_paper_correlationcalc.ipynb.
- **slopes_rs_melt.npz**: Contains monthly $A'$, $F_b'$, and SIE and their correlations in the sea ice melt region used in this study ($\sigma_2 = [1035.95, 1036.70]$ $\text{kg m}^{-3}$). Created in ECCO_WMT_paper_correlationcalc.ipynb.
- **slopes_rs_formation.npz**: Contains monthly $A'$, $F_b'$, and SIE and their correlations in the sea ice formation region used in this study ($\sigma_2 = [1036.79, 1037.25]$ $\text{kg m}^{-3}$). Created in ECCO_WMT_paper_correlationcalc.ipynb.
- **manuscript_figs**: Contains all figures and supplemental figures included in the manuscript.
- **freeboard_data_sfig1a**: Contains dataframes of the monthly mean freeboards from ICESat-2 and ECCO V4r5.
