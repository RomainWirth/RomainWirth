# Corrigés du chapitre 08 : le box model

Ce fichier contient les solutions des exercices du [chapitre 08](../08-box-model.md). Essaie d'abord de les résoudre sans le consulter.

---

## Exercice 1 : lire la boîte dans l'inspecteur

Le schéma de l'inspecteur affiche, de l'extérieur vers l'intérieur : margin 24, border 2, padding 16, puis les dimensions du contenu. Les valeurs sont identiques sur les quatre côtés, car tu as utilisé la valeur unique.

---

## Exercice 2 : calculer la largeur réelle

- (a) Par défaut : 400 + 20 + 20 (padding gauche et droite) + 2 + 2 (bordures) = 444px.
- (b) Avec `box-sizing: border-box` : 400px. Le contenu mesure alors 400 - 20 - 20 - 2 - 2 = 356px.

---

## Exercice 3 : les raccourcis

```css
margin: 10px 20px 30px 40px;
```

Les valeurs suivent le sens des aiguilles d'une montre : haut, droite, bas, gauche.

```css
margin: 12px 24px;
```

Deux valeurs : la première pour le haut et le bas, la seconde pour la gauche et la droite.

---

## Exercice 4 : centrer le contenu

```css
main {
  max-width: 800px;
  margin: 0 auto;
}
```

Quand la fenêtre est large, le bloc fait 800px et les marges automatiques le centrent. Quand elle est plus étroite que 800px, `max-width` lui permet de rétrécir : il n'y a pas de défilement horizontal. Avec `width: 800px`, il aurait débordé.

---

## Exercice 5 : une carte soignée

```css
.card {
  background-color: white;
  padding: 16px;
  border: 1px solid #dddddd;
  border-radius: 8px;
  box-shadow: 0 2px 6px #cccccc;
}
```

---

## Réponses aux questions d'auto-évaluation

1. `padding` est l'espace à l'intérieur de la boîte, entre le contenu et la bordure, et le fond le recouvre. `margin` est l'espace à l'extérieur, entre cette boîte et les autres, toujours transparent.
2. Par défaut, `width` désigne la largeur du contenu seul. Avec `border-box`, elle inclut le contenu, le padding et la bordure.
3. 8px en haut et en bas, 16px à gauche et à droite.
4. Le style de bordure (par exemple `solid`) est absent : sans lui, aucune bordure n'est dessinée.
5. `width: 800px` impose 800px, même si l'écran est plus petit, ce qui provoque un débordement. `max-width: 800px` plafonne la largeur à 800px, mais le bloc rétrécit si la fenêtre est plus étroite.

---

## État du projet à la fin du chapitre

Cet état décrit le projet « Mes recettes préférées » tel qu'il doit se présenter à la fin du [chapitre 08](../08-box-model.md). Compare-le avec ton propre dossier. Si ton projet est incomplet ou trop différent, repars de cet état : tu pourras suivre le chapitre suivant sans être bloqué.

Il reprend l'[état à la fin du chapitre 07](./07-css-premiers-pas.md#état-du-projet-à-la-fin-du-chapitre) avec une seule règle de plus, au début de la feuille de style : `* { box-sizing: border-box; }` (section 4). Les essais du chapitre (bordures rouges, page de test `boites.html` et ses exemples sur la carte) n'y figurent pas.

### L'arborescence

Inchangée : `index.html`, `contact.html`, `css/style.css` et `images/crepes.jpg`.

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

### `index.html` et `contact.html`

Inchangés : les fichiers de l'[état à la fin du chapitre 07](./07-css-premiers-pas.md#état-du-projet-à-la-fin-du-chapitre).
