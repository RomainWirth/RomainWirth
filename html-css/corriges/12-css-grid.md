# Corrigés du chapitre 12 : CSS Grid

Ce fichier contient les solutions des exercices du [chapitre 12](../12-css-grid.md). Essaie d'abord de les résoudre sans le consulter. Les solutions sont des propositions : d'autres écritures peuvent convenir.

---

## Exercice 1 : la liste des ingrédients

```css
#crepes ul {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
}
```

- `#crepes ul` : la liste des ingrédients de l'article « Crêpes ». Ce sélecteur évite le sommaire, qui contient aussi une liste ;
- `display: grid` : fait de la liste un conteneur de grille, dont les trois `<li>` sont les éléments de la grille ;
- `grid-template-columns: repeat(3, 1fr)` : crée trois colonnes de même largeur. L'écriture `1fr 1fr 1fr` convient aussi.

---

## Exercice 2 : une galerie de cartes

```css
.cartes {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
  gap: 1rem;
}
```

- `display: grid` : fait de `.cartes` un conteneur de grille, dont les six cartes sont les éléments de la grille ;
- `grid-template-columns: repeat(auto-fill, minmax(220px, 1fr))` : crée autant de colonnes d'au moins `220px` que la largeur le permet, chacune pouvant grandir jusqu'à une part de l'espace restant ;
- `gap: 1rem` : sépare les cartes de `1rem`.

Quand la fenêtre se réduit, le nombre de colonnes diminue, jusqu'à une seule. L'écriture avec `auto-fit` convient aussi : la différence n'apparaît que sur une fenêtre assez large pour contenir plus de colonnes que de cartes, c'est-à-dire plus de six colonnes ici, où `auto-fill` garde des colonnes vides.

---

## Exercice 3 : une carte plus large

```css
.carte:first-child {
  grid-column: span 2;
}
```

- `.carte:first-child` : la première carte uniquement ;
- `grid-column: span 2` : la première carte occupe deux colonnes.

Sur une fenêtre assez large pour au moins trois colonnes, la première carte occupe deux colonnes et les autres une seule. L'écriture `grid-column: 1 / 3` convient aussi. Ajouter une classe à la première carte dans le HTML, puis la cibler avec cette classe, convient aussi.

---

## Exercice 4 : trouver l'erreur

Le pied de page se place avec `grid-area: pieds`, alors que la zone s'appelle `pied` dans `grid-template-areas` : les deux noms ne sont pas les mêmes. Le nom `pieds` ne correspond à aucune zone, donc le pied de page ne se place pas dans la zone `pied`. La grille s'agrandit pour le recevoir, et l'en-tête n'occupe pas toute la largeur. Correction :

```css
.page footer {
  grid-area: pied;
  background: lightgray;
}
```

- `grid-area: pied` : le pied de page se place dans la zone `pied`, qui occupe les deux colonnes de la dernière ligne ;
- les autres règles ne changent pas : l'en-tête occupe toute la largeur, et le menu et le contenu occupent la ligne du milieu.

Écrire `pieds` à la place de `pied` dans `grid-template-areas` conviendrait aussi, à condition de changer ce nom aux deux endroits où il apparaît.

---

## Réponses aux questions d'auto-évaluation

1. Flexbox dispose les éléments sur une seule dimension, une ligne ou une colonne. Grid les dispose sur deux dimensions, en lignes et en colonnes.
2. Deux colonnes : la deuxième reçoit deux fois plus de l'espace restant que la première.
3. À créer trois colonnes de `1fr` sans écrire trois fois la valeur : `repeat(3, 1fr)` équivaut à `1fr 1fr 1fr`.
4. Chaque colonne mesure au moins `250px`, et peut grandir jusqu'à une part de l'espace restant.
5. Avec `auto-fill`, le navigateur crée autant de colonnes que la largeur le permet, même si certaines restent vides. Avec `auto-fit`, il supprime les colonnes vides, et les colonnes qui contiennent des éléments se partagent toute la largeur. Quand chaque colonne contient un élément, les deux valeurs donnent le même résultat.
6. Avec `grid-column: span 2` sur cet élément. L'écriture `grid-column: 1 / 3` donne le même résultat.
7. `grid-template-areas` dessine la grille avec des noms, sur le conteneur. `grid-area` place chaque élément dans la zone qui porte son nom.
8. La déclaration `grid-template-areas` est invalide, et le navigateur l'ignore : une zone doit former un rectangle.
9. Quand les éléments se disposent sur une seule dimension, par exemple un menu, un centrage ou une répartition d'espace sur une ligne, ou quand leur taille dépend de leur contenu.
10. Deux colonnes, la deuxième et la troisième : l'élément va de la deuxième à la quatrième ligne de grille.
11. Un tableau HTML (chapitre 6), car chaque valeur se lit grâce à l'en-tête de sa ligne et de sa colonne.

---

## État du projet à la fin du chapitre

Cet état décrit le projet « Mes recettes préférées » tel qu'il doit se présenter à la fin du [chapitre 12](../12-css-grid.md). Compare-le avec ton propre dossier. Si ton projet est incomplet ou trop différent, repars de cet état : tu pourras suivre le chapitre suivant sans être bloqué.

Il reprend l'[état à la fin du chapitre 11](./11-flexbox.md#état-du-projet-à-la-fin-du-chapitre) et les exemples du chapitre : les essais et les règles d'exercices n'y figurent pas. La galerie est refaite avec Grid, et le sommaire est ajouté.

### L'arborescence

```text
recipes/
  index.html
  contact.html
  css/
    style.css
  images/
    crepes.jpg
```

### `css/style.css`

```css
/* Tous les éléments */
* {
  box-sizing: border-box;
}

/* Variables */
:root {
  --color-primary: #2563eb;
  --color-secondary: #92400e;
  --color-text: #333333;
}

body {
  font-family: Arial, sans-serif;
  line-height: 1.6;
  color: var(--color-text);
}

/* En-tête et navigation */
.site-header {
  position: sticky;
  top: 0;
  z-index: 10;
  background-color: white;
}

h1,
nav a {
  color: var(--color-primary);
}

h1 {
  text-align: center;
  letter-spacing: 0.1em;
  text-shadow: 2px 2px 4px #94a3b8;
}

nav a {
  text-decoration: none;
  font-weight: bold;
  text-transform: uppercase;
}

.banner {
  height: 200px;
  background-color: #fef3c7;
  background-image: url("../images/crepes.jpg");
  background-repeat: no-repeat;
  background-size: cover;
  background-position: center;
  opacity: 0.6;
}

/* Contenu */
h2 {
  font-size: 1.5rem;
}

h3 {
  text-decoration: underline;
}

ul {
  list-style: square;
}

ol {
  list-style: lower-roman;
}

figure img {
  width: 300px;
  height: 300px;
  object-fit: cover;
}

.note {
  font-style: italic;
  color: var(--color-secondary);
  cursor: help;
}

#crepes {
  position: relative;
}

.badge {
  position: absolute;
  top: 0;
  right: 0;
  padding: 0.25rem 0.5rem;
  background-color: #fde68a;
}

/* Mise en page (chapitres 11 et 12) */
.site-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

nav {
  display: flex;
  gap: 1rem;
}

.gallery {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(380px, 1fr));
  gap: 1rem;
  grid-area: galerie;
}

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

#temps {
  grid-area: temps;
}
```

### `index.html`

```html
<!DOCTYPE html>
<html lang="fr">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Recettes</title>
    <link rel="stylesheet" href="css/style.css">
  </head>
  <body>
    <header class="site-header">
      <h1>Mes recettes préférées</h1>
      <nav>
        <a href="index.html">Accueil</a>
        <a href="contact.html">Contact</a>
      </nav>
    </header>

    <div class="banner"></div>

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
        <article id="crepes">
          <span class="badge">Facile</span>
          <h2>Crêpes</h2>
          <p>Une pâte souple, prête en dix minutes.</p>

          <figure>
            <img src="images/crepes.jpg" alt="Deux crêpes pliées en triangle et saupoudrées de sucre glace, sur une assiette bleue, avec des fraises et une feuille de menthe" width="800" height="600">
            <figcaption>Crêpes prêtes à servir.</figcaption>
          </figure>

          <h3>Ingrédients</h3>
          <ul>
            <li>250 g de farine</li>
            <li>3 œufs</li>
            <li>50 cl de lait</li>
          </ul>

          <h3>Préparation</h3>
          <ol>
            <li>Mélange la farine et les œufs.</li>
            <li>Ajoute le lait petit à petit.</li>
            <li>Laisse reposer la pâte.</li>
            <li>Fais cuire les crêpes dans une poêle chaude.</li>
          </ol>

          <p class="note">Laisse reposer la pâte <strong>une heure</strong>.</p>
        </article>

        <article id="notes">
          <h2>Notes</h2>
          <p class="note">Une pincée de sel suffit.</p>
          <p><a href="#crepes">Retour aux crêpes</a></p>
        </article>
      </div>

      <section id="temps">
        <h2>Temps de préparation</h2>
        <table>
          <caption>Temps de préparation des recettes</caption>
          <thead>
            <tr>
              <th scope="col">Recette</th>
              <th scope="col">Préparation</th>
              <th scope="col">Cuisson</th>
            </tr>
          </thead>
          <tbody>
            <tr>
              <th scope="row">Crêpes</th>
              <td>10 min</td>
              <td>20 min</td>
            </tr>
            <tr>
              <th scope="row">Gaufres</th>
              <td>15 min</td>
              <td>10 min</td>
            </tr>
          </tbody>
        </table>
      </section>
    </main>

    <footer>
      <p>© 2026 Mes recettes préférées.</p>
    </footer>
  </body>
</html>
```

### `contact.html`

Inchangé : le fichier de l'[état à la fin du chapitre 07](./07-css-premiers-pas.md#état-du-projet-à-la-fin-du-chapitre).
