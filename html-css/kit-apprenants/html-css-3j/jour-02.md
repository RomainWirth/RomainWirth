# Jour 02 : CSS et box model

Durée estimée : une journée

## Objectifs

- Lier le CSS et cibler des éléments avec les sélecteurs
- Styliser texte, couleurs, arrière-plans (et variables)
- Comprendre l'héritage
- Comprendre et maîtriser le box model
- Décorer les éléments (bordures, ombres, coins arrondis)

## Dans le cours

Pour revoir ou approfondir les notions de la journée, consulte les chapitres du cours :

- chapitre 07 : [CSS : premiers pas](../../07-css-premiers-pas.md)
- chapitre 08 : [Cascade et héritage](../../08-cascade-et-heritage.md)
- chapitre 09 : [Le box model](../../09-box-model.md)

---

## 2.1 Lier le CSS

Crée `css/style.css` puis, dans le `<head>` de `index.html` :

```html
<link rel="stylesheet" href="css/style.css">
```

Teste avec une règle :

```css
body {
  background-color: #f4f4f8;
}
```

Si le fond de la page change, le CSS est bien lié.

---

## 2.2 Syntaxe et sélecteurs

```css
h2 {                 /* sélecteur */
  color: #1f2937;    /* propriété : valeur ; */
  font-size: 1.8rem;
}
```

| Sélecteur | Cible | Exemple |
|---|---|---|
| `balise` | Tous les éléments de ce type | `p` |
| `.classe` | Les éléments ayant cette classe | `.card` |
| `#id` | L'élément unique avec cet id | `#contact` |
| `a b` | Les `b` à l'intérieur d'un `a` | `nav a` |

> Remarque : on utilise surtout les classes, car elles sont réutilisables. Les `id` servent aux ancres de navigation.

---

## 2.3 Couleurs, texte, variables et héritage

Définis tes couleurs une fois dans `:root` (la racine du document, c'est-à-dire la balise `<html>`), puis réutilise-les avec `var()` :

```css
:root {
  --color-primary: #2563eb;
  --color-text: #333333;
  --color-background: #f4f4f8;
}

body {
  font-family: system-ui, Arial, sans-serif;
  color: var(--color-text);
  background-color: var(--color-background);
  line-height: 1.6;
}

h2 {
  color: var(--color-primary);
}
```

`system-ui` utilise la police de l'interface du système, toujours installée et lisible. Ces trois couleurs offrent un contraste suffisant entre texte et fond (le jour 3 montre comment le vérifier).

Trois écritures de couleur : `red`, `#2563eb`, `rgb(37, 99, 235)`.

### Héritage

Certaines propriétés (`color`, `font-family`, `line-height`) sont transmises d'un élément parent à ses enfants. Avec ce style, le `<h1>` devient blanc sans règle propre :

```css
header {
  background-color: var(--color-primary);
  color: white;
}
```

Deux cas à connaître :

- Une règle écrite directement sur un élément l'emporte sur la valeur héritée : si tu écris `h1 { color: ... }`, le `<h1>` ne suit plus la couleur de `header`.
- Les liens font exception : le navigateur leur applique sa propre couleur, ils n'héritent donc pas de celle de `header`. Il faut cibler `nav a`.

### Pseudo-classes

Les pseudo-classes ciblent un état d'un élément, comme le survol :

```css
nav a {
  text-decoration: none;
  color: white;
}

nav a:hover {
  text-decoration: underline;
}
```

> Remarque : le navigateur applique ses propres styles par défaut, par exemple une marge de 8 px autour du `<body>`. Tu verras cet espace blanc autour de l'en-tête coloré (voir tâche 2.3).

---

## 2.4 Le box model

Chaque élément est une boîte à 4 couches :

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

| Propriété | Rôle |
|---|---|
| `width` / `height` | Taille de la boîte (voir `box-sizing` plus bas) |
| `padding` | Espace intérieur (contenu et bordure) |
| `border` | Le trait autour |
| `margin` | Espace extérieur (entre boîtes) |

> Astuce : clic droit sur un élément de ta page, puis « Inspecter » (ou touche `F12`). Le panneau des styles affiche le box model de l'élément avec ses valeurs, que tu peux modifier pour tester.

### `box-sizing`

Par défaut (`content-box`), `width` mesure seulement le contenu : le padding et la bordure s'ajoutent. Une boîte avec `width: 300px`, `padding: 16px` et `border: 1px` occupe 300 + 16 + 16 + 1 + 1 = 334 px.

Avec `border-box`, `width` inclut le padding et la bordure : la boîte occupe bien 300 px. C'est bien plus intuitif pour les calculs. On applique donc cette règle à tous les éléments, tout en haut du CSS :

```css
* {
  box-sizing: border-box;
}
```

> Remarque : pas besoin d'y ajouter une remise à zéro des marges. Les marges par défaut du navigateur (sur les titres, les paragraphes) sont utiles : tu les ajustes au cas par cas.

---

## 2.5 Décorer les boîtes

```css
.card {
  background-color: white;
  padding: 1.5rem;
  border-radius: 12px;                       /* coins arrondis */
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);  /* ombre douce */
}
```

- `border-radius` : arrondit les coins.
- `box-shadow` : `décalage-x décalage-y flou couleur`.

---

## Tâches du jour

### Tâche 2.1 : lier et poser les réglages de départ

Crée et lie `css/style.css`. Ajoute en haut la règle `* { box-sizing: border-box; }`.

### Tâche 2.2 : palette et typographie

Dans `:root`, définis les trois variables de couleur du 2.3. Applique-les sur `body` et sur les `<h2>`. Ajoute une police lisible et `line-height: 1.6` sur `body`.

### Tâche 2.3 : en-tête et navigation

Donne à `<header>` un fond (`var(--color-primary)`) et du texte blanc. Vérifie que le `<h1>` est bien blanc : si tu as écrit une règle `h1 { color: ... }`, supprime la propriété `color`. Supprime l'espace blanc autour de l'en-tête avec `body { margin: 0; }`.

Colore les liens du `<nav>` en blanc, retire le soulignement et fais-le réapparaître au survol (`:hover`).

### Tâche 2.4 : cartes de projets

Ajoute `class="card"` à tes 3 `<article>` de projets, puis stylise `.card` : fond blanc, `padding`, `border-radius`, `box-shadow`. Inspecte une carte avec les outils de développement.

### Tâche 2.5 : aérer

Ajoute du `padding` vertical sur tes `<section>` (`padding: 2rem 0`).

### Pour aller plus loin

Importe une police depuis un service de polices en ligne gratuit (par exemple Google Fonts : https://fonts.google.com) via un `<link>` dans le `<head>`, et applique-la au site.

---

## Livrable

- [ ] Le CSS est lié et fonctionne
- [ ] `box-sizing: border-box` est appliqué globalement
- [ ] J'utilise des variables CSS dans `:root`
- [ ] L'en-tête (fond coloré, titre blanc) et la navigation sont stylisés (avec `:hover`)
- [ ] Les cartes ont une classe `card`, du padding, des coins arrondis et une ombre

Prochain jour : [Jour 03](./jour-03.md), pour organiser la page avec Flexbox et la rendre responsive.
