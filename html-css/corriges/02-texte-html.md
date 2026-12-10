# Corrigés du chapitre 02 : le texte en HTML

Ce fichier contient les solutions des exercices du [chapitre 02](../02-texte-html.md). Essaie d'abord de les résoudre sans le consulter.

---

## Exercice 1 : écrire une recette

Exemple de solution (le contenu du `<body>`) :

```html
<h1>Mes recettes préférées</h1>

<h2>Crêpes</h2>

<h3>Ingrédients</h3>
<ul>
  <li>250 g de farine</li>
  <li>3 œufs</li>
  <li>50 cl de lait</li>
</ul>

<h3>Préparation</h3>
<ol>
  <li>Mélanger la farine et les œufs.</li>
  <li>Ajouter le lait petit à petit.</li>
  <li>Laisser reposer la pâte.</li>
</ol>

<p>Laisse reposer <strong>au moins une heure</strong>.</p>
```

La liste des ingrédients n'a pas d'ordre : `<ul>`. Les étapes se suivent : `<ol>`.

---

## Exercice 2 : choisir la bonne balise

- (a) `ol` : les étapes se font dans l'ordre, la numérotation a un sens.
- (b) `em` : c'est une emphase, un mot que l'on appuie.
- (c) `strong` : l'avertissement est essentiel, donc d'importance forte.
- (d) `ul` : une liste de courses n'a pas d'ordre imposé.

`br` ne convient à aucun de ces cas : il sert à forcer un retour à la ligne dans un contenu comme une adresse.

---

## Exercice 3 : corriger la structure

Les trois problèmes :

1. Le `<h4>` suit directement un `<h1>` : il saute deux niveaux. Il faut un `<h2>`.
2. Le `<p>Sucre</p>` est placé dans le `<ul>` : seuls des `<li>` doivent être enfants directs d'une liste. Il faut un `<li>Sucre</li>`.
3. Il y a un second `<h1>` : un seul par page en général. Le gâteau devient un `<h2>`.

```html
<h1>Mes desserts</h1>
<h2>Tarte aux pommes</h2>
<ul>
  <li>Pommes</li>
  <li>Sucre</li>
</ul>
<h2>Gâteau au chocolat</h2>
```

---

## Exercice 4 : afficher du code

```html
<p>Utilise &lt;h1&gt; &amp; &lt;p&gt; pour structurer.</p>
```

`&lt;` et `&gt;` remplacent `<` et `>`, `&amp;` remplace `&`.

---

## Réponses aux questions d'auto-évaluation

1. Parce qu'un titre donne la structure du contenu : les lecteurs d'écran et les moteurs de recherche s'appuient dessus. La taille du texte se règle avec le CSS.
2. `<strong>` marque une importance forte (un avertissement, une information essentielle). `<em>` marque une emphase, un mot que l'on appuie. Par défaut, le premier s'affiche en gras, le second en italique.
3. Quand l'ordre des entrées compte, par exemple des étapes numérotées.
4. Parce que le navigateur condense les espaces et les retours à la ligne en un seul espace. Pour séparer des blocs, on utilise des paragraphes ou le CSS.
5. Avec l'entité `&lt;`.
