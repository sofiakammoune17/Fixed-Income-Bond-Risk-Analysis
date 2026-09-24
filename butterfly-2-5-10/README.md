# Butterfly obligataire 2 / 5 / 10 ans

Projet personnel de Sofia Kammoune sur un butterfly de taux. Les rendements utilisés sont les indices français CNO-TEC 2, 5 et 10 ans publiés le **24 septembre 2026** par la Banque de France : **3,594 %, 4,049 % et 4,669 %**. Les coupons 3,5 %, 4 % et 4,5 % sont des hypothèses. Les indices représentent des maturités constantes, pas trois obligations précises négociables.

## Contenu

- `Butterfly_Taux_Sofia_Kammoune.xlsx` : taux publiés aux deux dates, hypothèses modifiables, prix et duration, quantités des trois jambes, contrôles et résultats sous cinq scénarios.
- `butterfly_rates.py` : calcul indépendant en Python standard, sans dépendance externe ; exporte `resultats_scenarios.csv`.
- `Presentation_Projet_Butterfly_Sofia_Kammoune.pdf` : synthèse en deux pages avec graphique des taux publiés et interprétation des risques.
- `courbe_TEC_23_24_septembre_2026.png` : graphique des trois points de maturité à chacune des deux dates.

## Utilisation

Ouvrir le classeur Excel et modifier les coupons et rendements des lignes 5 à 7. La position de 5 ans est fixée à -1 000 unités en H6. Les quantités des ailes se recalculent pour une valeur nette et une sensibilité parallèle proches de zéro. Les chocs de taux en points de base peuvent être changés aux lignes 14 à 18. Pour un autre jour, relever les trois taux sur la publication officielle et inscrire la date et l'URL de la source dans le classeur.

Dans un terminal, lancer `python butterfly_rates.py` depuis ce dossier pour recalculer l'exemple de référence et produire le CSV.

## Méthode et limites

Les prix correspondent à la somme actualisée de coupons annuels et du principal, avec rendement actuariel annuel, pour 100 de nominal. Le PVBP est le prix multiplié par la duration modifiée et 0,0001. Les quantités des deux ailes sont résolues par deux équations : somme des valeurs = 0 et somme des PVBP = 0. Le PnL de scénario est recalculé à partir des prix exacts sous choc, plutôt que d'utiliser l'approximation linéaire.

Hypothèses simplifiées : règlement à date de coupon, absence de coupon couru, de conventions calendaires, de spreads de crédit, de bid-ask, de financement et de frais. Le risque de courbure demeure, ainsi qu'un résidu de convexité sous choc parallèle. Les quantités peuvent être fractionnaires. Le scénario « amplitude observée » applique les variations de taux entre le 23 et le 24 septembre (+9,8, +17,3 et +19,2 pb) à la courbe du 24 septembre : c'est un **stress illustratif**, et non un PnL effectivement réalisé.

## Interprétation pour une décision

La position neutralise surtout les petits déplacements parallèles. Le scénario de courbure donne la perte la plus forte dans le jeu de chocs retenu : la surveillance doit donc porter sur le segment 5 ans et sur la pente relative des ailes. Avant toute décision réelle, il faudrait remplacer les proxys TEC par des titres identifiés et vérifier prix exécutables, spreads, liquidité, financement, limites de risque et coûts. Aucun scénario n'est une prévision ni une recommandation d'investissement.

## Inspiration pédagogique

Supports fournis par Sofia Kammoune : `S2 (35).pdf` (mouvements de courbe), `solveur butterfly (12).xls` (exercice butterfly), `oblig corrigé (12).xls` (prix, duration, convexité), ainsi que le dossier de formation DERIVATIVES sur la duration et la convexité. Aucune feuille du cours n'a été reproduite dans le livrable.

Source des taux : [Banque de France, indices obligataires du 24 septembre 2026](https://www.banque-france.fr/fr/statistiques/taux-et-cours/indices-obligataires-2026-09-24). La page donne également les valeurs du 23 septembre. Les indices CNO-TEC sont calculés et administrés par Euronext et leur réutilisation est soumise aux conditions indiquées sur cette page.
