# Corrigés du chapitre 04 : structurer une page

Ce fichier contient les solutions des exercices du [chapitre 04](../04-structurer-une-page.md). Essaie d'abord de les résoudre sans le consulter.

---

## Exercice 1 : structurer ta page de recettes

Exemple de solution (le contenu du `<body>`) :

```html
<header>
  <h1>Mes recettes préférées</h1>
  <nav>
    <a href="index.html">Accueil</a>
    <a href="contact.html">Contact</a>
  </nav>
</header>

<main>
  <article id="pancakes">
    <h2>Crêpes</h2>
    <p>Une pâte souple, prête en dix minutes.</p>
  </article>

  <article id="waffles">
    <h2>Gaufres</h2>
    <p>Croustillantes dehors, moelleuses dedans.</p>
  </article>
</main>

<footer>
  <p>© 2026 Mes recettes préférées</p>
</footer>
```

---

## Exercice 2 : choisir l'élément

- (a) `nav` : c'est un bloc de liens de navigation.
- (b) `article` : la recette garde son sens si on l'isole.
- (c) `aside` : c'est un contenu secondaire, lié à la recette sans en faire partie.
- (d) `span` : il n'existe pas de balise sémantique pour « un mot en rouge ». Le `span` permet de lui donner une classe pour le styliser, sans rien changer au sens.
- (e) `div` : regrouper trois blocs de contenu pour la mise en page n'a pas de sens propre, aucune balise sémantique ne s'applique.

---

## Exercice 3 : bloc ou en ligne ?

- Bloc : `p`, `ul`, `section`, `h2`.
- En ligne : `a`, `em`, `img`, `span`.

---

## Exercice 4 : nettoyer un code en soupe de div

```html
<header>
  <h1>Mes recettes préférées</h1>
  <nav>
    <a href="index.html">Accueil</a>
    <a href="contact.html">Contact</a>
  </nav>
</header>
<main>
  <article class="recipe">
    <h2>Crêpes</h2>
    <p>Une pâte souple.</p>
  </article>
</main>
<footer>
  <p>© 2026 Mes recettes préférées</p>
</footer>
```

Les classes `top`, `title`, `menu`, `content`, `recipe-title` et `bottom` ne sont plus nécessaires : les balises disent déjà le rôle. On garde une classe `recipe` seulement si on veut cibler les recettes en CSS.

---

## Réponses aux questions d'auto-évaluation

1. Parce que `<nav>` dit le rôle du bloc : un lecteur d'écran peut annoncer et rejoindre la navigation directement. Une `div` n'apporte aucune information.
2. Une `section` est une partie thématique d'un ensemble, avec son titre. Un `article` est un contenu autonome, qui garde son sens s'il est isolé.
3. Quand aucune balise sémantique ne convient, en particulier pour regrouper des éléments pour la mise en page ou le style.
4. Un `id` est unique dans la page (ancre, cible précise). Une `class` se réutilise sur autant d'éléments que l'on veut, et un élément peut en avoir plusieurs.
5. Comme un élément en ligne : il s'insère dans le texte et ne prend que la place de son contenu.
