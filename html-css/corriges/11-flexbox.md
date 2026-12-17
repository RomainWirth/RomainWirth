# Corrigés du chapitre 11 : Flexbox

Ce fichier contient les solutions des exercices du [chapitre 11](../11-flexbox.md). Essaie d'abord de les résoudre sans le consulter. Les solutions sont des propositions : d'autres écritures peuvent convenir.

---

## Exercice 1 : le pied de page

```html
<footer>
  <p>© 2026 Mes recettes préférées.</p>
  <a href="#crepes">Haut de page</a>
</footer>
```

```css
footer {
  display: flex;
  justify-content: flex-end;
  align-items: center;
  gap: 1rem;
}
```

- `display: flex` : fait du pied de page un conteneur flexible, dont le paragraphe et le lien sont les éléments flexibles ;
- `justify-content: flex-end` : regroupe le paragraphe et le lien à la fin de l'axe principal, donc à droite ;
- `align-items: center` : centre le paragraphe et le lien verticalement ;
- `gap: 1rem` : sépare le paragraphe du lien de `1rem`.

Le lien doit être un enfant direct du `<footer>`, à côté du paragraphe et non à l'intérieur : seuls les enfants directs deviennent des éléments flexibles.

---

## Exercice 2 : l'image et sa légende

```css
figure {
  display: flex;
  flex-direction: column;
  align-items: center;
}
```

- `display: flex` : fait de la figure un conteneur flexible, dont l'image et la légende sont les éléments flexibles ;
- `flex-direction: column` : l'axe principal devient vertical, donc l'image et la légende restent l'une sous l'autre ;
- `align-items: center` : l'axe croisé est alors horizontal, donc l'image et la légende sont centrées horizontalement.

Sans `flex-direction: column`, l'image et la légende se placeraient côte à côte.

---

## Exercice 3 : une carte plus large

```css
#crepes {
  flex-grow: 2;
}
```

La règle `.gallery article` donne `flex: 1 1 250px` aux deux articles : `flex-grow` vaut `1` pour chacun. `#crepes` vaut (1, 0, 0), supérieure à `.gallery article` qui vaut (0, 1, 1) : elle surcharge `flex-grow` pour « Crêpes », qui passe à `2`, sans toucher à `flex-shrink` ni à `flex-basis`.

Quand la fenêtre s'élargit, l'espace libre se partage dans la proportion de `flex-grow` : « Crêpes » reçoit deux parts, « Notes » une. La largeur de chaque article reste la somme de sa taille de départ et de sa part d'espace libre : « Crêpes » n'est donc pas exactement deux fois plus large que « Notes », mais il grandit deux fois plus.

Une écriture équivalente : `flex: 2 1 250px;`.

---

## Exercice 4 : trouver l'erreur

La règle ne contient pas `display: flex`. Sans elle, la galerie n'est pas un conteneur flexible : `flex-wrap` et `gap` n'ont aucun effet, et les deux articles restent des éléments de type bloc, l'un sous l'autre. Correction :

```css
.gallery {
  display: flex;
  flex-wrap: wrap;
  gap: 1rem;
}
```

---

## Exercice 5 : réécrire une mise en page ancienne

```css
.page {
  display: flex;
  justify-content: space-between;
}

.contenu {
  width: 70%;
  background: lightgray;
}

.menu {
  width: 25%;
  background: gainsboro;
}
```

- `.page` avec `display: flex` : fait du contenu et du menu des éléments flexibles, et le conteneur les englobe ; la règle `.page::after` (clearfix) devient inutile et disparaît ;
- `justify-content: space-between` : place le contenu à gauche et le menu à droite, avec l'espace restant (5 %) entre eux ;
- `.contenu` et `.menu` : les largeurs restent celles du code ancien ; `float` disparaît, et les deux blocs ont la même hauteur car `align-items` vaut `stretch` par défaut.

Une autre écriture convient aussi, par exemple `gap` à la place de `justify-content: space-between`.

---

## Réponses aux questions d'auto-évaluation

1. Sur le parent, c'est-à-dire le conteneur des éléments à organiser. Ses enfants directs deviennent des éléments flexibles.
2. La valeur initiale est `row` : les éléments se suivent sur une ligne. Avec `column`, l'axe principal devient vertical et les éléments s'empilent.
3. `justify-content` répartit les éléments sur l'axe principal, et `align-items` les aligne sur l'axe croisé.
4. Elle agit alors sur l'axe vertical, car l'axe principal est vertical. `align-items` agit alors sur l'axe horizontal.
5. Avec `space-between`, le premier et le dernier élément sont alignés sur les bords du conteneur, et l'espace est le même entre deux éléments. Avec `space-around`, il reste aussi de l'espace aux extrémités, égal à la moitié de l'espace entre deux éléments.
6. À permettre aux éléments de passer à la ligne quand la place manque, au lieu de rester sur une seule ligne.
7. Chaque élément part d'une taille de `250px`, peut grandir pour occuper l'espace libre (le premier `1`) et peut rétrécir (le second `1`).
8. `flex: 1` équivaut à `1 1 0%` : la taille de départ vaut `0%`, donc tous les éléments tiennent sur une ligne, quelle que soit la largeur du conteneur, et il n'y a pas de raison de passer à la ligne.
9. Rien ne change : sans `display: flex`, le parent n'est pas un conteneur flexible, et `justify-content` n'a aucun effet.
10. Il met `2rem` entre les lignes et `1rem` entre les colonnes, uniquement entre les éléments.
11. `float` sert à faire entourer un élément, par exemple une image, par du texte. Pour placer des éléments côte à côte, il impose de calculer les largeurs, les hauteurs ne s'alignent pas, et le conteneur n'englobe pas les éléments flottants : il faut un clearfix ou `display: flow-root`.

---

## État du projet à la fin du chapitre

Cet état décrit le projet « Mes recettes préférées » tel qu'il doit se présenter à la fin du [chapitre 11](../11-flexbox.md). Compare-le avec ton propre dossier. Si ton projet est incomplet ou trop différent, repars de cet état : tu pourras suivre le chapitre suivant sans être bloqué.

Il reprend l'[état à la fin du chapitre 09](./09-proprietes-css-courantes.md#état-du-projet-à-la-fin-du-chapitre) et les exemples du chapitre : les essais et les règles d'exercices n'y figurent pas.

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

/* Mise en page (chapitre 11) */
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
  display: flex;
  flex-wrap: wrap;
  gap: 1rem;
}

.gallery article {
  flex: 1 1 250px;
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
