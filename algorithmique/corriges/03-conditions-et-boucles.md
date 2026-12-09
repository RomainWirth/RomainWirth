# Corrigés du chapitre 03

À consulter après avoir essayé les exercices.

## Exercice 1 : évaluer des conditions

| N° | Condition | Résultat |
|---|---|---|
| 1 | `robotX = targetX` (3 = 3) | Vrai |
| 2 | `robotY = targetY` (2 = 5) | Faux |
| 3 | `robotX = targetX ET robotY = targetY` | Faux |
| 4 | `robotX = targetX OU robotY = targetY` | Vrai |
| 5 | `NON hasPriority` | Vrai |
| 6 | `batteryLevel < 20 ET NON hasPriority` (15 < 20 est vrai, `NON Faux` est vrai) | Vrai |
| 7 | `(robotX = targetX OU hasPriority) ET batteryLevel >= 20` | Faux |
| 8 | `robotX = targetX OU hasPriority ET batteryLevel >= 20` | Vrai |

Les conditions 7 et 8 ne diffèrent que par les parenthèses.

- Dans la 7, on calcule d'abord `(Vrai OU Faux)`, qui vaut `Vrai`, puis `Vrai ET (15 >= 20)`, soit `Vrai ET Faux` : `Faux`.
- Dans la 8, `ET` passe avant `OU` : on calcule d'abord `hasPriority ET batteryLevel >= 20`, soit `Faux ET Faux` : `Faux`, puis `Vrai OU Faux` : `Vrai`.

## Exercice 2 : trace d'une boucle

1. Départ `(1, 4)`, destination `(3, 2)` : le robot va d'abord vers la droite (la colonne est testée en premier), puis monte.

| Après le tour | `robotX` | `robotY` | `moves` | Il reste du chemin ? |
|---|---|---|---|---|
| 0 | 1 | 4 | 0 | oui |
| 1 | 2 | 4 | 1 | oui |
| 2 | 3 | 4 | 2 | oui |
| 3 | 3 | 3 | 3 | oui |
| 4 | 3 | 2 | 4 | non |

L'algorithme affiche `4` (2 pas vers la droite et 2 vers le haut).

2. Si le départ et la destination sont identiques, la condition `robotX != targetX OU robotY != targetY` est fausse dès le début : le bloc de la boucle ne s'exécute pas, le robot livre immédiatement et l'algorithme affiche `0`. Une boucle `Tant Que` peut s'exécuter zéro fois.

## Exercice 3 : dessiner une décision

```mermaid
flowchart TD
    A([Début]) --> B{"batteryLevel supérieur ou égal à 50 ?"}
    B -- oui --> C["afficher « Batterie suffisante »"]
    B -- non --> D{"batteryLevel supérieur ou égal à 20 ?"}
    D -- oui --> E["afficher « Batterie faible »"]
    D -- non --> F["afficher « Retour au dépôt »"]
    C --> G([Fin])
    E --> G
    F --> G
```

## Exercice 4 : la boucle `Pour`

1. `Pour i allant de 10 jusqu'à 0 pas -3` affiche `10`, `7`, `4`, `1` : **4 passages**. Le tour suivant donnerait `-2`, qui est en dehors de la borne `0`.
2. `Pour i allant de 2 jusqu'à 14 pas 4` affiche `2`, `6`, `10`, `14` : **4 passages**. La borne 14 est incluse et tombe juste.
3. `Pour i allant de 5 jusqu'à 1` n'affiche **rien** : le pas est positif (1 par défaut) et on part déjà au-dessus de la borne. Pour compter à l'envers, il aurait fallu écrire `pas -1`.

## Exercice 5 : boucles imbriquées

1. Les paires affichées, dans l'ordre : `0, 0`, `0, 1`, `0, 2`, `1, 1`, `1, 2`, `2, 2`. Soit **6 paires**. La colonne ne repart pas de 0 : elle commence à la valeur de la ligne, ce qui supprime les paires où la colonne est inférieure à la ligne.
2. Avec deux boucles de 0 à 9 : `10 x 10 = 100` passages. Avec une boucle intérieure de `row` à 9 : la ligne 0 donne 10 passages, la ligne 1 en donne 9, et ainsi de suite jusqu'à 1, soit `10 + 9 + 8 + ... + 1 = 55` passages.

## Exercice 6 : choisir la boucle

1. `Pour` : on sait qu'il faut exactement 5 tours.
2. `Tant Que` : on dépend d'un état (la case suivante), et si un mur est déjà devant le robot, il ne doit pas avancer du tout.
3. `Répéter ... Jusqu'à` : il faut poser la question au moins une fois avant de pouvoir vérifier la réponse.
4. Deux `Pour` imbriquées : une pour les lignes, une pour les colonnes, 10 tours chacune.
5. `Tant Que parcelCount > 0` : on répète tant qu'il reste des colis. S'il n'y en a aucun, aucune tournée n'est faite, ce qui est le comportement voulu.

## Exercice 7 : trouver l'erreur

1. L'ordre `left` déplace le robot, mais la variable `robotX` n'est jamais modifiée dans le bloc. La condition `robotX != targetX` garde donc toujours la même valeur : si elle est vraie au départ, elle le reste pour toujours.
2. Pour un robot situé à droite de la destination :

```text
Tant Que robotX != targetX
    left
    robotX <- robotX - 1
Fin Tant Que
```

Cette version se termine, mais seulement si le robot part à droite de la destination. Si le robot est à gauche, `robotX` diminue sans jamais retomber sur `targetX` : la boucle est de nouveau infinie. L'algorithme `GoTo` du chapitre, qui compare `robotX` à `targetX` avant de choisir la direction, évite ce piège.
