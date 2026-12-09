# 08 - Structures de données

## Objectifs du chapitre

- comprendre pourquoi la façon de ranger les données change le coût des opérations ;
- connaître la liste chaînée, la table de hachage, la pile et la file ;
- manipuler une liste chaînée avec des références ;
- savoir quel besoin correspond à quelle structure ;
- comparer les structures avec la notation `O(...)`.

## Pourquoi une seule structure ne suffit pas

Au chapitre 05, nous avons rangé les poids des colis dans un tableau. C'est idéal pour lire la case numéro `i`, mais il y a des situations moins confortables :

- insérer un arrêt au milieu de la tournée oblige à décaler tous les arrêts suivants ;
- retrouver un colis à partir de son numéro de commande oblige à parcourir tout le tableau ;
- revenir sur ses pas ou traiter les commandes dans l'ordre d'arrivée ne se traduit pas naturellement par des index.

Une **structure de données** est une manière d'organiser des données pour rendre certaines opérations simples et rapides. Chaque structure en favorise certaines et en pénalise d'autres. Ce chapitre en présente quatre.

## La liste chaînée : une tournée qu'on modifie

Une **liste chaînée** est une suite de **noeuds** reliés les uns aux autres. Chaque noeud contient :

- une donnée ;
- une **référence** vers le noeud suivant, c'est-à-dire l'endroit où le retrouver en mémoire.

Le dernier noeud ne pointe vers rien : sa référence vaut `null`. On décrit un noeud avec une **structure**, qui regroupe plusieurs données sous un même nom :

```text
Structure StopNode
    name : CHAÎNE
    next : StopNode
Fin Structure
```

Voici une tournée de trois arrêts :

```text
first
  |
  v
[A | .] -> [B | .] -> [D | null]
```

On garde seulement une référence vers le premier noeud (`first`) : on atteint les autres en suivant les liens.

### Parcourir la liste

On avance de noeud en noeud avec une boucle `Tant Que`, jusqu'à tomber sur `null` :

```text
current <- first
count <- 0
Tant Que current != null
    count <- count + 1
    current <- current.next
Fin Tant Que
afficher count
```

Pour la liste ci-dessus, l'algorithme affiche `3`. Atteindre le noeud numéro `n` demande de suivre `n - 1` liens : il n'y a **pas d'accès direct** par index comme dans un tableau.

### Insérer un noeud

Insérons un arrêt `C` entre `B` et `D`. Aucun arrêt n'est déplacé : il suffit de modifier deux références.

```text
Procédure insertAfter(previous : StopNode, newNode : StopNode)
Début
    newNode.next <- previous.next
    previous.next <- newNode
Fin Procédure
```

Appelons `insertAfter(B, C)` :

| Étape | Instruction | Résultat |
|---|---|---|
| départ | | `A -> B -> D -> null` et `C -> null` |
| 1 | `C.next <- B.next` | `C -> D` : le nouveau noeud pointe déjà vers la suite |
| 2 | `B.next <- C` | `B -> C` |

La liste est maintenant `A -> B -> C -> D -> null`. **L'ordre compte.** Si l'on inverse les deux instructions, `B.next <- C` est exécuté en premier : `B` ne pointe plus vers `D`, et `D` n'est plus référencé par personne. L'instruction suivante, `C.next <- B.next`, donne alors à `C` une référence vers lui-même.

### Ce qu'il faut retenir sur la liste chaînée

- insérer ou supprimer, une fois le noeud voisin atteint, ne demande que quelques références modifiées ;
- la liste grandit sans réserver de place à l'avance ;
- pour atteindre une position, il faut la parcourir depuis le début ;
- chaque noeud consomme de la mémoire en plus pour stocker sa référence.

## La table de hachage : retrouver par une clé

Une **table de hachage** (ou dictionnaire) associe à une **clé** une **valeur**. Au lieu de repérer une donnée par un numéro d'index, on la repère par sa clé : par exemple, le poids d'un colis à partir de son numéro de commande.

| Clé (numéro de commande) | Valeur (poids) |
|---|---|
| 472 | 7 |
| 135 | 3 |
| 87 | 9 |

On lit et on écrit avec la même notation que les tableaux, mais avec la clé entre crochets :

```text
weightByOrder[472] <- 7
afficher weightByOrder[472]
```

### Comment ça marche ?

La table range ses éléments dans un petit tableau interne. Une **fonction de hachage** transforme la clé en un nombre, qui désigne la case où ranger la valeur. Ici, prenons un tableau interne de 5 cases et le reste de la division par 5 comme fonction de hachage :

| Clé | Calcul | Case |
|---|---|---|
| 472 | `472 MOD 5` | 2 |
| 135 | `135 MOD 5` | 0 |
| 87 | `87 MOD 5` | 2 |

Pour retrouver la commande 135, on calcule directement la case 0 : on n'a pas parcouru les autres clés. C'est la force de la table.

Les clés 472 et 87 aboutissent à la même case 2 : c'est une **collision**. La table sait la gérer, par exemple en gardant dans chaque case une petite liste des éléments qui s'y trouvent. Chaque collision ralentit un peu la recherche, et avec beaucoup de collisions la table perd son avantage.

### Ce qu'il faut retenir sur la table de hachage

- lecture, ajout et suppression par clé en `O(1)` **en moyenne** ;
- les clés sont uniques ;
- pas d'ordre garanti entre les éléments ;
- demander une clé absente ne donne pas de valeur : il faut prévoir ce cas.

## La pile : dernier entré, premier sorti

Une **pile** est une collection où l'on ne touche qu'à une extrémité, le **sommet**. Le dernier élément ajouté est le premier retiré : c'est le principe **LIFO** (Last In, First Out), comme une pile d'assiettes. Deux opérations de base :

- `push(stack, x)` : **empiler**, poser `x` au sommet ;
- `pop(stack)` : **dépiler**, retirer et retourner l'élément du sommet.

Une troisième, `isEmpty(stack)`, indique si la pile est vide. Dépiler une pile vide est une erreur.

Application : **revenir sur ses pas**. Le robot note chaque case dépassée ; pour rentrer, il les reprend en sens inverse.

| Action du robot | Opération | Contenu de la pile (sommet à droite) |
|---|---|---|
| quitte (0, 0) vers (1, 0) | `push(path, (0, 0))` | (0, 0) |
| quitte (1, 0) vers (2, 0) | `push(path, (1, 0))` | (0, 0), (1, 0) |
| quitte (2, 0) vers (2, 1) | `push(path, (2, 0))` | (0, 0), (1, 0), (2, 0) |
| demi-tour | `pop(path)` retourne (2, 0) | (0, 0), (1, 0) |
| | `pop(path)` retourne (1, 0) | (0, 0) |
| | `pop(path)` retourne (0, 0) | vide |

Le robot repasse bien par les cases dans l'ordre inverse de l'aller. Vous reconnaissez la pile d'appels du chapitre 06 : une récursion empile ses appels en attente et les termine du plus récent au plus ancien.

## La file : premier entré, premier sorti

Une **file** est une collection où l'on ajoute à une extrémité (la fin) et où l'on retire à l'autre (le début). Le premier élément ajouté est le premier retiré : c'est le principe **FIFO** (First In, First Out), comme une file d'attente. Deux opérations de base :

- `enqueue(queue, x)` : **enfiler**, ajouter `x` à la fin ;
- `dequeue(queue)` : **défiler**, retirer et retourner l'élément du début.

Application : les commandes arrivent au dépôt et doivent être traitées dans l'ordre d'arrivée.

| Événement | Opération | Contenu de la file (début à gauche) |
|---|---|---|
| arrive la commande 472 | `enqueue(orders, 472)` | 472 |
| arrive la commande 135 | `enqueue(orders, 135)` | 472, 135 |
| le robot prend une commande | `dequeue(orders)` retourne 472 | 135 |
| arrive la commande 87 | `enqueue(orders, 87)` | 135, 87 |
| le robot prend une commande | `dequeue(orders)` retourne 135 | 87 |

La commande 472, arrivée la première, est servie la première. Au chapitre 09, une file nous servira à explorer la grille case par case.

## Comparer les structures

Avec la notation `O(...)` du chapitre 07, on peut maintenant comparer, pour `n` éléments :

| Structure | Accès | Insertion ou suppression | Ordre |
|---|---|---|---|
| Tableau | `O(1)` par index | `O(n)` au milieu (décalage) | par index |
| Liste chaînée | `O(n)` par position | `O(1)` une fois le noeud atteint | par chaînage |
| Table de hachage | `O(1)` en moyenne par clé | `O(1)` en moyenne | non garanti |
| Pile | sommet seulement | `O(1)` | dernier entré, premier sorti |
| File | début seulement | `O(1)` | premier entré, premier sorti |

Il n'existe pas de structure parfaite. On choisit en se posant les questions suivantes :

- accède-t-on surtout par position, par clé, ou seulement aux extrémités ?
- insère-t-on souvent au milieu ?
- l'ordre d'arrivée ou l'ordre inverse est-il important ?

## À retenir

- Une structure de données organise les données ; chaque structure rend certaines opérations rapides et d'autres lentes.
- Liste chaînée : noeuds reliés par des références ; insertion rapide, accès par position lent.
- Table de hachage : accès par clé en `O(1)` en moyenne grâce à une fonction de hachage ; les collisions la ralentissent.
- Pile (LIFO) : `push` et `pop` au sommet. File (FIFO) : `enqueue` à la fin, `dequeue` au début.
- On choisit la structure selon l'usage, en comparant les coûts.

## Exercices

Les corrigés sont dans [corriges/08-structures-de-donnees.md](./corriges/08-structures-de-donnees.md).

### Exercice 1 : insérer dans une liste chaînée

La tournée est `A -> B -> D -> null`. On veut insérer `C` entre `B` et `D`.

1. Écrivez les deux instructions, dans le bon ordre.
2. Dessinez la liste après chaque instruction.
3. Que se passe-t-il si l'on exécute d'abord `B.next <- C` ?

### Exercice 2 : parcourir une liste

Écrivez un algorithme qui affiche le nom de chaque arrêt de la liste, dans l'ordre. Donnez l'affichage pour la liste `A -> B -> C -> D -> null`. Combien de liens suit-on pour atteindre `D` depuis `first` ?

### Exercice 3 : la table de hachage

Une table de hachage a 5 cases internes et utilise `clé MOD 5`. Dans quelle case va chacune des clés `472`, `135`, `87` et `21` ? Y a-t-il des collisions ? Combien de comparaisons faut-il pour retrouver `135` ?

### Exercice 4 : la pile

On exécute : `push(s, A)`, `push(s, B)`, `pop(s)`, `push(s, C)`, `pop(s)`, `pop(s)`. Donnez les valeurs retournées par chaque `pop`, puis le contenu de la pile à la fin. Que se passe-t-il si l'on ajoute un `pop(s)` supplémentaire ?

### Exercice 5 : la file

On exécute : `enqueue(q, 472)`, `enqueue(q, 135)`, `dequeue(q)`, `enqueue(q, 87)`, `dequeue(q)`, `dequeue(q)`. Donnez les valeurs retournées par chaque `dequeue`.

### Exercice 6 : choisir

Pour chaque besoin, indiquez la structure la plus adaptée et justifiez en une phrase :

1. retrouver le poids d'un colis à partir de son numéro de commande ;
2. revenir sur ses pas dans l'ordre inverse de l'aller ;
3. traiter les commandes dans l'ordre d'arrivée ;
4. une tournée dans laquelle on insère souvent de nouveaux arrêts au milieu ;
5. lire directement le poids numéro `i` d'une liste de longueur connue.
