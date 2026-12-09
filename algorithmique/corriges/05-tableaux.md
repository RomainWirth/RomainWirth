# Corrigés du chapitre 05

À consulter après avoir essayé les exercices.

## Exercice 1 : lire un tableau

1. `weights[0]` vaut `7`.
2. `weights[4]` vaut `6`.
3. `Taille(weights) - 1` vaut `4` : `weights[4]` vaut `6`. Cette écriture désigne toujours la dernière case, quelle que soit la taille.
4. `weights[1] + weights[2]` donne `3 + 9 = 12`.
5. `weights[5]` n'existe pas : les index valides vont de 0 à 4. L'accès est une erreur d'exécution.

## Exercice 2 : moyenne

```text
Algorithme MeanWeight
Variables
    weights : TABLEAU DE ENTIER
    total : ENTIER
    mean : RÉEL
Début
    weights <- [7, 3, 9, 4, 6]
    total <- 0
    Pour i allant de 0 jusqu'à Taille(weights) - 1
        total <- total + weights[i]
    Fin Pour
    mean <- total / Taille(weights)
    afficher mean
Fin
```

La somme vaut `29` et la division réelle `29 / 5` donne `5.8`. La variable doit être de type `RÉEL` : avec un `ENTIER`, on perdrait la partie décimale (la division entière, `29 DIV 5`, donnerait `5`).

## Exercice 3 : compter

```text
evenCount <- 0
Pour i allant de 0 jusqu'à Taille(weights) - 1
    Si weights[i] MOD 2 = 0 Alors
        evenCount <- evenCount + 1
    Fin Si
Fin Pour
afficher evenCount
```

Seuls `4` et `6` sont pairs : l'algorithme affiche `2`.

## Exercice 4 : le maximum et sa position

Initialisation : `maxWeight <- 7`, `maxIndex <- 0`.

| i | weights[i] | weights[i] > maxWeight ? | maxWeight | maxIndex |
|---|---|---|---|---|
| 1 | 3 | non | 7 | 0 |
| 2 | 9 | oui | 9 | 2 |
| 3 | 4 | non | 9 | 2 |
| 4 | 6 | non | 9 | 2 |

Résultat : le colis le plus lourd pèse `9`, à l'index `2`.

## Exercice 5 : une procédure qui modifie un tableau

```text
Procédure doubleAll(values : TABLEAU DE ENTIER)
Début
    Pour i allant de 0 jusqu'à Taille(values) - 1
        values[i] <- values[i] * 2
    Fin Pour
Fin Procédure
```

Après `doubleAll(weights)`, le tableau contient `[14, 6, 18, 8, 12]`.

La procédure reçoit une référence vers le tableau de l'appelant, pas une copie : en modifiant les cases, elle modifie le tableau d'origine. Il n'y a donc rien à retourner.

## Exercice 6 : insérer

1. Pas à pas, avec une boucle qui va de 2 à 5 :
   - i = 2 : `values[2] <- values[1]` donne `[7, 3, 3, 4, 6, 0]` ;
   - i = 3 : `values[3] <- values[2]` donne `[7, 3, 3, 3, 6, 0]` ;
   - i = 4 : `[7, 3, 3, 3, 3, 0]` ;
   - i = 5 : `[7, 3, 3, 3, 3, 3]` ;
   - `values[1] <- 8` donne `[7, 8, 3, 3, 3, 3]`.

   Le tableau final est `[7, 8, 3, 3, 3, 3]`.

2. Le décalage commence par le début : la valeur `3` est recopiée partout, et les valeurs `9`, `4` et `6` sont écrasées avant d'avoir été déplacées. Il faut décaler **en partant de la fin** :

```text
Pour i allant de 5 jusqu'à 2 pas -1
    values[i] <- values[i - 1]
Fin Pour
values[1] <- 8
```

Le tableau final est `[7, 8, 3, 9, 4, 6]`. Le dernier élément du tableau d'origine (la case libre `0`) disparaît, ce qui est voulu ici.
