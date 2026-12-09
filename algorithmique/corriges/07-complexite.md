# Corrigés du chapitre 07

À consulter après avoir essayé les exercices.

## Exercice 1 : compter les tours de boucle

- Boucle A : le corps s'exécute `1000` fois. Complexité : `O(n)`.
- Boucle B : la boucle intérieure s'exécute 1000 fois pour chacun des 1000 tours de la boucle extérieure, donc `1000 * 1000 = 1 000 000` fois. Complexité : `O(n²)`.
- Boucle C : `i` vaut 1, 2, 4, 8, 16, 32, 64, 128, 256, 512 : ce sont 10 valeurs inférieures ou égales à 1000. À la valeur suivante, 1024, la boucle s'arrête. Le corps s'exécute donc `10` fois. Complexité : `O(log n)`, car `i` double à chaque tour.

## Exercice 2 : simplifier

1. `3n + 10` : `O(n)`. On ignore la constante `10` et le facteur `3`.
2. `n² + 5n` : `O(n²)`. Le terme `n²` domine.
3. `4` : `O(1)`. Le coût ne dépend pas de `n`.
4. `2n² + 100n + 7` : `O(n²)`. Pour `n` grand, `2n²` dépasse largement `100n`, et on ignore le facteur 2.

## Exercice 3 : dérouler la recherche dichotomique

Recherche de `3` :

| Étape | low | high | middle | values[middle] | Décision |
|---|---|---|---|---|---|
| 1 | 0 | 10 | 5 | 26 | 26 supérieur à 3 : `high` devient 4 |
| 2 | 0 | 4 | 2 | 12 | 12 supérieur à 3 : `high` devient 1 |
| 3 | 0 | 1 | 0 | 3 | trouvé |

La fonction retourne `0` après 3 étapes.

Recherche de `10` (absent) :

| Étape | low | high | middle | values[middle] | Décision |
|---|---|---|---|---|---|
| 1 | 0 | 10 | 5 | 26 | 26 supérieur à 10 : `high` devient 4 |
| 2 | 0 | 4 | 2 | 12 | 12 supérieur à 10 : `high` devient 1 |
| 3 | 0 | 1 | 0 | 3 | 3 inférieur à 10 : `low` devient 1 |
| 4 | 1 | 1 | 1 | 8 | 8 inférieur à 10 : `low` devient 2 |

Ensuite `low` vaut 2 et `high` vaut 1 : la condition `low <= high` est fausse, la boucle s'arrête et la fonction retourne `-1` après 4 étapes.

## Exercice 4 : estimer

1. Pour 1 000 éléments : 10 étapes au maximum. Pour 1 000 000 d'éléments : 20 étapes au maximum, car on peut diviser par 2 environ 19 fois avant d'arriver à 1, et il faut une comparaison de plus pour le dernier élément restant. Un million de cases se parcourent en 20 comparaisons seulement.
2. Pour 5 éléments, l'intérêt est faible : la recherche linéaire fait au plus 5 comparaisons, la dichotomique au plus 3. La différence est négligeable, et il faudrait en plus que le tableau soit trié. La notation `O` informe sur ce qui se passe quand `n` devient grand.

## Exercice 5 : comparer deux algorithmes

Pour `n = 1000` :

- A fait `1000 * 1000 = 1 000 000` opérations ;
- B fait environ `1000 * 10 = 10 000` opérations (`log n` vaut environ 10).

B est donc environ 100 fois plus rapide que A. L'écart se creuse encore quand `n` grandit.

## Exercice 6 : le temps qu'il faut

- `2^30` vaut environ 1,07 milliard d'opérations : à un million par seconde, environ 1 074 secondes, soit près de 18 minutes.
- `2^40` vaut environ 1 100 milliards : environ 1,1 million de secondes, soit près de 13 jours.

Pour `n = 40`, un algorithme en `O(2^n)` est donc déjà très lent, et chaque unité de `n` en plus double le temps. Pour `n = 50`, on atteint des dizaines d'années. Un tel algorithme n'est utilisable que pour de petites valeurs de `n`.
