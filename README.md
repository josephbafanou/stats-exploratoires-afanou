# Test de Bechdel : budget, recettes et évolution depuis 1970

**Équipe :** Joseph-Bernardin Afanou (projet réalisé seul) · Statistiques exploratoires · 17 décembre 2026

**Jeu de données :** `bechdel` ([fiche](catalogue/bechdel/FICHE.md))

## Question

Un film réussit le test de Bechdel s'il contient au moins deux personnages féminins nommés, qui se parlent, d'autre chose que d'un homme. J'ai voulu savoir si ces films se distinguent par leur budget et si leur part évolue avec le temps.

1. Les films qui réussissent le test de Bechdel ont-ils un budget différent des autres ?
2. La part de films qui réussissent le test change-t-elle selon la décennie de sortie ?
3. Un budget plus élevé va-t-il avec des recettes mondiales plus élevées ?

## Jeu de données

Les données viennent de FiveThirtyEight, à partir de BechdelTest.com et de The-Numbers.com (licence CC BY 4.0). Une ligne représente un film sorti entre 1970 et 2013. Après la préparation, il reste 1 783 films sur 1 794 : les 11 films sans recettes mondiales ont été retirés. Les montants sont en dollars de 2013.

## Reproduire l'analyse

```bash
git clone https://github.com/josephbafanou/stats-exploratoires-afanou.git
cd stats-exploratoires-afanou
pip install -r requirements.txt
jupyter lab notebooks/analyse.ipynb
```

Puis, dans Jupyter : *Noyau → Redémarrer et tout exécuter*.

## Résultats clés

1. **Les films qui réussissent le test ont un budget plus bas, avec un effet plutôt faible.** Leur budget moyen est de 46,5 millions de dollars, contre 63,2 millions pour les autres, soit 16,7 millions de moins (test de Student, p < 0,001 ; d de Cohen = −0,31).
2. **La part de films qui réussissent a augmenté, puis s'est stabilisée.** Elle passe de 26,4 % dans les années 1970 à 48,6 % dans les années 2000, puis 44,8 % dans les années 2010. Le lien avec la décennie est significatif mais faible (khi-deux, p < 0,001 ; V de Cramér = 0,12).
3. **Budget et recettes mondiales augmentent ensemble, sans garantie de succès.** La corrélation de Spearman est de 0,70.

![Budget selon le résultat du test de Bechdel](figures/budget_selon_test.png)

*Lecture : le budget médian des films qui réussissent le test est de 31,7 millions de dollars, contre 44,9 millions pour les autres. Les deux boîtes se recouvrent beaucoup : l'écart est une tendance, pas une règle.*

## Limites

- **Biais de sélection :** les films sont notés par des volontaires, pas tirés au hasard. Les films récents et connus sont sans doute surreprésentés.
- **Pas de causalité :** ces résultats sont des associations. Réussir le test ne fait pas baisser le budget.
- **Variables absentes :** le genre ou le pays du film, qui pourraient expliquer une partie de l'écart, ne sont pas dans le fichier.
- **Mesure imparfaite :** le résultat dépend du jugement des volontaires, et 141 films « douteux » sont comptés comme des échecs.

## Répartition du travail

Projet réalisé seul, avec l'aide d'un assistant IA décrite ci-dessous.

## Usage de l'IA

Claude (Anthropic), pour comprendre les notions, me guider dans les tests, écrire une partie du code et m'aider à rédiger les interprétations et le README.

## Sources

- Données : FiveThirtyEight. *The Dollar-And-Cents Case Against Hollywood's Exclusion of Women*, données `bechdel/movies.csv`. https://github.com/fivethirtyeight/data. Licence CC BY 4.0.
- Code : modèle du cours, [stats-exploratoires-modele](https://github.com/thiagolefebure/stats-exploratoires-modele), adapté et complété avec Claude (parties 1 à 5 du notebook).
