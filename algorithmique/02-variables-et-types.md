# 02 - Variables et types

## Objectifs du chapitre

- expliquer à quoi sert une variable et comment elle évolue pendant l'exécution ;
- utiliser l'affectation sans la confondre avec la comparaison ;
- choisir le bon type pour une information ;
- calculer avec les opérateurs, y compris la division entière ;
- écrire un algorithme qui lit et affiche des valeurs.

## Comment le robot retient-il où il est ?

Au chapitre 01, le robot recevait des ordres sans jamais savoir où il se trouvait. Or pour décider s'il est arrivé, ou combien de cases il lui reste à parcourir, il doit **retenir** sa position. C'est le rôle de la mémoire de l'algorithme.

## La variable : une valeur sous un nom

Une **variable** est un emplacement de la mémoire auquel on donne un nom. Elle contient une valeur, et cette valeur peut changer pendant l'exécution.

Pour le robot, deux variables suffisent à retenir sa position :

| Nom | Valeur au départ | Rôle |
|---|---|---|
| `robotX` | 0 | la colonne où se trouve le robot |
| `robotY` | 0 | la ligne où se trouve le robot |

Une variable a donc trois caractéristiques : un **nom**, une **valeur** et un **type** (on y vient plus bas). Le nom doit dire ce que la variable représente : `robotX` se comprend tout de suite, `a` ou `v2` obligent à deviner.

## L'affectation : ranger une valeur

Ranger une valeur dans une variable s'appelle l'**affectation**. Elle se note avec la flèche `<-`, qui se lit « reçoit » :

```text
robotX <- 3
```

`robotX` reçoit la valeur 3. Ce qui se trouvait avant dans `robotX` est remplacé.

Le côté droit peut être un calcul qui utilise la variable elle-même :

```text
robotX <- robotX + 1
```

L'ordinateur évalue d'abord le côté droit avec l'ancienne valeur de `robotX`, puis range le résultat dans `robotX`. Si `robotX` valait 3, il vaut maintenant 4. C'est exactement ce qui se passe quand le robot avance d'une case vers la droite.

### Ne pas confondre `<-` et `=`

- `robotX <- 3` **range** la valeur 3 dans `robotX`.
- `robotX = 3` **compare** : la réponse est vrai ou faux, rien n'est modifié.

### L'ordre des instructions compte

Les instructions s'exécutent l'une après l'autre. Observons deux variables :

```text
robotX <- 2
robotY <- robotX + 1
robotX <- 10
```

| Après l'instruction | `robotX` | `robotY` |
|---|---|---|
| `robotX <- 2` | 2 | non définie |
| `robotY <- robotX + 1` | 2 | 3 |
| `robotX <- 10` | 10 | 3 |

`robotY` a gardé la valeur 3 : elle a été calculée au moment de l'affectation et ne suit pas les changements ultérieurs de `robotX`. Une variable ne contient pas une formule, mais le résultat d'un calcul déjà fait.

## Quatre types de valeurs

Toutes les valeurs ne se ressemblent pas : on ne manipule pas un nom comme un nombre. Le **type** d'une variable indique quelle sorte de valeur elle contient, et donc quelles opérations ont un sens.

| Type | Contient | Exemple pour le robot |
|---|---|---|
| `ENTIER` | un nombre sans virgule | `robotX`, nombre de colis |
| `RÉEL` | un nombre à virgule | poids d'un colis : `3.5` |
| `CHAÎNE` | du texte, entre guillemets | nom du client : `"Martin"` |
| `BOOLÉEN` | `Vrai` ou `Faux` | `isDelivered` : le colis est-il livré ? |

Une confusion fréquente : `42` est un nombre, `"42"` est un texte qui s'écrit avec des chiffres. On peut multiplier le premier par 2, pas le second.

Autre piège : un identifiant qui ressemble à un nombre n'en est pas forcément un. Un code postal comme `"05000"` ne sert jamais à calculer, et son zéro initial disparaîtrait s'il était stocké comme un entier : c'est une chaîne.

## Calculer avec des valeurs

| Opérateur | Signification | Exemple |
|---|---|---|
| `+`, `-`, `*` | addition, soustraction, multiplication | `4 * 3` donne `12` |
| `/` | division réelle | `17 / 5` donne `3.4` |
| `DIV` | quotient de la division entière | `17 DIV 5` donne `3` |
| `MOD` | reste de la division entière | `17 MOD 5` donne `2` |

Les priorités sont celles des mathématiques : `*`, `/`, `DIV` et `MOD` passent avant `+` et `-`. Les parenthèses permettent de les modifier.

### Une division, trois résultats

Le robot doit livrer 17 colis et peut en emporter 5 par tournée.

- `17 / 5` donne `3.4` : c'est la division réelle, qui n'a pas de sens pour des colis entiers.
- `17 DIV 5` donne `3` : le nombre de tournées pleines.
- `17 MOD 5` donne `2` : le nombre de colis qui restent pour une dernière tournée.

Les deux dernières opérations vont toujours ensemble : `17 = 3 * 5 + 2`. Le `MOD` sert aussi à savoir si un nombre est divisible par un autre (`n MOD 2 = 0` si `n` est pair) ou à revenir au début d'un cycle.

## Écrire l'algorithme complet

En pseudo-code, on déclare d'abord les variables avec leur type dans la section `Variables`, puis on leur donne leurs valeurs entre `Début` et `Fin`.

```text
Algorithme PlanTours
Variables
    parcelCount : ENTIER
    batchSize : ENTIER
    fullBatches : ENTIER
    remaining : ENTIER
    ratio : RÉEL
Début
    parcelCount <- 17
    batchSize <- 5
    fullBatches <- parcelCount DIV batchSize
    remaining <- parcelCount MOD batchSize
    ratio <- parcelCount / batchSize
    afficher fullBatches, remaining, ratio
Fin
```

L'algorithme affiche `3`, `2` et `3.4`. Deux remarques : le type d'une variable doit correspondre à ce qu'on lui range (`ratio` est un `RÉEL` parce que `/` peut donner une virgule), et `afficher` accepte plusieurs valeurs séparées par des virgules.

```mermaid
flowchart TD
    A([Début]) --> B["parcelCount ← 17<br/>batchSize ← 5"]
    B --> C["fullBatches ← parcelCount DIV batchSize<br/>remaining ← parcelCount MOD batchSize"]
    C --> D["afficher fullBatches, remaining"]
    D --> E([Fin])
```

## Dialoguer : `lire` et `afficher`

Pour qu'un algorithme serve avec d'autres valeurs que celles écrites dedans, on lui demande de les lire :

- `afficher` montre des valeurs ;
- `lire` attend une valeur de l'utilisateur et la range dans une variable.

```text
Algorithme AskParcels
Variables
    parcelCount : ENTIER
    batchSize : ENTIER
Début
    afficher "Combien de colis ?"
    lire parcelCount
    afficher "Combien de colis par tournée ?"
    lire batchSize
    afficher "Tournées pleines :", parcelCount DIV batchSize
Fin
```

Ce nouvel algorithme fonctionne pour n'importe quel nombre de colis. Il a pourtant un cas limite : que se passe-t-il si l'utilisateur répond `0` à la deuxième question ? La division par zéro n'a pas de résultat. Ce genre de situation se traite avec une décision, au chapitre 03.

## À retenir

- Une variable a un nom, un type et une valeur, et sa valeur change au fil de l'exécution.
- `<-` range une valeur, `=` compare deux valeurs.
- Une variable contient le résultat d'un calcul déjà fait, pas une formule.
- Quatre types : `ENTIER`, `RÉEL`, `CHAÎNE`, `BOOLÉEN`. Le type dépend de l'usage de l'information, pas de son apparence.
- `/` est la division réelle ; `DIV` et `MOD` donnent le quotient et le reste de la division entière.
- `lire` et `afficher` font dialoguer l'algorithme avec l'utilisateur.

## Exercices

Les corrigés sont dans [corriges/02-variables-et-types.md](./corriges/02-variables-et-types.md).

### Exercice 1 : suivre les variables

Notez la valeur de `robotX` et `robotY` après chaque instruction.

```text
robotX <- 2
robotY <- 1
robotX <- robotX + 3
robotY <- robotY + robotX
robotX <- robotY - 4
```

### Exercice 2 : choisir le type

Pour chacune des informations suivantes, indiquez le type de variable le plus adapté et justifiez en une phrase.

1. le nombre de colis dans la camionnette ;
2. le poids d'un colis en kilogrammes ;
3. le nom du client ;
4. le colis a-t-il été livré ?
5. le code postal du client ;
6. la température extérieure.

### Exercice 3 : DIV et MOD

La tournée du robot dure 135 minutes.

1. Calculez `135 DIV 60` et `135 MOD 60`. Que représentent ces deux nombres ?
2. Le robot doit livrer 23 colis, à raison de 6 colis par tournée. Combien de tournées pleines ? Combien de colis restent pour la dernière ?
3. Combien de tournées faut-il au total, la dernière tournée incomplète comprise ? Trouvez une formule qui n'utilise que des opérations, sans décision.

### Exercice 4 : échanger deux valeurs

On a `weightA <- 12` et `weightB <- 7`. On veut que `weightA` vaille 7 et `weightB` vaille 12.

1. Que se passe-t-il avec les deux instructions `weightA <- weightB` puis `weightB <- weightA` ?
2. Écrivez une suite d'instructions qui réalise correctement l'échange.

### Exercice 5 : écrire un algorithme

Écrivez, en pseudo-code, un algorithme qui demande à l'utilisateur la durée d'une tournée en minutes, puis affiche cette durée en heures et minutes (par exemple `2` heures et `15` minutes pour 135 minutes). Dessinez ensuite son logigramme.
