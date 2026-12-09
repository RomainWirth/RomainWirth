# Corrigés du chapitre 08

À consulter après avoir essayé les exercices.

## Exercice 1 : insérer dans une liste chaînée

1. Dans le bon ordre :

```text
C.next <- B.next
B.next <- C
```

2. État de la liste :
   - départ : `A -> B -> D -> null`, et `C -> null` ;
   - après `C.next <- B.next` : `A -> B -> D -> null`, et `C -> D -> null` ;
   - après `B.next <- C` : `A -> B -> C -> D -> null`.

3. Si l'on exécute d'abord `B.next <- C`, `B` pointe vers `C`, et plus personne ne référence `D`. L'instruction suivante, `C.next <- B.next`, recopie alors la référence de `B.next`, qui est maintenant `C` : le noeud `C` pointe vers lui-même. La liste devient `A -> B -> C -> C -> ...`, `D` est perdu, et un parcours qui cherche `null` ne s'arrêterait jamais.

## Exercice 2 : parcourir une liste

```text
current <- first
Tant Que current != null
    afficher current.name
    current <- current.next
Fin Tant Que
```

Pour `A -> B -> C -> D -> null`, l'algorithme affiche `A`, `B`, `C`, `D`, dans cet ordre. Pour atteindre `D`, on suit 3 liens depuis `first` (de `A` à `B`, de `B` à `C`, de `C` à `D`) : il n'y a pas d'accès direct à la quatrième position.

## Exercice 3 : la table de hachage

| Clé | Calcul | Case |
|---|---|---|
| 472 | `472 MOD 5` | 2 |
| 135 | `135 MOD 5` | 0 |
| 87 | `87 MOD 5` | 2 |
| 21 | `21 MOD 5` | 1 |

Les clés `472` et `87` tombent dans la même case 2 : c'est une collision. Les clés `135` et `21` n'en ont pas.

Pour retrouver `135`, on calcule la case (0), puis on la regarde : la case ne contient qu'un élément, une seule comparaison suffit. Pour retrouver `87`, il faudrait comparer avec les éléments de la case 2 : `472` d'abord, puis `87`, soit deux comparaisons. C'est le coût d'une collision.

## Exercice 4 : la pile

| Opération | Valeur retournée | Contenu de la pile (sommet à droite) |
|---|---|---|
| `push(s, A)` | | A |
| `push(s, B)` | | A, B |
| `pop(s)` | B | A |
| `push(s, C)` | | A, C |
| `pop(s)` | C | A |
| `pop(s)` | A | vide |

Les trois `pop` retournent `B`, `C` puis `A`, et la pile est vide à la fin. Un `pop` supplémentaire serait une erreur : on ne peut pas dépiler une pile vide. On teste `isEmpty(s)` avant de dépiler quand ce cas est possible.

## Exercice 5 : la file

| Opération | Valeur retournée | Contenu de la file (début à gauche) |
|---|---|---|
| `enqueue(q, 472)` | | 472 |
| `enqueue(q, 135)` | | 472, 135 |
| `dequeue(q)` | 472 | 135 |
| `enqueue(q, 87)` | | 135, 87 |
| `dequeue(q)` | 135 | 87 |
| `dequeue(q)` | 87 | vide |

Les trois `dequeue` retournent `472`, `135` puis `87` : l'ordre d'arrivée est respecté.

## Exercice 6 : choisir

1. **Table de hachage** : on accède directement à la valeur à partir de la clé (le numéro de commande), sans parcourir les autres colis.
2. **Pile** : le dernier endroit visité doit être le premier retrouvé au retour (dernier entré, premier sorti).
3. **File** : la première commande arrivée doit être la première traitée (premier entré, premier sorti).
4. **Liste chaînée** : insérer un arrêt ne modifie que deux références, sans décaler les arrêts suivants comme dans un tableau.
5. **Tableau** : l'accès par index est immédiat, en `O(1)`, quelle que soit la taille.
