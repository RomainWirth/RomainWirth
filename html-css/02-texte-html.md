# 02. Le texte en HTML

Durée estimée : 45 minutes
Prérequis : chapitre 01 (une page HTML qui s'ouvre dans le navigateur)

## Objectifs

À la fin de ce chapitre, tu sais :

- structurer un texte avec des titres de niveaux différents ;
- écrire des paragraphes et savoir quand utiliser un retour à la ligne ;
- mettre un mot en valeur avec `strong` et `em` en comprenant la différence ;
- écrire des listes à puces, numérotées et imbriquées ;
- afficher des caractères spéciaux comme `<` et `&`.

---

## 1. Le point de départ

Dans le chapitre 01, ta page ne contenait qu'un titre, « Hello World! ». Une vraie page a du contenu plus riche : une recette, par exemple, avec un titre, des ingrédients et des étapes. Le HTML ne se contente pas d'afficher du texte : il dit ce que représente chaque morceau de texte (un titre, un paragraphe, un élément de liste). Cette information profite aux lecteurs d'écran, aux moteurs de recherche et au CSS.

À partir de ce chapitre, tu construis la page d'accueil d'un site de recettes. Dans `recipes/index.html`, pars de cette structure :

```html
<!DOCTYPE html>
<html lang="fr">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Recettes</title>
  </head>
  <body>
    <h1>Mes recettes préférées</h1>
    <p>Bienvenue sur mon site de cuisine.</p>
  </body>
</html>
```

Par rapport au chapitre 01, `lang="fr"` remplace `lang="en"` : l'attribut `lang` indique la langue du contenu, qui est maintenant du français. Le titre de l'onglet devient « Recettes ».

Les exemples de ce chapitre se placent dans le `<body>` de cette page : remplace son contenu à mesure que tu avances. Ils ne répètent pas la structure complète.

---

## 2. Les titres

Il existe six niveaux de titres, de `<h1>` (le plus important) à `<h6>` (le moins important). Par défaut, le navigateur les affiche avec une taille décroissante :

```html
<h1>Titre de niveau 1</h1>
<h2>Titre de niveau 2</h2>
<h3>Titre de niveau 3</h3>
<h4>Titre de niveau 4</h4>
<h5>Titre de niveau 5</h5>
<h6>Titre de niveau 6</h6>
```

Tu obtiens six lignes de titre, de plus en plus petites : le `<h1>` est le plus grand, le `<h6>` le plus petit.

Souvent, trois niveaux suffisent. Voici le plan d'une page de recettes :

```html
<h1>Mes recettes préférées</h1>
<!-- première recette -->
<h2>Crêpes</h2>
<h3>Ingrédients</h3>
<h3>Préparation</h3>
<!-- deuxième recette -->
<h2>Gaufres</h2>
```

Tu obtiens cinq titres de tailles différentes, du plus grand (`<h1>`) au plus petit (`<h3>`). Les commentaires n'apparaissent pas dans la page.

Les titres forment le plan de la page, comme la table des matières d'un livre : le `<h1>` donne le sujet de la page, les `<h2>` annoncent ses grandes sections, et chaque `<h3>` annonce une subdivision de la section d'un `<h2>`. Deux règles à respecter :

- un seul `<h1>` par page en général : le titre de la page ;
- ne saute pas de niveau (pas de `<h4>` directement sous un `<h2>`).

> Remarque : n'utilise jamais un titre pour obtenir « du gros texte ». La taille du texte se règle avec le CSS. Un titre sert à structurer.

Référence : [éléments `<h1>` à `<h6>`](https://developer.mozilla.org/fr/docs/Web/HTML/Element/Heading_Elements).

---

## 3. Paragraphes et retours à la ligne

Un paragraphe s'écrit entre deux balises :

- `<p>` ouvre le paragraphe ;
- `</p>` le ferme.

Le navigateur laisse un espace avant et après chaque paragraphe.

Pour forcer un retour à la ligne à l'intérieur d'un paragraphe, on utilise la balise `<br>`. C'est un élément vide : il n'a ni contenu ni balise fermante.

```html
<p>Mélange la farine et les œufs.</p>
<p>Ajoute le lait petit à petit.<br>Remue jusqu'à obtenir une pâte lisse.</p>
```

Tu obtiens deux paragraphes séparés par un espace. Le second est coupé en deux lignes par le `<br>`, sans espace supplémentaire entre elles.

Le navigateur condense les espaces et les retours à la ligne du fichier : taper cinq espaces ou trois lignes vides dans ton code ne change rien à l'affichage. Pour écarter des blocs de texte, on utilise le CSS, pas des `<br>` répétés. Réserve `<br>` aux cas où le retour à la ligne fait partie du contenu (une adresse, un poème).

Référence : [élément `<p>`](https://developer.mozilla.org/fr/docs/Web/HTML/Element/p) et [élément `<br>`](https://developer.mozilla.org/fr/docs/Web/HTML/Element/br).

---

## 4. Mettre en valeur du texte

Deux balises permettent de mettre des mots en valeur dans un texte, chacune avec un sens différent :

- `<strong>` marque une importance forte (affiché en gras par défaut) ;
- `<em>` marque une emphase, comme un mot que l'on appuie à l'oral (affiché en italique par défaut).

```html
<p>Laisse reposer <strong>au moins une heure</strong> : la pâte sera <em>plus souple</em>.</p>
```

Tu obtiens une phrase où « au moins une heure » est en gras et « plus souple » en italique.

Ces balises disent le sens, pas l'apparence. Si tu veux seulement mettre un mot en gras ou en italique pour le style, utilise le CSS (chapitre 07).

Référence : [élément `<strong>`](https://developer.mozilla.org/fr/docs/Web/HTML/Element/strong) et [élément `<em>`](https://developer.mozilla.org/fr/docs/Web/HTML/Element/em).

---

## 5. Les listes

Il existe deux types de liste :

- `<ul>` est une liste non ordonnée (non numérotée), `<ol>` une liste ordonnée (numérotée) ;
- chaque entrée est un `<li>`, directement imbriquée dans le `<ul>` ou le `<ol>`.

```html
<!-- Liste à puces : l'ordre n'a pas d'importance -->
<ul>
  <li>250 g de farine</li>
  <li>3 œufs</li>
  <li>50 cl de lait</li>
</ul>

<!-- Liste numérotée : l'ordre compte -->
<ol>
  <li>Mélanger les ingrédients secs.</li>
  <li>Ajouter le lait.</li>
  <li>Laisser reposer.</li>
</ol>
```

Tu obtiens une liste à puces de trois lignes, puis une liste numérotée de 1 à 3.

On peut imbriquer une liste dans un `<li>` :

```html
<ul>
  <li>Garniture sucrée
    <ul>
      <li>Confiture</li>
      <li>Sucre</li>
    </ul>
  </li>
  <li>Garniture salée</li>
</ul>
```

Tu obtiens une liste de deux entrées. La première contient une sous-liste, décalée vers la droite avec ses propres puces.

Référence : [élément `<ul>`](https://developer.mozilla.org/fr/docs/Web/HTML/Element/ul) et [élément `<ol>`](https://developer.mozilla.org/fr/docs/Web/HTML/Element/ol).

---

## 6. Afficher `<`, `>` et `&`

Ces caractères ont un rôle dans le code HTML : les chevrons `<` et `>` servent aux balises et l'esperluette `&` sert à introduire une entité. Si tu les tapes tels quels dans ton texte, le navigateur les interprète comme du code au lieu de les afficher.

Une entité (ou référence de caractère) est une suite de caractères qui représente un autre caractère, elle commence par `&` et finit par `;`. Le navigateur la remplace, à l'affichage, par le caractère qu'elle désigne. Pour afficher `<`, `>` et `&` dans le texte, on écrit donc leur entité :

| Pour afficher | Écris |
|---|---|
| `<` | `&lt;` |
| `>` | `&gt;` |
| `&` | `&amp;` |

```html
<p>Pour un paragraphe, on écrit &lt;p&gt; avant le texte.</p>
```

Tu obtiens la phrase « Pour un paragraphe, on écrit <p> avant le texte. », avec `<p>` affiché tel quel dans le texte.

> Remarque : les caractères accentués, le symbole € ou © n'ont pas besoin d'entité : tu peux les écrire directement, à condition que ta page déclare l'encodage UTF-8 (chapitre 01).

---

## À toi de jouer

Les solutions sont dans le fichier [corrigés du chapitre 02](./corriges/02-texte-html.md) : essaie d'abord sans.

### Exercice 1 : écrire une recette

Dans `recipes/index.html`, écris la recette de ton choix : un `<h1>` pour le site, un `<h2>` pour le nom de la recette, un `<h3>` « Ingrédients » suivi d'une liste à puces, un `<h3>` « Préparation » suivi d'une liste numérotée, et un paragraphe de conseil avec un mot en `<strong>`.

Critère : le plan des titres est `h1`, `h2`, `h3`, `h3` sans saut de niveau, et les deux types de liste sont utilisés à bon escient.

### Exercice 2 : choisir la bonne balise

Pour chaque cas, indique la balise adaptée parmi `strong`, `em`, `br`, `ul`, `ol` : (a) les étapes à suivre dans l'ordre, (b) un mot à appuyer à l'oral, (c) un avertissement essentiel (« Attention, ne laisse pas la poêle sans surveillance »), (d) une liste de courses sans ordre particulier.

Critère : quatre réponses avec une justification d'une phrase.

### Exercice 3 : corriger la structure

Ce code contient trois problèmes de structure. Trouve-les et corrige-les.

```html
<h1>Mes desserts</h1>
<h4>Tarte aux pommes</h4>
<ul>
  <li>Pommes</li>
  <p>Sucre</p>
</ul>
<h1>Gâteau au chocolat</h1>
```

Critère : tu as identifié le saut de niveau, l'élément mal placé dans la liste, et le second `h1`.

### Exercice 4 : afficher du code

Écris un paragraphe qui affiche exactement ce texte à l'écran : `Utilise <h1> & <p> pour structurer.`

Critère : le texte s'affiche tel quel, sans que le navigateur interprète `<h1>` comme une balise.

---

## Erreurs fréquentes

| Symptôme | Cause probable | Vérification |
|---|---|---|
| Le texte tapé sur plusieurs lignes s'affiche sur une seule | le navigateur condense les retours à la ligne | utilise des `<p>` séparés ou un `<br>` si le retour fait partie du contenu |
| Les puces ne s'affichent pas ou le texte est décalé | `<li>` placé hors d'un `<ul>` ou `<ol>` | vérifie que chaque `<li>` est enfant direct de la liste |
| Un titre est trop gros ou trop petit | le niveau de titre a été choisi pour sa taille | garde le niveau logique, règle la taille avec le CSS |
| Le texte disparaît après un `<` | `<` interprété comme début de balise | écris `&lt;` |

---

## Récapitulatif et auto-évaluation

À retenir :

- les titres forment un plan (`h1` à `h6`) : un seul `h1`, pas de saut de niveau ;
- `<p>` crée un paragraphe, `<br>` un retour à la ligne (usage rare) ;
- `<strong>` et `<em>` disent le sens, pas l'apparence ;
- `<ul>` pour une liste sans ordre, `<ol>` pour une liste ordonnée, `<li>` pour chaque entrée ;
- `&lt;`, `&gt;` et `&amp;` affichent les caractères que le HTML utilise.

Questions pour t'auto-évaluer (réponses dans le fichier de corrigés) :

1. Pourquoi ne choisit-on pas un titre pour sa taille ?
2. Quelle différence entre `<strong>` et `<em>` ?
3. Quand utilise-t-on `<ol>` plutôt que `<ul>` ?
4. Pourquoi cinq espaces consécutifs dans le code n'ont-ils aucun effet à l'écran ?
5. Comment afficher le caractère `<` dans un paragraphe ?

---

## Dans les kits

Ces notions sont appliquées au projet Ma Vitrine dans le [kit 5 jours](./kit-apprenants/html-css-5j/jour-01.md) (jour 1) et dans le [kit 3 jours](./kit-apprenants/html-css-3j/jour-01.md) (jour 1).

Chapitre suivant : 03, les liens et les images.
