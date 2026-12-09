# Corrigés du chapitre 09

À consulter après avoir essayé les exercices.

## Exercice 1 : vocabulaire

1. La racine est `Depot`. Les feuilles sont `Zone A`, `Zone B` et `Zone C`.
2. Le parent de `Zone C` est `South`.
3. Le sous-arbre de `South` contient `South` et `Zone C`.
4. Oui, l'arbre est binaire : aucun noeud n'a plus de deux enfants (`Depot` en a deux, `North` en a deux, `South` en a un).

## Exercice 2 : chercher dans un ABR

- `30` : on visite `40` (30 est plus petit, gauche), `25` (30 est plus grand, droite), `30`. Trouvé, 3 noeuds visités.
- `70` : on visite `40` (droite), `60` (droite), `70`. Trouvé, 3 noeuds visités.
- `55` : on visite `40` (droite), `60` (gauche), `50` (55 est plus grand, droite). L'enfant droit de `50` n'existe pas : valeur absente, 3 noeuds visités.

## Exercice 3 : insérer

Insertion de `35` : on compare avec `40` (plus petit, gauche), avec `25` (plus grand, droite), avec `30` (plus grand, droite). `30` n'a pas d'enfant droit : `35` devient son enfant droit.

Insertion de `65` : on compare avec `40` (plus grand, droite), avec `60` (plus grand, droite), avec `70` (plus petit, gauche). `70` n'a pas d'enfant gauche : `65` devient son enfant gauche.

```text
              40
           /      \
        25          60
       /  \        /  \
     15    30    50    70
             \   /    /
             35 45   65
```

La hauteur reste 4 : le chemin le plus long (`40`, `25`, `30`, `35` ou `40`, `60`, `50`, `45`) compte 4 noeuds. L'infixe donne `15, 25, 30, 35, 40, 45, 50, 60, 65, 70` : toujours croissant.

## Exercice 4 : trois parcours

- préfixe : `40, 25, 15, 30, 60, 50, 45, 70` ;
- infixe : `15, 25, 30, 40, 45, 50, 60, 70` ;
- suffixe : `15, 30, 25, 45, 50, 70, 60, 40`.

Dans le préfixe, la racine vient en premier ; dans le suffixe, elle vient en dernier ; dans l'infixe, les valeurs sortent triées.

## Exercice 5 : un arbre dégénéré

1. Chaque valeur est plus grande que la précédente : elle devient l'enfant droit de la dernière insérée.

```text
15
  \
   25
     \
      30
        \
         40
           \
            45
              \
               50
                 \
                  60
                    \
                     70
```

2. Pour chercher `70`, on visite les 8 noeuds : 8 comparaisons. Dans l'arbre équilibré du cours, la même recherche en visite 3. L'arbre dégénéré n'a plus aucun avantage sur une liste : la recherche est en `O(n)`.
3. L'ordre d'insertion décide de la forme. On évite le problème en insérant les valeurs dans un ordre mélangé, ou en utilisant une variante d'arbre qui se rééquilibre automatiquement.

## Exercice 6 : est-ce un tas ?

- Premier arbre : oui. `90` est plus grand que `70` et `80` ; `70` est plus grand que `40` et `60` ; `80` est plus grand que `50`. L'arbre est aussi presque complet.
- Second arbre : non. `85`, enfant de `70`, est plus grand que son parent. La règle « chaque noeud plus grand que ses enfants » n'est pas respectée.

## Exercice 7 : parcours en largeur sur une carte

1. Cases atteintes par niveau, à partir de la distance 3 déjà donnée :

| Niveau | Cases |
|---|---|
| 4 | (2, 2), (1, 3) |
| 5 | (3, 2), (1, 4) |
| 6 | (4, 2), (3, 3), (2, 4) |
| 7 | (3, 4) |
| 8 | (4, 4) |

2. `S` est à 8 déplacements de `T`. L'écart de colonnes et de lignes vaut `4 + 4 = 8` : ici, les murs n'obligent à aucun détour, un chemin direct existe, comme `(0,0)`, `(1,0)`, `(2,0)`, `(2,1)`, `(2,2)`, `(3,2)`, `(3,3)`, `(3,4)`, `(4,4)`.
3. La case `(4, 0)` n'est jamais atteinte : son voisin de gauche `(3, 0)` et son voisin du dessous `(4, 1)` sont des murs. Sa distance reste `-1`.

## Exercice 8 : contourner un mur

1. Sans tenir compte des murs, la distance est `|0 - 4| + |0 - 4| = 8`.
2. La vraie distance est 16. Le chemin suit toute la carte en serpentin :
   - de `(0, 0)` à `(4, 0)` : 4 déplacements ;
   - de `(4, 0)` à `(4, 2)` : 2 déplacements ;
   - de `(4, 2)` à `(0, 2)` : 4 déplacements ;
   - de `(0, 2)` à `(0, 4)` : 2 déplacements ;
   - de `(0, 4)` à `(4, 4)` : 4 déplacements.

   Le total est `4 + 2 + 4 + 2 + 4 = 16`.
3. Le parcours en largeur explore les cases par distance croissante en contournant les murs : il n'atteint `T` qu'après avoir exploré les 16 niveaux précédents, et la première fois qu'il la trouve, c'est par un plus court chemin. L'écart de colonnes et de lignes ne tient pas compte des murs : c'est un minimum, pas la vraie distance.
