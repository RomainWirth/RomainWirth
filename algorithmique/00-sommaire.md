# Algorithmique - Sommaire

Ce cours présente les bases de l'algorithmique, indépendamment de tout langage de programmation. Les algorithmes sont écrits en pseudo-code et illustrés par des logigrammes. Un fil rouge relie tous les chapitres : un robot de livraison qui évolue sur une grille.

## Comment utiliser ce cours

1. Lire le chapitre, crayon en main : les exemples sont à dérouler à la main.
2. Faire les exercices de la fin du chapitre sur papier.
3. Consulter le corrigé seulement après avoir essayé.

Aucun prérequis en programmation, et aucun logiciel à installer pour ce cours.

## Le monde du robot

Le robot évolue sur une grille de 10 colonnes et 10 lignes. La case `(0, 0)` est en haut à gauche ; `x` croît vers la droite et `y` vers le bas. Le dépôt est en `(0, 0)`. Le robot comprend cinq ordres : `right`, `left`, `up`, `down` et `deliver`. Des murs peuvent bloquer certaines cases. Le chapitre 01 détaille ce monde.

## Les conventions du pseudo-code

Elles sont présentées au chapitre 01 : mots-clés en français (`Si`, `Tant Que`, `Pour`, `Fonction`...), affectation `<-`, comparaison `=` et `!=`, types `ENTIER`, `RÉEL`, `CHAÎNE` et `BOOLÉEN`, identifiants en anglais.

## Parcours conseillé

| N° | Chapitre | Corrigés |
|---|---|---|
| 01 | [Introduction à l'algorithmique](./01-introduction-a-l-algorithmique.md) | [Corrigés](./corriges/01-introduction-a-l-algorithmique.md) |
| 02 | [Variables et types](./02-variables-et-types.md) | [Corrigés](./corriges/02-variables-et-types.md) |
| 03 | [Conditions et boucles](./03-conditions-et-boucles.md) | [Corrigés](./corriges/03-conditions-et-boucles.md) |
| 04 | [Fonctions](./04-fonctions.md) | [Corrigés](./corriges/04-fonctions.md) |
| 05 | [Tableaux](./05-tableaux.md) | [Corrigés](./corriges/05-tableaux.md) |
| 06 | [Récursivité](./06-recursivite.md) | [Corrigés](./corriges/06-recursivite.md) |
| 07 | [Complexité](./07-complexite.md) | [Corrigés](./corriges/07-complexite.md) |
| 08 | [Structures de données](./08-structures-de-donnees.md) | [Corrigés](./corriges/08-structures-de-donnees.md) |
| 09 | [Arbres et graphes](./09-arbres-et-graphes.md) | [Corrigés](./corriges/09-arbres-et-graphes.md) |
| 10 | [Tris](./10-tris.md) | [Corrigés](./corriges/10-tris.md) |

Les chapitres se suivent : chacun réutilise les notions des précédents. Les chapitres 01 à 05 forment les bases ; les chapitres 06 à 10 abordent les notions avancées.
