# 10 - Tris

## Objectifs du chapitre

- comprendre pourquoi on trie et ce qu'on compte pour comparer deux tris ;
- dérouler à la main le tri par sélection, le tri par insertion et le tri à bulles ;
- comprendre le principe du tri fusion (diviser pour régner) ;
- connaître les autres tris efficaces et choisir un tri selon le contexte ;
- savoir ce qu'est un tri « en place ».

## Dans quel ordre livrer ?

Le robot a cinq colis, chacun avec une heure limite de livraison. Il vaut mieux commencer par les plus urgents, donc **trier** les heures limites de la plus proche à la plus éloignée :

```text
avant : [14, 9, 17, 11, 8]
après : [8, 9, 11, 14, 17]
```

**Trier**, c'est réorganiser des données selon un ordre : croissant, alphabétique, chronologique ou selon un critère propre à l'application (les colis les plus lourds d'abord, les livraisons les plus proches d'abord). Le tri a une utilité directe : la recherche dichotomique (chapitre 07) exige un tableau trié, et le parcours infixe d'un arbre de recherche (chapitre 09) produit des valeurs triées.

Il existe de nombreux algorithmes de tri. Tous produisent le même résultat, mais à des coûts très différents. Pour les comparer, on **compte les comparaisons** (une valeur est-elle plus petite qu'une autre ?) et les **échanges ou déplacements** de valeurs. Changer de critère de tri ne change que la comparaison : l'organisation de l'algorithme reste la même.

## Échanger deux valeurs

Presque tous les tris échangent deux cases. Comme au chapitre 02, il faut une variable temporaire : sans elle, la première affectation écraserait une valeur avant qu'on l'ait sauvegardée.

```text
temp <- values[i]
values[i] <- values[j]
values[j] <- temp
```

## Le tri par sélection

Principe : à chaque tour, on cherche la **plus petite valeur** de la partie non triée, et on la place au début de cette partie.

```text
Procédure selectionSort(values : TABLEAU DE ENTIER)
Variables
    minIndex : ENTIER
    temp : ENTIER
Début
    Pour i allant de 0 jusqu'à Taille(values) - 2
        minIndex <- i
        Pour j allant de i + 1 jusqu'à Taille(values) - 1
            Si values[j] < values[minIndex] Alors
                minIndex <- j
            Fin Si
        Fin Pour
        Si minIndex != i Alors
            temp <- values[i]
            values[i] <- values[minIndex]
            values[minIndex] <- temp
        Fin Si
    Fin Pour
Fin Procédure
```

La boucle intérieure est la recherche du minimum du chapitre 05, appliquée à la partie non triée. Sur `[14, 9, 17, 11, 8]` :

| Tour (`i`) | Plus petite valeur de la partie non triée | Échange | Tableau (partie triée à gauche du `\|`) |
|---|---|---|---|
| 0 | 8 (index 4) | cases 0 et 4 | [8 \| 9, 17, 11, 14] |
| 1 | 9 (index 1) | aucun | [8, 9 \| 17, 11, 14] |
| 2 | 11 (index 3) | cases 2 et 3 | [8, 9, 11 \| 17, 14] |
| 3 | 14 (index 4) | cases 3 et 4 | [8, 9, 11, 14, 17] |

Il y a eu 4 tours, 3 échanges et `4 + 3 + 2 + 1 = 10` comparaisons. Pour `n` éléments, le tri par sélection fait toujours `(n - 1) + (n - 2) + ... + 1 = n(n - 1) / 2` comparaisons, quel que soit l'ordre de départ : même sur un tableau déjà trié, il refait toutes les recherches.

| n | 5 | 10 | 100 | 1 000 |
|---|---|---|---|---|
| comparaisons | 10 | 45 | 4 950 | 499 500 |

Doubler `n` multiplie les comparaisons par environ 4 : la complexité est `O(n²)`.

## Le tri par insertion

Principe : on construit une partie triée à gauche, et on **insère** chaque nouvelle valeur à sa place dans cette partie, comme on range des cartes dans sa main. Pour faire de la place, on décale vers la droite les valeurs plus grandes.

```text
Procédure insertionSort(values : TABLEAU DE ENTIER)
Variables
    key : ENTIER
    j : ENTIER
Début
    Pour i allant de 1 jusqu'à Taille(values) - 1
        key <- values[i]
        j <- i - 1
        Tant Que j >= 0 ET values[j] > key
            values[j + 1] <- values[j]
            j <- j - 1
        Fin Tant Que
        values[j + 1] <- key
    Fin Pour
Fin Procédure
```

On suppose que `ET` s'arrête dès que sa première condition est fausse : quand `j` vaut `-1`, `values[j]` n'est pas lu.

Sur `[13, 7, 10, 4, 9]` :

| Tour (`i`) | Valeur insérée (`key`) | Décalages | Tableau (partie triée à gauche du `\|`) |
|---|---|---|---|
| 1 | 7 | 13 | [7, 13 \| 10, 4, 9] |
| 2 | 10 | 13 | [7, 10, 13 \| 4, 9] |
| 3 | 4 | 13, 10, 7 | [4, 7, 10, 13 \| 9] |
| 4 | 9 | 13, 10 | [4, 7, 9, 10, 13] |

On compte 9 comparaisons et 7 décalages. Contrairement à la sélection, le tri par insertion **dépend de l'ordre de départ** :

- tableau déjà trié : chaque valeur n'est comparée qu'une fois, soit `n - 1` comparaisons (99 pour `n = 100`) ;
- tableau trié à l'envers : chaque valeur est décalée jusqu'au début, soit `n(n - 1) / 2` comparaisons (4 950 pour `n = 100`).

Le meilleur cas est en `O(n)`, le pire cas en `O(n²)`. C'est un bon choix pour de petits tableaux ou des données presque triées.

## Le tri à bulles

Principe : on parcourt le tableau en comparant chaque paire de voisins, et on les échange s'ils sont dans le mauvais ordre. Après un parcours, la plus grande valeur est arrivée à la fin, comme une bulle qui remonte.

```text
Procédure bubbleSort(values : TABLEAU DE ENTIER)
Variables
    temp : ENTIER
Début
    Pour pass allant de 1 jusqu'à Taille(values) - 1
        Pour j allant de 0 jusqu'à Taille(values) - pass - 1
            Si values[j] > values[j + 1] Alors
                temp <- values[j]
                values[j] <- values[j + 1]
                values[j + 1] <- temp
            Fin Si
        Fin Pour
    Fin Pour
Fin Procédure
```

À chaque passe, la fin du tableau est déjà triée : on raccourcit donc le parcours (`Taille(values) - pass - 1`). Sur `[6, 2, 5, 3]` :

| Passe | Comparaisons | Tableau à la fin de la passe |
|---|---|---|
| 1 | 6 et 2 (échange), 6 et 5 (échange), 6 et 3 (échange) | [2, 5, 3, 6] |
| 2 | 2 et 5 (rien), 5 et 3 (échange) | [2, 3, 5, 6] |
| 3 | 2 et 3 (rien) | [2, 3, 5, 6] |

Au total : 6 comparaisons et 4 échanges. Le tri à bulles est simple, mais il fait en général beaucoup d'échanges : il est en `O(n²)`, comme les deux précédents.

## Aller plus vite : diviser pour régner

Les trois tris précédents deviennent lents quand `n` grandit : pour 1 000 éléments, il faut environ 500 000 comparaisons. Pour faire beaucoup mieux, on utilise le principe **diviser pour régner** : on découpe le problème en morceaux plus petits, on résout chaque morceau, puis on assemble les résultats. C'est une application de la récursivité (chapitre 06).

### Le tri fusion

1. on coupe le tableau en deux moitiés ;
2. on trie chaque moitié, récursivement ;
3. on **fusionne** les deux moitiés triées en un seul tableau trié.

```text
Fonction mergeSort(values : TABLEAU DE ENTIER) : TABLEAU DE ENTIER
Début
    Si Taille(values) <= 1 Alors
        Retourner values
    Fin Si
    middle <- Taille(values) DIV 2
    left <- mergeSort(première moitié de values)
    right <- mergeSort(seconde moitié de values)
    Retourner merge(left, right)
Fin Fonction
```

Le cas de base est le tableau d'au plus un élément, déjà trié. Le travail se fait dans la fusion de deux tableaux **déjà triés** : on compare leurs premiers éléments et on prend le plus petit, jusqu'à épuiser l'un des deux.

```text
Fonction merge(left : TABLEAU DE ENTIER, right : TABLEAU DE ENTIER) : TABLEAU DE ENTIER
Variables
    i : ENTIER
    j : ENTIER
    result : TABLEAU DE ENTIER
Début
    i <- 0
    j <- 0
    result <- tableau vide
    Tant Que i < Taille(left) ET j < Taille(right)
        Si left[i] <= right[j] Alors
            ajouter left[i] à result
            i <- i + 1
        Sinon
            ajouter right[j] à result
            j <- j + 1
        Fin Si
    Fin Tant Que
    Tant Que i < Taille(left)
        ajouter left[i] à result
        i <- i + 1
    Fin Tant Que
    Tant Que j < Taille(right)
        ajouter right[j] à result
        j <- j + 1
    Fin Tant Que
    Retourner result
Fin Fonction
```

Fusionnons `[9, 14, 17]` et `[8, 11, 15]` :

| Comparaison | Valeur prise | Résultat |
|---|---|---|
| 9 et 8 | 8 | [8] |
| 9 et 11 | 9 | [8, 9] |
| 14 et 11 | 11 | [8, 9, 11] |
| 14 et 15 | 14 | [8, 9, 11, 14] |
| 17 et 15 | 15 | [8, 9, 11, 14, 15] |
| la seconde moitié est épuisée | 17 (reste de la première) | [8, 9, 11, 14, 15, 17] |

Cinq comparaisons suffisent. Pour trier `[14, 9, 17, 11, 8, 15]`, on coupe en `[14, 9, 17]` et `[11, 8, 15]`, on trie chaque moitié (ce qui donne `[9, 14, 17]` et `[8, 11, 15]`), puis on les fusionne.

Pourquoi est-ce rapide ? On peut couper `n` éléments en deux environ `log n` fois avant d'obtenir des morceaux d'un élément, et chaque niveau de découpage fusionne au total `n` éléments : le coût est en `O(n log n)`. Pour 1 000 éléments, cela fait environ 10 000 opérations au lieu de 500 000. En contrepartie, la fusion crée de nouveaux tableaux : il faut de la mémoire supplémentaire en `O(n)`.

### Le tri rapide

On choisit une valeur appelée **pivot**, on place à gauche les valeurs plus petites et à droite les plus grandes, puis on trie récursivement chacune des deux parties. En moyenne, il est en `O(n log n)` et travaille presque en place ; mais avec de mauvais pivots (par exemple toujours la plus petite valeur sur un tableau déjà trié), il retombe à `O(n²)`.

### Le tri par tas

Il construit un tas (chapitre 09), puis retire à chaque tour le plus grand élément pour le placer à la fin. Il est en `O(n log n)` dans tous les cas et travaille en place.

## Comparer les tris

| Tri | Pire cas | Cas moyen | Mémoire supplémentaire |
|---|---|---|---|
| Sélection | `O(n²)` | `O(n²)` | `O(1)` |
| Insertion | `O(n²)` | `O(n²)` | `O(1)` |
| Bulles | `O(n²)` | `O(n²)` | `O(1)` |
| Fusion | `O(n log n)` | `O(n log n)` | `O(n)` |
| Rapide | `O(n²)` | `O(n log n)` | `O(log n)` en moyenne |
| Tas | `O(n log n)` | `O(n log n)` | `O(1)` |

Un tri qui n'a pas besoin d'une copie du tableau, c'est-à-dire de mémoire supplémentaire proportionnelle à `n`, est dit **en place**.

Il n'y a pas de meilleur tri dans l'absolu :

- pour de petits tableaux ou des données presque triées, un tri simple comme l'insertion suffit ;
- pour de grandes quantités de données, on choisit un tri en `O(n log n)` ;
- si la mémoire est limitée et qu'on veut une garantie sur le pire cas, le tri par tas convient.

La plupart des langages fournissent un tri déjà écrit, en `O(n log n)`. Comprendre les tris sert à choisir et à utiliser ces outils en connaissance de cause, et à reconnaître les principes qu'ils emploient.

## À retenir

- Trier réorganise des données selon un ordre ; on compare les tris en comptant comparaisons et échanges.
- Sélection, insertion et bulles sont en `O(n²)` : simples, mais lents pour de grandes quantités de données.
- Le tri par insertion est rapide sur des données presque triées (`n - 1` comparaisons sur un tableau trié).
- Fusion, rapide et tas sont en `O(n log n)` en général ; fusion et rapide sont récursifs.
- Le tri fusion coupe en deux, trie chaque moitié, puis fusionne deux tableaux triés.
- Un tri « en place » n'utilise pas de mémoire supplémentaire proportionnelle à `n`.

## Exercices

Les corrigés sont dans [corriges/10-tris.md](./corriges/10-tris.md).

### Exercice 1 : tri par sélection

Déroulez le tri par sélection sur `[12, 5, 16, 3, 9]`. Pour chaque tour, donnez la plus petite valeur de la partie non triée, l'échange éventuel et l'état du tableau. Combien y a-t-il de comparaisons ? D'échanges ?

### Exercice 2 : tri par insertion

Déroulez le tri par insertion sur `[8, 3, 6, 1, 7]`. Pour chaque tour, donnez la valeur insérée, les valeurs décalées et l'état du tableau.

### Exercice 3 : tri à bulles

Déroulez le tri à bulles sur `[4, 1, 3, 2]`. Combien de comparaisons et d'échanges ?

### Exercice 4 : compter

1. Combien de comparaisons fait le tri par sélection sur 20 éléments ? Sur 200 ?
2. Ce nombre change-t-il si le tableau est déjà trié ? Pourquoi ?
3. Quand on passe de 20 à 200 éléments, par combien environ le nombre de comparaisons est-il multiplié ?

### Exercice 5 : le meilleur et le pire cas de l'insertion

Combien de comparaisons fait le tri par insertion sur `[3, 5, 8, 11, 14]` ? Et sur `[14, 11, 8, 5, 3]` ? Quelle est la différence entre les deux tableaux ?

### Exercice 6 : fusionner

Fusionnez les deux tableaux triés `[2, 7, 10]` et `[4, 5, 12]`, en détaillant chaque comparaison. Combien de comparaisons ?

### Exercice 7 : choisir un tri

Pour chaque situation, proposez un tri adapté et justifiez-le :

1. un tableau de 12 colis, déjà presque trié, auquel on ajoute un nouveau colis ;
2. un million de commandes à trier une fois par jour, sans contrainte de mémoire ;
3. un petit système embarqué avec très peu de mémoire, qui doit garantir un temps maximal.
