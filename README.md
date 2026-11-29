# Python pour l’analyse de données (PBD)

![Novaligne Conseil](figures/novaligne-conseil.svg)

Novaligne Conseil est un cabinet fictif qui accompagne des entreprises dans
leurs projets de transformation. Pour préparer un point sur les départs,
son équipe RH dispose de trois exports. Votre première mission consiste à
vérifier que les fichiers décrivent les mêmes personnes.

![Trois collègues de Novaligne Conseil examinent des tableaux autour d’une table de réunion](figures/novaligne-equipe.jpg)

Le parcours suit les six chapitres du
[programme PBD d’ORSYS](https://www.orsys.fr/formation/pbd).
Chaque TP contient deux ateliers, des exemples exécutables et un défi
facultatif. Toute la pratique se fait en Python. Le TP 02 compare les
approches Python, Excel et Power BI avant de préparer les données.
Les solutions expliquées sont dans le dossier [corrections](corrections/).

## Démarrer

Clonez le dépôt, puis ouvrez le dossier dans VS Code.

```bash
git clone https://github.com/lapeyrade/pbd-tp.git
cd pbd-tp
uv sync --locked
code .
```

Dans VS Code, ouvrez le TP 01. Avec les extensions Python et Jupyter de
Microsoft, sélectionnez l’interpréteur Python du dossier `.venv` comme
kernel. Exécutez les cellules dans l’ordre avec Maj+Entrée. Les
cellules de texte expliquent les nouvelles instructions Python au fur
et à mesure. Les blocs à compléter donnent une piste de départ.
En cas de blocage, relisez la cellule précédente ou comparez votre
démarche à celle du corrigé. Les trois CSV sont inclus.

## Parcours

| Chapitre | TP | Ce que vous construisez |
| --- | --- | --- |
| 1. Écosystème scientifique | [TP 01. Prendre en main les exports RH](TP01-prendre-en-main-les-exports.ipynb) | Un inventaire des clés, des valeurs et des bibliothèques. |
| 2. Préparation et exploration | [TP 02. Assembler et explorer les données](TP02-assembler-et-explorer.ipynb) | Une table jointe, une exploration avec `describe()` et `pairplot()`, puis une synthèse générée depuis Python. |
| 3. Modélisation | [TP 03. Choisir ce que le modèle doit apprendre](TP03-poser-un-probleme-de-modelisation.ipynb) | Des modèles de référence et un premier calcul de la MAE, de la RMSE, de la MAPE et du F1-score. |
| 4. Évaluation | [TP 04. Comparer des classifieurs et fixer un seuil](TP04-evaluer-les-classifieurs.ipynb) | Une comparaison ROC et un seuil selon le coût des erreurs. |
| 5. Apprentissage supervisé | [TP 05. Entraîner, sélectionner et évaluer les modèles](TP05-entrainer-et-evaluer.ipynb) | Un chemin dans un arbre de décision, une comparaison avec la régression logistique et une évaluation des choix figés sur le test. |
| 6. Apprentissage non supervisé | [TP 06. Explorer des groupes sans utiliser les départs](TP06-segmenter-les-profils.ipynb) | Des segmentations comparées avec k-means, Ward et une méthode mixte. |

## Données

L’adaptation reprend le principe des trois exports du projet P4
OpenClassrooms. Les tables ont été régénérées à partir du
[jeu de données RH fictif d’IBM sur Kaggle](https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset).
Le [dictionnaire des données](donnees/README.md) détaille la traduction,
les unités, la provenance et les licences. Les résultats décrivent un
jeu fictif et servent à apprendre les méthodes d’analyse.

![Trois exports RH et 237 départs parmi 1 470 dossiers fictifs](figures/novaligne-exports.svg)

![Taux de départ selon les heures supplémentaires et effectifs par groupe](figures/depart-heures-sup.svg)

Dans le TP 02, vous comparez les taux de départ et les effectifs sur lesquels
ils reposent. Ce graphique décrit une association dans le jeu fictif.
