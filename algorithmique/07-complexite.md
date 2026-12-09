# 07 - Complexité

## Objectifs du chapitre

- comprendre pourquoi on mesure le coût d'un algorithme en comptant des opérations ;
- lire et écrire la notation `O(...)` ;
- comparer deux algorithmes qui font le même travail (recherche linéaire et dichotomique) ;
- distinguer meilleur cas et pire cas ;
- distinguer complexité en temps et complexité en mémoire.

## Pourquoi un algorithme correct ne suffit pas

Au chapitre précédent, nous avons vu qu'essayer toutes les tournées de 15 colis prendrait plus de 15 jours. Pourtant, l'algorithme est **correct** : il finirait par trouver la meilleure tournée. Un algorithme doit aussi être utilisable dans un temps raisonnable.

Chronométrer un programme ne suffit pas : le résultat dépend de l'ordinateur, du langage, de ce qu'il fait en même temps. On préfère **compter les opérations** (comparaisons, additions, déplacements) en fonction de la taille `n` des données. Ce nombre ne dépend que de l'algorithme.

## Compter les opérations

Combien de comparaisons fait le parcours qui calcule le maximum d'un tableau de `n` éléments (chapitre 05) ? Une comparaison par tour de boucle, sur `n - 1` tours : environ `n`. Si l'on double la taille du tableau, on double le travail.

Pour la double boucle du chapitre 03, qui parcourait toutes les cases d'une grille de `n` colonnes et `n` lignes, le corps de boucle s'exécute `n * n` fois : 100 fois pour `n = 10`, 1 000 000 fois pour `n = 1000`.

Compter à chaque fois toutes les opérations serait pénible, et un détail comme « 2n + 5 » ou « n + 1 » n'a pas d'intérêt quand `n` devient grand. On retient seulement **comment le coût grandit** avec `n`.

## La notation O

La notation `O(...)` (« grand O ») décrit cette croissance. Deux règles :

1. on ne garde que le terme qui croît le plus vite : `n² + 3n + 7` est en `O(n²)` ;
2. on ignore les constantes multiplicatives : `2n` et `5n` sont tous deux en `O(n)`.

Voici les ordres de grandeur les plus courants, avec le nombre d'opérations pour `n = 1000` :

| Notation | Nom | Exemple | Opérations pour n = 1000 |
|---|---|---|---|
| `O(1)` | constant | lire `weights[3]` | 1 |
| `O(log n)` | logarithmique | recherche dichotomique | environ 10 |
| `O(n)` | linéaire | parcourir un tableau | 1 000 |
| `O(n log n)` | quasi-linéaire | bons algorithmes de tri | environ 10 000 |
| `O(n²)` | quadratique | double boucle sur `n` éléments | 1 000 000 |
| `O(2^n)` | exponentiel | tester tous les sous-ensembles | plus de 300 chiffres |

Ici, `log n` désigne le logarithme en base 2 : c'est le nombre de fois qu'on peut diviser `n` par 2 avant d'arriver à 1. Pour `n = 1000`, on arrive à 1 après environ 10 divisions.

Pour sentir ces différences, supposons qu'une machine fasse un million d'opérations par seconde :

| Opérations | Durée |
|---|---|
| 1 000 (`n` pour 1000) | un millième de seconde |
| 1 000 000 (`n²` pour 1000) | 1 seconde |
| 2^30, soit environ 1,07 milliard | environ 18 minutes |
| 2^40 | environ 12 jours |
| 2^50 | environ 36 ans |

Un algorithme exponentiel devient inutilisable dès que `n` dépasse quelques dizaines.

## Meilleur cas, pire cas

Le nombre d'opérations dépend parfois du contenu des données, pas seulement de leur taille. Pour chercher un colis dans un tableau :

- **meilleur cas** : il est à la première case, une comparaison ;
- **pire cas** : il est à la dernière case ou absent, `n` comparaisons.

Par défaut, on donne la complexité dans le **pire cas**, car elle offre une garantie : l'algorithme ne fera jamais pire.

## Deux façons de chercher

Le robot doit retrouver, parmi les poids de ses colis, une valeur donnée.

### Recherche linéaire

On regarde les cases une par une jusqu'à trouver la valeur.

```text
Fonction linearSearch(values : TABLEAU DE ENTIER, wanted : ENTIER) : ENTIER
Début
    Pour i allant de 0 jusqu'à Taille(values) - 1
        Si values[i] = wanted Alors
            Retourner i
        Fin Si
    Fin Pour
    Retourner -1
Fin Fonction
```

La fonction retourne l'index trouvé, ou `-1` si la valeur est absente. Dans le pire cas, elle fait `n` comparaisons : `O(n)`. Elle fonctionne sur n'importe quel tableau.

### Recherche dichotomique

Si le tableau est **trié**, on peut faire beaucoup mieux : on regarde la case du milieu, et selon sa valeur on élimine la moitié du tableau.

```text
Fonction binarySearch(values : TABLEAU DE ENTIER, wanted : ENTIER) : ENTIER
Variables
    low : ENTIER
    high : ENTIER
    middle : ENTIER
Début
    low <- 0
    high <- Taille(values) - 1
    Tant Que low <= high
        middle <- (low + high) DIV 2
        Si values[middle] = wanted Alors
            Retourner middle
        Sinon Si values[middle] < wanted Alors
            low <- middle + 1
        Sinon
            high <- middle - 1
        Fin Si
    Fin Tant Que
    Retourner -1
Fin Fonction
```

Cherchons `40` dans `[3, 8, 12, 17, 21, 26, 34, 40, 47, 55, 61]` (11 éléments, index de 0 à 10) :

| Étape | low | high | middle | values[middle] | Décision |
|---|---|---|---|---|---|
| 1 | 0 | 10 | 5 | 26 | 26 inférieur à 40 : `low` devient 6 |
| 2 | 6 | 10 | 8 | 47 | 47 supérieur à 40 : `high` devient 7 |
| 3 | 6 | 7 | 6 | 34 | 34 inférieur à 40 : `low` devient 7 |
| 4 | 7 | 7 | 7 | 40 | trouvé à l'index 7 |

Quatre comparaisons au lieu de huit pour la recherche linéaire. À chaque étape, la zone de recherche est divisée par deux : la complexité est `O(log n)`.

| Taille `n` du tableau | Linéaire (pire cas) | Dichotomique (pire cas) |
|---|---|---|
| 10 | 10 | 4 |
| 100 | 100 | 7 |
| 1 000 | 1 000 | 10 |
| 10 000 | 10 000 | 14 |

Passer de 1 000 à 10 000 éléments ajoute seulement 4 étapes à la recherche dichotomique. La contrepartie : le tableau doit être **trié**, et trier a lui-même un coût, que nous étudierons au chapitre 10.

## Complexité en mémoire

La **complexité spatiale** mesure la mémoire supplémentaire nécessaire en plus des données de départ.

- la recherche linéaire n'utilise que quelques variables : `O(1)` ;
- copier un tableau de `n` éléments demande `O(n)` de mémoire en plus ;
- une récursion de profondeur `n` garde `n` appels en attente dans la pile d'appels : `O(n)` (chapitre 06).

Un algorithme qui travaille directement dans le tableau reçu, sans le copier, est dit **en place**.

Il faut souvent choisir : gagner du temps en utilisant plus de mémoire, ou économiser la mémoire en refaisant des calculs.

## Ce qu'on a déjà croisé

Avec cette notation, on peut résumer plusieurs résultats des chapitres précédents :

- lire une case d'un tableau par son index : `O(1)` (chapitre 05) ;
- parcourir un tableau (somme, comptage, maximum) : `O(n)` ;
- insérer au début d'un tableau (décalage de tous les éléments) : `O(n)` ;
- double boucle imbriquée sur `n` éléments : en général `O(n²)` (chapitre 03) ;
- essayer toutes les tournées de `n` colis : `O(n!)`, encore pire que l'exponentiel (chapitre 06) ;
- `countRoutes` du chapitre 06 : un nombre d'appels qui explose.

Les chapitres suivants réutiliseront cette notation pour comparer les structures de données (chapitre 08), les parcours d'arbres et de graphes (chapitre 09) et les tris (chapitre 10).

## À retenir

- On mesure le coût d'un algorithme en comptant des opérations en fonction de `n`, pas en chronométrant.
- `O(...)` ne garde que le terme dominant et ignore les constantes.
- Ordre de croissance : `O(1)`, `O(log n)`, `O(n)`, `O(n log n)`, `O(n²)`, `O(2^n)`.
- Par défaut, on raisonne sur le pire cas.
- La recherche dichotomique (`O(log n)`) bat la recherche linéaire (`O(n)`), mais exige un tableau trié.
- La complexité spatiale mesure la mémoire supplémentaire utilisée.

## Exercices

Les corrigés sont dans [corriges/07-complexite.md](./corriges/07-complexite.md).

### Exercice 1 : compter les tours de boucle

Pour `n = 1000`, combien de fois s'exécute le corps de chaque boucle ?

```text
Boucle A
Pour i allant de 1 jusqu'à n
    afficher i
Fin Pour

Boucle B
Pour i allant de 1 jusqu'à n
    Pour j allant de 1 jusqu'à n
        afficher i, j
    Fin Pour
Fin Pour

Boucle C
i <- 1
Tant Que i <= n
    afficher i
    i <- i * 2
Fin Tant Que
```

Donnez ensuite la complexité de chacune avec la notation `O`.

### Exercice 2 : simplifier

Donnez la complexité de chaque coût :

1. `3n + 10`
2. `n² + 5n`
3. `4`
4. `2n² + 100n + 7`

### Exercice 3 : dérouler la recherche dichotomique

Avec le tableau `[3, 8, 12, 17, 21, 26, 34, 40, 47, 55, 61]`, déroulez `binarySearch` pour `3`, puis pour `10`. Pour chaque étape, notez `low`, `high`, `middle` et `values[middle]`. Que retourne la fonction dans chaque cas ?

### Exercice 4 : estimer

1. Combien d'étapes au maximum pour chercher dans un tableau trié de 1 000 éléments ? De 1 000 000 éléments ? (Indice : combien de fois peut-on diviser 1 000 000 par 2 avant d'arriver à 1 ?)
2. Votre réponse a-t-elle de l'intérêt pour un tableau de 5 éléments ? Pourquoi ?

### Exercice 5 : comparer deux algorithmes

Un algorithme A fait `n²` opérations et un algorithme B fait `n log n` opérations. Pour `n = 1000`, combien d'opérations chacun fait-il (au plus proche) ? Combien de fois B est-il plus rapide que A ?

### Exercice 6 : le temps qu'il faut

Une machine fait un million d'opérations par seconde. Combien de temps pour exécuter `2^30` opérations ? Et pour `2^40` ? Que pensez-vous d'un algorithme en `O(2^n)` pour `n = 40` ?
