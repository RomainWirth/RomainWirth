# Corrigés du chapitre 06

À consulter après avoir essayé les exercices.

## Exercice 1 : suivre les appels

1. `stepsToDepot(0, 2)` : `x` vaut 0, donc la branche `x > 0` est fausse et on avance sur `y`.

```text
stepsToDepot(0, 2) = 1 + stepsToDepot(0, 1)
                   = 1 + (1 + stepsToDepot(0, 0))
                   = 1 + (1 + 0)
                   = 2
```

2. `stepsToDepot(0, 0)` retourne `0` : c'est le cas de base. Un seul appel suffit.

## Exercice 2 : somme des chiffres

Le cas de base : quand `n` n'a qu'un chiffre (`n < 10`), la somme des chiffres est `n` lui-même.

```text
Fonction sumDigits(n : ENTIER) : ENTIER
Début
    Si n < 10 Alors
        Retourner n
    Sinon
        Retourner (n MOD 10) + sumDigits(n DIV 10)
    Fin Si
Fin Fonction
```

Le cas général s'appelle sur `n DIV 10`, qui a un chiffre de moins : on se rapproche bien du cas de base.

```text
sumDigits(472) = 2 + sumDigits(47)
               = 2 + (7 + sumDigits(4))
               = 2 + (7 + 4)
               = 13
```

- `sumDigits(472)` vaut `13` ;
- `sumDigits(9)` vaut `9` (cas de base) ;
- `sumDigits(1005)` vaut `5 + sumDigits(100)`, puis `0 + sumDigits(10)`, puis `0 + sumDigits(1)`, soit `5 + 0 + 0 + 1 = 6`.

## Exercice 3 : tournées possibles

1. 4 colis : `4 * 3 * 2 * 1 = 24` tournées. 6 colis : `6 * 5 * 4 * 3 * 2 * 1 = 720` tournées.
2. 12 colis donnent `479 001 600` tournées. À un million par seconde, il faut `479` secondes, soit environ 8 minutes.
3. 15 colis donnent `1 307 674 368 000` tournées, soit environ 1,3 million de secondes à un million de tournées par seconde, donc plus de 15 jours. Chaque colis supplémentaire multiplie le temps : trois colis de plus nous font passer de 8 minutes à plus de 15 jours. Il faut des méthodes plus malignes qu'un essai de toutes les tournées.

## Exercice 4 : compter les chemins

1. Appels de `countRoutes(2, 1)` :
   - `countRoutes(2, 1)` appelle `countRoutes(1, 1)` et `countRoutes(2, 0)` ;
   - `countRoutes(1, 1)` appelle `countRoutes(0, 1)` et `countRoutes(1, 0)` ;
   - `countRoutes(0, 1)`, `countRoutes(1, 0)` et `countRoutes(2, 0)` sont des cas de base et retournent `1`.

   Cela fait 5 appels. Résultat : `(1 + 1) + 1 = 3`.

2. `countRoutes(2, 2)` appelle `countRoutes(1, 2)` et `countRoutes(2, 1)` :
   - `countRoutes(2, 1)` vaut `3` (question précédente) ;
   - `countRoutes(1, 2)` vaut aussi `3`, par symétrie ;
   - le résultat est `3 + 3 = 6` chemins, avec 11 appels en tout.

   Vérification sur la grille : en notant D un pas à droite et B un pas vers le bas, les chemins sont `DDBB`, `DBDB`, `DBBD`, `BDDB`, `BDBD`, `BBDD`. On en trouve bien 6.

## Exercice 5 : chasse à l'erreur

1. `deliverAll(3)` livre un colis, puis appelle `deliverAll(2)`, puis `deliverAll(1)`, puis `deliverAll(0)` qui ne fait rien : trois livraisons au total.
2. Avec `-1`, la condition `count != 0` est vraie, la procédure livre, puis appelle `deliverAll(-2)`, `deliverAll(-3)`, etc. Le compteur s'éloigne de 0 : le cas de base n'est jamais atteint, la pile se remplit et le programme s'arrête avec un dépassement de pile (après avoir livré un nombre absurde de colis).
3. Il faut tester que `count` est strictement positif :

```text
Procédure deliverAll(count : ENTIER)
Début
    Si count > 0 Alors
        deliver
        deliverAll(count - 1)
    Fin Si
Fin Procédure
```

Pour toute valeur négative ou nulle, la procédure s'arrête immédiatement.

## Exercice 6 : de la récursion à la boucle

```text
Fonction sumDigitsLoop(n : ENTIER) : ENTIER
Variables
    total : ENTIER
Début
    total <- 0
    Tant Que n > 0
        total <- total + (n MOD 10)
        n <- n DIV 10
    Fin Tant Que
    Retourner total
Fin Fonction
```

Pour `472` :

| Tour | n au début | n MOD 10 | total | n après |
|---|---|---|---|---|
| 1 | 472 | 2 | 2 | 47 |
| 2 | 47 | 7 | 9 | 4 |
| 3 | 4 | 4 | 13 | 0 |

La boucle s'arrête car `n` vaut `0` : le résultat est `13`, comme avec la version récursive. Dans ce cas, la boucle est aussi simple et n'empile aucun appel.
