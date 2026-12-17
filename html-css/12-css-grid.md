# 12. CSS Grid

Durée estimée : 75 minutes
Prérequis : chapitres 08 et 11

## Objectifs

À la fin de ce chapitre, tu sais :

- activer une grille avec `display: grid` et définir des colonnes avec `grid-template-columns` ;
- répartir l'espace avec l'unité `fr` et répéter des colonnes avec `repeat()` ;
- créer une grille dont le nombre de colonnes s'adapte à la largeur disponible, avec `repeat()`, `auto-fill` ou `auto-fit`, et `minmax()` ;
- faire occuper plusieurs colonnes à un élément avec `grid-column` ;
- placer des éléments avec des zones nommées, grâce à `grid-template-areas` et `grid-area` ;
- choisir entre Flexbox et Grid ;
- refaire la galerie du projet de recettes avec Grid et lui ajouter un sommaire.

---

## 1. Le point de départ

Comme vu dans le chapitre précédent, Flexbox permet de disposer des éléments sur une seule dimension : une ligne, ou une colonne. Avec Flexbox, chaque ligne s'organise indépendamment des autres : les éléments d'une ligne ne s'alignent pas forcément sous ceux de la ligne précédente.

Pour aligner des éléments à la fois en lignes et en colonnes, on utilise CSS Grid, un système de mise en page à deux dimensions. Il sert à organiser l'aspect de la page : placer chaque zone là où on le souhaite, par exemple une grille de photos, ou un menu à gauche et un contenu à droite. Il ne sert pas à présenter des données qu'on lit grâce à l'en-tête de leur ligne et de leur colonne, comme un classement sportif (une ligne par équipe, une colonne par résultat) : pour cela, on utilise un tableau HTML (chapitre 6).

Dans le projet de recettes, la galerie est faite avec Flexbox (chapitre 11). Dans ce chapitre, tu la refais avec Grid, puis tu ajoutes à gauche du contenu un sommaire, c'est-à-dire une liste de liens vers les crêpes, les notes et le tableau des temps de préparation.

### Prépare ton projet

Utilise ton projet `recipes/`, dans l'état où il se trouve à la fin du chapitre 11. Si ton projet n'est pas dans cet état, repars de l'[état du projet à la fin du chapitre 11](./corriges/11-flexbox.md#état-du-projet-à-la-fin-du-chapitre). Les règles ajoutées par les exercices du chapitre 11 peuvent rester : elles ne gênent pas ce chapitre. Tu modifies `css/style.css` et, à partir de la section 6, `index.html`.

Les résultats décrits dans ce chapitre supposent une fenêtre de navigateur d'au moins 1 200 px de large. Si la tienne est plus étroite, agrandis-la avant de commencer. Si tu la redimensionnes ensuite, la disposition peut changer : c'est normal, et le chapitre 13 explique comment l'adapter. Si ton écran est trop étroit pour une telle fenêtre, réduis le zoom du navigateur : la page dispose alors de plus de largeur.

Référence : [Grilles](https://developer.mozilla.org/fr/docs/Learn_web_development/Core/CSS_layout/Grids) (MDN, en français).

---

## 2. Une première grille

Par défaut, les éléments de type bloc s'empilent les uns sous les autres, dans une seule colonne. Pour les répartir dans plusieurs colonnes alignées, on décrit une grille : le parent définit les colonnes, et ses enfants viennent s'y placer dans l'ordre où ils apparaissent dans le HTML. Pour cela, on déclare `display: grid` sur le parent, puis on définit les colonnes avec `grid-template-columns` :

```css
sélecteur {
  display: grid;
  grid-template-columns: largeur largeur;
}
```

- `display: grid` : le conteneur de grille ; ses enfants directs deviennent des éléments de la grille. Sans cette ligne, `grid-template-columns` n'a aucun effet ;
- `grid-template-columns` : la largeur de chaque colonne, séparées par des espaces. Chaque valeur crée une colonne, par exemple `250px`.

Sans `grid-template-columns`, la grille n'a qu'une seule colonne : les éléments s'empilent les uns sous les autres, comme le font par défaut les éléments de type bloc.

Jusqu'à présent, on a déclaré des colonnes, mais pas de lignes. Il n'est pas nécessaire de déclarer les lignes : la grille ajoute automatiquement autant de lignes qu'il faut pour placer tous les éléments. Quand une ligne est remplie, les éléments suivants passent à la ligne du dessous.

Pour espacer les lignes et les colonnes, on utilise `gap`, comme avec Flexbox (chapitre 11, section 5).

Dans le projet de recettes, la galerie utilise encore Flexbox. Pour la refaire avec Grid, on supprime d'abord la règle `.gallery article` du chapitre 11 : la propriété `flex` ne s'applique qu'aux éléments d'un conteneur flexible, elle n'aurait plus d'effet. Puis on remplace la règle `.gallery` par :

```css
.gallery {
  display: grid;
  grid-template-columns: 400px 400px;
  gap: 1rem;
}
```

- `display: grid` : fait de la galerie un conteneur de grille, dont les deux articles sont les éléments de la grille ;
- `grid-template-columns: 400px 400px` : crée deux colonnes de `400px` chacune ;
- `gap: 1rem` : sépare les colonnes et les lignes de `1rem`.

Tu obtiens les articles « Crêpes » et « Notes » côte à côte, dans deux colonnes de même largeur.

**Essaie :**

- Remplace le second `400px` par `600px` : la colonne de « Notes » s'élargit. Remets ensuite `400px`.
- Supprime la ligne `display: grid` : les articles s'empilent et `grid-template-columns` n'a plus d'effet. Remets ensuite la ligne.

Référence : [`grid-template-columns`](https://developer.mozilla.org/fr/docs/Web/CSS/grid-template-columns) (MDN).

---

## 3. L'unité `fr` et `repeat()`

Avec des largeurs en pixels, les colonnes gardent la même taille quelle que soit la largeur de la fenêtre : si elle est plus large, il reste de l'espace vide à droite. Pour que les colonnes se partagent toute la largeur du conteneur, on utilise l'unité `fr`, abréviation de « fraction ». Elle découpe la largeur du conteneur en parts, et chaque colonne reçoit le nombre de parts qu'on lui indique.

Par exemple, dans un conteneur de `900px` de large, sans `gap` :

- avec `grid-template-columns: 1fr 2fr`, on compte 1 + 2 = 3 parts. Chaque part fait 900 ÷ 3 = `300px`, donc la première colonne fait `300px` (1 part) et la seconde `600px` (2 parts) ;
- avec `grid-template-columns: 200px 1fr`, la première colonne garde ses `200px`, et la seconde reçoit tout le reste : 900 − 200 = `700px`.

> **[ILLUSTRATION ch12-1]** Schéma d'un conteneur de 900px divisé en deux colonnes avec `grid-template-columns: 1fr 2fr` : une première colonne de 1 part (300px) et une seconde de 2 parts (600px).

Quand une grille compte beaucoup de colonnes de même taille, écrire la valeur à chaque fois devient long. Selon le principe qu'on vient de voir, si on souhaite diviser en 6 colonnes égales, on serait obligé d'écrire ainsi : `1fr 1fr 1fr 1fr 1fr 1fr`. Pour éviter cette répétition, on utilise `repeat()`, qui répète une taille ou un motif de tailles un nombre de fois donné :

```css
sélecteur {
  display: grid;
  grid-template-columns: repeat(nombre, taille);
}
```

- `display: grid` : le conteneur de grille, comme à la section 2 ;
- `nombre` : le nombre de répétitions ;
- `taille` : la taille à répéter, par exemple `1fr`.

Si on souhaite que les deux articles aient la même largeur, on pourra déclarer ainsi :

```css
.gallery {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 1rem;
}
```

- `display: grid` : fait de la galerie un conteneur de grille ;
- `grid-template-columns: repeat(2, 1fr)` : crée deux colonnes de `1fr` chacune, c'est-à-dire de même largeur. Cette écriture équivaut à `1fr 1fr` ;
- `gap: 1rem` : sépare les colonnes de `1rem`.

Tu obtiens les articles « Crêpes » et « Notes » côte à côte, à largeur égale, qui se partagent toute la largeur de la galerie.

**Essaie :** remplace `repeat(2, 1fr)` par `2fr 1fr` : l'article « Crêpes » devient deux fois plus large que « Notes ». Remets ensuite `repeat(2, 1fr)`.

`repeat()` s'utilise aussi avec plusieurs tailles, et se combine avec d'autres colonnes. Le tableau suivant donne plusieurs exemples possibles d'écriture, et la liste de colonnes équivalente, écrite sans `repeat()` :

| Écriture avec `repeat()` | Équivaut à | Colonnes obtenues |
|---|---|---|
| `repeat(3, 1fr)` | `1fr 1fr 1fr` | Trois colonnes de même largeur. |
| `repeat(2, 1fr 2fr)` | `1fr 2fr 1fr 2fr` | Quatre colonnes : une étroite, une large, une étroite, une large. |
| `200px repeat(2, 1fr)` | `200px 1fr 1fr` | Une colonne de `200px`, suivie de deux colonnes de même largeur qui se partagent le reste. |
| `1fr repeat(2, 2fr) 1fr` | `1fr 2fr 2fr 1fr` | Quatre colonnes : les deux du milieu sont deux fois plus larges que les deux extrémités. |

Références : [`repeat()`](https://developer.mozilla.org/fr/docs/Web/CSS/repeat) (MDN).

---

## 4. Une grille qui s'adapte à la largeur

Avec un nombre de colonnes fixé, la grille garde le même nombre de colonnes quelle que soit la largeur de la fenêtre. Par exemple, avec `repeat(2, 1fr)`, on obtient toujours deux colonnes qui se partagent la largeur disponible. Si on rétrécit la fenêtre, les colonnes deviennent très étroites : le contenu dispose de moins de place et occupe plus de hauteur. On peut plutôt faire en sorte que le nombre de colonnes s'ajuste à la largeur disponible. On combine alors `repeat()` avec le mot-clé `auto-fill` et la fonction `minmax()` :

```css
sélecteur {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(minimum, maximum));
}
```

- `display: grid` : le conteneur de grille, comme à la section 2 ;
- `auto-fill` : à la place d'un nombre de colonnes, ce mot-clé demande au navigateur de créer autant de colonnes que la largeur du conteneur le permet, sans qu'elles débordent ;
- `minmax(minimum, maximum)` : cette fonction définit la taille de chaque colonne, comprise entre `minimum` et `maximum`. Le navigateur utilise `minimum` pour savoir combien de colonnes tiennent, puis chaque colonne grandit jusqu'à `maximum`.

Si on souhaite que le nombre de colonnes de la galerie s'adapte à la fenêtre, avec des colonnes d'au moins `380px`, on pourra déclarer ainsi :

```css
.gallery {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(380px, 1fr));
  gap: 1rem;
}
```

- `display: grid` : fait de la galerie un conteneur de grille ;
- `grid-template-columns: repeat(auto-fill, minmax(380px, 1fr))` : crée autant de colonnes d'au moins `380px` que la largeur le permet ; elles s'élargissent ensuite jusqu'à `1fr` pour se partager l'espace restant. `380px` est la largeur dont l'article « Crêpes » a besoin pour son image de `300px` et les marges de sa figure (`40px` de chaque côté) ;
- `gap: 1rem` : sépare les colonnes et les lignes de `1rem`.

Tu obtiens les articles « Crêpes » et « Notes » côte à côte, suivis d'une ou plusieurs colonnes vides à droite : la galerie compte plus de colonnes que d'articles.

La valeur `auto-fit` fonctionne comme `auto-fill`, avec une différence qui apparaît quand il y a moins d'éléments que de colonnes. Avec `auto-fill`, les colonnes vides sont conservées : elles occupent de la place, et les éléments ne s'étendent pas jusqu'au bord droit de la galerie. Avec `auto-fit`, les colonnes vides sont supprimées, et les colonnes qui contiennent des éléments s'élargissent pour se partager toute la largeur.

Par exemple, dans une fenêtre de `1 200px`, la galerie compte trois colonnes d'environ `384px`. Avec `auto-fill`, les deux articles occupent les deux premières colonnes, et la troisième reste vide. Avec `auto-fit`, la troisième colonne disparaît, et chaque article mesure environ `584px`.

`auto-fit` ne supprime que les colonnes qui ne contiennent aucun élément, sur toutes les lignes. Dès qu'il y a au moins autant d'éléments que de colonnes, chaque colonne contient un élément sur la première ligne : aucune n'est supprimée, et `auto-fit` donne le même résultat que `auto-fill`.

Par exemple, si la galerie contenait quatre articles, il y aurait trois articles sur la première ligne et un seul sur la seconde. Les colonnes restent toutes de `384px`, avec `auto-fill` comme avec `auto-fit` : le dernier article occupe la première colonne, et l'espace à sa droite reste vide.

> **[ILLUSTRATION ch12-2]** Deux schémas de galerie de trois colonnes. Premier schéma, deux articles : avec `auto-fill`, deux colonnes occupées et une colonne vide ; avec `auto-fit`, la colonne vide disparaît et les deux articles s'élargissent. Second schéma, quatre articles : trois articles sur la première ligne, un sur la seconde, identique avec `auto-fill` et `auto-fit`.

**Essaie :** remplace `auto-fill` par `auto-fit` : la colonne vide disparaît, et les deux articles se partagent la largeur de la galerie. Réduis ensuite la fenêtre : quand la place manque, « Notes » passe sous « Crêpes ». Agrandis de nouveau la fenêtre. Garde `auto-fit` pour la suite du chapitre.

Référence : [`minmax()`](https://developer.mozilla.org/fr/docs/Web/CSS/minmax) (MDN).

---

## 5. Occuper plusieurs colonnes

Par défaut, chaque élément d'une grille occupe une seule colonne. Pour mettre un élément en avant, par exemple un article plus large que les autres, on peut lui faire occuper plusieurs colonnes avec `grid-column` et le mot-clé `span` :

```css
sélecteur {
  grid-column: span nombre;
}
```

- `sélecteur` : un élément de la grille, donc un enfant direct d'un conteneur de grille ;
- `span nombre` : le nombre de colonnes que l'élément occupe.

Si on souhaite que l'article « Crêpes » occupe deux colonnes, on pourra déclarer ainsi :

```css
#crepes {
  grid-column: span 2;
}
```

- `#crepes` : l'article « Crêpes », qui est un élément de la grille ;
- `grid-column: span 2` : l'article occupe deux colonnes.

Tu obtiens, sur une fenêtre assez large pour trois colonnes, l'article « Crêpes » sur deux colonnes et l'article « Notes » sur la troisième. Sur une fenêtre plus étroite, la grille compte moins de colonnes : « Crêpes » occupe alors toute la ligne, et « Notes » passe en dessous.

Une autre écriture indique l'endroit où l'élément commence et l'endroit où il se termine. Elle utilise les lignes de grille (*grid lines* en anglais) : ce sont les traits verticaux qui séparent les colonnes, y compris à gauche de la première et à droite de la dernière. Elles sont numérotées à partir de `1` (à ne pas confondre avec les lignes d'éléments, c'est-à-dire les éléments alignés horizontalement dans la grille) :

```css
sélecteur {
  grid-column: début / fin;
}
```

- `sélecteur` : un élément de la grille ;
- `début` : le numéro de la ligne de grille où l'élément commence ;
- `fin` : le numéro de la ligne de grille où il se termine.

Avec trois colonnes, il y a quatre lignes de grille : la première est à gauche de la première colonne, la quatrième est à droite de la troisième. Par exemple, `grid-column: 1 / 3` va de la première à la troisième ligne de grille, et occupe donc les deux premières colonnes, comme `span 2`.

> **[ILLUSTRATION ch12-3]** Schéma d'une grille de trois colonnes avec les quatre lignes de grille numérotées de 1 à 4, et un élément placé avec `grid-column: 1 / 3` qui occupe les deux premières colonnes.

**Essaie :** remplace `span 2` par `1 / 3` : le résultat est le même. Supprime ensuite la règle `#crepes` : la suite du chapitre repart de la galerie de la section 4.

Référence : [`grid-column`](https://developer.mozilla.org/fr/docs/Web/CSS/grid-column) (MDN).

---

## 6. Les zones nommées

Quand une page est composée de plusieurs zones, comme un sommaire, une galerie et un tableau, on peut dessiner la mise en page avec des noms plutôt qu'avec des numéros de colonnes et de lignes. On donne un nom à chaque zone : on utilise `grid-template-areas` sur le conteneur, et `grid-area` sur chaque élément :

```css
conteneur {
  display: grid;
  grid-template-columns: largeur largeur;
  grid-template-areas:
    "zone zone"
    "zone zone";
}

élément {
  grid-area: zone;
}
```

- `display: grid` et `grid-template-columns` : le conteneur de grille et ses colonnes, comme aux sections précédentes ;
- `grid-template-areas` : un texte entre guillemets par ligne de la grille. Chaque texte contient un nom par colonne, séparés par des espaces : `"zone zone"` décrit une ligne de deux colonnes. Chaque nom occupe une cellule, c'est-à-dire l'intersection d'une ligne et d'une colonne. Un nom écrit dans plusieurs cellules forme une seule zone, qui s'étend sur ces cellules. Un point `.` laisse une cellule vide ;
- `grid-area` : le nom de la zone dans laquelle on place l'élément.

Pour résumer, voici le vocabulaire d'une grille : les colonnes, les lignes d'éléments, les lignes de grille numérotées (section 5), l'espace `gap` entre les colonnes et les lignes, les cellules et les zones. Une cellule est l'intersection d'une ligne et d'une colonne ; une zone est formée d'une ou plusieurs cellules voisines.

> **[ILLUSTRATION ch12-4]** Schéma d'une grille de trois colonnes et deux lignes, avec ses lignes de grille numérotées, une cellule, une zone de deux cellules, l'espace `gap` entre les colonnes et les lignes, et les étiquettes « colonne » et « ligne ».

Les cellules qui portent le même nom doivent, ensemble, dessiner un rectangle, sans forme en L ni trou : sinon, la déclaration `grid-template-areas` est invalide. Cette déclaration est valide : `menu` occupe deux cellules l'une sous l'autre, ce qui forme un rectangle.

```css
grid-template-areas:
  "menu contenu"
  "menu pied";
```

Celle-ci est invalide : `menu` occupe trois cellules en forme de L, ce qui ne forme pas un rectangle. Dans ce cas, le navigateur ignore la déclaration entière.

```css
grid-template-areas:
  "menu menu"
  "menu contenu";
```

> **[ILLUSTRATION ch12-5]** Deux schémas de grille de deux colonnes et deux lignes. Premier schéma, valide : `menu` occupe les deux cellules de la première colonne (un rectangle). Second schéma, invalide : `menu` occupe trois cellules en forme de L.

Sans `grid-template-areas`, aucune zone n'a de nom : les noms donnés par `grid-area` ne correspondent à rien, et les éléments ne sont pas placés comme prévu.

Pour ajouter le sommaire au projet de recettes, il faut d'abord un élément qui le contient : un `<aside>`, élément auquel on associe un contenu secondaire lié au contenu principal. Dans `index.html`, ajoute au début de `<main>` un `<aside>` qui contient un titre et trois liens :

```html
<main>
  <aside>
    <h2>Sommaire</h2>
    <ul>
      <li><a href="#crepes">Crêpes</a></li>
      <li><a href="#notes">Notes</a></li>
      <li><a href="#temps">Temps de préparation</a></li>
    </ul>
  </aside>

  <div class="gallery">
    <!-- contenu inchangé -->
  </div>

  <section id="temps">
    <!-- contenu inchangé -->
  </section>
</main>
```

Si on souhaite le sommaire à gauche, sur toute la hauteur du contenu, avec la galerie et le tableau l'un sous l'autre à droite, on pourra déclarer ainsi :

```css
main {
  display: grid;
  grid-template-columns: 220px 1fr;
  grid-template-areas:
    "sommaire galerie"
    "sommaire temps";
  gap: 1rem;
}

aside {
  grid-area: sommaire;
}

.gallery {
  grid-area: galerie;
}

#temps {
  grid-area: temps;
}
```

- `main` avec `display: grid` : fait de `<main>` un conteneur de grille, dont les enfants directs sont le sommaire, la galerie et le tableau ;
- `grid-template-columns: 220px 1fr` : une colonne de `220px` pour le sommaire, et une colonne qui prend le reste ;
- `grid-template-areas` : deux lignes et deux colonnes. Le nom `sommaire` est écrit sur les deux lignes de la première colonne, donc la zone du sommaire s'étend sur deux lignes ;
- `aside`, `.gallery` et `#temps` : chaque élément se place dans la zone qui porte son nom. Pour `.gallery`, écris la déclaration `grid-area` dans la règle de la section 4, qui existe déjà.

Tu obtiens le sommaire à gauche, sur toute la hauteur, avec la galerie à droite et le tableau sous la galerie. La galerie reste une grille : ses colonnes s'adaptent à la place qu'il lui reste à droite du sommaire.

> **[ILLUSTRATION ch12-6]** Schéma de la grille de `main` : deux colonnes (`220px` et `1fr`) et deux lignes, avec la zone `sommaire` sur les deux lignes de la première colonne, `galerie` en haut à droite et `temps` en bas à droite.

> Remarque : cette règle sur `main` s'applique à toutes les pages qui contiennent un `<main>`, dont `contact.html` : tu verras au chapitre 13 comment la limiter à la page d'accueil.

Les zones nommées peuvent servir à la mise en page générale d'une page : en-tête, menu, contenu principal, barre latérale et pied de page. C'est ce que fait le projet de recettes à son échelle, avec le sommaire, la galerie et le tableau.

**Essaie :** dans `grid-template-areas`, remplace le deuxième `sommaire` par un point `.` : le sommaire n'occupe plus que la première ligne, et la cellule en bas à gauche reste vide. Remets ensuite `sommaire`.

Références : [`grid-template-areas`](https://developer.mozilla.org/fr/docs/Web/CSS/grid-template-areas) et [`grid-area`](https://developer.mozilla.org/fr/docs/Web/CSS/grid-area) (MDN).

---

## 7. Flexbox ou Grid ?

Flexbox et Grid permettent tous deux de disposer des éléments : on peut donc hésiter entre les deux. Ils ne s'excluent pas : dans le projet de recettes, `main` et `.gallery` sont des grilles, alors que `.site-header` et `nav` sont des conteneurs flexibles.

Flexbox part des éléments : chacun a une taille de départ, et le conteneur répartit l'espace restant sur une ligne ou sur une colonne (chapitre 11). Grid part de la mise en page : on définit d'abord les colonnes, et éventuellement les zones, puis les éléments viennent s'y placer (sections 2 à 6). Pour choisir, on se demande donc si la mise en page se pense sur une dimension ou sur deux.

| Situation | Outil adapté |
|---|---|
| On veut aligner des éléments sur une seule ligne, comme un menu ou une barre d'outils. | Flexbox, qui dispose les éléments le long d'un seul axe. |
| On veut centrer des éléments ou répartir de l'espace entre eux sur une ligne. | Flexbox, avec `justify-content` et `align-items`. |
| On veut que la taille des éléments dépende de leur contenu. | Flexbox, où chaque élément part de sa taille et grandit ou rétrécit. |
| On veut des lignes et des colonnes alignées entre elles, comme une grille de photos. | Grid, qui définit des colonnes pour tous les éléments. |
| On veut décrire une page en zones, comme un sommaire, un contenu et un tableau. | Grid, avec `grid-template-areas`. |
| On veut présenter des données qu'on lit grâce à l'en-tête de leur ligne et de leur colonne, comme un classement sportif. | Ni Flexbox ni Grid : un tableau HTML (chapitre 6). |

Selon MDN, Flexbox est conçu pour une seule dimension, et Grid forme dans la plupart des cas la base de la mise en page des nouveaux projets.

---

## Pratiquer en jouant

Pour t'entraîner avec Grid, tu peux jouer à [Grid Garden](https://cssgridgarden.com/#fr), un jeu disponible en français où tu arroses des carottes en écrivant du CSS Grid. Il compte 28 niveaux, dans un ordre qui peut différer de celui de ce chapitre : certaines propriétés peuvent y apparaître avant d'avoir été vues ici. Le site peut afficher des publicités.

---

## À toi de jouer

L'exercice 1 se fait dans le projet de recettes, tel qu'il est à la fin de la section 6. Les exercices 2 à 4 donnent un fichier de départ à créer à côté de `index.html`. Chaque exercice indique la section du chapitre à relire en cas de blocage. Les solutions sont dans le fichier [corrigés du chapitre 12](./corriges/12-css-grid.md) : essaie d'abord sans.

### Exercice 1 : la liste des ingrédients

*Sections associées : [2. Une première grille](#2-une-première-grille) et [3. L'unité `fr` et `repeat()`](#3-lunité-fr-et-repeat).*

Dans l'article « Crêpes », répartis les trois ingrédients sur trois colonnes de même largeur, au lieu de les empiler.

Critère : les trois ingrédients sont côte à côte, dans des colonnes de même largeur, la règle ne concerne que la liste des ingrédients, et elle utilise les propriétés `display` et `grid-template-columns`.

### Exercice 2 : une galerie de cartes

*Section associée : [4. Une grille qui s'adapte à la largeur](#4-une-grille-qui-sadapte-à-la-largeur).*

Crée un fichier `cartes.html` à côté de `index.html`, avec ce code :

```html
<!DOCTYPE html>
<html lang="fr">
  <head>
    <meta charset="utf-8">
    <title>Cartes</title>
    <style>
      .carte {
        padding: 1rem;
        background: lightgray;
      }
    </style>
  </head>
  <body>
    <div class="cartes">
      <div class="carte">Carte 1</div>
      <div class="carte">Carte 2</div>
      <div class="carte">Carte 3</div>
      <div class="carte">Carte 4</div>
      <div class="carte">Carte 5</div>
      <div class="carte">Carte 6</div>
    </div>
  </body>
</html>
```

Ajoute une règle pour que les cartes forment une galerie dont le nombre de colonnes s'adapte à la largeur de la fenêtre, avec des colonnes d'au moins `220px` et un espace entre les cartes.

Critère : le nombre de colonnes change tout seul quand on réduit ou qu'on agrandit la fenêtre, chaque colonne mesure au moins `220px`, les cartes sont séparées par un espace, et la règle utilise les propriétés `display`, `grid-template-columns` et `gap`.

### Exercice 3 : une carte plus large

*Section associée : [5. Occuper plusieurs colonnes](#5-occuper-plusieurs-colonnes).*

Dans `cartes.html`, avec la galerie de l'exercice 2, la première carte doit occuper la largeur de deux colonnes.

Critère : sur une fenêtre assez large pour au moins trois colonnes, la première carte occupe deux colonnes et les autres une seule, la règle ne vise que la première carte, et elle utilise la propriété `grid-column`.

### Exercice 4 : trouver l'erreur

*Section associée : [6. Les zones nommées](#6-les-zones-nommées).*

Crée un fichier `page.html` à côté de `index.html`, avec ce code :

```html
<!DOCTYPE html>
<html lang="fr">
  <head>
    <meta charset="utf-8">
    <title>Page à zones</title>
    <style>
      .page {
        display: grid;
        grid-template-columns: 200px 1fr;
        grid-template-areas:
          "entete entete"
          "menu contenu"
          "pied pied";
        gap: 1rem;
      }

      .page header {
        grid-area: entete;
        background: lightgray;
      }

      .page nav {
        grid-area: menu;
        background: gainsboro;
      }

      .page main {
        grid-area: contenu;
        background: whitesmoke;
      }

      .page footer {
        grid-area: pieds;
        background: lightgray;
      }
    </style>
  </head>
  <body>
    <div class="page">
      <header>En-tête</header>
      <nav>Menu</nav>
      <main>Contenu</main>
      <footer>Pied de page</footer>
    </div>
  </body>
</html>
```

On veut l'en-tête et le pied de page sur toute la largeur, avec le menu à gauche et le contenu à droite. Pourtant, le pied de page n'est pas en bas sur toute la largeur, et l'en-tête n'occupe pas toute la largeur.

Le code ci-dessus n'est pas figé : tu peux le modifier ou en supprimer des parties pour corriger le problème.

Explique pourquoi, puis corrige.

Critère : l'explication identifie la cause du problème et cite les deux déclarations concernées, et la correction place le pied de page sous le menu et le contenu, sur toute la largeur.

---

## Erreurs fréquentes

| Symptôme | Cause probable | Vérification |
|---|---|---|
| Les colonnes, les zones ou `gap` n'ont aucun effet | `display: grid` n'est pas déclaré sur le conteneur, ou il est écrit sur les éléments à la place | déclare `display: grid` sur le parent direct des éléments |
| Un contenu dépasse de sa colonne | la colonne est plus étroite que son contenu, par exemple une image de largeur fixe | donne à la colonne une taille minimale suffisante avec `minmax()` |
| De l'espace vide à droite de la grille quand la fenêtre s'agrandit | les colonnes ont une largeur fixe, par exemple en `px` | utilise l'unité `fr` |
| Des colonnes vides à droite | il y a moins d'éléments que de colonnes, et `auto-fill` garde les colonnes vides | essaie `auto-fit` |
| Un élément n'occupe pas le nombre de colonnes attendu | `grid-column: début / fin` compte les lignes de grille, pas les colonnes : `1 / 3` occupe deux colonnes | compte les lignes de grille, ou utilise `span` |
| Un élément n'est pas à sa place | le nom de `grid-area` ne correspond pas à celui de `grid-template-areas` | compare les deux noms lettre par lettre |
| Aucune zone nommée ne s'applique | la déclaration `grid-template-areas` est invalide, par exemple parce qu'une zone n'est pas un rectangle | vérifie que chaque nom occupe un rectangle de cellules |

---

## Récapitulatif et auto-évaluation

À retenir :

- Grid organise les éléments en deux dimensions : en lignes et en colonnes ;
- `display: grid` s'écrit sur le parent, appelé conteneur de grille ; ses enfants directs deviennent des éléments de la grille ;
- `grid-template-columns` définit les colonnes ; `fr` répartit l'espace restant, `repeat()` évite de répéter une taille, `minmax()` fixe un minimum et un maximum ;
- `repeat(auto-fill, minmax(380px, 1fr))` adapte le nombre de colonnes à la largeur disponible, et `auto-fit` supprime les colonnes vides ;
- `grid-column: span 2` fait occuper deux colonnes à un élément ; `grid-column: début / fin` le place entre deux lignes de grille, numérotées à partir de `1` ;
- `grid-template-areas` dessine la mise en page avec des noms, une cellule par nom, et `grid-area` place un élément dans une zone ; une zone doit former un rectangle ;
- `grid-template-columns`, `grid-template-areas` et `gap` s'écrivent sur le conteneur de grille et ne fonctionnent qu'avec `display: grid` ; `grid-column` et `grid-area` s'écrivent sur les éléments ;
- Flexbox pour une dimension, Grid pour deux, et les deux se combinent ;
- Grid sert à la mise en page ; des données lues grâce à l'en-tête de leur ligne et de leur colonne se présentent dans un tableau HTML.

Questions pour t'auto-évaluer (réponses dans le fichier de corrigés) :

1. Quelle différence y a-t-il entre Flexbox et Grid ?
2. Que signifie `grid-template-columns: 1fr 2fr` ?
3. À quoi sert `repeat(3, 1fr)` ?
4. Que fait `minmax(250px, 1fr)` ?
5. Quelle différence y a-t-il entre `auto-fill` et `auto-fit` ?
6. Comment faire occuper deux colonnes à un élément ?
7. À quoi servent `grid-template-areas` et `grid-area` ?
8. Que se passe-t-il quand les cellules d'un même nom ne forment pas un rectangle dans `grid-template-areas` ?
9. Dans quel cas préfère-t-on Flexbox à Grid ?
10. Combien de colonnes occupe un élément avec `grid-column: 2 / 4` ?
11. Pour présenter un classement sportif, faut-il choisir Flexbox, Grid ou un tableau HTML ?

---

Chapitre suivant : 13, le responsive.
