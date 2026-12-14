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