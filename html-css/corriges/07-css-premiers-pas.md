# Corrigés du chapitre 07 : CSS, premiers pas

Ce fichier contient les solutions des exercices du [chapitre 07](../07-css-premiers-pas.md). Essaie d'abord de les résoudre sans le consulter.

---

## Exercice 1 : réutiliser une feuille de style

`contact.html`, dans le même dossier que `index.html` :

```html
<!DOCTYPE html>
<html lang="fr">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Contact</title>
    <link rel="stylesheet" href="css/style.css">
  </head>
  <body>
    <h1>Contact</h1>
    <p>Écris-moi pour proposer une recette.</p>
  </body>
</html>
```

Le chemin `css/style.css` est le même que pour `index.html`, car les deux pages sont dans le même dossier. Si `contact.html` était dans un sous-dossier, il faudrait remonter d'un niveau avec `../css/style.css`.

---

## Exercice 2 : viser seulement la navigation

```css
nav a {
  color: #991b1b;
}
```

Le sélecteur descendant `nav a` ne touche que les liens situés dans le `<nav>`. Écrire `a { ... }` aurait aussi coloré le lien « Retour aux crêpes ».

---

## Exercice 3 : écrire une couleur de trois façons

```css
color: lime;
color: #00ff00;
color: rgb(0, 255, 0);
```

Le nom CSS du vert pur (`#00ff00`) est `lime`. Le nom `green` désigne un vert plus sombre (`#008000`), ce n'est donc pas la même couleur.

---

## Exercice 4 : choisir une unité

```css
h1 {
  font-size: 2rem;
}
```

Avec une taille de texte de page de 16 px, `2rem` vaut 32 px, soit deux fois le texte courant. Écrire `32px` donnerait le même résultat à l'écran, mais ne suivrait plus le réglage de taille de texte du navigateur.

---

## Exercice 5 : factoriser avec une variable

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
  border-left: 4px solid var(--color-primary);
}
```

La valeur `#2563eb` n'apparaît plus qu'une fois. Pour changer la couleur partout, il suffit de modifier la ligne dans `:root`. Une variable peut se lire dans n'importe quelle valeur, y compris à l'intérieur d'une déclaration abrégée comme `border-left`.

---

## Réponses aux questions d'auto-évaluation

1. `p` est un sélecteur de balise : il cible tous les paragraphes. `.note` est un sélecteur de classe : il cible seulement les éléments qui portent `class="note"`, quelle que soit leur balise.
2. Il cible les éléments `a` situés à l'intérieur d'un élément `nav`, à n'importe quel niveau.
3. Parce que `rem` suit la taille de texte choisie dans le navigateur : une personne qui a agrandi son texte voit tout s'agrandir en proportion. Les `px` sont fixes.
4. Avec `var(--color-primary)`, par exemple `color: var(--color-primary);`.
5. Deux vérifications parmi : le chemin du `href` est correct (pas de 404 dans l'onglet Réseau), la balise `<link>` est bien dans le `<head>`, le fichier est enregistré, la page est rechargée, une accolade ou un point-virgule n'est pas oublié.
