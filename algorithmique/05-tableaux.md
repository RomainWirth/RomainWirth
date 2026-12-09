# 05 - Tableaux

## Objectifs du chapitre

- ranger plusieurs valeurs du même type dans une seule variable ;
- lire et modifier un élément grâce à son index ;
- parcourir un tableau avec une boucle `Pour` ;
- écrire les parcours classiques : somme, comptage, maximum ;
- comprendre qu'un tableau transmis à une fonction n'est pas copié ;
- mesurer pourquoi insérer au milieu d'un tableau coûte cher.

## Comment retenir dix colis sans dix variables ?

Le robot part avec cinq colis. Pour mémoriser leurs poids, on pourrait écrire :

```text
weight1 <- 7
weight2 <- 3
weight3 <- 9
weight4 <- 4
weight5 <- 6
```

Calculer le poids total oblige à écrire `weight1 + weight2 + weight3 + weight4 + weight5`. Avec cinquante colis, ce n'est plus tenable, et l'on ne peut pas non plus écrire une boucle qui passerait d'un nom de variable au suivant.

Il faut une variable qui contienne **plusieurs valeurs** et dont on peut choisir la case par un numéro : c'est un **tableau**.

## Le tableau : des cases numérotées

Un **tableau** est une suite de cases du même type, rangées dans une seule variable. Chaque case est repérée par son **index** (ou indice), et **la première case porte l'index 0**.

```text
Variables
    weights : TABLEAU DE ENTIER
Début
    weights <- [7, 3, 9, 4, 6]
```

| Index | 0 | 1 | 2 | 3 | 4 |
|---|---|---|---|---|---|
| Valeur | 7 | 3 | 9 | 4 | 6 |

- `weights[0]` vaut `7`, `weights[3]` vaut `4`.
- `Taille(weights)` vaut `5`.
- Les index valides vont de `0` à `Taille(weights) - 1`, donc de 0 à 4. Lire `weights[5]` est une **erreur**, car la case n'existe pas. Dans un programme réel, c'est une cause fréquente de plantage.

On modifie une case comme une variable :

```text
weights[1] <- 8
```

Le tableau contient alors `[7, 8, 9, 4, 6]`.

## Parcourir un tableau

Pour traiter toutes les cases, on utilise une boucle `Pour` dont la variable est l'index. Elle part de `0` et va jusqu'à `Taille(weights) - 1`.

### Calculer une somme

```text
Algorithme TotalWeight
Variables
    weights : TABLEAU DE ENTIER
    total : ENTIER
Début
    weights <- [7, 3, 9, 4, 6]
    total <- 0
    Pour i allant de 0 jusqu'à Taille(weights) - 1
        total <- total + weights[i]
    Fin Pour
    afficher total
Fin
```

```mermaid
flowchart TD
    A([Début]) --> B["total ← 0 ; i ← 0"]
    B --> C{"i inférieur ou égal à 4 ?"}
    C -- oui --> D["total ← total + weights[i]"]
    D --> E["i ← i + 1"]
    E --> C
    C -- non --> F["afficher total"]
    F --> G([Fin])
```

| i | weights[i] | total après le tour |
|---|---|---|
| 0 | 7 | 7 |
| 1 | 3 | 10 |
| 2 | 9 | 19 |
| 3 | 4 | 23 |
| 4 | 6 | 29 |

L'algorithme affiche `29`. Les bornes de `Pour` sont incluses : `i` prend bien les cinq valeurs de 0 à 4.

### Compter les éléments qui répondent à un critère

On combine la boucle et une décision. Combien de colis pèsent plus de 5 kg ?

```text
heavyCount <- 0
Pour i allant de 0 jusqu'à Taille(weights) - 1
    Si weights[i] > 5 Alors
        heavyCount <- heavyCount + 1
    Fin Si
Fin Pour
```

Les colis de 7, 9 et 6 kg sont concernés : `heavyCount` vaut `3`.

### Trouver le maximum

On part du premier élément, puis on le remplace chaque fois qu'on en voit un plus grand. Le piège serait d'initialiser `maxWeight` à `0` : cela échoue si toutes les valeurs sont négatives. Prendre le premier élément fonctionne toujours.

```text
maxWeight <- weights[0]
maxIndex <- 0
Pour i allant de 1 jusqu'à Taille(weights) - 1
    Si weights[i] > maxWeight Alors
        maxWeight <- weights[i]
        maxIndex <- i
    Fin Si
Fin Pour
```

Sur notre tableau, `maxWeight` vaut `9` et `maxIndex` vaut `2`. La boucle commence à `1` car la case `0` a déjà servi à initialiser.

Ces trois parcours (somme, comptage, maximum) ont la même forme : une variable de résultat initialisée avant la boucle, puis mise à jour à chaque tour.

## Le tableau passé à une fonction

Au chapitre 04, un paramètre était une copie de l'argument. Pour un tableau, ce n'est **pas** le cas : la fonction reçoit le tableau lui-même, ou plus exactement une référence vers lui. Si elle modifie une case, **le tableau de l'appelant est modifié**.

```text
Procédure addBonusToAll(values : TABLEAU DE ENTIER)
Début
    Pour i allant de 0 jusqu'à Taille(values) - 1
        values[i] <- values[i] + 10
    Fin Pour
Fin Procédure
```

Après l'appel `addBonusToAll(weights)` sur `[7, 3, 9, 4, 6]`, le tableau `weights` contient `[17, 13, 19, 14, 16]`, même si la procédure ne retourne rien.

| Type de variable | Ce que reçoit la fonction | Modifier le paramètre... |
|---|---|---|
| nombre, texte, booléen | une copie de la valeur | ...ne change pas la variable de l'appelant |
| tableau | une référence vers le même tableau | ...modifie le tableau de l'appelant |

C'est pratique, car on évite de recopier de gros tableaux, mais il faut y penser : une fonction qui doit laisser son tableau intact doit en travailler sur une copie.

## Insérer un élément coûte cher

Un tableau a une taille fixe et ses cases se suivent. Pour insérer une valeur au milieu, il faut **décaler** les éléments suivants.

Insérons `8` à l'index 1 dans `[7, 3, 9, 4, 6, 0]` (la dernière case est libre) :

```text
Pour i allant de 5 jusqu'à 2 pas -1
    values[i] <- values[i - 1]
Fin Pour
values[1] <- 8
```

On décale en partant **de la fin** : chaque valeur est recopiée dans la case de droite avant d'être écrasée.

| Étape | Tableau |
|---|---|
| départ | `[7, 3, 9, 4, 6, 0]` |
| i = 5 | `[7, 3, 9, 4, 6, 6]` |
| i = 4 | `[7, 3, 9, 4, 4, 6]` |
| i = 3 | `[7, 3, 9, 9, 4, 6]` |
| i = 2 | `[7, 3, 3, 9, 4, 6]` |
| `values[1] <- 8` | `[7, 8, 3, 9, 4, 6]` |

Dans le pire cas (insertion en début de tableau), on déplace tous les éléments : le coût croît avec la taille du tableau. Nous mesurerons cela au chapitre 07, et le chapitre 08 présente une structure qui évite ces décalages.

## Un tableau de tableaux : la grille

Les cases de la grille peuvent aussi se ranger dans un tableau à deux index, un par axe : un **tableau à deux dimensions**. Ici, `walls[x][y]` vaut `Vrai` s'il y a un mur sur la case de colonne `x` et de ligne `y`.

```text
Si walls[3][5] Alors
    afficher "Mur en (3, 5)"
Fin Si
```

On le parcourt avec deux boucles `Pour` imbriquées, comme au chapitre 03 : l'une pour les colonnes, l'autre pour les lignes.

## À retenir

- Un tableau range plusieurs valeurs de même type ; on accède à une case par son index, qui commence à `0`.
- Les index valides vont de `0` à `Taille(tableau) - 1` ; en dehors, c'est une erreur.
- On parcourt un tableau avec `Pour i allant de 0 jusqu'à Taille(tableau) - 1`.
- Somme, comptage et maximum suivent le même schéma : un résultat initialisé avant la boucle et mis à jour à chaque tour.
- Un tableau passé à une fonction n'est pas copié : la fonction peut le modifier.
- Insérer au milieu oblige à décaler les éléments suivants, en partant de la fin.

## Exercices

Les corrigés sont dans [corriges/05-tableaux.md](./corriges/05-tableaux.md).

### Exercice 1 : lire un tableau

Soit `weights <- [7, 3, 9, 4, 6]`. Donnez la valeur de :

1. `weights[0]`
2. `weights[4]`
3. `weights[Taille(weights) - 1]`
4. `weights[1] + weights[2]`
5. `weights[5]` : que se passe-t-il ?

### Exercice 2 : moyenne

Écrivez un algorithme qui calcule le poids moyen des colis du tableau `weights`. Quel type doit avoir la variable qui reçoit la moyenne ? Donnez le résultat.

### Exercice 3 : compter

Écrivez un algorithme qui compte combien de colis ont un poids pair. Donnez le résultat pour `[7, 3, 9, 4, 6]`. Indice : un nombre est pair si son reste dans la division par 2 vaut 0.

### Exercice 4 : le maximum et sa position

Déroulez l'algorithme de recherche du maximum sur `[7, 3, 9, 4, 6]` en notant, à chaque tour, `i`, `weights[i]`, `maxWeight` et `maxIndex`.

### Exercice 5 : une procédure qui modifie un tableau

Écrivez la procédure `doubleAll(values : TABLEAU DE ENTIER)` qui double chaque case. Donnez le contenu de `weights` après `doubleAll(weights)`. Pourquoi la procédure n'a-t-elle pas besoin de retourner quelque chose ?

### Exercice 6 : insérer

On veut insérer `8` à l'index 1 dans `[7, 3, 9, 4, 6, 0]`. Un élève écrit :

```text
Pour i allant de 2 jusqu'à 5
    values[i] <- values[i - 1]
Fin Pour
values[1] <- 8
```

1. Quel est le contenu du tableau à la fin ?
2. Expliquez l'erreur et corrigez le code.
