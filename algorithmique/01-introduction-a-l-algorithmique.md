# 01 - Introduction à l'algorithmique

## Objectifs du chapitre

- expliquer ce qu'est un algorithme et le distinguer d'un programme ;
- reconnaître les quatre briques de tout algorithme : séquence, mémoire, décision, répétition ;
- représenter un algorithme par un logigramme et par du pseudo-code ;
- vérifier un algorithme en le déroulant à la main.

## Un problème, des instructions

On veut qu'un robot de livraison dépose un colis chez un client. Lui dire « va chez le client » ne suffit pas : le robot ne comprend que quelques ordres très simples. Pour qu'il y arrive, il faut lui donner chaque ordre, un par un, dans le bon ordre.

### Le monde du robot

Tout au long du cours, les exemples se passent dans le même décor.

- Le robot évolue sur une grille de 10 cases sur 10.
- Une position s'écrit `(x, y)`. La case `(0, 0)` est en haut à gauche, `x` augmente vers la droite et `y` augmente vers le bas.
- Le robot comprend cinq ordres : `right`, `left`, `up` et `down` (qui le déplacent d'une case) et `deliver` (qui dépose le colis sur la case où il se trouve).
- Certaines cases sont des murs : le robot ne peut pas y entrer.

```text
x :   0 1 2 3 4
y=0   D . . . .
y=1   . . . . .
y=2   . . . C .
```

`D` est le dépôt, en `(0, 0)`. `C` est le client, en `(3, 2)`.

### Un premier algorithme

Pour conduire le robot du dépôt chez le client :

```text
right
right
right
down
down
deliver
```

Cette liste est un algorithme. Un **algorithme** est une suite finie d'instructions précises, exécutées dans un ordre défini, qui fait passer d'une situation de départ (le colis est au dépôt) à une situation d'arrivée (le colis est livré).

Trois mots comptent dans cette définition :

- **précises** : chaque instruction ne peut être comprise que d'une seule façon. « Avance un peu » n'est pas une instruction ;
- **dans un ordre défini** : inverser deux instructions change le résultat ;
- **finie** : l'algorithme doit se terminer.

## Algorithme et programme

L'algorithme décrit ce qu'il faut faire et dans quel ordre, sans parler d'un langage en particulier. Le **programme** est sa traduction dans un langage (Java, Go, JavaScript...) que la machine sait exécuter.

Un même algorithme peut donc donner plusieurs programmes. Apprendre l'algorithmique, c'est apprendre à concevoir la solution avant de choisir l'outil.

## Les briques d'un algorithme

Aussi compliqué soit-il, un algorithme est assemblé à partir de quatre briques.

| Brique | Ce qu'elle apporte | Exemple avec le robot | Chapitre |
|---|---|---|---|
| Séquence | Exécuter des instructions l'une après l'autre | `right`, puis `right`, puis `down` | 01 |
| Mémoire | Retenir une valeur sous un nom | `robotX` retient la colonne où se trouve le robot | 02 |
| Décision | Choisir selon une condition | si la case de droite est un mur, descendre, sinon avancer | 03 |
| Répétition | Recommencer tant qu'il le faut | tant que le robot n'est pas arrivé, avancer | 03 |

Un algorithme communique aussi avec l'extérieur : il peut lire une donnée fournie par l'utilisateur (`lire`) et afficher un résultat (`afficher`).

## Deux façons de décrire un algorithme

Prenons un problème un peu plus riche : le robot avance vers la droite jusqu'à la colonne 3, en comptant ses déplacements, puis affiche ce total. Il y a deux manières de le décrire.

### Le logigramme

Un **logigramme** (ou organigramme de programmation) est un dessin : on suit les flèches pour savoir ce que fait l'algorithme.

| Forme | Signification |
|---|---|
| Ovale | Début ou fin |
| Rectangle | Une action |
| Losange | Une question, avec deux sorties : oui et non |
| Flèche | L'ordre dans lequel on exécute |

```mermaid
flowchart TD
    A([Début]) --> B["robotX ← 0<br/>moves ← 0"]
    B --> C{"robotX inférieur à 3 ?"}
    C -- oui --> D["right"]
    D --> E["robotX ← robotX + 1<br/>moves ← moves + 1"]
    E --> C
    C -- non --> F["afficher moves"]
    F --> G([Fin])
```

La flèche qui revient vers le losange forme une boucle. La flèche `←` signifie « reçoit » : `robotX ← 0` range la valeur 0 dans `robotX`.

### Le pseudo-code

Le **pseudo-code** décrit le même algorithme avec du texte, sans dépendre d'un langage.

```text
Algorithme MoveToColumn
Variables
    robotX : ENTIER
    moves : ENTIER
Début
    robotX <- 0
    moves <- 0
    Tant Que robotX < 3
        right
        robotX <- robotX + 1
        moves <- moves + 1
    Fin Tant Que
    afficher moves
Fin
```

Le logigramme montre bien le chemin suivi par l'exécution. Le pseudo-code ressemble davantage au programme final. On utilise les deux : le dessin pour réfléchir, le texte pour préparer le code.

### Dérouler à la main

Pour vérifier un algorithme, on joue le rôle de la machine et on note les valeurs à chaque tour. C'est une **trace d'exécution**.

| Tour | `robotX` avant | `robotX < 3` ? | Action | `robotX` après | `moves` après |
|---|---|---|---|---|---|
| 1 | 0 | vrai | `right` | 1 | 1 |
| 2 | 1 | vrai | `right` | 2 | 2 |
| 3 | 2 | vrai | `right` | 3 | 3 |
| fin | 3 | faux | `afficher moves` | 3 | 3 |

L'algorithme affiche `3`. On remarque que la condition est testée quatre fois, mais que les instructions de la boucle ne sont exécutées que trois fois.

## Conventions de pseudo-code du cours

Le pseudo-code n'est pas normalisé : chaque cours choisit ses règles. Voici celles de ce cours.

- Les mots-clés sont en français avec une majuscule initiale : `Algorithme`, `Variables`, `Début`, `Fin`, `Si`, `Tant Que`, `Pour`, `Fonction`.
- Les instructions simples sont en minuscules : `afficher`, `lire` et les ordres du robot (`right`, `deliver`).
- L'affectation se note `<-` et la comparaison d'égalité se note `=`.
- Les noms de variables et de fonctions sont en anglais, en camelCase : `robotX`, `computeTotal`.
- Les types sont en majuscules : `ENTIER`, `RÉEL`, `CHAÎNE`, `BOOLÉEN`.
- L'indentation montre les blocs d'instructions.
- La division `/` est une division réelle. Pour la division entière, on utilise `DIV` (quotient) et `MOD` (reste).

Ces conventions sont reprises en détail quand chaque notion apparaît.

## Construire un algorithme : cinq questions

Avant d'écrire la moindre instruction, on se pose cinq questions.

1. **Quel est le point de départ ?** Où est le robot, où est le colis, quels sont les murs ?
2. **Quel est le résultat attendu ?** Le colis est livré, le robot affiche son nombre de déplacements.
3. **Quelles étapes mènent de l'un à l'autre ?** Si le problème est grand, on le découpe en sous-problèmes plus petits.
4. **L'algorithme se termine-t-il ?** Dans tous les cas, y compris quand la situation de départ est inattendue.
5. **Que se passe-t-il dans les cas limites ?** Le robot est déjà chez le client, un mur barre le chemin, le client est à gauche du robot.

Dans l'exemple précédent, que se passe-t-il si le robot part de `robotX = 5` ? La condition `robotX < 3` est fausse dès le début : la boucle ne s'exécute pas et l'algorithme affiche `0`, alors que le robot n'est pas dans la colonne 3. L'algorithme est correct pour un robot placé à gauche de la colonne 3, mais pas dans tous les cas. Repérer ce genre de cas limite avant de programmer évite bien des erreurs.

Un bon algorithme est :

- **correct** : il donne le bon résultat ;
- **fini** : il se termine toujours ;
- **lisible** : on comprend sa logique en le relisant ;
- **efficace** : il ne gaspille ni temps ni mémoire (voir le chapitre 07).

## À retenir

- Un algorithme est une suite finie d'instructions précises, exécutées dans un ordre défini.
- Un programme est la traduction d'un algorithme dans un langage. Un algorithme peut donner plusieurs programmes.
- Quatre briques : séquence, mémoire, décision, répétition.
- Le logigramme décrit un algorithme par un dessin, le pseudo-code par du texte.
- On vérifie un algorithme en le déroulant à la main dans une trace d'exécution, y compris sur les cas limites.

## Exercices

Les exercices se font sur papier. Les corrigés sont dans [corriges/01-introduction-a-l-algorithmique.md](./corriges/01-introduction-a-l-algorithmique.md) : essayez d'abord, consultez ensuite.

### Exercice 1 : écrire une suite d'ordres

Le robot est en `(0, 0)` et le client en `(3, 2)`.

1. Écrivez une suite d'ordres qui amène le robot chez le client et livre le colis.
2. Combien d'ordres faut-il au minimum, `deliver` compris ?
3. Écrivez une autre suite de même longueur. Combien de suites différentes de cette longueur existe-t-il ?

Bonus : un mur se trouve en `(1, 0)`. Combien de suites de cette longueur restent possibles ?

### Exercice 2 : lire un logigramme

```mermaid
flowchart TD
    A([Début]) --> B["robotY ← 1<br/>moves ← 0"]
    B --> C{"robotY = 4 ?"}
    C -- non --> D["down"]
    D --> E["robotY ← robotY + 1<br/>moves ← moves + 1"]
    E --> C
    C -- oui --> F["afficher moves"]
    F --> G([Fin])
```

1. Faites la trace d'exécution : notez `robotY` et `moves` à chaque tour.
2. Que l'algorithme affiche-t-il ? Combien de fois la question `robotY = 4 ?` est-elle posée ?
3. Si on remplace `robotY ← 1` par `robotY ← 6`, l'algorithme se termine-t-il ? Pourquoi ?

### Exercice 3 : dessiner un logigramme

Le robot fait un seul pas selon la règle suivante : si la case à sa droite est un mur, il descend d'une case, sinon il avance d'une case vers la droite. Dessinez le logigramme de cette règle.

### Exercice 4 : chasse aux défauts

Voici une liste d'instructions censée conduire le robot chez le client, qui se trouve en `(3, 2)` :

```text
1. Aller à la maison du client.
2. Tourner un peu à gauche.
3. Avancer jusqu'à ce que ce soit bon.
4. Déposer le colis.
```

1. Relevez au moins trois défauts.
2. Réécrivez un algorithme correct en n'utilisant que les ordres du robot.
