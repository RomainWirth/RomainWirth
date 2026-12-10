# 04. Structurer une page

Durée estimée : 50 minutes
Prérequis : chapitres 01 à 03

## Objectifs

À la fin de ce chapitre, tu sais :

- découper une page avec les balises sémantiques (`header`, `nav`, `main`, `section`, `article`, `aside`, `footer`) ;
- utiliser `div` et `span` quand aucune balise sémantique ne convient ;
- distinguer `id` et `class`, et savoir quand utiliser chacun ;
- distinguer les éléments de type bloc et les éléments en ligne.

---

## 1. Le point de départ

Jusqu'ici, ta page est une suite de titres, de paragraphes et de listes. Pour y ajouter du style et de la mise en page, il faut la découper en zones : un en-tête, une navigation, un contenu principal, un pied de page. Le HTML propose des balises qui disent le rôle de chaque zone. On parle de balises sémantiques.

Tu pourrais découper toute la page avec des `<div>`. Une `<div>` est un élément générique : c'est une simple boîte qui regroupe d'autres éléments, mais elle ne dit rien de ce qu'elle contient (tu la verras en détail dans la section 3). Si toute la page est faite de `<div>`, rien n'indique quelle zone est l'en-tête, la navigation ou le contenu principal.

Les balises sémantiques disent le rôle de chaque zone : elles permettent aux lecteurs d'écran de se déplacer d'une zone à l'autre, aident les moteurs de recherche, et rendent ton code lisible.

Référence : [Sémantique](https://developer.mozilla.org/fr/docs/Glossary/Semantics) (glossaire MDN).

---

## 2. Les balises sémantiques

Le HTML propose des balises qui disent le rôle de chaque zone d'une page :

| Balise | Rôle |
|---|---|
| `<header>` | en-tête de la page (titre du site, logo, navigation) |
| `<nav>` | bloc de liens de navigation principaux |
| `<main>` | contenu principal de la page, un seul par page |
| `<section>` | partie thématique du contenu, qui a normalement son propre titre |
| `<article>` | contenu autonome, qui garde son sens s'il est isolé (une recette, un article, une carte de projet) |
| `<aside>` | contenu secondaire, lié au contenu principal sans en faire partie |
| `<footer>` | pied de page (mentions, contact) |

Voici une page de recettes découpée avec ces balises :

```html
<body>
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

    <aside>
      <h2>Astuce</h2>
      <p>Une pincée de sel relève le goût.</p>
    </aside>
  </main>

  <footer>
    <p>© 2026 Mes recettes préférées</p>
  </footer>
</body>
```

> Remarque : `header` et `footer` peuvent aussi se trouver à l'intérieur d'un `article` ou d'une `section`, pour son propre en-tête ou son propre pied. Ils ne servent donc pas seulement pour la page entière.

Références : [éléments `<header>`](https://developer.mozilla.org/fr/docs/Web/HTML/Element/header), [`<nav>`](https://developer.mozilla.org/fr/docs/Web/HTML/Element/nav), [`<main>`](https://developer.mozilla.org/fr/docs/Web/HTML/Element/main), [`<section>`](https://developer.mozilla.org/fr/docs/Web/HTML/Element/section), [`<article>`](https://developer.mozilla.org/fr/docs/Web/HTML/Element/article), [`<aside>`](https://developer.mozilla.org/fr/docs/Web/HTML/Element/aside), [`<footer>`](https://developer.mozilla.org/fr/docs/Web/HTML/Element/footer).

---

## 3. `div` et `span`

Quand aucune balise sémantique ne convient, on utilise les deux éléments génériques :

- `<div>` est un conteneur générique de type bloc ;
- `<span>` est un conteneur générique en ligne.

Ils n'ont aucun sens par eux-mêmes. Ils servent surtout à regrouper des éléments pour leur appliquer un style ou une mise en page.

```html
<div class="gallery">
  <article class="card">...</article>
  <article class="card">...</article>
</div>

<p>Prix : <span class="price">4,50 €</span></p>
```

Règle pratique : prends d'abord une balise sémantique. Si aucune ne décrit ce que tu regroupes, prends une `div` (ou un `span` au milieu d'un texte).

Références : [élément `<div>`](https://developer.mozilla.org/fr/docs/Web/HTML/Element/div) et [élément `<span>`](https://developer.mozilla.org/fr/docs/Web/HTML/Element/span).

---

## 4. `id` et `class`

Deux attributs permettent d'identifier des éléments, par exemple pour les styliser :

| Attribut | Unicité | Usage |
|---|---|---|
| `id` | unique dans la page | cible précise : ancre de navigation (`#pancakes`), script |
| `class` | réutilisable sur autant d'éléments que voulu | regrouper des éléments pour les styliser ensemble |

```html
<article id="pancakes" class="card">...</article>
<article id="waffles" class="card featured">...</article>
```

- Un élément peut avoir plusieurs classes, séparées par des espaces (`class="card featured"`).
- Choisis des noms clairs, qui décrivent le rôle et non l'apparence : `card` plutôt que `blue-box`. Par convention dans ce cours, les noms sont en anglais, en minuscules, avec des tirets (`site-header`).

Référence : [attribut universel `class`](https://developer.mozilla.org/fr/docs/Web/HTML/Global_attributes/class).

---

## 5. Éléments de type bloc et en ligne

Chaque élément HTML s'affiche par défaut selon l'une de ces deux familles. Elles décrivent la façon dont un élément se place par rapport à ceux qui l'entourent :

- un élément de type **bloc** commence toujours sur une nouvelle ligne et occupe toute la largeur disponible de son parent. Les blocs s'empilent donc les uns sous les autres. Ils servent à structurer la page : titres, paragraphes, listes, zones ;
- un élément **en ligne** s'insère dans le texte, à la suite des autres éléments, et ne prend que la place de son contenu. Quand la ligne est pleine, il passe à la suivante. Ces éléments servent à marquer un morceau de texte à l'intérieur d'un bloc : un mot important, un lien, une image dans une phrase.

| Famille | Comportement | Exemples |
|---|---|---|
| bloc | commence sur une nouvelle ligne et occupe toute la largeur disponible | `h1`, `p`, `div`, `ul`, `li`, `header`, `section`, `article` |
| en ligne | s'insère dans le texte et ne prend que la place de son contenu | `a`, `strong`, `em`, `span`, `img` |

```html
<p>Voici un mot <strong>important</strong> dans une phrase.</p>
<p>Voici un second paragraphe.</p>

<nav>
  <a href="index.html">Accueil</a>
  <a href="contact.html">Contact</a>
</nav>
```

Tu obtiens deux paragraphes, l'un sous l'autre. Dans le premier, le mot « important » reste dans la ligne de texte : `<p>` est un bloc, `<strong>` est un élément en ligne. En dessous, les deux liens s'affichent côte à côte sur la même ligne, bien qu'ils soient écrits sur deux lignes dans le code : `<a>` est un élément en ligne, donc il ne force pas de retour à la ligne. Le retour à la ligne écrit entre les deux balises dans le code est, en général, transformé par le navigateur en un simple espace : c'est ce qui sépare les deux liens à l'écran.

Cette distinction détermine comment les éléments se placent les uns par rapport aux autres : c'est la base de la mise en page. Elle t'aide aussi à choisir : un bloc pour structurer, un élément en ligne pour marquer un morceau de texte.

Ce comportement n'est pas figé : c'est le CSS qui le décide, et la propriété `display` permet de le modifier (chapitres 09 et 10).

Essaie : dans le `<body>`, place l'un après l'autre un `<span>` et une `<div>` contenant chacun un texte, puis inspecte-les avec les outils de développement (chapitre 01). La `div` prend toute la ligne, le `span` s'arrête à la fin de son texte.

Références : [le modèle de boîte](https://developer.mozilla.org/fr/docs/Learn_web_development/Core/Styling_basics/Box_model) (qui présente les boîtes de type bloc et en ligne), [propriété `display`](https://developer.mozilla.org/fr/docs/Web/CSS/display), et le glossaire MDN (en anglais) : [block-level content](https://developer.mozilla.org/en-US/docs/Glossary/Block-level_content), [inline-level content](https://developer.mozilla.org/en-US/docs/Glossary/Inline-level_content), et [la gestion des espaces et retours à la ligne](https://developer.mozilla.org/en-US/docs/Web/API/Document_Object_Model/Whitespace) (en anglais).

---

## À toi de jouer

Les solutions sont dans le fichier [corrigés du chapitre 04](./corriges/04-structurer-une-page.md) : essaie d'abord sans.

### Exercice 1 : structurer ta page de recettes

Reprends `recipes/index.html` et organise-la avec `header` (le `h1` et une navigation), `main` (au moins deux `article`, chacun avec un `id`) et `footer`.

Critère : un seul `main`, un seul `h1`, chaque `article` a un titre `h2`, la navigation contient les liens vers `index.html` et `contact.html`.

### Exercice 2 : choisir l'élément

Pour chaque contenu, donne l'élément le plus adapté parmi `header`, `nav`, `article`, `aside`, `footer`, `div`, `span` : (a) un menu avec trois liens, (b) une recette complète qui pourrait être publiée seule, (c) une astuce en marge de la recette, (d) un mot en rouge au milieu d'une phrase, (e) un conteneur qui regroupe trois blocs de contenu pour la mise en page.

Critère : cinq réponses, dont la justification pour (d) et (e).

### Exercice 3 : bloc ou en ligne ?

Classe ces éléments en bloc ou en ligne : `p`, `a`, `ul`, `em`, `img`, `section`, `span`, `h2`.

Critère : huit éléments classés correctement.

### Exercice 4 : nettoyer un code en soupe de div

Réécris ce code avec les balises sémantiques adaptées.

```html
<div class="top">
  <div class="title">Mes recettes préférées</div>
  <div class="menu">
    <a href="index.html">Accueil</a>
    <a href="contact.html">Contact</a>
  </div>
</div>
<div class="content">
  <div class="recipe">
    <div class="recipe-title">Crêpes</div>
    <div>Une pâte souple.</div>
  </div>
</div>
<div class="bottom">© 2026 Mes recettes préférées</div>
```

Critère : le résultat utilise `header`, `nav`, `main`, `article`, `footer`, un vrai titre `h1` et un vrai titre `h2`.

---

## Erreurs fréquentes

| Symptôme | Cause probable | Vérification |
|---|---|---|
| Le lien d'ancre n'amène pas à la bonne section | deux éléments ont le même `id` | un `id` doit être unique dans la page |
| Une classe ne s'applique pas | faute dans le nom ou classe écrite avec une majuscule différente | compare l'attribut et le sélecteur CSS, la casse compte |
| Tout est dans des `div` | habitude de tout regrouper | cherche d'abord un élément sémantique adapté |
| Plusieurs `<main>` | un `main` par bloc de contenu | n'en garde qu'un, utilise `section` ou `article` pour le reste |

---

## Récapitulatif et auto-évaluation

À retenir :

- les balises sémantiques disent le rôle des zones de la page : `header`, `nav`, `main`, `section`, `article`, `aside`, `footer` ;
- `div` et `span` sont des conteneurs génériques, à utiliser quand aucune balise sémantique ne convient ;
- `id` est unique, `class` est réutilisable et peut être multiple ;
- les éléments de type bloc prennent toute la largeur, les éléments en ligne s'insèrent dans le texte.

Questions pour t'auto-évaluer (réponses dans le fichier de corrigés) :

1. Pourquoi préfère-t-on `<nav>` à `<div class="menu">` ?
2. Quelle différence entre `section` et `article` ?
3. Quand utilise-t-on une `div` ?
4. Quelle différence entre `id` et `class` ?
5. Un `<span>` se comporte-t-il comme un bloc ou comme un élément en ligne ?

---

## Dans les kits

Ces notions sont appliquées au projet Ma Vitrine dans le [kit 5 jours](./kit-apprenants/html-css-5j/jour-02.md) (jour 2) et dans le [kit 3 jours](./kit-apprenants/html-css-3j/jour-01.md) (jour 1).

Chapitre suivant : 05, les formulaires.
