# Jour 03 : mise en page et responsive

Durée estimée : une journée

## Objectifs

- Organiser la page avec Flexbox
- Centrer et limiter la largeur du contenu
- Adapter le site au mobile (media queries, images adaptables)
- Appliquer les bonnes pratiques d'accessibilité

## Dans le cours

Pour revoir ou approfondir les notions de la journée, consulte les chapitres du cours :

- chapitre 10 : [Flexbox](../../10-flexbox.md)
- chapitre 12 : [Le responsive](../../12-responsive.md)
- chapitre 13 : [Qualité et mise en ligne](../../13-qualite-et-mise-en-ligne.md)

Dernier jour : Ma Vitrine devient une page lisible sur tous les écrans.

---

## 3.1 Centrer le contenu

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

## 3.2 Flexbox : aligner des éléments

Flexbox aligne facilement des éléments. On l'active avec `display: flex` sur le conteneur ; ses enfants directs s'alignent.

### En-tête (titre à gauche, menu à droite)

```css
header {
  display: flex;
  justify-content: space-between;  /* écarte aux extrémités */
  align-items: center;             /* centre verticalement */
  padding: 1rem 2rem;
}

nav {
  display: flex;
  gap: 1.5rem;                     /* espace entre les liens */
}
```

Propriétés clés (sur le conteneur) :

| Propriété | Effet |
|---|---|
| `display: flex` | Active Flexbox |
| `gap` | Espace entre les éléments |
| `justify-content` | Axe principal (`center`, `space-between`...) |
| `align-items` | Axe secondaire (`center`...) |
| `flex-direction` | `row` (défaut) ou `column` |
| `flex-wrap` | `wrap` : passe à la ligne si ça déborde |

---

## 3.3 Galerie de cartes en Flexbox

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
  flex-wrap: wrap;      /* passage à la ligne automatique */
  gap: 1rem;
}

.card {
  flex: 1 1 250px;      /* peut grandir, peut rétrécir, largeur de départ 250px */
}
```

> Alternative CSS Grid : `display: grid; grid-template-columns: repeat(auto-fill, minmax(220px, 1fr)); gap: 1rem;` Pour aller plus loin : [chapitre 11](../../11-css-grid.md).

---

## 3.4 Le responsive

### Les media queries

Une media query applique des styles seulement sous une certaine largeur d'écran :

```css
@media (max-width: 600px) {
  header {
    flex-direction: column;   /* menu sous le titre */
    gap: 0.5rem;
  }

  h1 {
    font-size: 1.5rem;
  }
}
```

> Remarque : le `<meta name="viewport">` du jour 1 est indispensable au responsive. Teste en réduisant la fenêtre, ou avec les outils de développement (`F12`, puis l'icône mobile).

### Images adaptables

Une image plus large que l'écran déborde et provoque un défilement horizontal sur mobile. Cette règle la limite à la largeur de son conteneur et conserve ses proportions :

```css
img {
  max-width: 100%;
  height: auto;
}
```

### La galerie

Grâce à `flex-wrap: wrap` et `flex: 1 1 250px`, les cartes passent déjà en une seule colonne sur petit écran. Aucune media query n'est nécessaire pour cela.

### Unités souples

Préfère les unités relatives aux pixels fixes :

| Unité | Usage |
|---|---|
| `rem` | Polices, espacements |
| `%` | Largeurs |
| `vw` / `vh` | Pourcentage de la largeur / hauteur de l'écran |
| `px` | Bordures fines, petits détails |

Par exemple, la section d'accroche peut occuper au moins 60 % de la hauteur de l'écran :

```css
.hero {
  padding: 4rem 1rem;
  min-height: 60vh;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
}
```

---

## 3.5 Accessibilité de base

- Un `alt` descriptif sur toutes les images (jour 1).
- Des labels reliés aux champs de formulaire (jour 1).
- Une hiérarchie de titres logique (un seul `<h1>`, pas de saut de niveau).
- Un contraste suffisant entre texte et fond : le niveau AA demande au moins 4,5:1 pour du texte courant (3:1 pour du grand texte). Teste tes couleurs avec un vérificateur de contraste en ligne (par exemple celui de WebAIM : https://webaim.org/resources/contrastchecker/).
- Un focus clavier visible :

```css
:focus-visible {
  outline: 2px solid currentColor;
  outline-offset: 2px;
}
```

`:focus-visible` cible l'élément qui a le focus pendant une navigation au clavier. `currentColor` reprend la couleur du texte de l'élément : le contour reste visible sur l'en-tête coloré comme sur un champ de formulaire.

> Attention : les navigateurs affichent déjà un contour de focus par défaut. Ne le supprime jamais (`outline: none`) sans le remplacer par un style au moins aussi visible.

Vérifie que la touche `Tab` parcourt bien liens et champs, dans un ordre logique.

---

## Tâches du jour

### Tâche 3.1 : centrer le contenu

Limite `<main>` avec `max-width` et centre-le avec `margin: 0 auto`.

### Tâche 3.2 : en-tête en Flexbox

Passe le `<header>` en Flexbox : titre à gauche, navigation à droite, avec un `gap` entre les liens.

### Tâche 3.3 : galerie et accroche

Entoure tes cartes d'un `<div class="gallery">` et affiche-les côte à côte, avec passage à la ligne (`flex-wrap`). Donne à `.hero` un `padding` et centre son texte (`text-align: center`).

### Tâche 3.4 : responsive

Ajoute une media query `@media (max-width: 600px)` : en-tête en colonne et `<h1>` réduit. Ajoute `img { max-width: 100%; height: auto; }`. Teste sur un écran de téléphone simulé et vérifie que la galerie passe en une colonne.

### Tâche 3.5 : accessibilité

Ajoute le focus visible, vérifie les `alt`, la hiérarchie des titres et la navigation au clavier, puis contrôle le contraste de tes couleurs principales.

### Pour aller plus loin : mettre le site en ligne (facultatif)

La mise en ligne n'est pas nécessaire pour maîtriser HTML et CSS, mais c'est motivant de partager son site. La procédure avec GitHub Pages est détaillée dans la [version 5 jours (jour 05)](../html-css-5j/jour-05.md#56-mettre-le-site-en-ligne-avec-github-pages).

Avant de publier, valide ton HTML avec le validateur du W3C : https://validator.w3.org.

---

## Bilan

En 3 jours, tu as construit un site web complet. Tu as travaillé :

- HTML : structure, sémantique, liens, images, formulaires ;
- CSS : sélecteurs, couleurs, héritage, variables, box model, décoration ;
- la mise en page : Flexbox, centrage, responsive ;
- l'accessibilité de base.

La suite logique est le [kit JavaScript](../../../javascript/kit-apprenants/README.md) pour rendre tes pages interactives, ou la [version 5 jours](../html-css-5j/README.md) pour approfondir.

## Livrable final

- [ ] Le contenu est centré et de largeur limitée
- [ ] L'en-tête et la galerie utilisent Flexbox
- [ ] Le site s'adapte au mobile (media query) et les images ne débordent pas
- [ ] Les bonnes pratiques d'accessibilité sont respectées
- [ ] (Facultatif) Le site est en ligne
