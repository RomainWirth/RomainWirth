# 09 - Arbres et graphes

## Objectifs du chapitre

- connaître le vocabulaire des arbres et des arbres binaires ;
- comprendre l'arbre binaire de recherche et pourquoi il accélère la recherche ;
- reconnaître un tas ;
- représenter la grille du robot sous forme de graphe ;
- distinguer parcours en profondeur et parcours en largeur, et suivre un parcours en largeur à la main.

## Comment organiser des données qui se ramifient ?

Jusqu'ici, nos structures étaient des suites : tableau, liste, pile, file. Certaines données se ramifient : le dépôt répartit ses livraisons en deux secteurs, chaque secteur en plusieurs zones, et ainsi de suite. Cette organisation en niveaux s'appelle un **arbre**.

```text
                 Depot
               /       \
           North        South
          /     \          \
     Zone A    Zone B     Zone C
```

## L'arbre : vocabulaire

Un **arbre** est une structure hiérarchique composée de **noeuds** reliés entre eux.

- La **racine** est le noeud du sommet, celui qui n'a pas de parent (`Depot`).
- Un noeud a des **enfants** : les noeuds reliés juste en dessous de lui. `North` est le **parent** de `Zone A` et de `Zone B`.
- Une **feuille** est un noeud sans enfant (`Zone A`, `Zone B`, `Zone C`).
- Un **sous-arbre** est un noeud avec tous ses descendants : `North`, `Zone A` et `Zone B` forment un sous-arbre.
- La **hauteur** est le nombre de niveaux : ici 3.

On retrouve cette organisation dans les dossiers d'un ordinateur, dans les menus d'un site ou dans les arbres de décision.

## L'arbre binaire

Un **arbre binaire** est un arbre dans lequel chaque noeud a **au plus deux enfants**, l'enfant **gauche** et l'enfant **droit**. En pseudo-code, un noeud se décrit avec une structure (chapitre 08) ; `null` désigne l'absence d'enfant.

```text
Structure Node
    value : ENTIER
    left : Node
    right : Node
Fin Structure
```

## L'arbre binaire de recherche

Un **arbre binaire de recherche** (ABR) respecte une règle : pour chaque noeud, **toutes les valeurs du sous-arbre gauche sont plus petites** et **toutes celles du sous-arbre droit sont plus grandes**. Les valeurs de notre exemple sont des poids de colis, supposés tous différents :

```text
            40
          /    \
       25        60
      /  \      /  \
    15    30  50    70
              /
            45
```

Vérifions la règle sur `60` : sa gauche (`50` et `45`) est plus petite, sa droite (`70`) est plus grande.

### Chercher une valeur

Cherchons `45` :

1. on compare avec la racine `40` : 45 est plus grand, on va à droite ;
2. on compare avec `60` : 45 est plus petit, on va à gauche ;
3. on compare avec `50` : 45 est plus petit, on va à gauche ;
4. on trouve `45`.

On a visité 4 noeuds sur 8. À chaque comparaison, on écarte tout un côté de l'arbre. La recherche s'écrit naturellement de façon récursive (chapitre 06) :

```text
Fonction search(node : Node, wanted : ENTIER) : BOOLÉEN
Début
    Si node = null Alors
        Retourner Faux
    Sinon Si wanted = node.value Alors
        Retourner Vrai
    Sinon Si wanted < node.value Alors
        Retourner search(node.left, wanted)
    Sinon
        Retourner search(node.right, wanted)
    Fin Si
Fin Fonction
```

Il y a deux cas de base : l'emplacement est vide (`null`), la valeur est absente ; ou on a trouvé la valeur. Chercher `55` visite `40`, `60`, `50`, puis tombe sur l'enfant droit de `50`, qui est vide : la fonction retourne `Faux`.

### Insérer une valeur

L'insertion suit le chemin d'une recherche : on descend jusqu'à un emplacement vide, et la nouvelle valeur y devient une feuille.

```text
Fonction insert(node : Node, value : ENTIER) : Node
Début
    Si node = null Alors
        Retourner Node(value)
    Sinon Si value < node.value Alors
        node.left <- insert(node.left, value)
    Sinon
        node.right <- insert(node.right, value)
    Fin Si
    Retourner node
Fin Fonction
```

`Node(value)` crée un nouveau noeud sans enfant. Pour insérer `35` : on compare avec `40` (gauche), `25` (droite), `30` (droite) ; `30` n'a pas d'enfant droit : `35` devient son enfant droit.

### Les parcourir dans l'ordre

Le **parcours infixe** visite d'abord le sous-arbre gauche, puis le noeud, puis le sous-arbre droit.

```text
Procédure inOrder(node : Node)
Début
    Si node != null Alors
        inOrder(node.left)
        afficher node.value
        inOrder(node.right)
    Fin Si
Fin Procédure
```

Sur notre arbre, il affiche `15, 25, 30, 40, 45, 50, 60, 70` : **les valeurs dans l'ordre croissant**. L'ABR est donc aussi un moyen de trier.

### Arbre équilibré ou non

La rapidité de la recherche dépend de la forme de l'arbre. Dans un arbre **équilibré**, les deux côtés ont une hauteur voisine : la recherche coûte environ `log n` comparaisons, soit `O(log n)` (chapitre 07). Mais si l'on insère les valeurs déjà triées (`15, 25, 30, 40, ...`), chaque valeur devient l'enfant droit de la précédente : l'arbre est une chaîne, aussi longue qu'une liste, et la recherche retombe à `O(n)`. Il existe des variantes qui se rééquilibrent d'elles-mêmes, que ce cours ne détaille pas.

## Le tas

Un **tas** (heap) est un arbre binaire **presque complet** (tous les niveaux sont remplis, sauf peut-être le dernier, qui se remplit de gauche à droite) où **chaque noeud est plus grand que ses enfants**. Le plus grand élément est donc toujours à la racine.

```text
            90
          /    \
        70      80
       /  \    /
     40    60 50
```

On l'utilise pour retrouver immédiatement le plus grand élément (ici, la commande la plus urgente) : le lire coûte `O(1)`, le retirer et réorganiser l'arbre coûte `O(log n)`. Contrairement à l'ABR, un tas ne range pas ses valeurs dans l'ordre : `70` est à gauche de `80` bien qu'il soit plus petit, et rien n'oblige les enfants d'un côté à être plus petits ou plus grands que ceux de l'autre côté. Seule la relation entre un parent et ses enfants compte.

## Le graphe

Un **graphe** est un ensemble de **sommets** reliés par des **arêtes**. Un arbre est un cas particulier de graphe : connexe et sans cycle. Un graphe général peut contenir des cycles et ne représente pas forcément une hiérarchie.

On distingue :

- les graphes **non orientés** (une arête se parcourt dans les deux sens) et **orientés** (sens unique) ;
- les graphes **pondérés** (chaque arête porte une valeur, comme une distance ou un coût).

On l'utilise pour modéliser des réseaux : routes, relations entre personnes, ordinateurs connectés. On le stocke en mémoire par une **liste d'adjacence** (pour chaque sommet, la liste de ses voisins) ou une **matrice d'adjacence** (un tableau à deux dimensions qui indique si deux sommets sont reliés).

### La grille du robot est un graphe

Chaque case libre est un sommet. Deux cases voisines (haut, bas, gauche, droite) sont reliées par une arête, sauf si l'une des deux est un mur. Chercher le chemin du robot revient à chercher un chemin dans ce graphe. Voici une carte de 5 sur 5, `S` pour le départ en `(0, 0)`, `T` pour la destination en `(4, 4)` et `#` pour les murs :

```text
      x=0 x=1 x=2 x=3 x=4
y=0    S   .   .   #   .
y=1    .   #   .   #   #
y=2    .   #   .   .   .
y=3    .   .   #   .   #
y=4    #   .   .   .   T
```

## Parcourir un graphe

Pour explorer un arbre ou un graphe, il faut une stratégie.

- Le **parcours en profondeur** explore un chemin jusqu'au bout avant de revenir en arrière. Il s'écrit naturellement avec la récursivité (chapitre 06) ou avec une pile (chapitre 08). Le parcours infixe ci-dessus est un parcours en profondeur.
- Le **parcours en largeur** explore les sommets **niveau par niveau** : d'abord le point de départ, puis tous ses voisins, puis les voisins de ces voisins. Il utilise une **file** (chapitre 08).

Sur l'ABR, le parcours en largeur visite `40`, puis `25` et `60`, puis `15`, `30`, `50` et `70`, puis `45`. Un parcours en profondeur dit préfixe (le noeud, puis la gauche, puis la droite) visite `40, 25, 15, 30, 60, 50, 45, 70`.

### Le plus court chemin avec le parcours en largeur

Quand toutes les arêtes comptent pour 1 (un déplacement du robot), le parcours en largeur donne le **plus petit nombre de déplacements** vers chaque case : il visite d'abord les cases à la distance 1, puis 2, puis 3. La première fois qu'il atteint une case, c'est par un plus court chemin.

```text
Fonction bfsDistances(start) : tableau de distances
Début
    Pour chaque cellule cell de la carte
        distance[cell] <- -1
    Fin Pour
    distance[start] <- 0
    enqueue(queue, start)
    Tant Que NON isEmpty(queue)
        current <- dequeue(queue)
        Pour chaque neighbor de current
            Si distance[neighbor] = -1 Alors
                distance[neighbor] <- distance[current] + 1
                enqueue(queue, neighbor)
            Fin Si
        Fin Pour
    Fin Tant Que
    Retourner distance
Fin Fonction
```

La valeur `-1` signifie « pas encore visité ». `Pour chaque neighbor de current` parcourt les cases voisines qui sont dans la carte et qui ne sont pas des murs.

Déroulons l'algorithme sur la carte, en notant les cases à chaque niveau :

| Niveau | Cases à cette distance |
|---|---|
| 0 | (0, 0) |
| 1 | (1, 0), (0, 1) |
| 2 | (2, 0), (0, 2) |
| 3 | (2, 1), (0, 3) |

Les distances finales de toute la carte sont :

```text
      x=0 x=1 x=2 x=3 x=4
y=0    0   1   2   #   X
y=1    1   #   3   #   #
y=2    2   #   4   5   6
y=3    3   4   #   6   #
y=4    #   5   6   7   8
```

La case `T` en `(4, 4)` est à 8 déplacements. La case `X` en `(4, 0)` n'a jamais été atteinte : elle est entourée de murs, et sa distance reste `-1`. Le parcours en largeur sait donc aussi dire qu'une case est inaccessible.

Les distances ne se déduisent pas toujours de la formule des écarts de colonnes et de lignes (la distance du chapitre 04) : si les murs obligent à contourner, le chemin est plus long. L'écart de colonnes et de lignes n'est qu'un minimum.

Quand les arêtes ont des poids différents (par exemple des routes de longueurs variables), le parcours en largeur ne suffit plus : on utilise des algorithmes dédiés, comme celui de Dijkstra, qui ne sont pas détaillés ici.

## À retenir

- Un arbre est hiérarchique (racine, enfants, feuilles) ; un arbre binaire a au plus deux enfants par noeud.
- Dans un arbre binaire de recherche, les petites valeurs sont à gauche, les grandes à droite : le parcours infixe les donne dans l'ordre croissant.
- La recherche dans un ABR équilibré coûte `O(log n)` ; dans un arbre dégénéré (une chaîne), `O(n)`.
- Dans un tas, chaque noeud est plus grand que ses enfants : le maximum est à la racine.
- Un graphe est un ensemble de sommets et d'arêtes ; la grille du robot en est un.
- Le parcours en profondeur utilise la récursivité ou une pile ; le parcours en largeur utilise une file et donne les plus courts chemins quand chaque arête compte pour 1.

## Exercices

Les corrigés sont dans [corriges/09-arbres-et-graphes.md](./corriges/09-arbres-et-graphes.md).

### Exercice 1 : vocabulaire

Avec l'arbre des zones de livraison du début du chapitre :

1. Quelle est la racine ? Quelles sont les feuilles ?
2. Quel est le parent de `Zone C` ?
3. Quels noeuds forment le sous-arbre de `South` ?
4. Cet arbre est-il binaire ? Pourquoi ?

### Exercice 2 : chercher dans un ABR

Avec l'arbre de recherche du cours (racine `40`), donnez la liste des noeuds visités pour chercher `30`, `70` puis `55`. Dans chaque cas, quel est le résultat ?

### Exercice 3 : insérer

Insérez `35` puis `65` dans l'ABR du cours. Pour chaque valeur, listez les comparaisons effectuées et dessinez la feuille ajoutée. Quelle est ensuite la hauteur de l'arbre ?

### Exercice 4 : trois parcours

Donnez les trois parcours en profondeur de l'ABR du cours : préfixe (noeud, gauche, droite), infixe (gauche, noeud, droite) et suffixe (gauche, droite, noeud).

### Exercice 5 : un arbre dégénéré

On insère dans un ABR vide, dans cet ordre, les valeurs `15, 25, 30, 40, 45, 50, 60, 70`.

1. Dessinez l'arbre obtenu.
2. Combien de comparaisons pour chercher `70` ? Comparez avec l'arbre équilibré du cours.
3. Comment éviter ce problème en pratique ?

### Exercice 6 : est-ce un tas ?

Pour chacun des deux arbres, dites s'il s'agit d'un tas (chaque noeud plus grand que ses enfants). Le premier a pour racine `90`, enfants `70` et `80`, puis `40` et `60` sous `70`, et `50` sous `80`. Le second a pour racine `90`, enfants `70` et `80`, puis `40` et `85` sous `70`, et `50` sous `80`.

### Exercice 7 : parcours en largeur sur une carte

On utilise la carte du cours.

1. Complétez, niveau par niveau, les cases atteintes aux distances 4, 5, 6, 7 et 8.
2. Quelle est la distance de `S` à `T` ? Comparez avec l'écart de colonnes et de lignes.
3. Quelle case n'est jamais atteinte ?

### Exercice 8 : contourner un mur

```text
      x=0 x=1 x=2 x=3 x=4
y=0    S   .   .   .   .
y=1    #   #   #   #   .
y=2    .   .   .   .   .
y=3    .   #   #   #   #
y=4    .   .   .   .   T
```

1. Quelle est la distance `S` vers `T` si l'on ne tient pas compte des murs ?
2. Quelle est la vraie distance ? Décrivez le chemin.
3. Pourquoi le parcours en largeur donne-t-il le bon résultat ?
