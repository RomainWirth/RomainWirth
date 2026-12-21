# Corrigés du chapitre 16 : qualité

Ce fichier contient les solutions des exercices du [chapitre 16](../16-qualite.md). Essaie d'abord de les résoudre sans le consulter. Les solutions sont des propositions : d'autres écritures peuvent donner le même résultat.

---

## Exercice 1 : une page qui ne valide pas

Le validateur signale trois erreurs et un avertissement :

- il manque un `<title>` dans le `<head>` ;
- un `<p>` n'a pas le droit d'être enfant direct d'un `<ul>` ;
- l'attribut `for` de l'étiquette doit être l'`id` d'un champ, et aucun champ n'a l'`id` « prenom » ;
- l'attribut `align` est obsolète (avertissement) : le message conseille d'utiliser le CSS.

```html
<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="utf-8">
  <title>Mes recettes</title>
  <style>
    .merci {
      text-align: center;
    }
  </style>
</head>
<body>
  <h1>Mes recettes</h1>
  <ul>
    <li>Crêpes</li>
    <li>Gaufres</li>
  </ul>
  <form>
    <label for="prenom">Prénom</label>
    <input type="text" id="prenom" name="prenom">
    <p class="merci">Merci de votre visite</p>
  </form>
</body>
</html>
```

- `<title>Mes recettes</title>` : la page a un titre ;
- `<li>Crêpes</li>` : l'élément de liste remplace le `<p>` ;
- `id="prenom"` : l'`id` du champ correspond au `for` de l'étiquette ;
- `class="merci"` remplace `align="center"`, et la règle `.merci` avec `text-align: center;` centre le texte.

Le validateur affiche alors « No errors found ».

---

## Exercice 2 : une feuille de style qui ne valide pas

Le validateur signale quatre erreurs, une par ligne concernée :

- ligne 2 : la propriété `colour` n'existe pas, et le nom le plus proche est `color` ;
- ligne 3 : seul `0` peut s'écrire sans unité, et la valeur `10 px` demande une unité accolée au nombre ;
- ligne 8 : le message est rattaché à `font-size` et signale qu'il manque un point-virgule avant la propriété `color` ;
- ligne 11 : `centre` n'est pas une valeur de `text-align`.

```css
.carte {
  color: navy;
  padding: 10px;
  margin: 1rem;
}

.carte h2 {
  font-size: 1.5rem;
  color: #333333;
}

.carte p {
  text-align: center;
}
```

- `colour` devient `color` : le nom de la propriété est écrit à l'américaine ;
- `10 px` devient `10px` : le nombre et l'unité ne sont pas séparés par une espace ;
- un point-virgule est ajouté après `1.5rem` : sans lui, `1.5rem color: #333333` forme une seule déclaration invalide, et le navigateur l'ignore en entier. Le validateur désigne la ligne de `font-size`, alors que la faute est le point-virgule oublié ;
- `centre` devient `center` : c'est le mot attendu par `text-align`.

Le validateur n'affiche alors plus d'erreur. Les messages exacts peuvent changer si le service évolue.

---

## Exercice 3 : un projet à ranger

```text
essai-rangement/
  index.html
  style.css
  images/
    plat-crepes.jpg
```

`index.html` :

```html
<!DOCTYPE html>
<html lang="fr">
  <head>
    <meta charset="utf-8">
    <title>Plat du jour</title>
    <link rel="stylesheet" href="style.css">
  </head>
  <body>
    <main>
      <section class="plat-du-jour">
        <h1 class="gros-titre">Plat du jour</h1>
        <img src="images/plat-crepes.jpg" alt="Deux crêpes pliées en triangle, sur une assiette bleue" width="800" height="600">
        <p>Des crêpes servies avec des fraises.</p>
      </section>
    </main>
  </body>
</html>
```

`style.css` :

```css
.plat-du-jour {
  padding: 2rem;
  border: 1px solid #cccccc;
}

.gros-titre {
  color: #1e3a8a;
  margin: 0 0 1rem;
}

img {
  max-width: 100%;
  height: auto;
}
```

- le dossier `Mes Photos/` devient `images/`, l'image `plat-crepes.jpg` : minuscules, tiret, aucun accent ni espace ;
- `Page Accueil.html` devient `index.html` et `Style.CSS` devient `style.css`, avec les chemins mis à jour dans `href` et `src` ;
- les classes `platDuJour` et `grosTitre` deviennent `plat-du-jour` et `gros-titre`, dans le HTML comme dans le CSS ;
- `padding: 1rem;` est supprimé : `padding: 2rem;` le remplaçait déjà ;
- `margin: 0 0 1rem;` reste seul : `margin-top: 0;` répétait ce que le raccourci donnait déjà ;
- la règle vide `.Photo_Principale` est supprimée ;
- l'indentation est de deux espaces par niveau.

---

## Exercice 4 : une galerie lourde

Sans modification, le navigateur demande les huit images de la galerie dès l'ouverture. Il suffit d'ajouter `loading="lazy"` aux images de la galerie :

```html
<section class="galerie">
  <h2>Galerie</h2>
  <img src="images/plat-1.jpg" alt="Crêpes, vue 1" width="800" height="600" loading="lazy">
  <img src="images/plat-2.jpg" alt="Crêpes, vue 2" width="800" height="600" loading="lazy">
  <img src="images/plat-3.jpg" alt="Crêpes, vue 3" width="800" height="600" loading="lazy">
  <img src="images/plat-4.jpg" alt="Crêpes, vue 4" width="800" height="600" loading="lazy">
  <img src="images/plat-5.jpg" alt="Crêpes, vue 5" width="800" height="600" loading="lazy">
  <img src="images/plat-6.jpg" alt="Crêpes, vue 6" width="800" height="600" loading="lazy">
  <img src="images/plat-7.jpg" alt="Crêpes, vue 7" width="800" height="600" loading="lazy">
  <img src="images/plat-8.jpg" alt="Crêpes, vue 8" width="800" height="600" loading="lazy">
</section>
```

- `loading="lazy"` : une image n'est demandée que lorsque le visiteur s'en approche en défilant ;
- `width` et `height` restent en place : la place de chaque image est réservée avant son chargement.

Le nombre d'images demandées à l'ouverture dépend de la hauteur de ta fenêtre et du navigateur : les premières images, proches de la zone visible, peuvent être demandées tout de suite. Dans mon test avec Chrome (fenêtre de 700 px de haut), 3 images sur 8 étaient demandées à l'ouverture au lieu de 8.

---

## Réponses aux questions d'auto-évaluation

1. Une seule faute, comme une balise non fermée, peut provoquer plusieurs messages, et le premier n'est pas toujours la cause. On cherche le message qui nomme la balise ou l'attribut en cause, on le corrige, puis on revalide (section 2).
2. Le validateur CSS ne connaît pas encore certaines propriétés récentes, comme `animation-timeline` dans notre projet : il les signale alors que les navigateurs récents les comprennent. On vérifie la propriété sur MDN ou caniuse.com avant de la supprimer (section 3).
3. Le kebab case : des mots en minuscules séparés par des tirets. `Bloc_Recette` devient `bloc-recette` (section 4).
4. Une image du haut de la page est visible dès l'ouverture : la retarder la fait paraître plus lente (section 5).
5. Les attributs donnent au navigateur les proportions de l'image avant son chargement. Il réserve ainsi la place, et le contenu ne saute pas quand l'image arrive (section 5).

---

## État du projet à la fin du chapitre

Le chapitre 16 ne modifie pas le projet « Mes recettes préférées » : les essais et les exercices se font à côté, ou sont annulés. Son état à la fin est donc celui de la fin du [chapitre 15](./15-accessibilite.md#état-du-projet-à-la-fin-du-chapitre), repris ci-dessous. Compare-le avec ton propre dossier : si ton projet est incomplet ou trop différent, repars de cet état.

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
