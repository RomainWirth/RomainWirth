# Jour 04 : box model et mise en page

Durée estimée : une journée

## Objectifs

- Comprendre le box model (contenu, padding, bordure, marge)
- Maîtriser les espacements
- Décorer les éléments (bordures, coins arrondis, ombres)
- Organiser la page avec Flexbox

Ce chapitre est le plus dense du kit : prends ton temps.

## Dans le cours

Pour revoir ou approfondir les notions de la journée, consulte les chapitres du cours :

- chapitre 09 : [Le box model](../../09-box-model.md)
- chapitre 10 : [Flexbox](../../10-flexbox.md)
- chapitre 11 : [CSS Grid](../../11-css-grid.md) (bonus, pour aller plus loin)

---

## 4.1 Le box model

Chaque élément HTML est une boîte composée de 4 couches, de l'intérieur vers l'extérieur :

```text
+-----------------------------------------+
|  marge (margin)                         |
|  +-----------------------------------+  |
|  |  bordure (border)                 |  |
|  |  +-----------------------------+  |  |
|  |  |  padding                    |  |  |
|  |  |  +-----------------------+  |  |  |
|  |  |  |        contenu        |  |  |  |
|  |  |  +-----------------------+  |  |  |
|  |  +-----------------------------+  |  |
|  +-----------------------------------+  |
+-----------------------------------------+
```

| Couche | Propriété | Rôle |
|---|---|---|
| Contenu | `width`, `height` | Le texte, l'image... |
| Padding | `padding` | Espace intérieur, entre le contenu et la bordure |
| Bordure | `border` | Le trait autour |
| Marge | `margin` | Espace extérieur, entre cette boîte et les autres |

```css
.card {
  padding: 1rem;      /* espace intérieur sur les 4 côtés */
  border: 1px solid #ddd;
  margin: 1rem;       /* espace extérieur sur les 4 côtés */
}
```

On peut cibler un seul côté : `padding-top`, `margin-bottom`, etc.

> Astuce : clic droit sur un élément de ta page, puis « Inspecter » (ou touche `F12`). Le panneau des styles affiche un schéma du box model de l'élément avec les valeurs de contenu, padding, bordure et marge. Tu peux y modifier les valeurs pour tester.

---

## 4.2 `box-sizing` : comment la largeur est calculée

Par défaut (`box-sizing: content-box`), `width` mesure seulement le contenu : le padding et la bordure s'ajoutent. Prenons cette boîte :

```css
.box {
  width: 300px;
  padding: 16px;
  border: 1px solid #ddd;
}
```

Elle occupe en réalité 300 + 16 + 16 + 1 + 1 = 334 px de large, ce qui complique les calculs de mise en page.

Avec `box-sizing: border-box`, `width` inclut le padding et la bordure : la boîte occupe bien 300 px. On applique cette règle à tous les éléments, tout en haut du CSS :

```css
* {
  box-sizing: border-box;
}
```

> Remarque : c'est une règle de départ standard sur presque tous les sites. Pas besoin d'y ajouter une remise à zéro des marges : les marges par défaut du navigateur (sur les titres, les paragraphes) sont utiles, tu les ajustes au cas par cas.

---

## 4.3 Décorer les boîtes

```css
.card {
  background-color: white;
  padding: 1.5rem;
  border-radius: 12px;                        /* coins arrondis */
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);   /* ombre douce */
}
```

- `border-radius` : arrondit les coins ;
- `box-shadow` : ombre portée (`décalage-x décalage-y flou couleur`).

---

## 4.4 Centrer et limiter la largeur du contenu

Sur grand écran, un contenu pleine largeur est difficile à lire. On limite la largeur et on centre :

```css
main {
  max-width: 960px;
  margin: 0 auto;   /* 0 en haut et en bas, auto à gauche et à droite : centré */
  padding: 1rem;
}
```

> Remarque : `margin: 0 auto` est la technique pour centrer horizontalement un bloc de largeur limitée. On utilise `max-width` plutôt que `width` : sur un écran plus étroit que 960 px, le bloc se réduit au lieu de déborder.

---

## 4.5 Flexbox : aligner des éléments

Flexbox aligne des éléments sur une ligne (ou une colonne). On l'active avec `display: flex` sur le conteneur ; ses enfants directs deviennent des éléments flexibles.

### Répartir l'en-tête (titre à gauche, menu à droite)

```css
header {
  display: flex;
  justify-content: space-between;  /* écarte les éléments aux extrémités */
  align-items: center;             /* centre verticalement */
  padding: 1rem 2rem;
}

nav {
  display: flex;
  gap: 1.5rem;                     /* espace entre les liens */
}
```

Propriétés Flexbox les plus utiles (sur le conteneur) :

| Propriété | Effet |
|---|---|
| `display: flex` | Active Flexbox |
| `gap` | Espace entre les éléments |
| `justify-content` | Alignement sur l'axe principal (`center`, `space-between`...) |
| `align-items` | Alignement sur l'axe secondaire (`center`...) |
| `flex-direction` | `row` (défaut) ou `column` |
| `flex-wrap` | `wrap` pour passer à la ligne si ça déborde |

---

## 4.6 Une galerie de cartes en Flexbox

Les trois cartes doivent avoir un conteneur commun. Comme aucune balise sémantique ne convient pour simplement regrouper des cartes, on utilise un `<div>` :

```html
<section id="projects">
  <h2>Projets</h2>
  <div class="gallery">
    <article class="card">...</article>
    <article class="card">...</article>
    <article class="card">...</article>
  </div>
</section>
```

```css
.gallery {
  display: flex;
  flex-wrap: wrap;      /* les cartes passent à la ligne si besoin */
  gap: 1rem;
}

.card {
  flex: 1 1 250px;      /* peut grandir, peut rétrécir, largeur de départ 250px */
}
```

La valeur `flex: 1 1 250px` se lit : « chaque carte part d'une largeur de 250 px et s'étire pour remplir la ligne ».

---

## Tâches du jour

### Tâche 4.1 : réglages de départ

Ajoute la règle `* { box-sizing: border-box; }` en haut de ton CSS. Inspecte une carte avec les outils de développement et repère les valeurs de padding et de bordure.

### Tâche 4.2 : centrer le contenu

Limite `<main>` avec `max-width` (par exemple 960px) et centre-le avec `margin: 0 auto`.

### Tâche 4.3 : styliser les cartes

Donne à `.card` du `padding`, un `border-radius`, une `box-shadow` et un fond blanc.

### Tâche 4.4 : en-tête en Flexbox

Passe le `<header>` en `display: flex` avec le titre à gauche et la navigation à droite (`justify-content: space-between`, `align-items: center`). Passe aussi `<nav>` en Flexbox avec un `gap` entre les liens.

### Tâche 4.5 : galerie en Flexbox

Entoure tes 3 cartes de projets d'un `<div class="gallery">` et applique Flexbox pour les afficher côte à côte, avec passage à la ligne (`flex-wrap: wrap`).

### Tâche 4.6 : espacer les sections

Ajoute du `padding` vertical (`padding: 2rem 0`) sur tes `<section>` pour les aérer.

### Tâche 4.7 : section d'accroche

Donne à `.hero` un `padding: 4rem 1rem` et centre son texte (`text-align: center`).

### Pour aller plus loin

Découvre CSS Grid pour la galerie : remplace le Flexbox de `.gallery` par
`display: grid; grid-template-columns: repeat(auto-fill, minmax(220px, 1fr)); gap: 1rem;`
et compare le comportement. Le [chapitre 11](../../11-css-grid.md) détaille CSS Grid, avec un jeu pour s'entraîner.

---

## Livrable

- [ ] `box-sizing: border-box` est appliqué globalement
- [ ] Le contenu principal est centré et de largeur limitée
- [ ] Les cartes ont padding, coins arrondis et ombre
- [ ] L'en-tête est aligné avec Flexbox
- [ ] La galerie affiche les cartes côte à côte et passe à la ligne
- [ ] Les sections sont correctement espacées, la section d'accroche est stylée

Prochain jour : [Jour 05](./jour-05.md), pour rendre le site adaptable au mobile, soigner l'accessibilité et le mettre en ligne.
