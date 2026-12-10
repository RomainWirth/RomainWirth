# Corrigés du chapitre 03 : liens et images

Ce fichier contient les solutions des exercices du [chapitre 03](../03-liens-et-images.md). Essaie d'abord de les résoudre sans le consulter.

---

## Exercice 1 : relier deux pages

Dans `index.html` :

```html
<a href="contact.html">Contact</a>
```

Dans `contact.html` :

```html
<a href="index.html">Retour à l'accueil</a>
```

Les deux fichiers sont dans le même dossier : le chemin est simplement le nom du fichier.

---

## Exercice 2 : une ancre interne

```html
<p>
  <a href="#ingredients">Ingrédients</a>
  <a href="#preparation">Préparation</a>
</p>

<h3 id="ingredients">Ingrédients</h3>
...
<h3 id="preparation">Préparation</h3>
```

La valeur de `href` (après le `#`) doit être identique à celle de l'attribut `id`, sans faute de casse ni d'accent.

---

## Exercice 3 : écrire les chemins

- (a) depuis `index.html` : `src="images/logo.svg"`
- (b) depuis `pages/about.html` : `src="../images/logo.svg"` (on remonte d'un niveau, puis on descend dans `images/`)
- (c) depuis `pages/about.html` vers `contact.html` : `href="../contact.html"`

---

## Exercice 4 : choisir les textes alternatifs

- (a) `alt="Une pile de crêpes dorées servie avec du sucre"` : l'image apporte une information, on la décrit.
- (b) `alt=""` : l'image est décorative. Un `alt` vide dit au lecteur d'écran de l'ignorer. L'attribut doit rester présent.
- (c) `alt="Retour à l'accueil"` : l'image est un lien, le texte alternatif décrit l'action et non l'image.

---

## Exercice 5 : réparer une image cassée

Problèmes dans `<img src="Images/Tarte aux pommes.JPG">`, alors que le fichier s'appelle `images/tarte-aux-pommes.jpg` :

1. Les majuscules et minuscules ne correspondent pas : `Images/`, `Tarte` et `.JPG` au lieu de `images/`, `tarte` et `.jpg`. Sur un serveur, `Images/` et `images/` sont deux dossiers différents, de même que `.JPG` et `.jpg`.
2. Le nom écrit contient des espaces, alors que le vrai nom utilise des tirets. Les espaces sont à éviter dans les noms de fichiers, car ils compliquent les chemins : on utilise des tirets.
3. Il manque l'attribut `alt`. Ce défaut n'empêche pas l'image de s'afficher, mais il la rend inaccessible aux personnes qui ne la voient pas.

Version corrigée :

```html
<img src="images/tarte-aux-pommes.jpg" alt="Une tarte aux pommes dorée, coupée en parts">
```

---

## Réponses aux questions d'auto-évaluation

1. Le lien mène à l'élément de la même page dont l'`id` est `faq`. Il faut que cet élément existe, avec `id="faq"`, et que l'orthographe soit identique.
2. Parce que le texte ne dit rien sur la destination. Un lecteur d'écran qui liste les liens de la page ne peut pas distinguer deux « cliquez ici ».
3. Remonter d'un niveau, vers le dossier parent du fichier courant.
4. Quand l'image est purement décorative et n'apporte aucune information : le lecteur d'écran l'ignore alors.
5. SVG, car il reste net à toutes les tailles.
