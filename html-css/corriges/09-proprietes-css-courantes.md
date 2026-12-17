# Corrigés du chapitre 09 : les propriétés CSS courantes

Ce fichier contient les solutions des exercices du [chapitre 09](../09-proprietes-css-courantes.md). Essaie d'abord de les résoudre sans le consulter.

---

## Exercice 1 : le texte

```css
h1 {
  text-align: center;
  letter-spacing: 0.1em;
  text-shadow: 2px 2px 4px #94a3b8;
}

nav a {
  font-weight: bold;
  text-transform: uppercase;
}

h3 {
  text-decoration: underline;
}
```

La règle `h1` :

- `text-align: center` : le texte du titre est centré dans sa boîte ;
- `letter-spacing: 0.1em` : les lettres sont écartées d'un dixième de la taille du texte (une autre valeur positive avec une unité, comme `1px`, convient aussi) ;
- `text-shadow: 2px 2px 4px #94a3b8` : l'ombre est décalée de 2 px vers la droite et de 2 px vers le bas, avec un flou de 4 px et la couleur `#94a3b8`.

La règle `nav a` :

- `font-weight: bold` : les liens sont en gras ;
- `text-transform: uppercase` : ils s'affichent « ACCUEIL » et « CONTACT ». Le HTML contient toujours « Accueil » et « Contact », parce que cette propriété ne modifie que l'affichage.

La règle `h3` :

- `text-decoration: underline` : les titres « Ingrédients » et « Préparation » sont soulignés.

---

## Exercice 2 : un bandeau

Dans `index.html`, une `<div>` vide avec la classe `banner`, placée ici juste après le `<header>` (on peut aussi la placer ailleurs dans la page) :

```html
<div class="banner"></div>
```

Dans `css/style.css` :

```css
.banner {
  height: 200px;
  background-color: #fef3c7;
  background-image: url("../images/crepes.jpg");
  background-repeat: no-repeat;
  background-size: cover;
  background-position: center;
}
```

- `height: 200px` : le bandeau mesure 200 px de haut ; sans hauteur, une `<div>` vide n'aurait aucune hauteur et resterait invisible ;
- `background-color: #fef3c7` : la couleur de repli, affichée si l'image ne se charge pas ;
- `background-image: url("../images/crepes.jpg")` : la photo des crêpes. Le chemin se lit à partir du fichier `css/style.css`, d'où le `../` ;
- `background-repeat: no-repeat` : la photo n'est pas répétée ;
- `background-size: cover` : la photo remplit tout le bandeau, quitte à être rognée ;
- `background-position: center` : la partie conservée est le centre de la photo.

---

## Exercice 3 : une image dans un cadre

```css
figure img {
  width: 250px;
  height: 250px;
  object-fit: cover;
}
```

- `width: 250px` et `height: 250px` : le cadre de l'image est un carré de 250 px de côté ;
- `object-fit: cover` : la photo garde ses proportions et remplit tout le cadre. Comme elle est plus large que haute (800 sur 600 px), ses côtés sont rognés.

Sans `object-fit`, la valeur initiale `fill` étirerait la photo pour remplir le carré, et elle serait déformée.

---

## Exercice 4 : les puces

```css
ul {
  list-style: circle;
}

ol {
  list-style: upper-roman;
}
```

- `ul { list-style: circle; }` : les puces des listes non ordonnées deviennent des cercles vides ;
- `ol { list-style: upper-roman; }` : les listes ordonnées sont numérotées en chiffres romains majuscules (I, II, III…).

On peut aussi écrire `list-style-type` à la place de `list-style` : dans les deux cas, seul le type de puce change. Toutes les valeurs de `list-style-type` sont listées sur la page MDN de [`list-style-type`](https://developer.mozilla.org/fr/docs/Web/CSS/list-style-type).

---

## Exercice 5 : opacité et curseur

```css
.banner {
  opacity: 0.5;
}

.note {
  cursor: help;
}
```

- `opacity: 0.5` : le bandeau est à moitié transparent (50 %), donc le fond de la page transparaît à travers la photo ;
- `cursor: help` : au survol d'un paragraphe de classe `note`, le pointeur prend la forme d'une aide.

---

## Exercice 6 : l'affichage des liens

Première version, les liens l'un sous l'autre :

```css
nav a {
  display: block;
}
```

- `display: block` : chaque lien devient un bloc, qui occupe toute la largeur disponible. Les deux liens passent donc l'un sous l'autre.

Seconde version, les liens côte à côte, comme des boutons (elle remplace la première règle) :

```css
nav a {
  display: inline-block;
  padding: 0.5rem 1rem;
  background-color: #dbeafe;
}
```

- `display: inline-block` : chaque lien reste sur la ligne, à côté du suivant, mais accepte une hauteur et un espace intérieur qui prennent vraiment de la place ;
- `padding: 0.5rem 1rem` : de l'espace autour du texte du lien (0,5 rem en haut et en bas, 1 rem à gauche et à droite) ;
- `background-color: #dbeafe` : un fond coloré (la couleur est libre).

---

## Exercice 7 : masquer sans décaler

```css
#notes .note {
  visibility: hidden;
}
```

- `#notes .note` : le sélecteur cible seulement la note de l'article « Notes ». La note de l'article « Crêpes » reste visible ;
- `visibility: hidden` : la note devient invisible, mais elle garde sa place. Le lien « Retour aux crêpes » ne bouge donc pas.

Avec `display: none`, la note serait retirée de la mise en page : elle ne prendrait plus de place, et le lien « Retour aux crêpes » remonterait pour occuper l'espace libéré.

---

## Exercice 8 : une zone défilante

```css
#notes {
  height: 5rem;
  overflow: auto;
}
```

- `#notes` : le sélecteur cible l'article « Notes » ;
- `height: 5rem` : l'article a une hauteur fixe de 5 rem ;
- `overflow: auto` : la barre de défilement n'apparaît que si le contenu dépasse de l'article.

Avec `scroll`, la barre serait toujours affichée, même sans débordement. Avec `hidden`, la fin de l'article serait coupée, sans barre de défilement.

---

## Exercice 9 : coller l'en-tête

```css
.site-header {
  position: sticky;
  top: 0;
  z-index: 10;
  background-color: white;
}
```

- `position: sticky` : l'en-tête reste à sa place normale, puis se colle à la fenêtre quand on le fait défiler ;
- `top: 0` : le seuil. L'en-tête se colle quand son bord haut atteint le haut de la fenêtre ;
- `z-index: 10` : l'en-tête passe devant les éléments positionnés qui défilent derrière lui, comme l'étiquette « Facile » ;
- `background-color: white` : le fond empêche de voir le contenu à travers l'en-tête.

---

## Exercice 10 : une étiquette dans un coin

Dans `index.html`, l'étiquette est placée dans l'article « Crêpes », juste après la balise ouvrante `<article id="crepes">` (elle y est déjà si tu as suivi la section 3.2) :

```html
<span class="badge">Facile</span>
```

Dans `css/style.css` :

```css
#crepes {
  position: relative;
}

.badge {
  position: absolute;
  bottom: 0;
  left: 0;
  padding: 0.25rem 0.5rem;
  background-color: #fde68a;
}
```

- `#crepes { position: relative; }` : l'article devient le point de référence de l'étiquette, sans bouger lui-même ;
- `position: absolute` : l'étiquette est retirée du flux normal et se place par rapport à l'article, son ancêtre positionné le plus proche ;
- `bottom: 0` et `left: 0` : l'étiquette se colle au bord bas et au bord gauche de l'article ;
- `padding: 0.25rem 0.5rem` et `background-color: #fde68a` : un peu d'espace autour du texte et un fond, pour qu'elle ressemble à une étiquette.

Sans la règle sur `#crepes`, l'étiquette n'aurait pas d'ancêtre positionné : elle se placerait par rapport à la zone d'affichage située tout en haut de la page, et non plus dans l'article. Comme elle est dans l'article, elle défile avec lui.

---

## Réponses aux questions d'auto-évaluation

1. `text-align: center` centre le contenu en ligne (le texte) à l'intérieur de la boîte du `<h1>`, qui garde sa largeur et sa place. Centrer la boîte elle-même est un autre réglage, expliqué au chapitre 08.
2. Les graisses disponibles dépendent de la police choisie avec `font-family`. Si la police n'a pas de graisse 300, le navigateur en choisit une autre parmi celles qu'elle propose : le rendu peut alors être identique à celui d'une autre graisse.
3. La couleur de fond sert de repli : elle s'affiche si l'image ne se charge pas, et sur les zones que l'image ne couvre pas.
4. `cover` agrandit ou réduit l'image, sans la déformer, jusqu'à couvrir toute la zone, quitte à la rogner. `contain` l'agrandit ou la réduit jusqu'à ce qu'elle tienne entièrement dans la zone, quitte à laisser de l'espace vide (ou à la répéter, sauf avec `no-repeat`).
5. `object-fit` pour une image HTML (`<img>`), `background-size` pour une image de fond.
6. `display: none` retire l'élément de la mise en page : il ne prend plus de place et les éléments suivants prennent la sienne. `visibility: hidden` le rend invisible mais il garde sa place. Dans les deux cas, les lecteurs d'écran n'annoncent plus l'élément.
7. Un élément `absolute` se place par rapport à son ancêtre positionné le plus proche. Sans ancêtre positionné, il se place par rapport à la zone d'affichage située tout en haut de la page. `position: relative` sur le conteneur, sans décalage, en fait le point de référence sans le déplacer.
8. `z-index` n'a aucun effet sur un élément qui n'est pas positionné (`position: static`).
9. Sur la page MDN de la propriété, dans sa définition formelle, avec la valeur initiale et les éléments concernés.
10. Avec `hidden`, le contenu qui dépasse est rogné, sans barre de défilement. Avec `auto`, il est aussi rogné, mais une barre de défilement apparaît seulement quand le contenu déborde, ce qui permet de le faire défiler.

---

## État du projet à la fin du chapitre

Cet état décrit le projet « Mes recettes préférées » tel qu'il doit se présenter à la fin du [chapitre 09](../09-proprietes-css-courantes.md). Compare-le avec ton propre dossier. Si ton projet est incomplet ou trop différent, repars de cet état : tu pourras suivre le chapitre suivant sans être bloqué.

Il reprend l'[état à la fin du chapitre 08](./08-box-model.md#état-du-projet-à-la-fin-du-chapitre) et les exemples du chapitre : les essais (`font-weight: 400` sur les `h2`, valeurs de comparaison) et les règles d'exercices n'y figurent pas, et les règles d'une même propriété sont regroupées.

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
