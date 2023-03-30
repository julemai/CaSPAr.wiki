Please find the English version of this page [here](https://github.com/julemai/CaSPAr/wiki/Connection-between-CaSPAr-and-MSC-Datamart). <br>
Veuillez trouver la version anglaise de cette page [ici](https://github.com/julemai/CaSPAr/wiki/Connection-between-CaSPAr-and-MSC-Datamart).



Alors que CaSPAr archive les prévisions émises il y a 7 jours ou plus, les prévisions opérationnelles sont distribuées via [MSC Datamart](https://eccc-msc.github.io/open-data/msc-datamart/readme_en/) sous forme de fichiers plats (pas recadrage temporel ou spatial).

Malheureusement, MSC Datamart et CaSPAr suivent des conventions de dénomination différentes pour leurs variables fournies. Vous trouverez ci-dessous une cartographie des variables disponibles sur Datamart et leur contrepartie correspondante sur CaSPAr. Sachez qu'il existe :
1. variables disponibles dans Datamart mais non archivées dans CaSPAr et
2. les variables qui sont archivées dans CaSPAr mais qui sont trop nombreuses pour être distribuées via MSC Datamart en temps réel.

### Variables du RDPS

Le système de prédiction déterministe régional (RDPS) est disponible sur MSC Datamart [ici](https://dd.meteo.gc.ca/model_gem_regional/10km/grib2/) au format GRIB2.

Descriptif                                       | Nom du datamart                       | Nom CaSPar
:---------------------------------------------           | :---------------------------  | :---------------------------
Pression superficielle (Pa) | PRES_SFC_0 | RDPS_P_P0_SFC
Taux de précipitations à la surface (kg/m<sup>2</sup>/sec) | PRATE_SFC_0<sup>2</sup> | non disponible dans CaSPAr
Pression au niveau moyen de la mer (Pa) | PRMSL_MSL_0 | RDPS_P_PN_SFC
Température à 2 m au-dessus de la surface   | TMP_TGL_2 | RDPS_P_TT_10000 (TT à 2 m)
Température à environ 40 m au-dessus de la surface   | non disponible sur MSC Datamart | RDPS_P_TT_09950 (TT à ~40 m)
Point de rosée à 2 m au-dessus de la surface | DPT_TGL_2<sup>1</sup> | RDPS_P_TD_10000 (TD à 2 m)
Précipitations accumulées en surface (kg/m<sup>2</sup>)   | APCP_SFC_0<sup>2</sup> | RDPS_P_PR_SFC
Précipitations convectives en surface (kg/m<sup>2</sup>)   | ACPCP_SFC_0<sup>2</sup> | non disponible dans CaSPAr
Flux solaire incident descendant (Joules/m<sup>2</sup>)   | DSWRF_SFC_0<sup>2</sup> | non disponible dans CaSPAr
Flux visible absorbé à la surface – Accumulé | NSWRS_SFC_0 | non disponible dans CaSPAr
Flux cumulé IR entrant | DLWRF_SFC_0<sup>2</sup> | RDPS_P_AD_SFC
Flux IR net accumulé en surface  | NLWRS_SFC_0<sup>2</sup> | non disponible dans CaSPAr
Flux de chaleur sensible de surface vers le haut | SHTFL_SFC_0 | non disponible dans CaSPAr
Flux de chaleur latente de surface vers le haut | LHTFL_SFC_0 | non disponible dans CaSPAr
U Composante du vent à 10 m au-dessus du sol | UGRD_TGL_10 | RDPS_P_UU_10000 (UU à ~10 m)
V Composante du vent à 10 m au-dessus du sol | VGRD_TGL_10 | RDPS_P_VV_10000 (VV à ~10 m)
U Composante du vent à 40 m au-dessus du sol | UGRD_TGL_40 | RDPS_P_UU_09950 (UU à ~40 m)
V Composante du vent à 40 m au-dessus du sol | VGRD_TGL_40 | RDPS_P_VV_09950 (VV à ~40 m)
U Composante du vent à 80 m au-dessus du sol | UGRD_TGL_80 | non disponible dans CaSPAr
V Composante du vent à 80 m au-dessus du sol | VGRD_TGL_80 | non disponible dans CaSPAr
U Composante du vent à 120 m au-dessus du sol | UGRD_TGL_120 | non disponible dans CaSPAr
V Composante du vent à 120 m au-dessus du sol | VGRD_TGL_120 | non disponible dans CaSPAr
Humidité spécifique à la surface  | SPFH_SFC_0<sup>3</sup> | RDPS_P_HU_10000 (HU en surface)
Dépression du point de rosée à 2 m au-dessus du sol | DEPR_TGL_2 | non disponible dans CaSPAr
Albédo de surface | ALBDO_SFC_0 | non disponible dans CaSPAr
Type de précipitations accumulées - Neige | WEASN_SFC_0<sup>2</sup> | non disponible dans CaSPAr
Type de précipitations accumulées - Pluie | WEARN_SFC_0<sup>2</sup> | RDPS_P_RN_SFC
Type de précipitations accumulées - Granules de glace | WEAPE_SFC_0<sup>2</sup> | non disponible dans CaSPAr
Type de précipitations accumulées - Pluie verglaçante | WEAFR_SFC_0<sup>2</sup> | non disponible dans CaSPAr
Hauteur géopotentielle (à 2 m) | HGT_SFC_0 | RDPS_P_GZ_10000 (GZ à 2 m)
Hauteur géopotentielle (à ~40m) | non disponible sur MSC Datamart | RDPS_P_GZ_0995 (GZ à ~40 m)

**Légende :** <br>
<sup>1</sup> Divergence avec le dictionnaire ECCC : le dictionnaire indique qu'il s'agit d'une variable SFC <br>
<sup>2</sup> Il ne s'agit pas d'une variable de prévision à zéro heure <br>
<sup>3</sup> Divergence avec le dictionnaire ECCC : le dictionnaire indique qu'il s'agit d'une variable de 2 m <br>
