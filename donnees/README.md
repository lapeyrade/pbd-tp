# Exports RH de Novaligne Conseil

Les trois fichiers sont dérivés du
[jeu de données RH d’IBM publié sur Kaggle](https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset),
un jeu fictif attribué aux data scientists d’IBM et publié par
Pavan Subhash sur Kaggle. La base dérivée est distribuée sous
[ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/), avec
[DbCL 1.0](https://opendatacommons.org/licenses/dbcl/1-0/) pour le contenu
individuel. Toute utilisation de la base ou d’une base dérivée doit conserver
cette attribution et respecter les termes de l’ODbL.

Les trois CSV sont prêts à l’emploi. La transformation a traduit les
libellés, réparti les colonnes par source et mélangé l’ordre des lignes
indépendamment dans chaque fichier. Les identifiants et les verdicts
correspondent à ceux du CSV d’origine.

## Une même personne dans trois fichiers

| Fichier | Clé | Exemple | Rôle |
| --- | --- | --- | --- |
| extrait_sirh.csv | id_employee | 10 | Profil, poste et revenu |
| extrait_eval.csv | eval_number | E_10 | Performance, implication et historique professionnel |
| extrait_sondage.csv | code_sondage | 0000010 | Déplacements, satisfaction, conditions de travail et verdict du jeu IBM |

Chaque export contient 1 470 lignes, dans un ordre distinct.
Les codes du sondage ajoutent cinq zéros devant l’identifiant, quelle que
soit sa longueur. La cible présente 237 « Oui » et 1 233 « Non ».
Les libellés des départements, des postes et des études ont été adaptés
au scénario français. Les revenus gardent leurs valeurs et l’unité du jeu
source. La distance n’est pas convertie en kilomètres. Les échelles
ordinales restent celles de la source. Les colonnes DailyRate, HourlyRate
et MonthlyRate sont écartées.

JobInvolvement décrit le niveau d’implication, tandis que PerformanceRating
est une note de performance. StockOptionLevel est un niveau d’options sur
actions. Over18, EmployeeCount et StandardHours sont des constantes dans
la source. Elles sont conservées pour les contrôles de données et exclues
des modèles, tout comme les identifiants, le genre, l’âge et le statut
marital. Aucune conclusion sur des personnes réelles ou sur l’effet causal
d’une variable ne peut être déduite de ce jeu.

## Correspondance des colonnes

| Export | Colonne adaptée | Colonne IBM |
| --- | --- | --- |
| sirh | id_employee | EmployeeNumber |
| sirh | age | Age |
| sirh | genre | Gender |
| sirh | statut_marital | MaritalStatus |
| sirh | departement | Department |
| sirh | poste | JobRole |
| sirh | niveau_poste | JobLevel |
| sirh | revenu_mensuel | MonthlyIncome |
| sirh | distance_domicile | DistanceFromHome |
| sirh | niveau_etudes | Education |
| sirh | domaine_etudes | EducationField |
| sirh | anciennete_entreprise | YearsAtCompany |
| eval | eval_number | EmployeeNumber |
| eval | niveau_implication | JobInvolvement |
| eval | note_performance | PerformanceRating |
| eval | augmentation_salaire | PercentSalaryHike |
| eval | niveau_options_actions | StockOptionLevel |
| eval | experience_totale | TotalWorkingYears |
| eval | formations_annee_precedente | TrainingTimesLastYear |
| eval | anciennete_poste | YearsInCurrentRole |
| eval | annees_depuis_promotion | YearsSinceLastPromotion |
| eval | anciennete_responsable | YearsWithCurrManager |
| sondage | code_sondage | EmployeeNumber |
| sondage | a_quitte_l_entreprise | Attrition |
| sondage | frequence_deplacement | BusinessTravel |
| sondage | heures_supplementaires | OverTime |
| sondage | satisfaction_environnement | EnvironmentSatisfaction |
| sondage | satisfaction_poste | JobSatisfaction |
| sondage | satisfaction_relations | RelationshipSatisfaction |
| sondage | equilibre_vie_pro_vie_privee | WorkLifeBalance |
| sondage | entreprises_precedentes | NumCompaniesWorked |
| sondage | compteur_salarie | EmployeeCount |
| sondage | indicateur_majeur | Over18 |
| sondage | heures_standard | StandardHours |
