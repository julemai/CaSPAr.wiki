Please find the English version of this page [here](https://github.com/julemai/CaSPAr/wiki/Available-products). <br>
Veuillez trouver la version anglaise de cette page [ici](https://github.com/julemai/CaSPAr/wiki/Available-products).


## Produits disponibles : la couverture spatiale et la signification des abréviations

Les produits CaSPAr disponibles sont :

1a. Système global de prédiction d'ensemble (GEPS ; archivé 06/2017 - 05/2021)<br>
1b. Global Ensemble Prediction System - Sous-ensemble Amérique du Nord (GEPS_NA ; archivé depuis 05/2021)<br>
2. Système mondial de prédiction déterministe (GDPS ; archivé depuis 06/2017)<br>
3. Système de prévision d'ensemble régional (REPS ; archivé depuis 06/2017)<br>
4. Système régional de prédiction déterministe (RDPS ; archivé depuis le 01/2015)<br>

GEPS                                 | GDPS                                  | REPS                                 | RDPS
:----------------------------------: | :-----------------------------------: | :----------------------------------: | :-----------------------------------:
[[images/test_geps_domain_ECCC.png]] |  [[images/test_gdps_domain_ECCC.png]] | [[images/test_reps_domain_ECCC.png]] | [[images/test_rdps_domain_ECCC.png]]


5. Système régional de reprévision déterministe (RDRS_v1; jeu de données horaire du 01/2010 au 12/2014)
6. Système régional de reprévision déterministe (RDRS_v2; jeu de données horaire du 01/2000 au 12/2017)
7. Système régional de reprévision déterministe (RDRS_v2.1; jeu de données horaire du 1/1980 au 12/2018)

RDRS_v1                                   | RDRS_v2                                   | RDRS_v2.1
:---------------------------------------: | :---------------------------------------: | :---------------------------------------:
[[images/test_rdrs_prec_domain_ECCC.png]] | [[images/test_rdrsv2_domain_ECCC.png]]    | [[images/test_rdrsv2_domain_ECCC.png]]

8. Système de prédiction déterministe haute résolution (HRDPS; archivé depuis 06/2017)
9. Système canadien d'assimilation des données terrestres (CaLDAS; archivé depuis 06/2017)

HRDPS                                 | CaLDAS
:-----------------------------------: | :-----------------------------------:
[[images/test_hrdps_domain_ECCC.png]] | [[images/test_caldas_domain_ECCC.png]]

10. Analyse des précipitations canadiennes - expérimentale à résolution grossière (CaPA_coarse_exp; archivé du 1er janvier 2002 au 30 juin 2012)
11. Analyse des précipitations canadiennes - résolution grossière opérationnelle (CaPA_coarse ; archivé depuis 09/2012)
12. Analyse des précipitations au Canada - expérimentale à résolution fine (CaPA_fine_exp; archivé du 1er juin 2017 au 2 mars 2018)
13. Analyse des précipitations canadiennes - résolution fine opérationnelle (CaPA_fine; archivé depuis le 3 mars 2018)

CaPA_coarse_exp                            | CaPA_coarse                                | CaPA_fine_exp                              | CaPA_fine
:----------------------------------------: | :----------------------------------------: | :----------------------------------------: | :-----------------------------------:
[[images/test_capacoarseexp_domain_ECCC.png]] |  [[images/test_capacoarse_domain_ECCC.png]]  | [[images/test_capafine_domain_ECCC.png]] |  [[images/test_capafine_domain_ECCC.png]]

## Produits disponibles : Un tableau avec des spécificités

Le détail des produits archivés est donné dans le tableau ci-dessous. Veuillez noter que ces spécifications sont susceptibles d'être modifiées. Les détails présentés sont valables entre juin 2017 et décembre 2017.

   | Produit | Document | Archivé depuis | Archivé jusqu'au | Pas de temps prévus [h] | Problèmes | Taille de l'ensemble | Nombre de variables | Résolution | Mémoire [GB/mois] |
   | :---------- | :--- | :--------- | :---- | :------------------------- | :----- | ------------: | ------------------: | ---------: | ----------------: |
   | GEPS        | <a href="https://eccc-msc.github.io/open-data/msc-data/nwp_geps/changelog_geps_en/">changelog</a>/<br><a href="https://eccc-msc.github.io/open-data/msc-data/nwp_geps/readme_geps_en/">docu</a> |2017-05-23 | 2021-05-20 | 1,2,..., 72, 96,..., 384   | 2/day  | 21            | 55                  | ~50.0km    | 6700
   | GEPS_NA<sup>1)</sup> | <a href="https://eccc-msc.github.io/open-data/msc-data/nwp_geps/changelog_geps_en/">changelog</a>/<br><a href="https://eccc-msc.github.io/open-data/msc-data/nwp_geps/readme_geps_en/">docu</a> |2021-05-07 | today | 1,2,..., 72, 96,..., 384   | 2/day  | 21            | 55                  | ~39.0km    | 895             |
   | GDPS        | <a href="https://eccc-msc.github.io/open-data/msc-data/nwp_gdps/changelog_gdps_en/">changelog</a>/<br><a href="https://eccc-msc.github.io/open-data/msc-data/nwp_gdps/readme_gdps_en/">docu</a> | 2017-05-22 | today | 1,2,..., 144, 147,..., 240 | 2/day  | 1             | 55                  | ~15.0km    | 506               |
   | REPS        | <a href="https://eccc-msc.github.io/open-data/msc-data/nwp_reps/changelog_reps_en/">changelog</a>/<br><a href="https://eccc-msc.github.io/open-data/msc-data/nwp_reps/readme_reps_en/">docu</a> | 2017-05-23 | today | 1,2,..., 72                | 2/day  | 21            | 52                  | ~10.0km    | 1902              |
   | RDPS        |  <a href="https://eccc-msc.github.io/open-data/msc-data/nwp_rdps/changelog_rdps_en/">changelog</a>/<br><a href="https://eccc-msc.github.io/open-data/msc-data/nwp_rdps/readme_rdps_en/">docu</a> |2015-01-01 | today | 1,2,..., 84                | 4/day  | 1             | 55                  | ~10.0km    | 723               |
   | RDRS_v1<sup>2)</sup>     | <a href="https://collaboration.cmc.ec.gc.ca/science/outgoing/capa.grib/hindcast/capa_hindcast_rdrs_v1/Evaluation_CaPA_Reanalysis_North_America_2010-2014.pdf">pdf</a> | 2010-01-01 | 2014-12-31 | 1,2,..., 24           | 1/day  | 1             | 12                  | ~15.0km    | 5                 |
   | RDRS_v2<sup>2)</sup>     | <a href="https://hess.copernicus.org/articles/25/4917/2021/hess-25-4917-2021.pdf">pdf</a> | 2000-01-01 | 2017-12-31 | 1,2,..., 24           | 1/day  | 1             | 28 <br> ([list](https://github.com/julemai/CaSPAr/wiki/Available-products#list-of-available-variables-in-rdrs-v2-and-rdrs-v21))                 | ~10.0km    | 21                |
   | RDRS_v2.1<sup>2)</sup>   | <a href="https://hess.copernicus.org/articles/25/4917/2021/hess-25-4917-2021.pdf">pdf</a> | 1980-01-01 | 2018-12-31 | 1,2,..., 24           | 1/day  | 1             | 28 <br> ([list](https://github.com/julemai/CaSPAr/wiki/Available-products#list-of-available-variables-in-rdrs-v2-and-rdrs-v21))                 | ~10.0km    | 21                |
   | HRDPS       | <a href="https://eccc-msc.github.io/open-data/msc-data/nwp_hrdps/changelog_hrdps_en/">changelog</a>/<br><a href="https://eccc-msc.github.io/open-data/msc-data/nwp_hrdps/readme_hrdps_en/">docu</a> | 2017-05-22 | today | 1,2,..., 48                | 4/day  | 1             | 50                  | ~2.5km     | 910               |
   | CaLDAS      | | 2017-05-22 | today | N/A                        | 8/day  | 25            | 14                  | ~2.5km     | 281               |
   | CaPA_coarse_exp<sup>3)</sup> | <a href="https://eccc-msc.github.io/open-data/msc-data/nwp_rdpa/changelog_rdpa_en/">changelog</a>/<br><a href="https://eccc-msc.github.io/open-data/msc-data/nwp_rdpa/readme_rdpa_en/">docu</a> | 2002-01-01 | 2012-06-30 | N/A               | 4/day  | 1             | 2                   | ~10.0km    | 1                 |
   | CaPA_coarse<sup>3)</sup>     | <a href="https://eccc-msc.github.io/open-data/msc-data/nwp_rdpa/changelog_rdpa_en/">changelog</a>/<br><a href="https://eccc-msc.github.io/open-data/msc-data/nwp_rdpa/readme_rdpa_en/">docu</a> | 2012-09-17 | today      | N/A               | 4/day  | 1             | 2                   | ~10.0km    | 1                 |
   | CaPA_fine_exp<sup>3)</sup>   | <a href="https://eccc-msc.github.io/open-data/msc-data/nwp_hrdpa/changelog_hrdpa_en/">changelog</a>/<br><a href="https://eccc-msc.github.io/open-data/msc-data/nwp_hrdpa/readme_hrdpa_en/">docu</a> | 2016-06-01 | 2018-03-02 | N/A               | 4/day  | 1             | 2                   | ~2.5km     | 2                 |
   | CaPA_fine<sup>3)</sup>       | <a href="https://eccc-msc.github.io/open-data/msc-data/nwp_hrdpa/changelog_hrdpa_en/">changelog</a>/<br><a href="https://eccc-msc.github.io/open-data/msc-data/nwp_hrdpa/readme_hrdpa_en/">docu</a>  | 2018-02-02 | today      | N/A               | 4/day  | 1             | 2                   | ~2.5km     | 2                 |

<sup>1)</sup> Le produit <i>GEPS_NA</i> est exactement le même que GEPS (variables, résolution, horizons, etc) ; il n'est recadré qu'au domaine de l'Amérique du Nord dans le but d'économiser du stockage. <br>
<sup>2)</sup> Il y a une discontinuité tout au sud du domaine (voir [ici](https://github.com/julemai/CaSPAr/wiki/images/RDRS_issue_discontinuity.png)). Cela est dû aux différences dans les domaines des composants du système (CaLDAS, RDPS et CaPA) utilisés pour produire le RDRS. Pour éviter cette discontinuité, vous devez ignorer les 30 à 40 rangées de cellules de grille les plus au sud disponibles dans les produits de réanalyse. Le problème existe dans RDRS_v1, RDRS_v2 et RDRS_v2.1 mais sera résolu dans les versions ultérieures. <br>
<sup>3)</sup> Les produits CaPA disponibles sont les cumuls 6h. Il existe également des accumulations de 24h qui pourraient être ajoutées à CaSPAr à l'avenir.

Plus d'informations peuvent être disponibles sur ce [site Web ECCC] (https://eccc-msc.github.io/open-data/msc-data/readme_en/). Vous pouvez trouver plus d'informations sur les conventions de nommage des fichiers et certaines variables sur une autre page wiki de CaSPAr [ici](https://github.com/julemai/CaSPAr/wiki/CaSPAr-file-naming-convention-and-variables).


## Variables disponibles dans le système régional de réanalyse déterministe (RDRS-v2 et RDRS-v2.1)

La publication décrivant et évaluant ce produit est disponible [ici](https://hess.copernicus.org/articles/25/4917/2021/hess-25-4917-2021.pdf).

Les données ont une résolution temporelle horaire et une résolution spatiale d'environ 10 km. Il est disponible pendant 18 ans (2000 à 2017) pour RDRS-v2 et 39 ans (1980-2018) pour RDRS-v2.1. L'ensemble de données couvre l'Amérique du Nord et centrale.

### À propos des champs de précipitations

Les produits RDRS-v2 et RDRS-v2.1 contiennent deux variables de précipitation :

* `RDRS_v2_P_PR0_SFC`/`RDRS_v2.1_P_PR0_SFC` : modèle de précipitations prévues (champ de fond utilisé par CaPA pour produire l'analyse) étiqueté avec l'étiquette `RDRS02PROD` dans les fichiers FST originaux fournis par ECCC et appelé `RDRS_v2_P_PR0_SFC`/`RDRS_v2.1_P_PR0_SFC ` dans les fichiers NetCDF fournis par CaSPAr
* `RDRS_v2_A_PR0_SFC`/`RDRS_v2.1_A_PR0_SFC` : Précipitations analysées étiquetées avec l'étiquette `MODEL+CaPA24h` dans les fichiers FST originaux fournis par ECCC et appelées `RDRS_v2_A_PR0_SFC`/`RDRS_v2.1_A_PR0_SFC` dans les fichiers NetCDF fournis via CaSPAr

Procédures de calcul des précipitations horaires hors ligne finales :
1. CaPA-6h est désagrégé à un pas de temps horaire en rééchelonnant linéairement les taux de précipitations horaires du modèle atmosphérique afin de faire correspondre les accumulations sur 6 h estimées par CaPA-6h.
2. La même procédure est appliquée à l'analyse de précipitation CaPA-24h, mais en utilisant le produit CaPA-6h désagrégé comme référence.

Dans les cas où les précipitations du modèle étaient négligeables, mais des précipitations ont été observées, un taux de précipitations constant a été supposé pour cette période. Vous pouvez trouver plus d'informations sur les conventions de nommage des fichiers et certaines variables sur une autre page wiki de CaSPAr [ici](https://github.com/julemai/CaSPAr/wiki/CaSPAr-file-naming-convention-and-variables_fr).

### Comment sont construits les fichiers de forçage fournis dans CaSPAr

La réanalyse est initialement exécutée deux fois par jour à 00Z et 12Z UTC (en interne sous forme de fichiers `fst`). Chacun de ces deux run effectue des prévisions sur 24 h.
Par exemple, la réanalyse publiée pour le 2 décembre 2004 à 12 Z UTC (à savoir `2004120212.nc`) couvre la période du 2 décembre 2004 à 13 h au 3 décembre 2004 à 12 h. Il est construit en assemblant les prévisions suivantes :
* La prévision 13-18 h UTC de la course 00Z (`2004120200_013.fst` à `2004120200_018.fst`) donne les heures 13-18 UTC dans le fichier final `2004120212.nc` distribué via CaSPAr.
* Les prévisions de 7 à 18 h UTC de la course 12Z (`2004120212_007.fst` à `2004120212_018.fst`) donnent les heures 19-24 UTC dans le fichier final `2004120212.nc` et 1-6 UTC dans le fichier final `2004120312. nc`.
* Les prévisions de 7 à 12 h UTC à partir de la course 00Z du jour suivant (`2004120300_007.fst` à `2004120300_012.fst`) donnent les heures 7 à 12 UTC dans le fichier final `2004120312.nc`.



### Liste des variables disponibles dans RDRS-v2 et RDRS-v2.1

Les variables disponibles dans le jeu de données sont répertoriées dans le tableau suivant. Vous pouvez trouver des informations plus utiles sur des variables spécifiques sur une autre page wiki de CaSPAr [ici](https://github.com/julemai/CaSPAr/wiki/CaSPAr-file-naming-convention-and-variables_fr).

variables | Nom long de la variable | Unité | Niveau
:----------------------------------------------- | :-------------------------------------------------------------- -------------- | :---------------- | :---
RDRS_v2_P_PR0_SFC <br> RDRS_v2.1_P_PR0_SFC | Quantité de précipitations (modèle) | [m] | SFC
RDRS_v2_A_PR0_SFC <br> RDRS_v2.1_A_PR0_SFC | Quantité de précipitations (CaPA) | [m] | SFC
RDRS_v2_P_TT_1.5m <br> RDRS_v2.1_P_TT_1.5m | Température de l'air | [°C] | 1,5 m
RDRS_v2_P_TT_09944 <br> RDRS_v2.1_P_TT_09944 | Température de l'air | [°C] | ~40m
RDRS_v2_P_FB_SFC <br> RDRS_v2.1_P_FB_SFC | Flux solaire descendant | [W/m<sup>2</sup>] | SFC
RDRS_v2_P_FI_SFC <br> RDRS_v2.1_P_FI_SFC | Flux infrarouge entrant de surface | [W/m<sup>2</sup>] | SFC
RDRS_v2_P_HR_1.5m <br> RDRS_v2.1_P_HR_1.5m | Humidité relative (fraction) | [-] | 1,5 m
RDRS_v2_P_HR_09944 <br> RDRS_v2.1_P_HR_09944 | Humidité relative (fraction) | [-] | ~40m
RDRS_v2_P_HU_1.5m <br> RDRS_v2.1_P_HU_1.5m | Humidité spécifique | [kg/kg] | 1,5 m
RDRS_v2_P_HU_09944 <br> RDRS_v2.1_P_HU_09944 | Humidité spécifique | [kg/kg] | ~40m
RDRS_v2_P_P0_SFC <br> RDRS_v2.1_P_P0_SFC | Pression superficielle | [Mo] | SFC
RDRS_v2_P_PN_SFC <br> RDRS_v2.1_P_PN_SFC | Pression au niveau de la mer | [Mo] | SFC
RDRS_v2_P_TD_1.5m <br> RDRS_v2.1_P_TD_1.5m | Température du point de rosée | [°C] | 1,5 m
RDRS_v2_P_TD_09944 <br> RDRS_v2.1_P_TD_09944 | Température du point de rosée | [°C] | ~40m
RDRS_v2_P_UU_10m <br> RDRS_v2.1_P_UU_10m | Composante U du vent (le long de l'axe X de la grille) | kts | 10m
RDRS_v2_P_VV_10m <br> RDRS_v2.1_P_VV_10m | Composante V du vent (le long de l'axe Y de la grille) | kts | 10m
RDRS_v2_P_UUC_10m <br> RDRS_v2.1_P_UUC_10m | composante U corrigée du vent (dans la direction Ouest-Est) | kts | 10m
RDRS_v2_P_VVC_10m <br> RDRS_v2.1_P_VVC_10m | composante V corrigée du vent (dans la direction sud-nord) | kts | 10m
RDRS_v2_P_UVC_10m <br> RDRS_v2.1_P_UVC_10m | Module du vent (dérivé à l'aide de UU et VV) | kts | 10m
RDRS_v2_P_WDC_10m <br> RDRS_v2.1_P_WDC_10m | Direction météorologique du vent (dérivée à l'aide de UU et VV) | [degré] | 10m
RDRS_v2_P_UU_09944 <br> RDRS_v2.1_P_UU_09944 | Composante U du vent (le long de l'axe X de la grille) | kts | ~40m
RDRS_v2_P_VV_09944 <br> RDRS_v2.1_P_VV_09944 | Composante V du vent (le long de l'axe Y de la grille) | kts | ~40m
RDRS_v2_P_UUC_09944 <br> RDRS_v2.1_P_UUC_09944| composante U corrigée du vent (dans la direction Ouest-Est) | kts | ~40m
RDRS_v2_P_VVC_09944 <br> RDRS_v2.1_P_VVC_09944| composante V corrigée du vent (dans la direction sud-nord) | kts | ~40m
RDRS_v2_P_UVC_09944 <br> RDRS_v2.1_P_UVC_09944| Module du vent (dérivé à l'aide de UU et VV) | kts | ~40m
RDRS_v2_P_WDC_09944 <br> RDRS_v2.1_P_WDC_09944| Direction météorologique du vent (dérivée à l'aide de UU et VV) | [degré] | ~40m
RDRS_v2_P_GZ_10000 <br> RDRS_v2.1_P_GZ_10000 | Hauteur géopotentielle | barrage | SFC
RDRS_v2_P_GZ_09944 <br> RDRS_v2.1_P_GZ_09944 | Hauteur géopotentielle | barrage | ~40m



**Remarques :** Les noms des variables suivent la convention `<Product>_<Type:A=Analysis,P=Prediction>_<ECCC name>_<Level/Tile/Category>`. Les variables de niveau `10000` sont au niveau de la surface. La hauteur [m] des variables de niveau `0XXXX` doit être déduite à l'aide des champs correspondants de hauteur géopotentielle (`GZ_0XXXX - GZ_10000`). Les variables UUC, VVC, UVC et WDC ne sont pas modélisées mais déduites de UU et VV pour la commodité des utilisateurs.
