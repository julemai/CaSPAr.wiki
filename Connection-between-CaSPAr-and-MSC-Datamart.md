Please find the French version of this page [here](https://github.com/julemai/CaSPAr/wiki/Connection-between-CaSPAr-and-MSC-Datamart_fr). <br>
Veuillez trouver la version française de cette page [ici](https://github.com/julemai/CaSPAr/wiki/Connection-between-CaSPAr-and-MSC-Datamart_fr).


While CaSPAr archives forecasts issued 7 days or longer ago, the operational forecasts are distributed through [MSC Datamart](https://eccc-msc.github.io/open-data/msc-datamart/readme_en/) as flat files (no temporal or spatial cropping).

Unfortunately, MSC Datamart and CaSPAr follow different naming conventions for their variables provided. Below you can find a mapping of variables available on Datamart and their corresponding counterpart on CaSPAr. Please be aware that there are:
1. variables that are available in Datamart but are not archived in CaSPAr and
2. variables that are archived in CaSPAr but are too much to be distributed through MSC Datamart on a real-time basis.

### Variables of RDPS

The Regional Deterministic Prediction System (RDPS) is available on MSC Datamart [here](https://dd.meteo.gc.ca/model_gem_regional/10km/grib2/) in GRIB2 format.

Description					         | Datamart Name                 | CaSPAr Name
:---------------------------------------------           | :---------------------------  | :---------------------------
Surface Pressure (Pa)				         | PRES_SFC_0                    | RDPS_P_P0_SFC
Precipitation Rate at the Surface (kg/m<sup>2</sup>/sec) | PRATE_SFC_0<sup>2</sup>       | not available in CaSPAr
Mean Sea Level Pressure (Pa)			         | PRMSL_MSL_0                   | RDPS_P_PN_SFC
Temperature 2m above surface  			         | TMP_TGL_2                     | RDPS_P_TT_10000 (TT at 2m)
Temperature ~40m above surface  		         | not available on MSC Datamart | RDPS_P_TT_09950 (TT at ~40m)
Dew point 2m above surface 			         | DPT_TGL_2<sup>1</sup>         | RDPS_P_TD_10000 (TD at 2m)
Surface Accumulated Precipitation (kg/m<sup>2</sup>) 	 | APCP_SFC_0<sup>2</sup>        | RDPS_P_PR_SFC
Surface Convective Precipitation (kg/m<sup>2</sup>) 	 | ACPCP_SFC_0<sup>2</sup>       | not available in CaSPAr
Downward Incident Solar Flux (Joules/m<sup>2</sup>) 	 | DSWRF_SFC_0<sup>2</sup>       | not available in CaSPAr
Visible Flux Absorbed at Surface – Accumulated           | NSWRS_SFC_0                   | not available in CaSPAr
Incoming IR Accumulated Flux			         | DLWRF_SFC_0<sup>2</sup>       | RDPS_P_AD_SFC
Surface Accumulated Net IR Flux 		         | NLWRS_SFC_0<sup>2</sup>       | not available in CaSPAr
Upward Surface Sensible Heat Flux 		         | SHTFL_SFC_0 		         | not available in CaSPAr
Upward Surface Latent Heat Flux 		         | LHTFL_SFC_0 		         | not available in CaSPAr
U Wind Component 10m above ground		         | UGRD_TGL_10 		         | RDPS_P_UU_10000 (UU at ~10m)
V Wind Component 10m above ground		         | VGRD_TGL_10 		         | RDPS_P_VV_10000 (VV at ~10m)
U Wind Component 40m above ground		         | UGRD_TGL_40 		         | RDPS_P_UU_09950 (UU at ~40m)
V Wind Component 40m above ground		         | VGRD_TGL_40 		         | RDPS_P_VV_09950 (VV at ~40m)
U Wind Component 80m above ground		         | UGRD_TGL_80 		         | not available in CaSPAr
V Wind Component 80m above ground		         | VGRD_TGL_80 		         | not available in CaSPAr
U Wind Component 120m above ground		         | UGRD_TGL_120		         | not available in CaSPAr
V Wind Component 120m above ground		         | VGRD_TGL_120		         | not available in CaSPAr
Specific Humidity at the Surface 		         | SPFH_SFC_0<sup>3</sup>        | RDPS_P_HU_10000 (HU at surface)
Dew Point Depression 2m above ground		         | DEPR_TGL_2                    | not available in CaSPAr
Surface Albedo					         | ALBDO_SFC_0                   | not available in CaSPAr
Accumulated Precipitation Type - Snow		         | WEASN_SFC_0<sup>2</sup>       | not available in CaSPAr
Accumulated Precipitation Type - Rain		         | WEARN_SFC_0<sup>2</sup>       | RDPS_P_RN_SFC
Accumulated Precipitation Type - Ice Pellets	         | WEAPE_SFC_0<sup>2</sup>       | not available in CaSPAr
Accumulated Precipitation Type - Freezing Rain	         | WEAFR_SFC_0<sup>2</sup>       | not available in CaSPAr
Geopotential Height (at 2m)			         | HGT_SFC_0                     | RDPS_P_GZ_10000 (GZ at 2m)
Geopotential Height (at ~40m)			         | not available on MSC Datamart | RDPS_P_GZ_0995 (GZ at ~40m)

**Legend:** <br>
<sup>1</sup> Discrepancy with ECCC dictionary: dictionary says it is a SFC variable <br>
<sup>2</sup> Not a zero-hour forecast variable <br>
<sup>3</sup> Discrepancy with ECCC dictionary: dictionary says it is a 2m variable <br>
