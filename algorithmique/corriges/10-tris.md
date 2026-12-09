# Corrigés du chapitre 10

À consulter après avoir essayé les exercices.

## Exercice 1 : tri par sélection

Sur `[12, 5, 16, 3, 9]` :

| Tour (`i`) | Plus petite valeur de la partie non triée | Échange | Tableau |
|---|---|---|---|
| 0 | 3 (index 3) | cases 0 et 3 | [3 \| 5, 16, 12, 9] |
| 1 | 5 (index 1) | aucun | [3, 5 \| 16, 12, 9] |
| 2 | 9 (index 4) | cases 2 et 4 | [3, 5, 9 \| 12, 16] |
| 3 | 12 (index 3) | aucun | [3, 5, 9, 12, 16] |

Résultat : `[3, 5, 9, 12, 16]`, avec `4 + 3 + 2 + 1 = 10` comparaisons et 2 échanges.

## Exercice 2 : tri par insertion

Sur `[8, 3, 6, 1, 7]` :

| Tour (`i`) | Valeur insérée | Valeurs décalées | Tableau (partie triée à gauche du `\|`) |
|---|---|---|---|
| 1 | 3 | 8 | [3, 8 \| 6, 1, 7] |
| 2 | 6 | 8 | [3, 6, 8 \| 1, 7] |
| 3 | 1 | 8, 6, 3 | [1, 3, 6, 8 \| 7] |
| 4 | 7 | 8 | [1, 3, 6, 7, 8] |

Résultat : `[1, 3, 6, 7, 8]`. Au tour 2, la comparaison avec `3` arrête le décalage, car `3` n'est pas plus grand que `6`.

## Exercice 3 : tri à bulles

Sur `[4, 1, 3, 2]` :

| Passe | Comparaisons | Tableau à la fin de la passe |
|---|---|---|
| 1 | 4 et 1 (échange), 4 et 3 (échange), 4 et 2 (échange) | [1, 3, 2, 4] |
| 2 | 1 et 3 (rien), 3 et 2 (échange) | [1, 2, 3, 4] |
| 3 | 1 et 2 (rien) | [1, 2, 3, 4] |

Résultat : `[1, 2, 3, 4]`, avec 6 comparaisons et 4 échanges. La valeur la plus grande (`4`) est à sa place dès la première passe.

## Exercice 4 : compter

1. Pour `n = 20` : `20 * 19 / 2 = 190` comparaisons. Pour `n = 200` : `200 * 199 / 2 = 19 900` comparaisons.
2. Non. Le tri par sélection cherche le minimum de la partie non triée à chaque tour, sans savoir si elle est déjà dans le bon ordre : il fait toujours le même nombre de comparaisons, quel que soit l'ordre de départ.
3. Le nombre de comparaisons est multiplié par environ 100 (19 900 divisé par 190 donne un peu plus de 100). Quand `n` est multiplié par 10, `n²` est multiplié par 100 : c'est la signature d'un coût en `O(n²)`.

## Exercice 5 : le meilleur et le pire cas de l'insertion

- Sur `[3, 5, 8, 11, 14]` (déjà trié) : chaque valeur est comparée une seule fois à sa voisine de gauche, qui est plus petite ; il n'y a aucun décalage. Total : `4` comparaisons, soit `n - 1`.
- Sur `[14, 11, 8, 5, 3]` (trié à l'envers) : chaque valeur est plus petite que toutes celles qui la précèdent, donc elle est décalée jusqu'au début. Total : `1 + 2 + 3 + 4 = 10` comparaisons, soit `n(n - 1) / 2`.

Le même algorithme coûte donc `O(n)` dans le meilleur cas et `O(n²)` dans le pire cas : le coût dépend de l'ordre des données, pas seulement de leur taille.

## Exercice 6 : fusionner

Fusion de `[2, 7, 10]` et `[4, 5, 12]` :

| Comparaison | Valeur prise | Résultat |
|---|---|---|
| 2 et 4 | 2 | [2] |
| 7 et 4 | 4 | [2, 4] |
| 7 et 5 | 5 | [2, 4, 5] |
| 7 et 12 | 7 | [2, 4, 5, 7] |
| 10 et 12 | 10 | [2, 4, 5, 7, 10] |
| la première moitié est épuisée | 12 (reste de la seconde) | [2, 4, 5, 7, 10, 12] |

Résultat : `[2, 4, 5, 7, 10, 12]`, avec 5 comparaisons.

## Exercice 7 : choisir un tri

1. **Tri par insertion** : le tableau est presque trié, donc le tri par insertion fait très peu de décalages. Il convient aussi à un petit tableau comme celui-ci (12 éléments), où un tri plus complexe n'apporte rien.
2. **Tri fusion** (ou tri rapide) : pour un million d'éléments, un tri en `O(n²)` demanderait de l'ordre de 500 milliards de comparaisons, alors qu'un tri en `O(n log n)` en demande environ 20 millions. Sans contrainte de mémoire, la mémoire supplémentaire du tri fusion n'est pas un problème, et il garantit son temps dans le pire cas. En pratique, on utilise le tri fourni par le langage.
3. **Tri par tas** : il travaille en place (peu de mémoire) et garantit `O(n log n)` dans le pire cas. Le tri rapide n'offre pas cette garantie, et le tri fusion exige de la mémoire supplémentaire.
