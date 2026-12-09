# Corrigés du chapitre 04

À consulter après avoir essayé les exercices.

## Exercice 1 : suivre des appels

1. `absoluteValue(-9)` retourne `9` : `-9 < 0` est vrai, donc la fonction retourne `-(-9)`.
2. `absoluteValue(0)` retourne `0` : `0 < 0` est faux, la fonction retourne `n`.
3. `computeDistance(2, 5, 6, 1)` :
   - `x1 - x2` donne `2 - 6 = -4`, `absoluteValue(-4)` retourne `4` ;
   - `y1 - y2` donne `5 - 1 = 4`, `absoluteValue(4)` retourne `4` ;
   - le résultat est `4 + 4 = 8`.
4. `computeDistance(9, 0, 0, 9)` :
   - `x1 - x2` donne `9 - 0 = 9`, `absoluteValue(9)` retourne `9` ;
   - `y1 - y2` donne `0 - 9 = -9`, `absoluteValue(-9)` retourne `9` ;
   - le résultat est `9 + 9 = 18`. C'est la plus grande distance possible entre deux cases de la grille.

## Exercice 2 : écrire une fonction booléenne

```text
Fonction isInsideGrid(x : ENTIER, y : ENTIER) : BOOLÉEN
Début
    Retourner x >= 0 ET x <= 9 ET y >= 0 ET y <= 9
Fin Fonction
```

Une condition est elle-même une valeur booléenne : on peut donc la retourner directement.

| Appel | Résultat |
|---|---|
| `isInsideGrid(0, 0)` | Vrai |
| `isInsideGrid(9, 9)` | Vrai |
| `isInsideGrid(10, 3)` | Faux (`x` dépasse 9) |
| `isInsideGrid(-1, 0)` | Faux (`x` est négatif) |
| `isInsideGrid(5, 10)` | Faux (`y` dépasse 9) |

Les deux premiers appels testent les coins de la grille : ce sont des cas limites à toujours essayer.

## Exercice 3 : le paramètre est une copie

1. L'algorithme affiche `5`. La procédure reçoit une copie de la valeur de `points` dans son paramètre `score`, et elle modifie cette copie. La variable `points` de l'algorithme n'est pas touchée.
2. Il faut que la fonction retourne le résultat, et que l'algorithme le range dans `points` :

```text
Fonction addBonus(score : ENTIER) : ENTIER
Début
    Retourner score + 10
Fin Fonction

Algorithme Test
Variables
    points : ENTIER
Début
    points <- 5
    points <- addBonus(points)
    afficher points
Fin
```

L'algorithme affiche `15`.

## Exercice 4 : un pas vers la destination

```text
Fonction stepToward(position : ENTIER, target : ENTIER) : ENTIER
Début
    Si position < target Alors
        Retourner position + 1
    Sinon Si position > target Alors
        Retourner position - 1
    Sinon
        Retourner position
    Fin Si
Fin Fonction
```

- `stepToward(2, 5)` retourne `3`.
- `stepToward(7, 5)` retourne `6`.
- `stepToward(4, 4)` retourne `4` : le robot est déjà à la bonne place sur cet axe.

Le bloc du chapitre 03 se réécrit ainsi :

```text
Si robotX != targetX Alors
    robotX <- stepToward(robotX, targetX)
Sinon Si robotY != targetY Alors
    robotY <- stepToward(robotY, targetY)
Sinon
    deliver
Fin Si
```

Le bloc passe de 15 lignes à 7 : on gagne 8 lignes. Les quatre cas de déplacement se réduisent à deux, parce que la fonction gère elle-même le sens du déplacement. Le robot garde le même comportement : il traite d'abord les colonnes, puis les lignes. La nouvelle version calcule les positions mais n'émet plus les ordres `right`, `left`, `up` et `down` : dans un programme, une autre fonction ou procédure se chargerait d'envoyer l'ordre qui correspond au changement de position.

## Exercice 5 : la portée

1. Deux erreurs :
   - le résultat de `computeEnergy(5)` n'est pas récupéré : l'appel est exécuté, mais la valeur retournée est perdue ;
   - `energy` est une variable locale de `computeEnergy` : elle n'existe pas dans l'algorithme `Battery`, donc `afficher energy` provoque une erreur.
2. Version corrigée :

```text
Algorithme Battery
Variables
    energyNeeded : ENTIER
Début
    energyNeeded <- computeEnergy(5)
    afficher energyNeeded
Fin
```

L'algorithme affiche `10`.

## Exercice 6 : découper un problème

| Besoin | Fonction ou procédure | Nom | Paramètres | Résultat |
|---|---|---|---|---|
| distance entre deux positions | fonction | `computeDistance` | `x1`, `y1`, `x2`, `y2` : `ENTIER` | `ENTIER` |
| position dans la grille ? | fonction | `isInsideGrid` | `x`, `y` : `ENTIER` | `BOOLÉEN` |
| énergie consommée | fonction | `computeEnergy` | `distance` : `ENTIER` | `ENTIER` |
| résumé de la tournée | procédure | `printTourSummary` | `distance`, `energy` : `ENTIER` | aucun |

Les trois premières calculent une valeur : ce sont des fonctions. La dernière affiche et ne renvoie rien : c'est une procédure. D'autres noms conviennent, à condition qu'ils disent ce que fait le sous-programme.
