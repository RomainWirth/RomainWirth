# 06 - Récursivité

## Objectifs du chapitre

- reconnaître un problème qui contient une version plus petite de lui-même ;
- écrire une fonction récursive avec son cas de base et son cas général ;
- suivre les appels grâce à la pile d'appels ;
- repérer une récursion qui ne s'arrête pas ;
- savoir quand une boucle suffit et quand la récursivité devient très coûteuse.

## Comment ramener le robot au dépôt sans boucle ?

Le robot est en `(x, y)` et doit rentrer au dépôt `(0, 0)`. Combien de pas lui faut-il ? Raisonnons ainsi :

- s'il est déjà au dépôt, il faut **0** pas ;
- sinon, il fait un pas vers le dépôt, puis il lui reste le même problème à résoudre depuis sa nouvelle case, **un pas plus près**.

La deuxième phrase définit le problème à l'aide de lui-même. Quand une solution s'exprime ainsi, on peut l'écrire avec une **fonction récursive** : une fonction qui s'appelle elle-même.

```text
Fonction stepsToDepot(x : ENTIER, y : ENTIER) : ENTIER
Début
    Si x = 0 ET y = 0 Alors
        Retourner 0
    Sinon Si x > 0 Alors
        Retourner 1 + stepsToDepot(x - 1, y)
    Sinon
        Retourner 1 + stepsToDepot(x, y - 1)
    Fin Si
Fin Fonction
```

Une fonction récursive contient toujours :

- un **cas de base** : une situation où la réponse est connue et où la fonction ne s'appelle plus (ici, le robot est au dépôt) ;
- un **cas général** : un appel à elle-même sur un problème **plus proche du cas de base** (ici, une case de moins à parcourir).

## Suivre les appels

Calculons `stepsToDepot(2, 1)`. La fonction attend le résultat de chaque appel avant de pouvoir répondre.

```text
stepsToDepot(2, 1) = 1 + stepsToDepot(1, 1)
                   = 1 + (1 + stepsToDepot(0, 1))
                   = 1 + (1 + (1 + stepsToDepot(0, 0)))
                   = 1 + (1 + (1 + 0))      cas de base atteint
                   = 1 + (1 + 1)
                   = 1 + 2
                   = 3
```

Il y a deux phases :

- la **descente** : les appels se succèdent jusqu'au cas de base, sans qu'aucun ne soit terminé ;
- la **remontée** : chaque appel reçoit le résultat de celui qu'il avait lancé et peut enfin calculer le sien.

Le résultat, `3`, est bien `x + y`. Une simple addition ferait le même travail : cet exemple sert à comprendre le mécanisme, pas à remplacer le calcul.

## La pile d'appels

Pendant la descente, chaque appel en attente doit être gardé en mémoire avec ses valeurs de `x` et `y`. L'ordinateur les range les uns sur les autres : c'est la **pile d'appels**. Le dernier appel lancé est le premier à se terminer. Cette organisation « dernier entré, premier sorti » s'appelle une **pile** (nous l'étudierons au chapitre 08).

| Moment | Appels en attente (du plus ancien au plus récent) |
|---|---|
| départ | `stepsToDepot(2, 1)` |
| descente | `stepsToDepot(2, 1)`, `stepsToDepot(1, 1)` |
| descente | `stepsToDepot(2, 1)`, `stepsToDepot(1, 1)`, `stepsToDepot(0, 1)` |
| cas de base | ..., `stepsToDepot(0, 0)` qui retourne `0` |
| remontée | les appels se terminent un par un, du plus récent au plus ancien |

Une récursion de profondeur `n` garde donc `n` appels en mémoire en même temps.

## Quand la récursion ne s'arrête pas

Que se passe-t-il avec `stepsToDepot(-1, 0)` ? Le cas de base n'est pas satisfait (`x` n'est pas 0), `x > 0` est faux, donc la fonction appelle `stepsToDepot(-1, -1)`, puis `stepsToDepot(-1, -2)`, et ainsi de suite : `y` s'éloigne de 0 au lieu de s'en approcher. Les appels s'empilent sans fin jusqu'à saturer la pile d'appels : le programme s'arrête avec une erreur de **dépassement de pile**.

Avant d'écrire une fonction récursive, on vérifie deux choses :

1. le cas de base existe ;
2. **pour toutes les valeurs prévues**, chaque appel se rapproche du cas de base.

Ici, il faudrait refuser les positions négatives ou les traiter à part.

## Récursivité ou boucle ?

Toute fonction récursive peut s'écrire avec une boucle, et inversement. Pour le retour au dépôt :

```text
Fonction stepsToDepotLoop(x : ENTIER, y : ENTIER) : ENTIER
Variables
    steps : ENTIER
Début
    steps <- 0
    Tant Que x > 0
        x <- x - 1
        steps <- steps + 1
    Fin Tant Que
    Tant Que y > 0
        y <- y - 1
        steps <- steps + 1
    Fin Tant Que
    Retourner steps
Fin Fonction
```

La boucle n'empile aucun appel. On préfère la récursivité quand elle rend la solution plus claire, en particulier pour les problèmes qui se découpent en sous-problèmes semblables ou pour les structures qui se contiennent elles-mêmes (les arbres, au chapitre 09).

## Combien de tournées possibles ? La factorielle

Le robot doit livrer `n` colis dans l'ordre de son choix. Combien d'ordres existent ?

- avec 1 colis : 1 ordre ;
- avec `n` colis, on choisit le premier parmi `n`, puis on ordonne les `n - 1` restants.

Le nombre d'ordres de `n` colis vaut donc `n` fois le nombre d'ordres de `n - 1` colis : c'est la **factorielle**, notée `n!`.

```text
Fonction countTours(n : ENTIER) : ENTIER
Début
    Si n <= 1 Alors
        Retourner 1
    Sinon
        Retourner n * countTours(n - 1)
    Fin Si
Fin Fonction
```

| Nombre de colis | Tournées possibles |
|---|---|
| 4 | 24 |
| 5 | 120 |
| 8 | 40 320 |
| 10 | 3 628 800 |
| 12 | 479 001 600 |
| 15 | 1 307 674 368 000 |

Si l'on essayait toutes les tournées en testant un million d'ordres par seconde, 12 colis demanderaient environ 8 minutes, et 15 colis plus de 15 jours. La croissance est vertigineuse : on retrouvera cette idée au chapitre suivant.

Attention aussi au type : dans de nombreux langages, l'entier standard (32 bits) est limité à environ 2,1 milliards. La factorielle de 13 (plus de 6 milliards) dépasse cette limite, et le résultat est alors faux sans aucun message d'erreur.

## Une récursion qui coûte cher

Quand une fonction s'appelle **deux fois**, le nombre d'appels peut exploser. Comptons les plus courts chemins du robot : combien de façons existe-t-il d'aller de `(0, 0)` à `(x, y)` en ne faisant que des pas vers la droite ou vers le bas ?

- si `x = 0` ou `y = 0`, il n'y a qu'un seul chemin (tout droit) ;
- sinon, le dernier pas arrive soit de la gauche, soit du haut.

```text
Fonction countRoutes(x : ENTIER, y : ENTIER) : ENTIER
Début
    Si x = 0 OU y = 0 Alors
        Retourner 1
    Sinon
        Retourner countRoutes(x - 1, y) + countRoutes(x, y - 1)
    Fin Si
Fin Fonction
```

Pour `countRoutes(2, 1)` :

```text
countRoutes(2, 1) = countRoutes(1, 1) + countRoutes(2, 0)
                  = (countRoutes(0, 1) + countRoutes(1, 0)) + 1
                  = (1 + 1) + 1
                  = 3
```

Il y a 3 chemins, et 5 appels ont été nécessaires. La fonction recalcule souvent les mêmes cases :

| Destination | Chemins | Appels |
|---|---|---|
| (2, 1) | 3 | 5 |
| (2, 2) | 6 | 11 |
| (4, 3) | 35 | 69 |
| (7, 7) | 3 432 | 6 863 |
| (9, 9) | 48 620 | 97 239 |

Le nombre d'appels croît bien plus vite que la taille de la grille. Mesurer ce coût est le sujet du chapitre 07.

## À retenir

- Une fonction récursive s'appelle elle-même sur un problème plus petit.
- Elle a un cas de base (elle s'arrête) et un cas général qui se rapproche du cas de base.
- Les appels en attente s'empilent dans la pile d'appels, puis se terminent du plus récent au plus ancien.
- Sans cas de base atteignable, la pile se remplit : dépassement de pile.
- Toute récursion peut s'écrire avec une boucle ; on choisit selon la clarté.
- Une fonction qui s'appelle plusieurs fois peut refaire les mêmes calculs et devenir très coûteuse.

## Exercices

Les corrigés sont dans [corriges/06-recursivite.md](./corriges/06-recursivite.md).

### Exercice 1 : suivre les appels

1. Développez `stepsToDepot(0, 2)` comme dans le cours, étape par étape.
2. Donnez le résultat de `stepsToDepot(0, 0)`. Combien d'appels a-t-il fallu ?

### Exercice 2 : somme des chiffres

Le numéro d'une commande est un entier, par exemple `472`. Écrivez la fonction récursive `sumDigits(n : ENTIER) : ENTIER` qui retourne la somme de ses chiffres (`4 + 7 + 2`). Indices : `n MOD 10` donne le dernier chiffre et `n DIV 10` supprime le dernier chiffre. Quel est le cas de base ? Donnez `sumDigits(472)`, `sumDigits(9)` et `sumDigits(1005)`.

### Exercice 3 : tournées possibles

1. Combien de tournées différentes existe-t-il pour 4 colis ? Pour 6 colis ?
2. Avec un million de tournées testées par seconde, combien de temps faut-il pour tester toutes les tournées de 12 colis ?
3. Pourquoi ne peut-on pas, en pratique, tester toutes les tournées de 15 colis ?

### Exercice 4 : compter les chemins

1. Développez `countRoutes(2, 1)` en listant les appels. Combien y en a-t-il ?
2. Combien de chemins pour aller de `(0, 0)` à `(2, 2)` ? Vérifiez en dessinant la grille 3 par 3 des positions.

### Exercice 5 : chasse à l'erreur

```text
Procédure deliverAll(count : ENTIER)
Début
    Si count != 0 Alors
        deliver
        deliverAll(count - 1)
    Fin Si
Fin Procédure
```

1. Que fait `deliverAll(3)` ?
2. Que se passe-t-il pour `deliverAll(-1)` ?
3. Corrigez la procédure.

### Exercice 6 : de la récursion à la boucle

Réécrivez `sumDigits` sans récursivité, avec une boucle `Tant Que`. Déroulez-la pour `472`.
