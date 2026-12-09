# 03 - Conditions et boucles

## Objectifs du chapitre

- faire décider un algorithme avec `Si`, `Sinon Si` et `Sinon` ;
- combiner des conditions avec `ET`, `OU` et `NON` ;
- répéter des instructions avec `Tant Que`, `Répéter ... Jusqu'à` et `Pour` ;
- choisir la bonne boucle selon la situation ;
- vérifier une boucle avec une trace d'exécution.

## Comment le robot choisit-il, et comment répète-t-il ses pas ?

Jusqu'ici, le robot exécute ses instructions dans l'ordre, sans jamais s'adapter. Or le bon ordre dépend de la situation : avancer ou descendre selon qu'un mur se trouve à droite, s'arrêter quand on est arrivé. Il faut deux outils nouveaux : la **décision**, qui choisit quoi faire, et la **boucle**, qui recommence tant qu'il le faut.

## Décider

### Une condition : vrai ou faux

Une **condition** est une question dont la réponse est `Vrai` ou `Faux`. On l'obtient en comparant deux valeurs.

| Opérateur | Signification | Exemple | Résultat si `robotX` vaut 3 |
|---|---|---|---|
| `=` | égal à | `robotX = 3` | Vrai |
| `!=` | différent de | `robotX != 3` | Faux |
| `<` | strictement inférieur à | `robotX < 3` | Faux |
| `>` | strictement supérieur à | `robotX > 2` | Vrai |
| `<=` | inférieur ou égal à | `robotX <= 3` | Vrai |
| `>=` | supérieur ou égal à | `robotX >= 4` | Faux |

Rappel du chapitre 02 : `=` compare, `<-` range.

### `Si ... Alors ... Sinon`

L'instruction `Si` exécute un bloc seulement quand la condition est vraie. On peut ajouter un bloc `Sinon`, exécuté dans le cas contraire.

```text
Si wallOnRight Alors
    down
    robotY <- robotY + 1
Sinon
    right
    robotX <- robotX + 1
Fin Si
```

Ici `wallOnRight` est une variable de type `BOOLÉEN` : elle est vraie quand la case de droite est un mur. Un seul des deux blocs s'exécute, jamais les deux.

### Plus de deux cas : `Sinon Si`

Pour faire avancer le robot d'un pas vers sa destination, quatre cas se présentent : la destination est à droite, à gauche, en dessous ou au-dessus. On enchaîne les tests avec `Sinon Si`. Ils sont évalués dans l'ordre et **seul le premier bloc dont la condition est vraie s'exécute**. Le dernier `Sinon` couvre tout le reste : ici, le robot est arrivé.

```text
Si robotX < targetX Alors
    right
    robotX <- robotX + 1
Sinon Si robotX > targetX Alors
    left
    robotX <- robotX - 1
Sinon Si robotY < targetY Alors
    down
    robotY <- robotY + 1
Sinon Si robotY > targetY Alors
    up
    robotY <- robotY - 1
Sinon
    deliver
Fin Si
```

```mermaid
flowchart TD
    A([Début]) --> B{"robotX inférieur à targetX ?"}
    B -- oui --> C["right<br/>robotX ← robotX + 1"]
    B -- non --> D{"robotX supérieur à targetX ?"}
    D -- oui --> E["left<br/>robotX ← robotX - 1"]
    D -- non --> F{"robotY inférieur à targetY ?"}
    F -- oui --> G["down<br/>robotY ← robotY + 1"]
    F -- non --> H{"robotY supérieur à targetY ?"}
    H -- oui --> I["up<br/>robotY ← robotY - 1"]
    H -- non --> J["deliver"]
    C --> K([Fin])
    E --> K
    G --> K
    I --> K
    J --> K
```

On remarque que ce bloc répète quatre fois la même idée (ordre du robot, puis mise à jour de sa position). Le chapitre 04 montrera comment éviter cette répétition.

### Combiner des conditions

Une condition peut en combiner plusieurs.

| Opérateur | Il est vrai quand... |
|---|---|
| `A ET B` | `A` et `B` sont toutes les deux vraies |
| `A OU B` | au moins l'une des deux est vraie |
| `NON A` | `A` est fausse |

Exemple : le robot est arrivé quand ses deux coordonnées sont celles de la destination.

```text
Si robotX = targetX ET robotY = targetY Alors
    afficher "Arrivé"
Fin Si
```

Quand on mélange `ET` et `OU`, `ET` passe en premier, comme `*` passe avant `+`. Pour éviter toute ambiguïté, on met des parenthèses :

```text
Si (robotX = targetX ET robotY = targetY) OU hasPriority Alors
    afficher "Livraison immédiate"
Fin Si
```

## Répéter

### La boucle `Tant Que`

Une **boucle** répète un bloc d'instructions. `Tant Que` le répète aussi longtemps qu'une condition est vraie. La condition est testée **avant** chaque tour : si elle est fausse dès le départ, le bloc ne s'exécute jamais.

Voici l'algorithme qui conduit le robot de `(4, 3)` à la destination `(1, 1)` : il répète un pas vers la destination tant qu'il n'y est pas, compte ses pas, puis livre.

```text
Algorithme GoTo
Variables
    robotX : ENTIER
    robotY : ENTIER
    targetX : ENTIER
    targetY : ENTIER
    moves : ENTIER
Début
    robotX <- 4
    robotY <- 3
    targetX <- 1
    targetY <- 1
    moves <- 0
    Tant Que robotX != targetX OU robotY != targetY
        Si robotX < targetX Alors
            right
            robotX <- robotX + 1
        Sinon Si robotX > targetX Alors
            left
            robotX <- robotX - 1
        Sinon Si robotY < targetY Alors
            down
            robotY <- robotY + 1
        Sinon
            up
            robotY <- robotY - 1
        Fin Si
        moves <- moves + 1
    Fin Tant Que
    deliver
    afficher moves
Fin
```

La condition de la boucle dit « il reste du chemin » : l'une des deux coordonnées diffère encore de la destination. Dans le `Si` interne, le dernier `Sinon` ne peut donc concerner que le cas où `robotY` est supérieur à `targetY`.

```mermaid
flowchart TD
    A([Début]) --> B["Positions de départ et de destination<br/>moves ← 0"]
    B --> C{"Le robot est-il arrivé ?"}
    C -- non --> D["Faire un pas vers la destination<br/>moves ← moves + 1"]
    D --> C
    C -- oui --> E["deliver<br/>afficher moves"]
    E --> F([Fin])
```

### Dérouler la boucle : la trace d'exécution

Pour vérifier une boucle, on note les variables après chaque tour.

| Après le tour | `robotX` | `robotY` | `moves` | Il reste du chemin ? |
|---|---|---|---|---|
| 0 (avant la boucle) | 4 | 3 | 0 | oui |
| 1 | 3 | 3 | 1 | oui |
| 2 | 2 | 3 | 2 | oui |
| 3 | 1 | 3 | 3 | oui |
| 4 | 1 | 2 | 4 | oui |
| 5 | 1 | 1 | 5 | non : la boucle s'arrête |

L'algorithme affiche `5`, soit `3` pas horizontaux et `2` pas verticaux. Cet algorithme ne tient pas compte des murs : le robot traverse les cases en ligne droite. Savoir contourner un obstacle demandera un algorithme plus malin (chapitre 09).

### Éviter la boucle infinie

Une boucle `Tant Que` ne s'arrête que si son bloc fait évoluer ce que teste la condition. Dans `GoTo`, chaque tour rapproche le robot de la destination d'une case, donc la condition finit par devenir fausse. Si on oubliait de mettre à jour `robotX` et `robotY`, la condition resterait vraie pour toujours et l'algorithme ne se terminerait jamais : c'est une **boucle infinie**.

Avant d'écrire une boucle, on se pose donc deux questions : qu'est-ce qui doit devenir faux, et quelle instruction du bloc s'en charge ?

### La boucle `Répéter ... Jusqu'à`

Ici, le bloc s'exécute **d'abord**, la condition est testée **ensuite**, et la boucle s'arrête quand la condition devient vraie. Le bloc passe donc au moins une fois. C'est la bonne forme pour redemander une saisie tant qu'elle n'est pas valable :

```text
Répéter
    afficher "Combien de colis par tournée (au moins 1) ?"
    lire batchSize
Jusqu'à batchSize >= 1
```

Cette boucle règle le cas limite signalé à la fin du chapitre 02 : on ne pourra plus diviser par zéro.

### La boucle `Pour`

Quand on sait à l'avance combien de tours il faut, `Pour` est plus lisible : elle gère elle-même son compteur.

```text
Pour i allant de 1 jusqu'à 4
    right
    robotX <- robotX + 1
Fin Pour
```

Le robot avance de 4 cases. Les règles de ce cours :

- les bornes sont **incluses** : `de 1 jusqu'à 4` donne 4 passages (`i` vaut 1, 2, 3 puis 4) ;
- le compteur `i` est géré par la boucle : on ne le modifie pas dans le bloc ;
- il augmente de 1 à chaque tour, sauf si on indique un `pas`. Un pas négatif compte à l'envers :

```text
Pour i allant de 10 jusqu'à 0 pas -5
    afficher i
Fin Pour
```

Cette boucle affiche `10`, `5`, puis `0`.

### Les boucles imbriquées

Une boucle peut contenir une autre boucle. À chaque tour de la boucle extérieure, la boucle intérieure est entièrement rejouée. C'est la manière de parcourir une grille : une boucle pour les lignes, une pour les colonnes.

```text
Pour row allant de 0 jusqu'à 2
    Pour column allant de 0 jusqu'à 2
        afficher column, row
    Fin Pour
Fin Pour
```

Le bloc intérieur s'exécute `3 x 3 = 9` fois, une fois par case d'un carré de 3 cases de côté. Sur la grille du robot (10 sur 10), il s'exécuterait 100 fois. Ce nombre de passages a une conséquence directe sur le temps d'exécution : on y reviendra au chapitre 07.

## Quelle boucle choisir ?

| Situation | Boucle |
|---|---|
| le nombre de tours est connu à l'avance | `Pour` |
| on répète tant qu'un état dure, et il se peut qu'on ne passe jamais | `Tant Que` |
| il faut passer au moins une fois, par exemple pour une saisie | `Répéter ... Jusqu'à` |

## À retenir

- Une condition donne `Vrai` ou `Faux`. `Si`, `Sinon Si`, `Sinon` : seul le premier bloc dont la condition est vraie s'exécute.
- `ET`, `OU`, `NON` combinent les conditions. `ET` passe avant `OU` ; les parenthèses évitent les doutes.
- `Tant Que` teste avant chaque tour, `Répéter ... Jusqu'à` teste après et passe au moins une fois, `Pour` s'utilise quand on connaît le nombre de tours (bornes incluses).
- Une boucle doit toujours se rapprocher de sa condition d'arrêt, sinon elle est infinie.
- La trace d'exécution vérifie une boucle à la main.
- Deux boucles imbriquées sur `n` éléments exécutent leur bloc intérieur `n x n` fois.

## Exercices

Les corrigés sont dans [corriges/03-conditions-et-boucles.md](./corriges/03-conditions-et-boucles.md).

### Exercice 1 : évaluer des conditions

On a `robotX = 3`, `robotY = 2`, `targetX = 3`, `targetY = 5`, `batteryLevel = 15` et `hasPriority = Faux`. Donnez le résultat (`Vrai` ou `Faux`) de chaque condition.

1. `robotX = targetX`
2. `robotY = targetY`
3. `robotX = targetX ET robotY = targetY`
4. `robotX = targetX OU robotY = targetY`
5. `NON hasPriority`
6. `batteryLevel < 20 ET NON hasPriority`
7. `(robotX = targetX OU hasPriority) ET batteryLevel >= 20`
8. `robotX = targetX OU hasPriority ET batteryLevel >= 20`

Pourquoi les deux dernières donnent-elles des résultats différents ?

### Exercice 2 : trace d'une boucle

Reprenez l'algorithme `GoTo` avec le départ `(1, 4)` et la destination `(3, 2)`.

1. Faites la trace d'exécution complète. Que l'algorithme affiche-t-il ?
2. Que se passe-t-il si le départ et la destination sont identiques ?

### Exercice 3 : dessiner une décision

Dessinez le logigramme de la règle suivante : si le niveau de batterie est d'au moins 50, afficher « Batterie suffisante » ; sinon, s'il est d'au moins 20, afficher « Batterie faible » ; sinon afficher « Retour au dépôt ».

### Exercice 4 : la boucle `Pour`

Pour chaque boucle, indiquez les valeurs affichées et le nombre de passages.

1. `Pour i allant de 10 jusqu'à 0 pas -3`
2. `Pour i allant de 2 jusqu'à 14 pas 4`
3. `Pour i allant de 5 jusqu'à 1`

### Exercice 5 : boucles imbriquées

```text
Pour row allant de 0 jusqu'à 2
    Pour column allant de row jusqu'à 2
        afficher row, column
    Fin Pour
Fin Pour
```

1. Quelles paires sont affichées, dans quel ordre ?
2. Combien de fois le bloc intérieur s'exécuterait-il si les deux boucles allaient de 0 jusqu'à 9 (bornes de la grille du robot) ? Et si la boucle intérieure allait de `row` jusqu'à 9 ?

### Exercice 6 : choisir la boucle

Pour chaque situation, indiquez la boucle la plus adaptée et pourquoi.

1. afficher « bip » 5 fois ;
2. avancer tant que la case suivante n'est pas un mur ;
3. redemander le nombre de colis tant que la réponse est négative ;
4. parcourir les 100 cases de la grille ;
5. retirer 5 colis à chaque tournée jusqu'à ce qu'il n'en reste plus.

### Exercice 7 : trouver l'erreur

```text
Tant Que robotX != targetX
    left
Fin Tant Que
```

1. Pourquoi cette boucle ne se termine-t-elle jamais ?
2. Corrigez-la pour un robot situé à droite de la destination.
