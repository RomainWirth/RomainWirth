# Jour 03 : CSS fondamentaux

Durée estimée : une journée

## Objectifs

- Lier une feuille de style à la page
- Cibler des éléments avec les sélecteurs
- Styliser texte, couleurs et arrière-plans
- Comprendre l'héritage
- Utiliser des polices et des variables CSS

## Dans le cours

Pour revoir ou approfondir les notions de la journée, consulte les chapitres du cours :

- chapitre 07 : [CSS : premiers pas](../../07-css-premiers-pas.md)
- chapitre 08 : [Cascade et héritage](../../08-cascade-et-heritage.md)

---

## 3.1 Le rôle du CSS

Le CSS (Cascading Style Sheets) définit l'apparence : couleurs, tailles, espacements, polices, mise en page. Le HTML structure, le CSS met en forme.

---

## 3.2 Lier le CSS au HTML

Crée un dossier `css/` et un fichier `css/style.css`. Puis, dans le `<head>` de `index.html` :

```html
<link rel="stylesheet" href="css/style.css">
```

Teste tout de suite avec une règle dans `style.css` :

```css
body {
  background-color: #f4f4f8;
}
```

Recharge la page : le fond doit changer de couleur. Si c'est le cas, le CSS est bien lié.

---

## 3.3 La syntaxe CSS

```css
h2 {
  color: blue;
  font-size: 2rem;
}
```

- `h2` : le sélecteur (quels éléments cibler) ;
- `{ }` : le bloc de déclarations ;
- `color`, `font-size` : les propriétés ;
- `blue`, `2rem` : les valeurs.

Chaque déclaration se termine par un `;`.

---

## 3.4 Les sélecteurs essentiels

```css
/* Par balise : tous les <p> */
p {
  color: #333;
}

/* Par classe : les éléments class="card" (le point) */
.card {
  background-color: white;
}

/* Par id : l'élément id="contact" (le dièse) */
#contact {
  color: green;
}

/* Descendant : les <a> à l'intérieur d'un <nav> */
nav a {
  color: white;
}
```

| Sélecteur | Cible | Exemple |
|---|---|---|
| `balise` | Tous les éléments de ce type | `p` |
| `.classe` | Les éléments ayant cette classe | `.card` |
| `#id` | L'élément unique avec cet id | `#contact` |
| `a b` | Les `b` à l'intérieur d'un `a` | `nav a` |

> Remarque : on utilise surtout les classes, car elles sont réutilisables sur plusieurs éléments. Les `id` servent plutôt pour les ancres de navigation.

---

## 3.5 Couleurs et texte

```css
body {
  font-family: system-ui, Arial, sans-serif;  /* police */
  color: #333333;                             /* couleur du texte */
  line-height: 1.6;                           /* hauteur de ligne (lisibilité) */
}

h1 {
  font-size: 2rem;
}

h2 {
  color: #1f2937;
  font-size: 1.8rem;
}
```

`system-ui` utilise la police de l'interface du système (Segoe UI sous Windows, San Francisco sous macOS...), toujours installée et lisible.

Trois façons d'écrire une couleur :

```css
color: red;                  /* nom */
color: #2563eb;              /* hexadécimal */
color: rgb(37, 99, 235);     /* rouge, vert, bleu */
```

---

## 3.6 Arrière-plans et héritage

```css
header {
  background-color: #2563eb;
  color: white;
}
```

Le texte du `<h1>` devient blanc sans que tu l'aies demandé : c'est l'héritage. Certaines propriétés (`color`, `font-family`, `line-height`) sont transmises d'un élément parent à ses enfants.

Deux cas à connaître :

- Une règle écrite directement sur un élément l'emporte sur la valeur héritée. Si tu écris `h1 { color: ... }`, le `<h1>` ne suit plus la couleur de `header`.
- Les liens font exception : le navigateur leur applique sa propre couleur (bleue), ils n'héritent donc pas de celle de `header`. C'est pourquoi on écrit `nav a { color: white; }`.

> Remarque : le navigateur applique aussi ses propres styles par défaut, par exemple une marge de 8 px autour du `<body>`. Tu verras cet espace blanc autour de l'en-tête coloré (voir tâche 3.3).

---

## 3.7 Les variables CSS

Pour réutiliser tes couleurs sans les répéter, définis-les une fois dans `:root` :

```css
:root {
  --color-primary: #2563eb;
  --color-text: #333333;
  --color-background: #f4f4f8;
}

body {
  color: var(--color-text);
  background-color: var(--color-background);
}

h2 {
  color: var(--color-primary);
}
```

`:root` désigne la racine du document (la balise `<html>`) : les variables définies ici sont disponibles dans toute la feuille de style.

> Remarque : changer une couleur du site devient simple, tu modifies une seule ligne dans `:root`. Ces trois couleurs offrent un contraste suffisant entre texte et fond. Le jour 5 montre comment le vérifier.

---

## 3.8 Les pseudo-classes utiles

Elles ciblent un état d'un élément :

```css
/* Au survol de la souris */
a:hover {
  text-decoration: underline;
}

/* Un élément sur deux dans une liste */
li:nth-child(even) {
  background-color: #f0f0f0;
}
```

---

## Tâches du jour

### Tâche 3.1 : lier le CSS

Crée `css/style.css`, lie-le, et vérifie avec une couleur de fond sur `body`.

### Tâche 3.2 : palette et typographie

Dans `:root`, définis les trois variables de couleur du 3.7. Applique-les sur `body` et sur les `<h2>`. Ajoute une police lisible et `line-height: 1.6` sur `body`.

### Tâche 3.3 : styliser l'en-tête

Donne à `<header>` un fond (`var(--color-primary)`) et du texte blanc. Vérifie que le `<h1>` est bien blanc : si tu as écrit une règle `h1 { color: ... }`, supprime la propriété `color`.

Un espace blanc entoure l'en-tête : c'est la marge par défaut du `<body>`. Supprime-la avec `body { margin: 0; }`.

### Tâche 3.4 : styliser la navigation

Colore les liens du `<nav>` en blanc, retire le soulignement (`text-decoration: none;`) et ajoute un effet au survol : le soulignement réapparaît avec `:hover`.

### Tâche 3.5 : classes sur les cartes

Ajoute `class="card"` à tes 3 `<article>` de projets dans le HTML, puis stylise `.card` : fond blanc.

### Pour aller plus loin

Importe une police depuis un service de polices en ligne gratuit (par exemple Google Fonts : https://fonts.google.com) via un `<link>` dans le `<head>`, et applique-la à ton site.

---

## Livrable

- [ ] Le fichier CSS est lié et fonctionne
- [ ] J'utilise des variables CSS dans `:root`
- [ ] Le texte a une police, une couleur et une hauteur de ligne lisibles
- [ ] L'en-tête (fond coloré, titre blanc) et la navigation sont stylisés
- [ ] Les liens du menu ont un effet au survol (`:hover`)
- [ ] Mes cartes de projets utilisent une classe commune (`card`)

Prochain jour : [Jour 04](./jour-04.md), pour maîtriser les espacements avec le box model et organiser la page avec Flexbox.
