# Corrigés du chapitre 07 : CSS, premiers pas

Ce fichier contient les solutions des exercices du [chapitre 07](../07-css-premiers-pas.md). Essaie d'abord de les résoudre sans le consulter.

---

## Exercice 1 : le style en ligne l'emporte

Dans `style.css` :

```css
h1 {
  color: blue;
}
```

Dans `index.html` :

```html
<h1 style="color: red;">Mes recettes préférées</h1>
```

Le titre est rouge : le style en ligne l'emporte sur celui de la feuille de style. Quand tu supprimes l'attribut `style`, la règle de `style.css` s'applique de nouveau et le titre redevient bleu. Pour cette raison, on évite de laisser des attributs `style` dans une page : ils sont plus difficiles à retrouver quand une couleur ne change pas comme prévu.

---

## Exercice 2 : réutiliser une feuille de style

Dans `contact.html`, ajoute dans le `<head>` la même ligne `<link>` que dans `index.html` :

```html
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Contact</title>
  <link rel="stylesheet" href="css/style.css">
</head>
```

Le chemin `css/style.css` est le même que pour `index.html`, car les deux pages sont dans le même dossier. Si `contact.html` était dans un sous-dossier, il faudrait remonter d'un niveau avec `../css/style.css`.

---

## Exercice 3 : classe, identifiant et plusieurs sélecteurs

Dans `index.html`, ajoute la classe sur le paragraphe de ton choix :

```html
<p class="important">Une pâte souple, prête en dix minutes.</p>
```

Dans `style.css` :

```css
.important {
  color: red;
}

#temps {
  background-color: lightgray;
}

h2,
h3 {
  color: gray;
}
```

- le sélecteur de classe `.important` (avec un point) cible tous les éléments qui portent cette classe ;
- le sélecteur d'identifiant `#temps` (avec un dièse) cible l'unique élément qui a `id="temps"` ;
- les deux sélecteurs séparés par une virgule partagent les mêmes déclarations.

---

## Exercice 4 : viser seulement la navigation

```css
nav a {
  color: #991b1b;
}
```

Le sélecteur descendant `nav a` ne touche que les liens situés dans le `<nav>`. Écrire `a { ... }` aurait aussi coloré le lien « Retour aux crêpes ».

---

## Exercice 5 : écrire une couleur de trois façons

```css
color: lime;
color: #00ff00;
color: rgb(0, 255, 0);
```

Le nom CSS du vert pur (`#00ff00`) est `lime`. Le nom `green` désigne un vert plus sombre (`#008000`), ce n'est donc pas la même couleur.

---

## Exercice 6 : choisir une unité

```css
h1 {
  font-size: 2rem;
}
```

Avec une taille de texte de page de 16 px, `2rem` vaut 32 px, soit deux fois le texte courant. Écrire `32px` donnerait le même résultat à l'écran, mais ne suivrait plus le réglage de taille de texte du navigateur.

---

## Exercice 7 : régler la typographie

```css
body {
  font-family: "Times New Roman", serif;
  line-height: 1.6;
}
```

Le nom de la police contient des espaces : on le met entre guillemets. La famille générique `serif` (avec empattements) est en dernier, pour le cas où la police n'est pas installée. La valeur de `line-height` est un nombre sans unité : c'est un multiple de la taille de texte, ici 1,6 fois.

---

## Exercice 8 : charger une police web

Arborescence du projet :

```text
recipes/
├── index.html
├── contact.html
├── css/
│   └── style.css
├── fonts/
│   └── lora-regular.woff2
└── images/
    └── crepes.jpg
```

Dans `style.css` :

```css
@font-face {
  font-family: "Lora";
  src: url("../fonts/lora-regular.woff2") format("woff2");
}

h1,
h2 {
  font-family: Lora, serif;
}
```

Le chemin de `url()` part du fichier CSS : `style.css` est dans `css/`, donc il faut remonter d'un niveau avec `../` pour atteindre `fonts/`. Si le chemin est faux, l'onglet Réseau affiche un code 404 pour le fichier de police, et les titres s'affichent avec la famille générique `serif`.

---

## Exercice 9 : factoriser avec une variable

```css
:root {
  --color-primary: #2563eb;
}

h1 {
  color: var(--color-primary);
}

a {
  color: var(--color-primary);
}

.note {
  color: var(--color-primary);
}
```

La valeur `#2563eb` n'apparaît plus qu'une fois. Pour changer la couleur partout, il suffit de modifier la ligne dans `:root`.

---

## Réponses aux questions d'auto-évaluation

1. `p` est un sélecteur de balise : il cible tous les paragraphes. `.note` est un sélecteur de classe : il cible seulement les éléments qui portent `class="note"`, quelle que soit leur balise.
2. Il cible les éléments `a` situés à l'intérieur d'un élément `nav`, à n'importe quel niveau.
3. Parce que `rem` suit la taille de texte choisie dans le navigateur : une personne qui a agrandi son texte voit tout s'agrandir en proportion. Les `px` sont fixes.
4. Avec `var(--color-primary)`, par exemple `color: var(--color-primary);`.
5. Deux vérifications parmi : le chemin du `href` est correct (pas de 404 dans l'onglet Réseau), la balise `<link>` est bien dans le `<head>`, le fichier est enregistré, la page est rechargée, une accolade ou un point-virgule n'est pas oublié.
6. L'attribut `style` (CSS en ligne, qui ne concerne qu'un seul élément), l'élément `<style>` dans le `<head>` (CSS interne, à répéter dans chaque page) et un fichier `.css` séparé relié avec `<link>` (CSS externe, partagé par toutes les pages). En pratique, on utilise le fichier séparé. Le style en ligne l'emporte sur les deux autres.
7. Rouge au maximum (`ff`, soit 255), sans vert ni bleu (`00` et `00`) : du rouge pur. Les trois paires dosent, dans l'ordre, le rouge, le vert et le bleu.
8. On ne sait pas quelles polices sont installées sur l'appareil. Le navigateur prend la première police disponible de la liste : la famille générique en dernier garantit un repli acceptable. On met un nom entre guillemets quand il contient des espaces, comme `"Times New Roman"`. Une famille générique, comme `serif`, n'en prend jamais.
9. Le chemin part du fichier CSS, et non de la page HTML : depuis `css/style.css`, on écrit `../fonts/...`. Avant d'utiliser une police, on lit sa licence : usage commercial, usage sur le Web, citation de l'auteur, redistribution du fichier.

---

## État du projet à la fin du chapitre

Cet état décrit le projet « Mes recettes préférées » tel qu'il doit se présenter à la fin du [chapitre 07](../07-css-premiers-pas.md). Compare-le avec ton propre dossier. Si ton projet est incomplet ou trop différent, repars de cet état : tu pourras suivre le chapitre suivant sans être bloqué.

Il reprend la feuille de style construite au fil des sections du chapitre, avec les variables de la section 10. Il ne contient pas les essais des exercices (style en ligne, police Lora, couleurs de l'exercice 4) : ils servaient à t'entraîner.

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

h1,
nav a {
  color: var(--color-primary);
}

nav a {
  text-decoration: none;
}

h2 {
  font-size: 1.5rem;
}

.note {
  font-style: italic;
  color: var(--color-secondary);
}
```

### `index.html`

Le fichier de l'[état à la fin du chapitre 06](./etat-du-projet-fin-chapitre-06.md), avec trois changements : le lien vers la feuille de style dans le `<head>`, `class="site-header"` sur le `<header>`, et `class="note"` sur les deux paragraphes de conseil.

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

    <main>
      <article id="crepes">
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
      <p>© 2026 Mes recettes préférées</p>
    </footer>
  </body>
</html>
```

### `contact.html`

Le fichier de l'[état à la fin du chapitre 06](./etat-du-projet-fin-chapitre-06.md), avec une seule ligne ajoutée dans le `<head>`, après `<title>` :

```html
<link rel="stylesheet" href="css/style.css">
```
