# Corrigés du chapitre 02

À consulter après avoir essayé les exercices.

## Exercice 1 : suivre les variables

| Après l'instruction | `robotX` | `robotY` |
|---|---|---|
| `robotX <- 2` | 2 | non définie |
| `robotY <- 1` | 2 | 1 |
| `robotX <- robotX + 3` | 5 | 1 |
| `robotY <- robotY + robotX` | 5 | 6 |
| `robotX <- robotY - 4` | 2 | 6 |

À la fin, `robotX` vaut 2 et `robotY` vaut 6.

## Exercice 2 : choisir le type

1. Nombre de colis : `ENTIER`, on ne livre pas une fraction de colis.
2. Poids d'un colis : `RÉEL`, un poids a souvent une virgule (par exemple `3.5`).
3. Nom du client : `CHAÎNE`, c'est du texte.
4. Colis livré ou non : `BOOLÉEN`, il n'y a que deux réponses possibles.
5. Code postal : `CHAÎNE`. On ne calcule jamais avec un code postal, et un `ENTIER` supprimerait le zéro initial de `"05000"`.
6. Température : `RÉEL`, une mesure a des décimales et peut être négative.

## Exercice 3 : DIV et MOD

1. `135 DIV 60` vaut 2 et `135 MOD 60` vaut 15. La tournée dure 2 heures et 15 minutes : le quotient donne les heures pleines, le reste donne les minutes qui restent.
2. `23 DIV 6` vaut 3 : trois tournées pleines. `23 MOD 6` vaut 5 : cinq colis restent pour la dernière tournée. On vérifie : `23 = 3 * 6 + 5`.
3. Il faut 4 tournées au total. Une formule sans décision : `(23 + 6 - 1) DIV 6`, soit `28 DIV 6 = 4`. En général, pour `n` colis et des tournées de `b` colis, le nombre de tournées est `(n + b - 1) DIV b`. L'idée : en ajoutant `b - 1` colis fictifs, on pousse au tour suivant toute division qui ne tombe pas juste. Si `n` est un multiple de `b` (par exemple 24 colis), la formule donne `29 DIV 6 = 4`, ce qui est bien le résultat attendu.

## Exercice 4 : échanger deux valeurs

1. Avec `weightA <- weightB`, la valeur 12 de `weightA` est écrasée par 7. Ensuite `weightB <- weightA` recopie 7 : les deux variables valent 7 et la valeur 12 est perdue.

| Après l'instruction | `weightA` | `weightB` |
|---|---|---|
| départ | 12 | 7 |
| `weightA <- weightB` | 7 | 7 |
| `weightB <- weightA` | 7 | 7 |

2. Il faut une variable temporaire qui garde la valeur menacée :

```text
temp <- weightA
weightA <- weightB
weightB <- temp
```

| Après l'instruction | `temp` | `weightA` | `weightB` |
|---|---|---|---|
| départ | non définie | 12 | 7 |
| `temp <- weightA` | 12 | 12 | 7 |
| `weightA <- weightB` | 12 | 7 | 7 |
| `weightB <- temp` | 12 | 7 | 12 |

L'échange de deux valeurs reviendra dans les algorithmes de tri (chapitre 10).

## Exercice 5 : écrire un algorithme

```text
Algorithme TourDuration
Variables
    totalMinutes : ENTIER
    hours : ENTIER
    minutes : ENTIER
Début
    afficher "Durée de la tournée en minutes ?"
    lire totalMinutes
    hours <- totalMinutes DIV 60
    minutes <- totalMinutes MOD 60
    afficher hours, "h", minutes, "min"
Fin
```

Avec 135 minutes, l'algorithme affiche `2`, `h`, `15`, `min`.

```mermaid
flowchart TD
    A([Début]) --> B["afficher « Durée de la tournée en minutes ? »"]
    B --> C["lire totalMinutes"]
    C --> D["hours ← totalMinutes DIV 60<br/>minutes ← totalMinutes MOD 60"]
    D --> E["afficher hours, h, minutes, min"]
    E --> F([Fin])
```
