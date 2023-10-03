Please find the English version of this page [here](https://github.com/julemai/CaSPAr/wiki/CaSPAr-file-naming-convention-and-variables). <br>
Veuillez trouver la version anglaise de cette page [ici](https://github.com/julemai/CaSPAr/wiki/CaSPAr-file-naming-convention-and-variables).

# Convention de nommage des fichiers
Chaque fichier téléchargé a une convention de dénomination de fichier commune pour plus de commodité.

### Produits déterministes
Pour les produits déterministes, la convention de dénomination est `YYYYMMDDHH.nc` (par exemple, pour le RDPS, un fichier est `2017100200.nc`) où `YYYYMMDDHH` spécifie la date d'émission de la prévision. L'axe du temps dans le fichier NetCDF sont les horizons de prévision (en heures).

### Produits Ensemble
La convention de dénomination des produits d'ensemble est la même, sauf que tous les ensembles se trouvent dans des fichiers indépendants. La convention est `YYYYMMDDHH_EEE.nc` (par exemple, un membre de CaLDAS est nommé `2017100200_002.nc`) où le `002` indique qu'il s'agit du deuxième membre de l'ensemble. Le numéro d'ensemble « 000 » est un membre spécial en ce sens qu'il s'agit du membre d'ensemble de référence. Encore une fois, le "AAAAMMJJH" indique l'heure d'émission de la prévision. Si vous demandez un produit d'ensemble dans CaSPAR, vous recevrez tous les membres de l'ensemble plutôt que de simplement pouvoir demander des membres individuels. (__Si vous y réfléchissez vraiment, pourquoi voudriez-vous un ensemble si vous ne vouliez pas tous les membres ?__)

# Données variables du produit

## Informations générales

### Disponibilité des pas de temps

Toutes les dates et heures sont en UTC.

Chaque produit de données CaSPAr peut être associé à plusieurs variables. Chacune de ces variables est utilisée dans le processus de modélisation d'ECCC et n'est parfois disponible que pendant des horizons de prévision spécifiques. La plupart des variables sont disponibles à tous les horizons de prévision. Certaines variables sont utilisées pour initialiser la prévision et ne sont disponibles qu'au tout premier pas de temps, généralement `T=0`. Dans d'autres cas, une variable peut n'être disponible qu'à des horizons de prévision spécifiques, par exemple toutes les 4 ou toutes les 6 heures.

Un fichier netCDF contiendra des données stockées dans un tableau `(lat, lon, time)` où le temps est l'horizon de prévision. Malheureusement, les variables d'axe dans le fichier netCDF doivent avoir des dimensions cohérentes. Si une variable demandée n'est pas disponible à tous les horizons, une valeur manquante sera automatiquement insérée. Les détails sont quelque peu hors de propos pour nos besoins ici, mais l'API netCDF remplace et compresse efficacement les valeurs manquantes, de sorte que la différence de taille de fichier est négligeable.

### Convention de dénomination des variables
Une simple convention de nommage des variables est appliquée, c'est-à-dire `PPPP_T_VV_LLLLL` où :
* `PPPP` - nom du produit (si vous l'extrayez) mais il existe également un attribut netCDF global appelé `product` que vous devez utiliser car la longueur de `PPPP` sera variable et peut inclure des traits de soulignement.
* `T` - type de produit. Ce sera un "P" pour la prédiction ou la prévision et un "A" pour l'analyse.
* `VV` - un nom de variable interne utilisé par ECCC que CaSPAr a conservé par souci de cohérence. Dans le fichier netCDF, le `long_name` sera également disponible pour une description plus détaillée de la variable.
* `LLLLL` - indicateur de niveau de produit.

L'indicateur de niveau de produit "LLLLL" peut en fait avoir plusieurs significations. Pour les variables atmosphériques, il s'agit du pourcentage de l'atmosphère basé sur l'élévation de la pression. Divisez le nombre par 100 pour obtenir la valeur en pourcentage. '10000' est le bas de l'atmosphère, '0' est le haut de l'atmosphère, '09950' serait 99,5% etc. surface. Le niveau '0' peut également indiquer certaines variables de surface. Dans CaSPAr, cela a été commodément remplacé par `SFC`. D'autres variables ont des nombres entiers pour les niveaux. Nous le remplaçons à nouveau pour la commodité des utilisateurs. Pour les informations sur le sol, il s'agit généralement de "10 cm", ce qui signifie une couche de sol d'une profondeur de 0 à 10 cm, ou de "Profil", qui est de 0 à [2] m ou de la profondeur totale du profil de sol modélisé. _Il est important de noter que cela chevauche les données 0-10cm_. Dans d'autres cas, les nombres entiers représentent d'autres types de couverture terrestre. Par exemple, dans RDPS `1=Vegeted Land`, `2=Glaciers`, `3=Open Water`. Encore une fois, les entiers ont été remplacés dans les noms de variables.

### Niveaux variables
Les noms de variables suivent la convention `<Product>_<Type:A=Analysis,P=Prediction>_<ECCC name>_<Level/Tile/Category>`. Les variables de niveau `10000` sont au niveau de la surface. La hauteur [m] des variables de niveau `0XXXX` doit être déduite à l'aide des champs correspondants de hauteur géopotentielle (`GZ_0XXXX - GZ_10000`).

### Vitesse et direction du vent
Dans un modèle de prévision météorologique, le vent est traité comme un vecteur à deux composantes. Les gens sont habitués à entendre le vent rapporté par direction sur une boussole (0-360 degrés) et par sa vitesse. La sortie du modèle NWP est basée sur le vecteur de la composante u qui est parallèle à l'axe des x et le vecteur de la composante v qui est parallèle à l'axe des y. Dans les deux cas, les vecteurs et les angles sont mesurés à partir des méridiens de longitude. Tout comme dans les projections cartographiques, une grille de modèle climatique doit être «enroulée» autour d'un géoïde terrestre, ce qui entraîne une distorsion. Afin de minimiser la distorsion, il est courant que la grille lat-lon d'un modèle climatique soit tournée et déformée pour minimiser la distorsion sur la zone d'intérêt. [Le modèle WRF utilise cette approche](https://www.atmos.washington.edu/~ovens/wrfwinds.html). Dans CaSPAr, lorsque vous demandez les composants `UU` et `VV`, il s'agit de la sortie brute du modèle climatique qui suit la philosophie CaSPAr de ne pas modifier les données fournies aux utilisateurs. Cela permet à l'utilisateur d'avoir le contrôle ultime sur les types de transformation qui sont appliqués. Cependant, dans le cas des composantes de vent u et v, CaSPAr fournit également des valeurs corrigées basées sur une grille non tournée. Ce sont les variables `UUC` et `VVC`, qui doivent être sélectionnées sauf si vous, en tant qu'utilisateur, souhaitez effectuer la correction. CaSPAr a également converti les composantes u et v en vitesse du vent (`UVC`) et en direction du vent (`WDC`).

## Conventions spécifiques
Certaines variables sont spécifiées pour être au niveau de la surface dans les noms de variables (c'est-à-dire, montrant `SFC`; ECCC `IP1=12000`) même si les variables sont en effet à des niveaux plus élevés. Ces variables sont :
* les variables liées au vent (`UU`, `VV`, `UV`, `WD`, `UUC`, `VVC`, `UVC`, `WDC`) sont à 10m plutôt que `SFC`
* la température variable ('TT') est à 1,5 m plutôt que 'SFC'
* le point de rosée variable (`TD`) est à 1,5 m plutôt que `SFC`
