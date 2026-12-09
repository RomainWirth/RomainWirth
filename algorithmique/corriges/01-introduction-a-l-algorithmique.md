# Corrigés du chapitre 01

À consulter après avoir essayé les exercices.

## Exercice 1 : écrire une suite d'ordres

1. Une suite possible :

```text
right
right
right
down
down
deliver
```

2. Il faut 3 déplacements vers la droite et 2 vers le bas, soit 5 déplacements, plus `deliver` : **6 ordres au minimum**.

3. Une autre suite : `down`, `down`, `right`, `right`, `right`, `deliver`. Pour compter toutes les suites, on choisit parmi les 5 déplacements les 2 qui sont des `down` (le reste sont des `right`) : 10 façons de les placer. Il existe donc **10 suites** différentes de 6 ordres.

**Bonus.** Le mur est en `(1, 0)`. Toute suite qui commence par `right` entre dans le mur : il y en a 6 (après le premier `right`, il reste 2 `right` et 2 `down` à placer, soit 6 façons). Toute suite qui commence par `down` évite le mur, puisque le robot reste ensuite sur les lignes 1 et 2 : il y en a 4 (il reste 3 `right` et 1 `down` à placer, soit 4 façons). Il reste donc **4 suites** possibles (6 + 4 = 10).

## Exercice 2 : lire un logigramme

1. Trace d'exécution :

| Tour | `robotY` avant | `robotY = 4` ? | Action | `robotY` après | `moves` après |
|---|---|---|---|---|---|
| 1 | 1 | non | `down` | 2 | 1 |
| 2 | 2 | non | `down` | 3 | 2 |
| 3 | 3 | non | `down` | 4 | 3 |
| fin | 4 | oui | `afficher moves` | 4 | 3 |

2. L'algorithme affiche **3**. La question `robotY = 4 ?` est posée **4 fois** (aux valeurs 1, 2, 3 et 4).

3. Avec `robotY ← 6`, **l'algorithme ne se termine pas** : le robot ne sait que descendre, donc `robotY` vaut 7, 8, 9, 10... et ne retombe jamais sur 4. Le robot sortirait même de la grille. Remplacer `robotY = 4` par `robotY < 4` arrêterait l'algorithme tout de suite, mais le robot ne serait toujours pas sur la ligne 4. Il faudrait choisir entre `down` et `up` selon la situation : c'est le rôle des décisions (chapitre 03).

## Exercice 3 : dessiner un logigramme

```mermaid
flowchart TD
    A([Début]) --> B{"La case à droite est un mur ?"}
    B -- oui --> C["down"]
    B -- non --> D["right"]
    C --> E([Fin])
    D --> E
```

## Exercice 4 : chasse aux défauts

1. Défauts, par ligne :
   - ligne 1 : « la maison du client » n'est pas une position précise (il faut `(3, 2)`) et « aller » n'est pas un ordre du robot ;
   - ligne 2 : le robot ne sait pas « tourner », et « un peu » est imprécis ;
   - ligne 3 : « jusqu'à ce que ce soit bon » n'est pas une condition qu'on peut tester, et rien ne garantit que l'algorithme se termine ;
   - ligne 4 : « déposer » n'est pas le nom d'un ordre du robot (c'est `deliver`).

   Défaut commun : les instructions ne reposent pas sur le vocabulaire du robot.

2. Une version correcte, en partant du dépôt `(0, 0)` :

```text
right
right
right
down
down
deliver
```
