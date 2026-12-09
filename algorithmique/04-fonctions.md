# 04 - Fonctions

## Objectifs du chapitre

- repérer un bloc d'instructions répété et en faire une fonction ;
- distinguer une fonction (qui retourne un résultat) d'une procédure (qui ne retourne rien) ;
- déclarer des paramètres, appeler une fonction et récupérer son résultat ;
- comprendre qu'une variable déclarée dans une fonction n'existe que là ;
- savoir qu'un paramètre est une copie de la valeur transmise.

## Comment éviter de réécrire le même bloc ?

Le robot doit souvent savoir combien de cases le séparent d'une destination. Sur une grille où l'on ne se déplace pas en diagonale, ce nombre est la somme de l'écart de colonnes et de l'écart de lignes :

```text
distance = |x1 - x2| + |y1 - y2|
```

Les barres désignent la **valeur absolue** : l'écart sans son signe (`|-4|` et `|4|` valent 4). Aucune instruction du pseudo-code ne la calcule, donc il faut l'écrire :

```text
Si x1 - x2 < 0 Alors
    horizontal <- -(x1 - x2)
Sinon
    horizontal <- x1 - x2
Fin Si
Si y1 - y2 < 0 Alors
    vertical <- -(y1 - y2)
Sinon
    vertical <- y1 - y2
Fin Si
distance <- horizontal + vertical
```

Les deux blocs sont identiques à un détail près. Si on recopie ce code à chaque fois qu'on a besoin d'une distance, l'algorithme s'allonge, et une erreur doit être corrigée à chaque endroit. La solution est de donner un nom à ce bloc et de l'appeler quand on en a besoin : c'est une **fonction**.

## La fonction : un bloc qui a un nom

Une **fonction** est un bloc d'instructions nommé. Elle reçoit des valeurs en entrée, les **paramètres**, et renvoie un **résultat** avec `Retourner`.

```text
Fonction absoluteValue(n : ENTIER) : ENTIER
Début
    Si n < 0 Alors
        Retourner -n
    Sinon
        Retourner n
    Fin Si
Fin Fonction
```

- La première ligne est la **signature** : le nom, les paramètres avec leur type, et le type du résultat après les deux-points.
- `Retourner` termine la fonction et renvoie la valeur à celui qui l'a appelée.

```mermaid
flowchart TD
    A([Début de absoluteValue]) --> B{"n inférieur à 0 ?"}
    B -- oui --> C["Retourner -n"]
    B -- non --> D["Retourner n"]
    C --> E([Fin])
    D --> E
```

### Appeler une fonction

On **appelle** une fonction en écrivant son nom, suivi entre parenthèses des valeurs à lui transmettre, les **arguments**. L'appel vaut le résultat retourné, qu'on peut ranger dans une variable ou utiliser dans un calcul.

```text
horizontal <- absoluteValue(-4)
```

Ici `-4` est l'argument. À l'intérieur de la fonction, le paramètre `n` prend cette valeur : `n` vaut `-4`, la condition `n < 0` est vraie et la fonction retourne `4`. `horizontal` reçoit `4`.

On distingue donc le **paramètre**, variable de la fonction (`n`), de l'**argument**, valeur fournie à l'appel (`-4`). Une même fonction peut être appelée avec des arguments différents : `absoluteValue(3)` retourne `3`.

### Une fonction qui en appelle une autre

La distance de notre problème s'écrit maintenant sans répétition :

```text
Fonction computeDistance(x1 : ENTIER, y1 : ENTIER, x2 : ENTIER, y2 : ENTIER) : ENTIER
Début
    Retourner absoluteValue(x1 - x2) + absoluteValue(y1 - y2)
Fin Fonction
```

Appelons `computeDistance(4, 3, 1, 1)` :

| Étape | Calcul | Valeur |
|---|---|---|
| 1 | `x1 - x2` donne `4 - 1` | 3 |
| 2 | `absoluteValue(3)` | 3 |
| 3 | `y1 - y2` donne `3 - 1` | 2 |
| 4 | `absoluteValue(2)` | 2 |
| 5 | `3 + 2` | 5 |

La fonction retourne `5`, soit exactement le nombre de pas de l'algorithme `GoTo` du chapitre 03 pour aller de `(4, 3)` à `(1, 1)`.

## Fonction ou procédure ?

Certains sous-programmes calculent une valeur : ce sont des **fonctions**. D'autres font une action sans rien renvoyer, comme afficher un message : ce sont des **procédures**.

```text
Procédure announceDelivery(clientName : CHAÎNE, steps : ENTIER)
Début
    afficher "Colis livré à", clientName, "en", steps, "pas"
Fin Procédure
```

Une procédure n'a pas de type de résultat et ne contient pas de `Retourner`. On l'appelle comme une instruction :

```text
Algorithme Report
Variables
    steps : ENTIER
Début
    steps <- computeDistance(4, 3, 1, 1)
    announceDelivery("Martin", steps)
Fin
```

L'algorithme affiche : `Colis livré à Martin en 5 pas`.

## Où vivent les variables ?

Les variables déclarées **dans** une fonction sont **locales** : elles n'existent que pendant l'exécution de cette fonction et personne d'autre ne peut les utiliser. Chaque appel repart avec des variables neuves.

```text
Fonction computeDistance(x1 : ENTIER, y1 : ENTIER, x2 : ENTIER, y2 : ENTIER) : ENTIER
Variables
    horizontal : ENTIER
    vertical : ENTIER
Début
    horizontal <- absoluteValue(x1 - x2)
    vertical <- absoluteValue(y1 - y2)
    Retourner horizontal + vertical
Fin Fonction
```

Dans cette version, `horizontal` et `vertical` ne sont connues que dans `computeDistance`. Un algorithme qui écrirait `afficher horizontal` après l'appel provoquerait une erreur : la variable n'existe plus.

C'est une qualité : deux fonctions peuvent utiliser un même nom de variable sans se gêner, et on peut comprendre une fonction sans lire le reste de l'algorithme. La partie de l'algorithme où une variable est utilisable s'appelle sa **portée**.

## Un paramètre est une copie

Quand on appelle une fonction, ses paramètres reçoivent une **copie** de la valeur de l'argument. Modifier le paramètre ne change pas la variable de celui qui appelle.

```text
Procédure addBonus(score : ENTIER)
Début
    score <- score + 10
Fin Procédure

Algorithme Bonus
Variables
    points : ENTIER
Début
    points <- 5
    addBonus(points)
    afficher points
Fin
```

L'algorithme affiche `5` : `addBonus` a modifié sa copie, pas `points`. Pour récupérer un résultat, il faut le retourner :

```text
Fonction addBonus(score : ENTIER) : ENTIER
Début
    Retourner score + 10
Fin Fonction
```

puis écrire `points <- addBonus(points)`, qui range `15` dans `points`. Ce comportement, le **passage par valeur**, s'applique aux nombres, aux textes et aux booléens. Les tableaux (chapitre 05) fonctionnent différemment.

## Bien écrire une fonction

- **Un nom qui dit ce qu'elle fait**, en anglais, de préférence avec un verbe : `computeDistance`, `isInsideGrid`.
- **Une seule tâche** : si on a du mal à la nommer, elle en fait peut-être deux.
- **Peu de paramètres** : plus il y en a, plus l'appel est difficile à lire.
- **Une fonction qu'on peut tester seule** : on choisit quelques valeurs, on calcule le résultat à la main, on vérifie. Par exemple `computeDistance(0, 0, 0, 0)` doit donner `0`.

## À retenir

- Une fonction est un bloc nommé qui reçoit des paramètres et retourne un résultat ; une procédure fait une action sans rien retourner.
- On appelle une fonction par son nom avec des arguments ; l'appel vaut son résultat.
- Les variables déclarées dans une fonction sont locales : elles disparaissent à la fin de l'appel.
- Un paramètre est une copie : la fonction ne modifie pas la variable de l'appelant (passage par valeur).
- Une fonction peut en appeler d'autres, ce qui évite de répéter du code.

## Exercices

Les corrigés sont dans [corriges/04-fonctions.md](./corriges/04-fonctions.md).

### Exercice 1 : suivre des appels

Donnez le résultat de chaque appel, avec les étapes de calcul pour les deux derniers.

1. `absoluteValue(-9)`
2. `absoluteValue(0)`
3. `computeDistance(2, 5, 6, 1)`
4. `computeDistance(9, 0, 0, 9)`

### Exercice 2 : écrire une fonction booléenne

La grille du robot va de 0 à 9 en colonnes et en lignes. Écrivez la fonction `isInsideGrid(x : ENTIER, y : ENTIER) : BOOLÉEN` qui retourne `Vrai` quand la position est dans la grille. Donnez le résultat attendu pour `(0, 0)`, `(9, 9)`, `(10, 3)`, `(-1, 0)` et `(5, 10)`.

### Exercice 3 : le paramètre est une copie

```text
Procédure addBonus(score : ENTIER)
Début
    score <- score + 10
Fin Procédure

Algorithme Test
Variables
    points : ENTIER
Début
    points <- 5
    addBonus(points)
    afficher points
Fin
```

1. Que cet algorithme affiche-t-il ? Pourquoi ?
2. Modifiez le code pour que `points` vaille `15` à la fin.

### Exercice 4 : un pas vers la destination

Écrivez la fonction `stepToward(position : ENTIER, target : ENTIER) : ENTIER` qui retourne la position après un pas vers la cible sur un seul axe : `position + 1` si `position` est inférieur à `target`, `position - 1` s'il est supérieur, et `position` sinon. Donnez le résultat de `stepToward(2, 5)`, `stepToward(7, 5)` et `stepToward(4, 4)`.

Réécrivez ensuite avec `stepToward` le bloc `Si ... Sinon Si ... Sinon` du chapitre 03 (quatre cas de déplacement, puis la livraison) : combien de lignes gagne-t-on ?

### Exercice 5 : la portée

```text
Fonction computeEnergy(distance : ENTIER) : ENTIER
Variables
    energy : ENTIER
Début
    energy <- distance * 2
    Retourner energy
Fin Fonction

Algorithme Battery
Début
    computeEnergy(5)
    afficher energy
Fin
```

1. Relevez les deux erreurs de l'algorithme `Battery`.
2. Corrigez-le pour qu'il affiche l'énergie nécessaire à une distance de 5.

### Exercice 6 : découper un problème

Pour préparer une tournée, on a besoin de : calculer la distance entre deux positions, vérifier qu'une position est dans la grille, calculer l'énergie consommée pour une distance donnée (2 unités par case), et afficher un résumé de la tournée. Pour chacun de ces besoins, indiquez s'il s'agit d'une fonction ou d'une procédure, proposez un nom, les paramètres avec leur type, et le type du résultat.
