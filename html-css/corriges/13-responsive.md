# Corrigés du chapitre 13 : le responsive

Ce fichier contient les solutions des exercices du [chapitre 13](../13-responsive.md). Essaie d'abord de les résoudre sans le consulter. Les solutions sont des propositions : d'autres écritures peuvent convenir.

---

## Exercice 1 : une bannière plus basse sur smartphone

```css
.banner {
  height: 100px;
  /* … autres déclarations inchangées … */
}

@media screen and (min-width: 768px) {
  .banner {
    height: 200px;
  }
}
```

- `.banner { height: 100px; }` : la règle de base décrit le smartphone, la bannière mesure 100 px ;
- `@media screen and (min-width: 768px)` : la media query s'applique à partir de la tablette ;
- `.banner { height: 200px; }` : dans la media query, la bannière retrouve sa hauteur d'origine.

Dans le code d'origine, la hauteur de 100 px s'appliquait jusqu'à 767 px inclus (`max-width: 767px`). Le point d'arrêt `min-width: 768px` donne donc exactement le même résultat à toutes les largeurs.

---

## Exercice 2 : un titre qui tient sur une ligne

```css
h1 {
  font-size: 1.4rem;
  /* … autres déclarations inchangées … */
}

@media screen and (min-width: 434px) {
  h1 {
    font-size: 2rem;
  }
}
```

- `h1 { font-size: 1.4rem; }` : dans la règle de base, le titre est assez petit pour tenir sur une ligne jusqu'à 320 px ;
- `@media screen and (min-width: 434px)` : à partir de cette largeur, le titre retrouve sa taille d'origine ;
- `h1 { font-size: 2rem; }` : c'est la taille par défaut d'un `<h1>` (32 px si la taille de base du navigateur est de 16 px).

Dans le mode appareil, on relève que le titre, à sa taille d'origine, passe sur deux lignes à 432 px et moins, et tient sur une ligne à partir de 434 px. La largeur relevée dépend de ta police et de l'espacement entre les lettres (`letter-spacing`) : la tienne peut différer légèrement. Une valeur plus grande que celle relevée convient aussi, tant que le titre tient sur une ligne ; une valeur plus petite ferait passer le titre sur deux lignes. Une autre solution consiste à réduire `letter-spacing` sur les écrans étroits.

À 1 200 px, le titre a le même aspect qu'avant, puisque la règle de base n'est plus utilisée pour `font-size`.

---

## Exercice 3 : une page sans navigation à l'impression

```css
@media print {
  nav {
    display: none;
  }
}
```

- `@media print` : la media query ne s'applique qu'à l'impression (et à l'enregistrement en PDF) ;
- `nav { display: none; }` : le menu de navigation n'est plus affiché.

À l'écran, la media query est fausse : la navigation reste affichée à toutes les largeurs. La règle s'applique aussi à `contact.html`, puisque le sélecteur `nav` concerne toutes les pages. Pour la vérifier : aperçu avant impression du navigateur (`Ctrl + P`) ou, dans Firefox, bouton de simulation d'impression du volet des règles de l'inspecteur.

---

## Exercice 4 : une colonne latérale plus étroite sur tablette

```css
@media screen and (min-width: 768px) and (max-width: 1023px) {
  .accueil {
    grid-template-columns: 160px 1fr;
  }
}
```

- `@media screen and (min-width: 768px) and (max-width: 1023px)` : la media query est vraie uniquement de 768 px à 1 023 px inclus ;
- `grid-template-columns: 160px 1fr` : la colonne du sommaire passe à 160 px (toute valeur inférieure à 220 px convient) ;
- la règle est placée après la media query de 768 px : les deux ont la même spécificité, donc la dernière l'emporte (chapitre 10).

À 1 024 px et au-delà, la media query est fausse : la colonne garde ses 220 px. Sous 768 px, la page reste sur une colonne.

---

## Réponses aux questions d'auto-évaluation

1. Le navigateur du téléphone simule un écran large, puis réduit la page pour l'afficher : le texte est minuscule, et les media queries sur la largeur ne se déclenchent pas comme prévu.
2. On écrit d'abord le style du smartphone, puis on ajoute des règles avec `min-width` pour les écrans plus larges : on limite ainsi l'écriture et la redondance, et la majorité des utilisateurs étant sur smartphone, c'est leur cas qui sert de base.
3. Les règles de la media query s'appliquent à l'écran, quand la largeur du viewport est de 768 px ou plus.
4. L'image ne dépasse jamais la largeur de son conteneur, mais elle ne s'agrandit pas au-delà de sa taille d'origine.
5. En combinant deux conditions avec `and` : `@media (min-width: 768px) and (max-width: 1023px)`.

---

## État du projet à la fin du chapitre

Cet état décrit le projet « Mes recettes préférées » tel qu'il doit se présenter à la fin du [chapitre 13](../13-responsive.md) (section 7). Compare-le avec ton propre dossier. Si ton projet est incomplet ou trop différent, repars de cet état : tu pourras suivre le chapitre suivant sans être bloqué.

Il reprend l'[état à la fin du chapitre 12](./12-css-grid.md#état-du-projet-à-la-fin-du-chapitre) : la mise en page est réécrite en mobile first, les images deviennent fluides, et la page d'accueil reçoit la classe `accueil`. Les essais et les règles d'exercices n'y figurent pas.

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
  .site-header {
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

    <main class="accueil">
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
