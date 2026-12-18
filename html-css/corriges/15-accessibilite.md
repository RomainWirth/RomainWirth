# Corrigés du chapitre 15 : accessibilité

Ce fichier contient les solutions des exercices du [chapitre 15](../15-accessibilite.md). Essaie d'abord de les résoudre sans le consulter. Les solutions sont des propositions : d'autres écritures peuvent donner le même résultat.

---

## Exercice 1 : un lien qui se perd dans la phrase

```css
.contact-info a {
  color: var(--color-secondary);
}
```

- `color: var(--color-secondary);` : la couleur du lien ne change pas ;
- la déclaration `text-decoration: none;` est supprimée : le soulignement par défaut du navigateur réapparaît. Le lien ne dépend plus de sa couleur pour se repérer.

La couleur secondaire (`#92400e`) et la couleur du texte (`#333333`) ont un contraste d'environ 1,78:1, très inférieur aux 3:1 de la technique G183. Sans soulignement, le lien se confond donc avec le texte pour une personne qui ne distingue pas les couleurs.

Une autre écriture est possible : garder `text-decoration: none;` et ajouter `font-weight: bold;`. Le W3C indique qu'un texte en gras peut suffire à satisfaire le critère 1.4.1 ; le soulignement reste la solution la plus claire, car c'est celle que les visiteurs reconnaissent.

---

## Exercice 2 : un bouton difficile à lire

```css
button {
  color: var(--color-text);
  background-color: #93c5fd;
  border: none;
  padding: 0.5rem 1rem;
}
```

- `color: var(--color-text);` : le texte prend la couleur du texte du projet (`#333333`), foncée sur un fond clair ;
- les autres déclarations ne changent pas.

Le texte blanc sur `#93c5fd` a un contraste d'environ 1,8:1, très inférieur aux 4,5:1 demandés pour un texte de cette taille (critère 1.4.3). Avec `#333333`, il passe à environ 7,0:1. Une autre couleur foncée convient aussi, par exemple `#1e3a8a` (environ 5,7:1). Tu peux vérifier avec les outils de la section 4 : la valeur doit atteindre 4,5:1.

---

## Exercice 3 : un formulaire sans repère au clavier

```css
button,
input,
textarea {
  outline: none;
}

button:focus-visible,
input:focus-visible,
textarea:focus-visible {
  outline: 3px solid var(--color-secondary);
  outline-offset: 2px;
}
```

- `button, input, textarea { outline: none; }` : la règle du collègue est conservée, le contour du navigateur reste supprimé ;
- `button:focus-visible, input:focus-visible, textarea:focus-visible` : cette règle cible le bouton et les champs quand ils sont sélectionnés au clavier (chapitre 10) ;
- `outline: 3px solid var(--color-secondary);` : le contour fait 3 px d'épaisseur, plein, avec la couleur secondaire du projet ;
- `outline-offset: 2px;` : le contour est décalé de 2 px par rapport au bord du champ, ce qui le détache de la bordure.

La couleur secondaire (`#92400e`) contraste d'environ 7,1:1 avec le fond blanc, au-dessus des 3:1 demandés pour un indicateur de focus (critère 1.4.11).

---

## Exercice 4 : un bandeau qui cache le bouton

```css
html {
  scroll-padding-bottom: 6rem;
}
```

- `scroll-padding-bottom: 6rem;` : le navigateur garde une marge de 6 rem (96 px avec la taille de police du projet) en bas de la zone de défilement. Quand un élément est sélectionné au clavier, il est amené au-dessus de cette marge, donc au-dessus du bandeau (environ 58 px de haut).

La valeur doit être au moins égale à la hauteur du bandeau.

---

## Exercice 5 : des numéros trop petits

```css
.pagination {
  display: flex;
}

.pagination a {
  font-size: 0.75rem;
  min-width: 1.5rem;
  min-height: 1.5rem;
  text-align: center;
}
```

- `.pagination { display: flex; }` : les liens sont alignés sur une ligne ; chacun devient un élément flexible, ce qui permet de lui donner une largeur et une hauteur minimales ;
- `font-size: 0.75rem;` : la taille du texte ne change pas ;
- `min-width: 1.5rem;` et `min-height: 1.5rem;` : chaque lien mesure au moins 1,5 rem, soit 24 px avec la taille de police par défaut ;
- `text-align: center;` : le numéro est centré dans sa zone, plutôt que collé à gauche.

Avec `padding`, il faut compter la largeur du chiffre : un `padding: 0.5rem` donne environ 22,7 px de large, soit moins de 24 px, et les liens se touchent. Un `padding: 0.5rem 0.75rem` convient : il donne environ 30,7 px sur 35,2 px.

---

## Exercice 6 : un lien d'évitement qui n'apparaît jamais

```css
.skip-link {
  position: absolute;
  top: 0;
  left: 0;
  z-index: 20;
  padding: 0.5rem 1rem;
  background-color: white;
  transform: translateY(-100%);
}

.skip-link:focus-visible {
  transform: translateY(0);
}
```

- `display: none;` est supprimé : un élément en `display: none` est retiré de l'ordre de la touche Tab, donc il ne reçoit jamais le focus, et la règle `:focus-visible` ne s'applique jamais ;
- `transform: translateY(-100%);` : le lien est décalé vers le haut de sa propre hauteur, donc hors de l'écran, mais il reste dans l'ordre de Tab ;
- `.skip-link:focus-visible` : quand le lien reçoit le focus au clavier, `transform: translateY(0);` le ramène à sa place.

Une autre écriture est possible : `left: -9999px;` dans la règle de base, et `left: 0;` dans la règle `:focus-visible`. `visibility: hidden` ne convient pas non plus : il retire le lien de l'ordre de Tab.

---

## Exercice 7 : un lien qu'on ne voit pas mais qu'on atteint

```css
.aide {
  display: none;
}
```

- `display: none;` : le panneau n'est plus affiché et ne prend aucune place. Il est aussi retiré de l'ordre de la touche Tab : le lien qu'il contient n'est plus atteignable au clavier ;
- les déclarations `opacity: 0;`, `height: 0;` et `overflow: hidden;` sont supprimées : elles cachent le panneau à l'œil, mais pas au clavier, et ne sont plus utiles.

`visibility: hidden;` donne aussi le résultat attendu, mais le panneau garderait sa place dans la page. Il faudrait alors conserver `height: 0;`.

---

## Exercice 8 : un mini-audit

Dans `contact.html` :

```html
<meta name="viewport" content="width=device-width, initial-scale=1">
```

Dans `css/style.css` :

```css
.atelier {
  width: 20rem;
  min-height: 7rem;
}

.nouveau {
  animation: clignote 1s 3;
}

@keyframes clignote {
  50% {
    opacity: 0.3;
  }
}
```

- `user-scalable=no` est retiré de la balise `viewport` : la personne peut agrandir la page avec ses doigts (chapitre 13) ;
- `height: 7rem;` devient `min-height: 7rem;` : la boîte garde au moins la même hauteur, mais grandit quand le texte prend plus de place ;
- `overflow: hidden;` est supprimé : il ne sert plus, puisque la boîte s'adapte à son contenu ;
- `animation: clignote 1s 3;` : l'animation se répète 3 fois, soit 3 secondes, au lieu de `infinite`. C'est sous les 5 secondes de la section 11.

Une autre écriture est possible : garder `infinite` et ajouter `@media (prefers-reduced-motion: reduce) { .nouveau { animation: none; } }`. Elle supprime le clignotement pour les personnes qui ont activé le réglage, mais pas pour les autres : le clignotement infini reste donc un défaut pour elles, d'après la section 11.

---

## Réponses aux questions d'auto-évaluation

1. Sans soulignement, seule la couleur distingue le lien du texte qui l'entoure. Une personne qui ne distingue pas les couleurs ne le repère pas, d'autant que le contraste entre la couleur du lien et celle du texte est inférieur à 3:1 (section 3).
2. Le texte ordinaire doit atteindre au moins 4,5:1 avec son fond (3:1 pour un grand texte), et les composants d'interface au moins 3:1 (section 4).
3. `opacity: 0` rend le lien invisible, mais il reste dans l'ordre de la touche Tab : on s'arrête sur un lien qu'on ne voit pas. `display: none` et `visibility: hidden` le retirent de l'écran et du clavier (section 10).
4. Elle règle un décalage en haut de la zone de défilement. Le navigateur sait alors que le haut de la zone est masqué par l'en-tête et amène l'élément sélectionné en dessous, plutôt que derrière lui (section 6).
5. L'outil ne vérifie qu'une partie des critères : les contrôles manuels ne sont pas notés. Une page peut avoir 100 et pourtant cacher le focus sous un en-tête collant, sans lien d'évitement ou avec un titre ambigu (section 12).

---

## État du projet à la fin du chapitre

Cet état décrit le projet « Mes recettes préférées » tel qu'il doit se présenter à la fin du [chapitre 15](../15-accessibilite.md) (section 13). Compare-le avec ton propre dossier. Si ton projet est incomplet ou trop différent, repars de cet état : tu pourras suivre le chapitre suivant sans être bloqué.

Il reprend l'[état à la fin du chapitre 14](./14-transitions-et-animations.md#état-du-projet-à-la-fin-du-chapitre), avec quatre corrections : le titre de `contact.html` est précis, un lien d'évitement mène au contenu sur les deux pages, l'en-tête n'est collant qu'à partir de 768 px, et `scroll-padding-top` empêche l'en-tête de cacher l'élément qui reçoit le focus. Les essais et les règles d'exercices n'y figurent pas.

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
  background-color: white;
}

h1,
nav a {
  color: var(--color-primary);
}

h1 {
  text-align: center;
  letter-spacing: 0.1em;
  text-shadow: 0 0 4px var(--color-primary), 0 0 12px var(--color-primary);
  animation: 3s ease-out allumage;
}

@keyframes allumage {
  from {
    color: #94a3b8;
    text-shadow: none;
  }
}

@media (prefers-reduced-motion: reduce) {
  h1 {
    animation: none;
  }
}

nav a {
  text-decoration: none;
  font-weight: bold;
  text-transform: uppercase;
  transition: color 0.3s;
}

nav a:hover {
  color: var(--color-secondary);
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
  max-width: 100%;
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

/* Mise en page : mobile first */
nav {
  display: flex;
  flex-direction: column;
  align-items: center;
}

.accueil,
.gallery {
  display: grid;
  gap: 1rem;
}

@media screen and (min-width: 768px) {
  html {
    scroll-padding-top: 7rem;
  }

  .site-header {
    position: sticky;
    top: 0;
    z-index: 10;
    display: flex;
    justify-content: space-between;
    align-items: center;
  }

  nav {
    flex-direction: row;
    gap: 1rem;
  }

  .accueil {
    grid-template-columns: 220px 1fr;
    grid-template-areas:
      "sommaire galerie"
      "sommaire temps";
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
}

@media screen and (min-width: 1024px) {
  .gallery {
    grid-template-columns: repeat(2, 1fr);
  }
}

/* Transitions */
.gallery article {
  transition: transform 0.3s;
}

.gallery article:hover {
  transform: translateY(-8px);
}

/* Animations liées au défilement */
@supports (animation-timeline: scroll()) {
  body::before {
    content: "";
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 4px;
    background-color: var(--color-primary);
    transform-origin: left;
    animation: progression linear;
    animation-timeline: scroll();
  }

  #temps {
    animation: apparition linear both;
    animation-timeline: view();
    animation-range: entry;
  }
}

@keyframes progression {
  from { transform: scaleX(0); }
  to { transform: scaleX(1); }
}

@keyframes apparition {
  from { opacity: 0; }
  to { opacity: 1; }
}

@media (prefers-reduced-motion: reduce) {
  #temps {
    animation: none;
  }
}

.skip-link {
  position: absolute;
  top: 0;
  left: 0;
  z-index: 20;
  padding: 0.5rem 1rem;
  background-color: white;
  transform: translateY(-100%);
}

.skip-link:focus-visible {
  transform: translateY(0);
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
    <a class="skip-link" href="#contenu">Aller au contenu</a>
    <header class="site-header">
      <h1>Mes recettes préférées</h1>
      <nav>
        <a href="index.html">Accueil</a>
        <a href="contact.html">Contact</a>
      </nav>
    </header>

    <div class="banner"></div>

    <main id="contenu" class="accueil">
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

```html
<!DOCTYPE html>
<html lang="fr">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Contact : Mes recettes préférées</title>
    <link rel="stylesheet" href="css/style.css">
  </head>
  <body>
    <a class="skip-link" href="#contenu">Aller au contenu</a>
    <header>
      <h1>Mes recettes préférées</h1>
      <nav>
        <a href="index.html">Accueil</a>
        <a href="contact.html">Contact</a>
      </nav>
    </header>

    <main id="contenu">
      <h2>Contact</h2>
      <form action="/contact" method="post">
        <label for="name">Nom</label>
        <input type="text" id="name" name="name" required>

        <label for="email">Adresse e-mail</label>
        <input type="email" id="email" name="email" required>

        <label for="message">Message</label>
        <textarea id="message" name="message" rows="5" required></textarea>

        <button type="submit">Envoyer</button>
      </form>
    </main>

    <footer>
      <p>© 2026 Mes recettes préférées</p>
    </footer>
  </body>
</html>
```
