# 07. CSS : premiers pas

Durée estimée : 45 minutes
Prérequis : chapitres 01 à 04 (une page HTML avec des classes et des identifiants)

## Objectifs

À la fin de ce chapitre, tu sais :

- lier une feuille de style à une page et vérifier qu'elle est bien chargée ;
- écrire une règle CSS (sélecteur, propriété, valeur) ;
- choisir entre un sélecteur de balise, de classe, d'identifiant et descendant ;
- écrire une couleur de trois façons différentes ;
- choisir une unité de taille adaptée ;
- définir et utiliser une variable CSS.

---

## 1. Le point de départ

Une page HTML sans CSS est lisible mais brute : le navigateur applique ses propres styles par défaut (texte noir sur fond blanc, titres en gras, liens bleus soulignés). Le CSS (Cascading Style Sheets) permet de changer cette apparence sans toucher à la structure.

Pour ce chapitre, crée un dossier `recipes/` avec un fichier `index.html` contenant cette page. Tu la modifieras uniquement avec le CSS.

```html
<!DOCTYPE html>
<html lang="fr">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Recettes simples</title>
  </head>
  <body>
    <header class="site-header">
      <h1>Recettes simples</h1>
      <nav>
        <a href="#pancakes">Crêpes</a>
        <a href="#notes">Notes</a>
      </nav>
    </header>

    <main>
      <article id="pancakes">
        <h2>Crêpes</h2>
        <p>Une pâte souple, prête en dix minutes.</p>
        <ul>
          <li>250 g de farine</li>
          <li>3 œufs</li>
          <li>50 cl de lait</li>
        </ul>
        <p class="note">Laisse reposer la pâte une heure.</p>
      </article>

      <article id="notes">
        <h2>Notes</h2>
        <p class="note">Une pincée de sel suffit.</p>
        <p><a href="#pancakes">Retour aux crêpes</a></p>
      </article>
    </main>
  </body>
</html>
```

Ouvre la page dans le navigateur pour voir son aspect de départ.

---

## 2. Lier la feuille de style

Crée un dossier `css/` et, dedans, un fichier `style.css`. Dans le `<head>` de `index.html`, ajoute :

```html
<link rel="stylesheet" href="css/style.css">
```

- `rel="stylesheet"` indique la nature du fichier lié ;
- `href` donne son chemin, relatif au fichier HTML (voir le chapitre 03 sur les chemins).

Teste tout de suite, avec une première règle dans `style.css` :

```css
body {
  background-color: #f5f5f0;
}
```

Enregistre et recharge la page : le fond doit changer. Si rien ne bouge, ouvre les outils de développement (touche `F12`), onglet Réseau, recharge la page et cherche `style.css`. Un code 200 signifie que le fichier est trouvé. Un code 404 signifie que le chemin est faux.

Référence : [élément `<link>`](https://developer.mozilla.org/fr/docs/Web/HTML/Element/link) et [Commencer avec le CSS](https://developer.mozilla.org/fr/docs/Learn_web_development/Core/Styling_basics/Getting_started).

---

## 3. Écrire une règle

Une feuille de style est une suite de règles. Chaque règle a la même forme :

```css
h1 {
  color: #2563eb;
  font-size: 2rem;
}
```

- `h1` est le sélecteur : il dit quels éléments sont concernés ;
- les accolades `{ }` entourent les déclarations ;
- `color` et `font-size` sont des propriétés ;
- `#2563eb` et `2rem` sont les valeurs ;
- chaque déclaration se termine par un point-virgule.

Ajoute cette règle et observe le titre de la page. Pour écrire un commentaire, utilise `/* ... */` : le navigateur l'ignore.

---

## 4. Cibler des éléments : les sélecteurs

Les sélecteurs sont le cœur du CSS. Ajoute ces règles une par une et observe, après chacune, quels éléments changent.

### Par balise

```css
p {
  color: #444444;
}
```

Tous les paragraphes de la page changent, y compris ceux qui ont la classe `note`.

### Par classe

```css
.note {
  font-style: italic;
}
```

Seuls les éléments qui portent `class="note"` sont concernés (ici, deux paragraphes). Le point devant le nom signale une classe. Une même classe peut être utilisée sur autant d'éléments que tu veux.

### Par identifiant

```css
#notes {
  background-color: #fff8e1;
}
```

Seul l'élément `id="notes"` est concerné. Le dièse signale un identifiant, unique dans la page. Dans la pratique, on stylise surtout avec des classes : les identifiants servent plutôt aux ancres de navigation.

### Descendant

```css
nav a {
  color: #2563eb;
  text-decoration: none;
}
```

Les deux sélecteurs séparés par une espace se lisent « les `a` situés à l'intérieur d'un `nav` ». Le lien « Retour aux crêpes », qui est dans le `main`, ne change pas.

### Plusieurs sélecteurs à la fois

```css
h1,
h2 {
  font-family: Georgia, serif;
}
```

La virgule sépare des sélecteurs qui reçoivent les mêmes déclarations.

| Sélecteur | Cible | Exemple |
|---|---|---|
| balise | tous les éléments de ce type | `p` |
| `.classe` | les éléments qui ont cette classe | `.note` |
| `#id` | l'élément qui a cet identifiant | `#notes` |
| `a b` | les `b` à l'intérieur d'un `a` | `nav a` |
| `a, b` | les `a` et les `b` | `h1, h2` |

Références : [vue d'ensemble des sélecteurs](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_selectors) (en anglais), [sélecteurs de type](https://developer.mozilla.org/fr/docs/Web/CSS/Type_selectors), [sélecteurs de classe](https://developer.mozilla.org/en-US/docs/Web/CSS/Class_selectors) (en anglais), [sélecteurs d'ID](https://developer.mozilla.org/fr/docs/Web/CSS/ID_selectors), [sélecteur descendant](https://developer.mozilla.org/fr/docs/Web/CSS/Descendant_combinator).

---

## 5. Couleurs

Deux propriétés reviennent tout le temps : `color` (la couleur du texte) et `background-color` (la couleur de fond).

```css
.note {
  color: #92400e;
  background-color: #fef3c7;
}
```

Une couleur s'écrit de plusieurs façons :

```css
color: red;                  /* un nom de couleur */
color: #ff0000;              /* hexadécimal : rouge, vert, bleu */
color: rgb(255, 0, 0);       /* rouge, vert, bleu de 0 à 255 */
```

Ces trois lignes donnent le même rouge. Il existe aussi `hsl()`, que tu pourras découvrir dans la documentation.

> Remarque : le choix d'un texte et d'un fond doit laisser un contraste suffisant pour rester lisible. Le chapitre 13 explique comment le mesurer.

Références : [propriété `color`](https://developer.mozilla.org/fr/docs/Web/CSS/color), [propriété `background-color`](https://developer.mozilla.org/fr/docs/Web/CSS/background-color), [type `<color>`](https://developer.mozilla.org/fr/docs/Web/CSS/color_value).

---

## 6. Unités de taille

| Unité | Signification | Usage courant |
|---|---|---|
| `px` | pixel, taille fixe | bordures fines, petits détails |
| `rem` | multiple de la taille de texte de la page (celle de `<html>`) | tailles de texte, espacements |
| `em` | multiple de la taille de texte de l'élément | ajustements locaux |
| `%` | pourcentage de la valeur du parent | largeurs |

Par défaut, la taille de texte de la page est de 16 px, donc `1rem` vaut 16 px et `2rem` vaut 32 px. L'avantage de `rem` sur `px` : si une personne règle une taille de texte plus grande dans son navigateur, tout ce qui est en `rem` s'agrandit avec elle.

```css
h1 {
  font-size: 2rem;
}
```

Référence : [type `<length>`](https://developer.mozilla.org/fr/docs/Web/CSS/length).

---

## 7. Mettre le texte en forme

```css
body {
  font-family: system-ui, Arial, sans-serif;
  line-height: 1.6;
  color: #333333;
}

h2 {
  font-size: 1.5rem;
}
```

- `font-family` reçoit une liste de polices : le navigateur prend la première disponible. On termine toujours par une famille générique (`sans-serif`, `serif`...). `system-ui` correspond à la police de l'interface du système.
- `line-height` règle la hauteur de ligne. Sans unité, la valeur est un multiple de la taille du texte : `1.6` est un bon point de départ pour la lisibilité.
- `font-size` règle la taille du texte (voir les unités ci-dessus).

Références : [`font-family`](https://developer.mozilla.org/fr/docs/Web/CSS/font-family), [`font-size`](https://developer.mozilla.org/fr/docs/Web/CSS/font-size), [`line-height`](https://developer.mozilla.org/fr/docs/Web/CSS/line-height).

---

## 8. Variables CSS

Quand une même valeur revient plusieurs fois (une couleur de marque, par exemple), on la définit une fois et on la réutilise. Les variables CSS se déclarent dans `:root`, qui désigne la racine du document (la balise `<html>`) :

```css
:root {
  --color-primary: #2563eb;
  --color-text: #333333;
}

body {
  color: var(--color-text);
}

h1 {
  color: var(--color-primary);
}

nav a {
  color: var(--color-primary);
}
```

- un nom de variable commence par deux tirets ;
- `var(--nom)` lit la valeur de la variable ;
- pour changer la couleur du site, il suffit de modifier une ligne dans `:root`.

> Remarque : on préfixe les noms par leur rôle (`--color-`, plus tard `--space-`...) pour s'y retrouver quand la feuille de style grandit.

Références : [utiliser des propriétés personnalisées CSS](https://developer.mozilla.org/fr/docs/Web/CSS/Using_CSS_custom_properties) et [pseudo-classe `:root`](https://developer.mozilla.org/fr/docs/Web/CSS/:root).

---

## À toi de jouer

Utilise la page `recipes/` de ce chapitre. Les critères de réussite te permettent de te corriger toi-même. Les solutions sont dans le fichier [corrigés du chapitre 07](./corriges/07-css-premiers-pas.md) : essaie d'abord sans.

### Exercice 1 : réutiliser une feuille de style

Crée une seconde page `contact.html` dans le même dossier, avec un `<h1>` et un paragraphe. Applique-lui la feuille de style existante.

Critère : les deux pages ont le même fond.

### Exercice 2 : viser seulement la navigation

Colore en rouge foncé (`#991b1b`) les liens de la navigation, sans changer le lien « Retour aux crêpes ».

Critère : seuls les deux liens du `<nav>` changent de couleur.

### Exercice 3 : écrire une couleur de trois façons

Écris trois déclarations équivalentes pour un vert pur : par son nom, en hexadécimal et avec `rgb()`.

Critère : les trois lignes donnent exactement la même couleur à l'écran.

### Exercice 4 : choisir une unité

Le texte courant fait 16 px. Donne au `<h1>` une taille deux fois plus grande, avec une unité qui suit le réglage de texte du navigateur.

Critère : la valeur est exprimée en `rem`, et le titre est visiblement deux fois plus grand que le texte.

### Exercice 5 : factoriser avec une variable

Ce code répète la même couleur trois fois :

```css
h1 {
  color: #2563eb;
}

a {
  color: #2563eb;
}

.note {
  border-left: 4px solid #2563eb;
}
```

Réécris-le avec une variable `--color-primary`, puis change la couleur à un seul endroit.

Critère : la couleur n'apparaît qu'une fois dans le fichier, et les trois éléments changent ensemble.

---

## Erreurs fréquentes

| Symptôme | Cause probable | Vérification |
|---|---|---|
| Aucun style ne s'applique | chemin du `href` faux ou balise `<link>` absente | onglet Réseau des outils de développement : 404 sur `style.css` |
| Une déclaration est ignorée | point-virgule oublié sur la ligne précédente, ou faute dans le nom de la propriété | l'inspecteur barre ou n'affiche pas la déclaration |
| La règle ne touche rien | `.` oublié pour une classe, ou `#` pour un identifiant | relis le sélecteur et la valeur de l'attribut dans le HTML |
| Toute la suite du fichier est ignorée | accolade `}` oubliée | cherche la dernière règle qui fonctionne et relis la suivante |
| Une taille n'a aucun effet | unité oubliée (`font-size: 2` au lieu de `2rem`) | une longueur non nulle exige une unité (`line-height` accepte un nombre seul) |

---

## Pratiquer en jouant

CSS Diner est un jeu gratuit, en anglais, où tu écris des sélecteurs pour désigner les bons éléments d'une table de restaurant. Il s'adresse exactement à ce chapitre : [flukeout.github.io](https://flukeout.github.io/). Les premiers niveaux (balise, classe, identifiant, descendant) suffisent pour consolider les notions de ce chapitre.

---

## Récapitulatif et auto-évaluation

À retenir :

- une règle CSS associe un sélecteur à des déclarations (propriété et valeur) ;
- on lie la feuille de style avec `<link rel="stylesheet" href="...">` dans le `<head>` ;
- on cible par balise, par classe (`.`), par identifiant (`#`), ou avec un sélecteur descendant ;
- une couleur s'écrit avec un nom, en hexadécimal ou avec `rgb()` ;
- `rem` est l'unité de référence pour les tailles de texte ;
- une variable se déclare dans `:root` et se lit avec `var()`.

Questions pour t'auto-évaluer (réponses dans le fichier de corrigés) :

1. Quelle différence y a-t-il entre `p` et `.note` comme sélecteurs ?
2. Que cible exactement `nav a` ?
3. Pourquoi préfère-t-on `rem` à `px` pour la taille du texte ?
4. Comment lit-on la variable `--color-primary` dans une règle ?
5. Ta feuille de style ne s'applique pas : cite deux vérifications.

---

## Dans les kits

Ces notions sont appliquées au projet Ma Vitrine dans le [kit 5 jours](./kit-apprenants/html-css-5j/jour-03.md) (jour 3) et dans le [kit 3 jours](./kit-apprenants/html-css-3j/jour-02.md) (jour 2).

Chapitre suivant : 08, la cascade et l'héritage (pourquoi une règle l'emporte sur une autre).
