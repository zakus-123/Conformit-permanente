# Conformit-permanente
1. Contexte et objectif de la conformité permanente

Dans le cadre de Solvabilité II, Prédica doit assurer un suivi continu de la couverture de son capital de solvabilité requis (SCR). La réalisation fréquente d’un calcul complet présente toutefois des contraintes opérationnelles importantes, notamment en raison du nombre de simulations nécessaires à la valorisation des NAV centrales et choquées.

Afin de répondre à cette problématique, Prédica a développé une méthodologie reposant sur le calibrage de proxys polynomiaux permettant d’approcher les NAV centrales et choquées, puis d’estimer le SCR et le ratio de solvabilité.

Le dispositif poursuit deux objectifs principaux :

* Déterminer une zone de validité des facteurs de risque et identifier les limites associées à la couverture du SCR.
* Assurer un suivi régulier du ratio de solvabilité à partir des proxys calibrés.

2. Modélisation des transitions économiques

La méthodologie repose sur la notion de transition économique, définie comme l’évolution des conditions de marché entre la date de calibration des proxys et une date ultérieure d’observation.

Cinq facteurs de risque ont été retenus pour synthétiser cette évolution : le risque actions, le risque de taux, le spread souverain, le spread corporate et la prime d’illiquidité.

Le facteur actions est représenté par un rendement logarithmique. Le facteur taux correspond à l’opposé de la variation moyenne des taux zéro-coupon continus. Les facteurs de spread et de prime d’illiquidité sont définis par leurs variations absolues entre les deux dates.

3. Méthodologie d’approximation retenue

La méthode Least Squares Monte Carlo (LSMC) a été privilégiée compte tenu du nombre de facteurs de risque et des contraintes de simulations. Elle permet de calibrer des fonctions polynomiales reliant les transitions économiques aux NAV centrales et choquées.

Le dispositif repose également sur plusieurs hypothèses simplificatrices, notamment la limitation du nombre de facteurs de risque et le maintien des volatilités implicites à leur niveau initial pendant la période d’utilisation des proxys.

Source interne — Prédica, Conformité permanente, Guide technique, sections 0 à 1.2.1, pages 4 à 7.

9. Ce que tu dois retenir avant de continuer

Si ton manager te demande demain de lui expliquer la méthodologie actuelle, tu dois pouvoir répondre :

La conformité permanente vise à suivre la couverture du SCR entre deux calculs complets. Pour limiter les temps de calcul, Prédica utilise des proxys polynomiaux calibrés par LSMC. Ces proxys prennent en entrée cinq facteurs de risque représentant l’évolution de la situation économique. Ils permettent d’approcher les NAV centrales et choquées, puis d’estimer le SCR et le ratio de solvabilité. Leur utilisation repose sur une zone de validité et nécessite un recalibrage périodique.

Nous sommes toujours dans la première phase d’analyse documentaire.

8. Ce que tu dois mettre dans ton Word

Voici la suite de ta synthèse, prête à intégrer après les trois premières parties précédemment rédigées.

4. Prise en compte des volatilités implicites

Les volatilités implicites actions et taux sont maintenues à leur niveau initial dans le cadre du calibrage des proxys polynomiaux. Leur évolution fait toutefois l’objet d’un traitement complémentaire reposant sur une approximation au premier ordre de la VIF, à partir de ses sensibilités aux variations de volatilité.

Cette approche permet de tenir compte partiellement de l’évolution des volatilités tout en limitant la dimension du problème de calibration.

5. Estimation de la NAV et du SCR

La méthodologie décrite repose sur le calibrage de sept proxys polynomiaux permettant d’estimer la NAV centrale ainsi que six NAV choquées correspondant aux risques de rachat, de taux, de spread, d’illiquidité et aux deux catégories de risque actions, Global et Other.

Chaque proxy est une fonction polynomiale des cinq facteurs de risque, dont le degré total est inférieur ou égal à trois.

Les coefficients sont estimés à partir des simulations réalisées dans le cadre du dispositif LSMC.

Les NAV estimées permettent ensuite de déterminer des approximations des exigences de capital associées aux risques modélisés, puis de reconstituer le SCR global selon les règles d’agrégation retenues.

Certains SCR marginaux considérés comme peu significatifs ou peu volatils à court et moyen terme sont maintenus à leur niveau de calibration. Le dampener actions est également figé.

6. Détermination de la zone de validité des proxys

Afin de garantir une précision satisfaisante sur les situations économiques les plus vraisemblables, le calibrage est réalisé sur un domaine défini à partir des variations historiques des facteurs de risque.

La méthodologie retient un niveau de 90 % pour chaque facteur, correspondant aux quantiles empiriques à 5 % et 95 % des variations historiques.

Les données utilisées sont notamment constituées d’historiques trimestriels de taux swap, d’indices actions et d’indices de spreads représentatifs du portefeuille.

La fréquence de recalibrage envisagée est trimestrielle ou semestrielle. Une évolution économique extrême située hors du domaine de validité peut nécessiter un recalibrage anticipé des proxys.

7. Détermination de la frontière de conformité permanente

L’utilisation des proxys calibrés permet d’estimer le ratio de solvabilité pour différentes configurations économiques. L’objectif est de déterminer une zone au sein de laquelle le ratio estimé demeure supérieur à 100 %, afin d’identifier les limites de risque compatibles avec la couverture du SCR.

7. Ce que tu dois mettre dans ton Word

Voici la suite de ta synthèse professionnelle.

8. Détermination des bornes de réalisation des facteurs de risque

La zone de validité des proxys est déterminée à partir des variations historiques trimestrielles des cinq facteurs de risque retenus.

Les bornes relatives aux actions, aux taux et aux spreads souverains et corporate sont obtenues à partir des quantiles empiriques à 5 % et 95 %.

Concernant la prime d’illiquidité, la forte volatilité de ses variations historiques a conduit à retenir une approche paramétrique gaussienne. Les bornes sont déterminées à partir de l’écart-type historique des variations et des quantiles de la loi normale centrée réduite.

Un outil Excel centralise les données historiques et les bornes associées à chacun des cinq facteurs de risque.

9. Génération des scénarios de transition

La génération des scénarios de transition repose sur l’utilisation d’une suite de Sobol à cinq dimensions.

Cette méthode de quasi-Monte Carlo permet d’assurer une couverture régulière du domaine de calibration défini par les bornes des facteurs de risque.

Dans le cadre de l’étude documentée, 100 000 scénarios de transition sont générés. Chaque scénario correspond à une combinaison des cinq facteurs de risque et permet de déterminer un nouvel état initial de l’économie.

Les transformations appliquées concernent :

* La modification multiplicative de l’indice actions par exponentiation du facteur actions.
* La translation parallèle des courbes de taux zéro-coupon réelles et nominales.
* L’ajustement additif des spreads souverains et corporate.
* L’ajustement additif de la prime d’illiquidité.

La génération des tables de transition repose sur un outil Excel intégrant des macros VBA et faisant intervenir Scilab.

10. Construction des scénarios économiques risque-neutre

Le dispositif décrit dans le guide s’appuie également sur une table de 120 000 scénarios économiques risque-neutre, générée par Milliman à partir des conditions de marché du 29 juin 2012.

Ces scénarios constituent un support de projection économique destiné aux calculs de valorisation. Leur articulation avec les scénarios de transition repose sur une étape d’ajustement et de génération de tables hybrides.

17. Synthèse à intégrer dans ton document de travail

Construction et utilisation des tables hybrides

Source — Guide technique de la conformité permanente, section 2.3.5, pages 21 à 27.

La méthodologie de conformité permanente repose sur l’ajustement de scénarios économiques risque-neutre à partir de scénarios de transition représentant différentes évolutions des conditions de marché.

Ces ajustements, dits Simulations dans les Simulations (SdS), permettent d’adapter les conditions initiales et les trajectoires économiques projetées tout en préservant les propriétés de martingalité de la table risque-neutre initiale.

Trois types de tables hybrides sont construits dans le dispositif étudié.

* Une table centrale intégrant les nouvelles conditions économiques.
* Une table choquée en illiquidité, caractérisée par l’annulation de la prime d’illiquidité.
* Une table choquée en taux, intégrant des chocs par maturité sur les courbes de taux nominales et réelles.

Ces tables alimentent les runs Prophet nécessaires à la production des données de calibrage des proxys polynomiaux de NAV centrale et choquées. Certains chocs, notamment les chocs de spread et de rachat, sont directement intégrés au paramétrage des runs Prophet utilisant la table centrale.
Identification des développements spécifiques à la conformité permanente

Dans le cadre de la revue de l’existant, une recherche globale du flag CONF_PERMANENTE a été réalisée dans la bibliothèque Asset Liability Strategy du modèle Prophet.

Cette recherche a permis d’identifier 113 occurrences réparties entre plusieurs variables du modèle. Une première classification fonctionnelle fait apparaître trois principaux domaines d’intervention :

* Le pilotage des développements spécifiques à travers la variable I_CUSTOMCODE ;
* La gestion et la lecture des scénarios économiques à travers les variables de préfixe E_ ;
* La construction et la valorisation des actifs à travers les variables de préfixe A_.

Cette cartographie constitue le point de départ de l’analyse détaillée des traitements spécifiques à la conformité permanente. L’objectif est d’identifier leurs conditions d’activation, leurs fondements économiques, leurs formulations mathématiques ainsi que leurs impacts sur les résultats du modèle ALM.

Revue de la variable I_CUSTOMCODE

La variable I_CUSTOMCODE constitue le mécanisme de centralisation et de contrôle des développements spécifiques du modèle ALS.

Le flag CONF_PERMANENTE est déclaré en tant que variable publique numérique et alimenté à partir de la table CUSTOM_CODE_FLAGS au moyen de la fonction READ_GENERIC_TABLE.

Les commentaires associés précisent que la conformité permanente repose sur la réalisation de nombreuses simulations dont les conditions économiques initiales correspondent à des situations ayant préalablement subi une transition. Les cinq facteurs économiques identifiés sont la courbe des taux swap, la prime de liquidité, les spreads souverains et corporate ainsi que l’indice actions.

L’analyse du code met en évidence des contrôles d’exclusivité entre les traitements de conformité permanente, les traitements ORSA et le mécanisme d’écrêtement risque-neutre.

L’activation du flag CONF_PERMANENTE impose la désactivation des flags ORSA et ECRET_RN. Elle entraîne également, de manière indirecte, la désactivation effective de ECRET_RN_SHOCK et nécessite la désactivation de ECRET_RN_SWAP pour éviter une erreur.

Ces résultats sont cohérents avec le paramétrage récapitulatif présenté aux pages 48 et 49 du mode opératoire historique.

Les extraits étudiés de I_CUSTOMCODE assurent le pilotage des traitements spécifiques. Les mécanismes de valorisation financière associés devront être analysés dans les variables économiques et les variables relatives aux actifs.

Revue de la variable I_FILE_NAMES

La variable I_FILE_NAMES assure la gestion centralisée des références aux différentes tables utilisées par le modèle ALS.

Son fonctionnement repose sur une boucle parcourant 188 indices de tables. Pour chaque indice, le modèle identifie la table logique recherchée, détermine le nom du fichier associé et enregistre cette référence dans une variable publique de type texte.

Dans le cadre de la conformité permanente, la table CUSTOM_CODE_FLAGS correspond à l’indice interne 16. Le nom du fichier associé est enregistré dans la variable I_FILE_NAMES.CUSTOM_CODE_FLAGS, puis utilisé dans I_CUSTOMCODE afin de récupérer la valeur du flag CONF_PERMANENTE.

Cette organisation permet de dissocier le paramétrage des runs des formules de calcul du modèle ALM. Elle est cohérente avec le mode opératoire historique, qui prévoit l’utilisation de différentes tables de paramètres selon la nature des simulations réalisées.

La vérification du mécanisme de sélection du fichier et des références effectivement utilisées constitue une étape préalable à la réalisation des tests d’impact.

Analyse du paramétrage des tables d’entrée

L’analyse de la table FILE_NAMES.fac du workspace Pilier1_Dev a permis d’identifier plusieurs configurations de fichiers d’entrée pour le produit EURO.

Une référence générale associée au numéro de run −1 est présente pour les différentes tables du modèle. Le run 18 dispose également d’un paramétrage spécifique correspondant à la configuration CEV.

Cette configuration utilise notamment des références distinctes pour la table des Custom Code Flags, les scénarios économiques stochastiques, les courbes de spreads et les matrices de transition du modèle de crédit.

Ces observations mettent en évidence la nécessité de contrôler les fichiers effectivement utilisés par chaque run avant de procéder aux analyses de sensibilité. Cette vérification permettra de distinguer les effets liés à l’activation des traitements de conformité permanente des effets provenant des autres hypothèses économiques et financières.

Analyse du paramétrage de la conformité permanente

L’analyse de la table CUSTOM_CODE_FLAGS_Q3_2026.fac du workspace de développement a permis d’identifier une configuration dans laquelle le flag CONF_PERMANENTE est positionné à 1.

Les paramètres ORSA, ECRET_RN, ECRET_RN_SHOCK, ECRET_RN_SWAP et RATE_ADJ_ORSA sont positionnés à 0. Cette configuration respecte les principales contraintes de compatibilité identifiées dans la variable I_CUSTOMCODE.

Le modèle de crédit est également activé à travers le paramètre CREDIT_RISK, ce qui se traduit par la présence de références aux tables de transition de crédit et aux courbes de spreads dans FILE_NAMES.

Un premier point d’attention a été identifié concernant le paramètre DERIV_CMS, positionné à 1. La combinaison des valeurs observées satisfait la condition de déclenchement d’un avertissement dans I_CUSTOMCODE. Une analyse complémentaire des traitements de valorisation des dérivés sera nécessaire afin de déterminer les conséquences économiques éventuelles de cette configuration.

Le paramétrage de la valeur nette comptable, piloté par ECRET_VNC, devra également faire l’objet d’une analyse spécifique.


Analyse comparative des paramètres d’activation de la conformité permanente

L’analyse des tables CUSTOM_CODE_FLAGS du modèle ALS, sur le périmètre A_EURO du workspace Q3 2026 étudié, met en évidence deux configurations distinctes.

La première configuration active le mécanisme de conformité permanente et désactive les mécanismes d’écrêtement risque-neutre pilotés par ECRET_RN et ECRET_RN_SWAP.

La seconde configuration, associée à la table CEV, désactive la conformité permanente et active ces deux mécanismes d’écrêtement.

Ces différences sont cohérentes avec les contrôles d’incompatibilité implémentés dans la variable I_CUSTOMCODE.

La présence de plusieurs modifications simultanées du paramétrage nécessite néanmoins une attention particulière lors de la mesure des impacts financiers, afin de distinguer les effets propres à la conformité permanente de ceux provenant des autres mécanismes de valorisation.

Analyse de la variable E_INFO – Economic Information Flags

Objectif

La variable E_INFO assure l’initialisation et la classification des données économiques utilisées par le modèle ALS. Elle permet notamment de définir les identifiants des données économiques, leurs dimensions, leurs catégories de taux et les types de courbes utilisés dans les traitements de risque-neutralisation.

Traitements spécifiques à la conformité permanente

L’activation du paramètre CONF_PERMANENTE entraîne la mise en place de traitements spécifiques liés aux facteurs de transition économiques.

Trois types de données sont explicitement identifiés dans le modèle :

* TYPE_SPREAD_GOV, correspondant à la variation du spread souverain.
* TYPE_SPREAD_CORP, correspondant à la variation du spread corporate.
* TYPE_ILLIQ_DIFF, correspondant à la variation de la prime de liquidité.

Lorsque CONF_PERMANENTE est activé et ORSA désactivé, ces trois facteurs sont classés comme des indices économiques.

Le modèle prévoit également la gestion de courbes zéro-coupon de référence à travers les types TYPE_ZCB_INPUT_BASE et TYPE_ZCB_PRICE_BASE. Ces données sont classées comme des courbes, associées aux taux nominaux de référence et rattachées à la catégorie BASE_CURVE pour les traitements de risque-neutralisation à la date initiale.

Cohérence avec la documentation

Les traitements identifiés présentent une cohérence de principe avec la méthodologie décrite dans le guide technique et le mode opératoire de la conformité permanente, notamment concernant la prise en compte des transitions économiques et l’utilisation de scénarios risque-neutres ajustés.

Les modalités de transmission et d’application des variations économiques aux actifs et aux passifs restent à analyser dans les variables situées en aval.

Points de vigilance

Les principaux points de vigilance concernent l’initialisation des différentes catégories de taux, le traitement des courbes réelles, la correspondance entre la prime de liquidité historique et le Volatility Adjustment ainsi que les interactions entre les différents paramètres de contrôle du modèle.

Analyse de la variable E_BASIS_INFO – Economic Basis Information

Objectif

La variable E_BASIS_INFO assure la définition des différentes bases économiques nécessaires aux projections du modèle ALS ainsi que la sélection des données économiques requises pour chacune de ces bases.

Elle permet notamment de gérer la base principale de calcul, les bases associées aux simulations imbriquées, les situations économiques antérieures aux chocs et les bases relatives aux stress locaux.

Traitements spécifiques à la conformité permanente

La sélection des données économiques repose sur un tableau à deux dimensions, ESD_CALC, dont les indices correspondent respectivement à la base économique considérée et au type de donnée économique défini dans E_INFO.

L’analyse du code a permis d’identifier deux blocs spécifiques à la conformité permanente.

Le premier bloc, situé aux lignes 191 à 195, active les indicateurs associés aux variations des spreads souverains, corporate et de la prime de liquidité.

Le second bloc, situé aux lignes 237 à 242, active les indicateurs associés aux données d’entrée et aux prix zéro-coupon de référence.

Ces traitements assurent la sélection des informations économiques nécessaires aux calculs réalisés en aval du modèle, sous réserve des conditions d’exécution propres aux bases concernées.

Cohérence avec la documentation

Les traitements observés présentent une cohérence de principe avec les facteurs de transition et la gestion des courbes de référence décrits dans la documentation technique de la conformité permanente.

L’analyse devra être poursuivie afin de déterminer les modalités de récupération de ces données, leur transformation et leur utilisation dans la valorisation des actifs et des passifs.

Points d’attention

Les principaux points d’attention concernent l’identification des bases économiques auxquelles les traitements spécifiques sont appliqués, les interactions avec les mécanismes de risque-neutralisation et de calibration économique ainsi que la distinction entre les paramètres CREDIT_RW et CREDIT_RISK.