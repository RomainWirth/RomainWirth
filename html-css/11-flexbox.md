# 11. Flexbox

Durée estimée : 90 minutes
Prérequis : chapitres 04, 07, 08 et 09

## Objectifs

À la fin de ce chapitre, tu sais :

- activer Flexbox avec `display: flex` et distinguer le conteneur flexible de ses éléments flexibles ;
- choisir la direction des éléments avec `flex-direction` ;
- répartir et aligner les éléments avec `justify-content` et `align-items` ;
- espacer les éléments avec `gap` ;
- autoriser le passage à la ligne avec `flex-wrap` et régler la taille des éléments avec `flex` ;
- reconnaître `float` dans du code ancien et le remplacer par Flexbox ;
- mettre en page l'en-tête et une galerie d'articles dans le projet de recettes.

---

## 1. Le point de départ

Par défaut, les éléments de type bloc s'empilent les uns sous les autres. Pour placer un titre à gauche et un menu à droite, ou deux articles côte à côte, il faut une mise en page. Flexbox est une méthode de mise en page selon un axe principal : elle dispose des éléments le long d'un axe, par défaut sur une ligne, et permet de les répartir, de les aligner et de choisir leur direction.

Avant Flexbox, on plaçait des éléments côte à côte avec la propriété `float`, conçue à l'origine pour faire entourer une image par du texte. Cet usage détourné posait plusieurs difficultés : les largeurs devaient être calculées, les hauteurs des éléments voisins ne s'alignaient pas, et le conteneur ne les englobait plus. Flexbox répond à une partie de ces difficultés. La section 8 revient sur `float`, pour le reconnaître dans du code ancien.

Dans le projet de recettes, le titre « Mes recettes préférées » et le menu sont empilés dans l'en-tête, et les articles « Crêpes » et « Notes » sont l'un sous l'autre. Dans ce chapitre, tu mets le titre et le menu sur une même ligne, puis les deux articles côte à côte.

### Prépare ton projet

Utilise ton projet `recipes/`, dans l'état où il se trouve à la fin du chapitre 09. Si ton projet n'est pas dans cet état, repars de l'[état du projet à la fin du chapitre 09](./corriges/09-proprietes-css-courantes.md#état-du-projet-à-la-fin-du-chapitre). Les règles ajoutées au chapitre 10 ne gênent pas celui-ci : tu peux les garder ou les supprimer. Tu modifies `css/style.css` et, à partir de la section 6, `index.html`.

Les résultats décrits dans ce chapitre supposent une fenêtre de navigateur d'au moins 1 200 px de large. Si la tienne est plus étroite, agrandis-la avant de commencer. Si tu la redimensionnes ensuite, la disposition peut changer : c'est normal, la section 6 explique pourquoi.

Référence : [Flexbox](https://developer.mozilla.org/fr/docs/Learn_web_development/Core/CSS_layout/Flexbox) (MDN, en français).

---

## 2. Conteneur et éléments flexibles

Par défaut, les éléments de type bloc s'empilent les uns sous les autres. Pour les disposer autrement, par exemple côte à côte, on déclare `display: flex` sur leur parent :

```css
sélecteur {
  display: flex;
}
```

- `sélecteur` : l'élément parent, appelé **conteneur flexible** ;
- `display: flex` : le conteneur se comporte comme un bloc et dispose son contenu selon le modèle des boîtes flexibles. Ses enfants directs deviennent des **éléments flexibles**.

Les enfants directs d'un élément sont ceux qui sont placés immédiatement à l'intérieur de lui, sans élément intermédiaire (parents et enfants : chapitre 10, section 3).

Si on souhaite placer le titre et le menu de l'en-tête sur une même ligne, on pourra déclarer ainsi :

```css
.site-header {
  display: flex;
}
```

- `.site-header` : le conteneur flexible. Ses deux enfants directs, le `<h1>` et le `<nav>`, deviennent les éléments flexibles.

Tu obtiens le titre et le menu sur la même ligne : le menu se place à droite du titre, à la suite de celui-ci. Le titre n'est plus centré, car il ne prend plus que la largeur de son contenu. Seuls les enfants directs deviennent des éléments flexibles : les liens, qui sont les enfants du `<nav>`, ne sont pas concernés.

**Essaie :** supprime la règle et observe le menu repasser sous le titre. Remets-la ensuite.

Référence : [`display`](https://developer.mozilla.org/fr/docs/Web/CSS/display) (MDN).

---

## 3. Les deux axes

Flexbox raisonne avec deux axes : l'**axe principal**, dans la direction duquel les éléments sont disposés (horizontal par défaut), et l'**axe croisé**, perpendiculaire à l'axe principal.

Pour changer l'axe principal, on utilise `flex-direction` :

```css
sélecteur {
  display: flex;
  flex-direction: valeur;
}
```

- `display: flex` : le sélecteur désigne un conteneur flexible (section 2). Sans cette ligne, `flex-direction` n'a aucun effet ;
- `flex-direction` : la direction de l'axe principal.

Valeurs possibles de la propriété :

- `row` : l'axe principal suit la direction du texte, donc les éléments se suivent sur une ligne. C'est la valeur par défaut ;
- `row-reverse` : comme `row`, avec l'ordre inversé : le premier élément est placé au bord de fin ;
- `column` : l'axe principal est vertical, donc les éléments s'empilent ;
- `column-reverse` : comme `column`, avec l'ordre inversé.

Si on souhaite que le titre et le menu s'empilent de nouveau, on pourra déclarer ainsi :

```css
.site-header {
  display: flex;
  flex-direction: column;
}
```

- `display: flex` : fait de l'en-tête un conteneur flexible ;
- `flex-direction: column` : l'axe principal devient vertical, donc le titre est placé au-dessus du menu.

Tu obtiens le titre au-dessus du menu. En apparence, rien n'a changé par rapport à la page sans `display: flex`. Il y a pourtant une différence : le titre et le menu sont maintenant des éléments flexibles, qui occupent toute la largeur de l'en-tête.

**Essaie :** remplace `column` par `row-reverse` : le titre se place à droite et le menu à gauche. Supprime ensuite la ligne `flex-direction` : l'en-tête reprend sa disposition en ligne, qui est celle des sections suivantes.

Référence : [`flex-direction`](https://developer.mozilla.org/fr/docs/Web/CSS/flex-direction) (MDN).

---

## 4. Aligner et répartir

Les éléments flexibles ne remplissent pas toujours tout le conteneur : sur une ligne, il pourrait rester de la place à côté d'eux. On peut alors vouloir les regrouper au centre, les écarter aux deux extrémités, les répartir avec des espaces égaux, ou encore les centrer verticalement. Pour cela, on utilise deux propriétés :

* `justify-content` répartit les éléments le long de l'axe principal ;
* `align-items` les aligne le long de l'axe croisé.

```css
sélecteur {
  display: flex;
  justify-content: valeur;
  align-items: valeur;
}
```

- `display: flex` : le conteneur flexible, comme à la section 2. Sans cette ligne, les deux propriétés suivantes n'ont aucun effet ;
- `justify-content` : la répartition le long de l'axe principal ;
- `align-items` : l'alignement le long de l'axe croisé.

Valeurs possibles de `justify-content` :

- `flex-start` : les éléments sont regroupés au début de l'axe principal ;
- `flex-end` : les éléments sont regroupés à la fin de l'axe principal ;
- `center` : les éléments sont regroupés au centre de l'axe principal ;
- `space-between` : l'espace est le même entre deux éléments, et le premier et le dernier sont alignés sur les bords du conteneur ;
- `space-around` : l'espace est le même entre deux éléments, et l'espace entre un bord du conteneur et l'élément voisin en est la moitié ;
- `space-evenly` : l'espace est le même entre deux éléments et entre les éléments et les bords du conteneur.

Si on ne la déclare pas, la propriété `justify-content` prend par défaut sa valeur initiale, `normal`, qui place les éléments au début de l'axe principal, comme `flex-start`.

Valeurs possibles de `align-items` :

- `stretch` : les éléments sont étirés pour remplir le conteneur le long de l'axe croisé ;
- `flex-start` : les éléments sont alignés au début de l'axe croisé ;
- `flex-end` : les éléments sont alignés à la fin de l'axe croisé ;
- `center` : les éléments gardent leur taille et sont centrés sur l'axe croisé.

Si on ne la déclare pas, la propriété `align-items` prend par défaut sa valeur initiale, `normal`, qui se comporte comme `stretch` pour des éléments flexibles. D'autres valeurs existent, comme `baseline` ; elles sont décrites sur la page MDN de la propriété.

Si on souhaite le titre à gauche et le menu à droite, centrés verticalement, on pourra déclarer ainsi :

```css
.site-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
}
```

- `display: flex` : fait de l'en-tête un conteneur flexible ;
- `justify-content: space-between` : le titre est placé contre le bord gauche de l'en-tête, le menu contre le bord droit ;
- `align-items: center` : le titre et le menu sont centrés verticalement dans l'en-tête.

Tu obtiens le titre à gauche et le menu à droite, sur la même ligne et centrés l'un par rapport à l'autre. Sans `align-items: center`, le menu serait étiré sur toute la hauteur de l'en-tête, et ses liens resteraient en haut.

**Essaie :** remplace `space-between` par `center`, puis par `flex-end`, `space-around` et `space-evenly`, et observe la position du titre et du menu. Remets ensuite `space-between`. Supprime enfin la ligne `align-items` et observe les liens du menu remonter.

Ces deux propriétés suivent les axes, pas l'horizontal et le vertical : si `flex-direction` vaut `column`, `justify-content` agit sur l'axe vertical et `align-items` sur l'axe horizontal.

Références : [`justify-content`](https://developer.mozilla.org/fr/docs/Web/CSS/justify-content) et [`align-items`](https://developer.mozilla.org/fr/docs/Web/CSS/align-items) (MDN).

---

## 5. Espacer avec `gap`

Pour espacer des éléments flexibles sans poser de marge sur chacun, on utilise `gap` :

```css
sélecteur {
  display: flex;
  gap: valeur;
}
```

- `display: flex` : le conteneur flexible, comme à la section 2 ;
- `valeur` : une longueur, par exemple `1rem`, qui sépare deux éléments voisins. La propriété accepte aussi deux valeurs, présentées à la section suivante.

Si on souhaite écarter les liens du menu, on pourra déclarer ainsi :

```css
nav {
  display: flex;
  gap: 1rem;
}
```

- `display: flex` : fait du menu un conteneur flexible, dont les liens sont les éléments flexibles ;
- `gap: 1rem` : sépare chaque lien du suivant de `1rem`.

Tu obtiens des liens du menu séparés de `1rem`. Le premier lien reste contre le bord gauche du menu : l'espace n'est ajouté qu'entre les éléments.

**À savoir :** le `<nav>` est ici à la fois un élément flexible de `.site-header` et un conteneur flexible pour ses liens. On peut faire d'un élément flexible un conteneur flexible : ses enfants sont alors disposés à leur tour comme des éléments flexibles.

**Essaie :** supprime la ligne `gap` : les liens se touchent. Remets-la ensuite.

Référence : [`gap`](https://developer.mozilla.org/fr/docs/Web/CSS/gap) (MDN).

---

## 6. Passer à la ligne : `flex-wrap`

Par défaut, les éléments flexibles restent sur une seule ligne, quitte à se serrer ou à dépasser du conteneur. Pour leur permettre de passer à la ligne, on utilise `flex-wrap` :

```css
sélecteur {
  display: flex;
  flex-wrap: valeur;
}
```

- `display: flex` : le conteneur flexible, comme à la section 2. Sans cette ligne, `flex-wrap` n'a aucun effet.

Valeurs possibles de la propriété :

- `nowrap` : les éléments restent sur une seule ligne, quitte à dépasser du conteneur. C'est la valeur initiale ;
- `wrap` : les éléments passent à la ligne quand la place manque ;
- `wrap-reverse` : comme `wrap`, avec les lignes dans l'ordre inverse.

Pour mettre en page les articles, il faut d'abord un conteneur qui les regroupe. Dans `index.html`, entoure les deux articles « Crêpes » et « Notes » d'un `<div class="gallery">` :

```html
<main>
  <div class="gallery">
    <article id="crepes">
      <!-- contenu inchangé -->
    </article>

    <article id="notes">
      <!-- contenu inchangé -->
    </article>
  </div>

  <section id="temps">
    <!-- contenu inchangé -->
  </section>
</main>
```

Commençons sans `flex-wrap`, pour voir ce qui se passe quand la place manque. Si on souhaite placer les deux articles côte à côte, on pourra déclarer ainsi :

```css
.gallery {
  display: flex;
  gap: 1rem;
}
```

- `display: flex` : fait de la galerie un conteneur flexible, dont les deux articles sont les éléments flexibles ;
- `gap: 1rem` : sépare les deux articles de `1rem`.

Tu obtiens les articles « Crêpes » et « Notes » côte à côte, chacun à la largeur de son contenu.

**Essaie :** réduis la largeur de la fenêtre du navigateur jusqu'à environ 450 px : l'article « Notes » se serre, et une barre de défilement horizontale apparaît. Rien n'oblige les éléments à passer à la ligne. Agrandis ensuite de nouveau la fenêtre.

Pour autoriser le passage à la ligne, on ajoute `flex-wrap: wrap`. Si on souhaite que les articles passent à la ligne quand la place manque, on pourra déclarer ainsi :

```css
.gallery {
  display: flex;
  flex-wrap: wrap;
  gap: 1rem;
}
```

- `display: flex` : inchangé, la galerie reste un conteneur flexible ;
- `flex-wrap: wrap` : les articles passent à la ligne quand ils ne tiennent plus côte à côte ;
- `gap: 1rem` : inchangé, l'espace entre les articles reste de `1rem`.

Tu obtiens les articles côte à côte sur une fenêtre large, et l'article « Notes » sous l'article « Crêpes » quand la fenêtre est étroite.

Avec `flex-wrap`, la disposition dépend de la place disponible : le nombre d'éléments par ligne change selon la largeur de la fenêtre. Adapter la mise en page à toutes les tailles d'écran est le sujet du chapitre 13.

**Essaie :** réduis la largeur de la fenêtre à moins de 580 px environ : l'article « Notes » passe sous « Crêpes », et la barre de défilement horizontale disparaît. Agrandis ensuite de nouveau la fenêtre.

Quand les éléments sont répartis sur plusieurs lignes, `gap` peut prendre deux valeurs :

```css
.gallery {
  display: flex;
  flex-wrap: wrap;
  gap: 2rem 1rem;
}
```

- `gap: 2rem 1rem` : la première valeur règle l'espace entre les lignes, la seconde l'espace entre les colonnes.

**Essaie :** remplace `gap: 1rem` par `gap: 2rem 1rem`. Réduis la largeur de la fenêtre à moins de 580 px environ : l'espace entre « Crêpes » et « Notes » est plus grand qu'avant. Agrandis ensuite de nouveau la fenêtre : l'espace entre les deux articles redevient de `1rem`.

Référence : [`flex-wrap`](https://developer.mozilla.org/fr/docs/Web/CSS/flex-wrap) (MDN).

---

## 7. Régler la taille : `flex`

Quand il reste de l'espace libre, ou qu'il en manque, il faut décider quels éléments grandissent, lesquels rétrécissent, et de quelle taille ils partent. La propriété raccourcie `flex` règle ces trois choses :

```css
sélecteur {
  flex: grandir rétrécir base;
}
```

- `sélecteur` : un élément flexible, donc un enfant direct d'un conteneur flexible. La propriété `flex` n'agit pas sur le conteneur lui-même ;
- `grandir` (`flex-grow`) : un nombre sans unité. Plus il est grand, plus l'élément reçoit une grande part de l'espace libre, par rapport aux autres éléments. Avec `0`, il ne grandit pas ;
- `rétrécir` (`flex-shrink`) : un nombre sans unité, la part dans laquelle l'élément rétrécit quand l'espace manque. Avec `0`, il ne rétrécit pas ;
- `base` (`flex-basis`) : la taille de départ de l'élément, par exemple `250px`. Avec `auto`, l'élément part de la valeur de sa propriété `width` ; si celle-ci vaut aussi `auto`, il part de la taille de son contenu.

Si on ne la déclare pas, la propriété `flex` prend par défaut sa valeur initiale, `0 1 auto` : l'élément ne grandit pas, mais peut rétrécir. D'autres écritures existent, comme les mots-clés `auto` et `none` ; elles sont décrites sur la page MDN de la propriété.

Quelques écritures courantes :

| Écriture | Effet |
|---|---|
| `flex: 1` | Équivaut à `1 1 0%` : les éléments grandissent et prennent chacun une part égale de l'espace libre. |
| `flex: 0 0 200px` | L'élément garde une taille de `200px` : il ne grandit pas et ne rétrécit pas. |
| `flex: 1 1 250px` | L'élément part d'une taille de `250px`, grandit pour occuper l'espace libre et peut rétrécir. |

Si on souhaite que les deux articles se partagent la largeur de la galerie, tout en passant à la ligne quand la place manque, on pourra déclarer ainsi :

```css
.gallery article {
  flex: 1 1 250px;
}
```

- `.gallery article` : les articles de la galerie, qui sont les éléments flexibles ;
- `flex: 1 1 250px` : chaque article part d'une taille de `250px`, peut grandir pour occuper l'espace libre et peut rétrécir.

Tu obtiens les deux articles à largeur égale, qui se partagent la largeur de la galerie. Quand la fenêtre se réduit, ils passent l'un sous l'autre, et chacun occupe alors toute la largeur. Sur une fenêtre de largeur moyenne, les deux articles peuvent ne plus avoir la même largeur : un élément flexible ne rétrécit pas en dessous de la taille minimale de son contenu, ici celle de l'image et de ses marges.

**Essaie :** remplace `1 1 250px` par `1`, puis réduis la largeur de la fenêtre : les articles ne passent plus à la ligne, même sur une fenêtre étroite, car leur taille de départ vaut `0%` (voir le tableau). Remets ensuite `1 1 250px` et agrandis de nouveau la fenêtre.

Référence : [`flex`](https://developer.mozilla.org/fr/docs/Web/CSS/flex) (MDN).

---

## 8. Reconnaître `float` dans du code ancien

Dans du code ancien, on rencontre souvent la propriété `float` pour placer des éléments côte à côte. Pour lire ce code, il faut connaître son usage d'origine, puis ses limites.

### L'usage d'origine

Pour que du texte entoure un élément, par exemple une image, on utilise `float` :

```css
sélecteur {
  float: valeur;
}
```

- `sélecteur` : l'élément qui doit flotter ;
- `valeur` : le côté vers lequel l'élément flotte.

Valeurs possibles de la propriété :

- `left` : l'élément flotte du côté gauche du bloc qui le contient ;
- `right` : l'élément flotte du côté droit du bloc qui le contient ;
- `none` : l'élément ne flotte pas. C'est la valeur initiale.

D'autres valeurs existent, comme `inline-start` ; elles sont décrites sur la page MDN de la propriété.

Un élément flottant est retiré du flux normal : le texte et les éléments en ligne qui le suivent l'entourent.

Si on souhaite que le texte de l'article « Crêpes » entoure l'image, on pourra déclarer ainsi :

```css
figure {
  float: left;
}
```

- `figure` : le bloc qui contient l'image et sa légende ;
- `float: left` : place la figure à gauche de l'article ; le texte qui suit l'entoure.

Tu obtiens l'image à gauche, avec les titres et les listes qui suivent à sa droite.

**Essaie :** agrandis la fenêtre du navigateur, environ 1 200 px de large, pour que le texte ait de la place à côté de l'image. Remplace ensuite `left` par `right` : la figure passe à droite. Remets `left`.

Pour qu'un élément passe sous les éléments flottants qui le précèdent, on utilise `clear` :

```css
sélecteur {
  clear: valeur;
}
```

- `sélecteur` : l'élément qui doit passer sous l'élément flottant ;
- `valeur` : le côté du flottement à dégager.

Valeurs possibles de la propriété :

- `left` : l'élément est déplacé vers le bas pour dégager les éléments flottants à gauche ;
- `right` : l'élément est déplacé vers le bas pour dégager les éléments flottants à droite ;
- `both` : l'élément est déplacé vers le bas pour dégager les éléments flottants à gauche et à droite ;
- `none` : l'élément n'est pas déplacé. C'est la valeur initiale.

Si on souhaite que le titre « Ingrédients » passe sous l'image, on pourra déclarer ainsi :

```css
h3 {
  clear: left;
}
```

- `h3` : les titres de niveau 3 ;
- `clear: left` : chaque titre passe sous les éléments flottants à gauche qui le précèdent.

Tu obtiens le titre « Ingrédients » sous l'image, au lieu d'être à sa droite.

**Essaie :** supprime la règle `h3` : les titres reviennent à côté de l'image. Supprime ensuite les règles `figure` et `h3` pour retrouver la page de la section 7.

Référence : [`float`](https://developer.mozilla.org/fr/docs/Web/CSS/float) et [`clear`](https://developer.mozilla.org/fr/docs/Web/CSS/clear) (MDN).

### L'ancien usage : des colonnes

Avant Flexbox, on faisait aussi flotter des éléments pour les placer côte à côte, par exemple des cartes. Dans du code ancien, on trouve par exemple :

```html
<div class="cartes">
  <div class="carte">…</div>
  <div class="carte">…</div>
  <div class="carte">…</div>
</div>
```

```css
.carte {
  float: left;
  width: 31%;
  margin-right: 3.5%;
}

.carte:last-child {
  margin-right: 0;
}

.cartes::after {
  content: "";
  display: block;
  clear: both;
}
```

- `float: left` : chaque carte flotte à gauche, donc les cartes se suivent sur une ligne ;
- `width: 31%` : chaque carte prend 31 % de la largeur du conteneur ;
- `margin-right: 3.5%` : chaque carte laisse 3,5 % d'espace à sa droite ;
- `.carte:last-child` : la dernière carte n'a pas de marge à droite ;
- `.cartes::after` : un pseudo-élément vide, de type bloc, placé après les cartes, qui passe sous elles grâce à `clear: both`. On l'appelle le « clearfix ».

Cette technique a trois limites :

- **Les largeurs se calculent à la main.** Ici, 3 × 31 % + 2 × 3,5 % = 100 %. Si la somme dépasse 100 %, la dernière carte descend à la ligne suivante ;
- **Les hauteurs ne s'alignent pas.** Chaque carte garde la hauteur de son contenu, donc les cartes n'ont pas toutes la même hauteur ;
- **Le conteneur ne les englobe pas.** Un élément flottant est retiré du flux normal : sans le clearfix, le conteneur n'a plus de hauteur, et le texte qui le suit passe sous les cartes.

Avec Flexbox, une mise en page équivalente s'écrit :

```css
.cartes {
  display: flex;
  gap: 1rem;
}

.carte {
  flex: 1;
}
```

- `display: flex` : fait des cartes des éléments flexibles, et le conteneur les englobe ;
- `gap: 1rem` : sépare les cartes de `1rem` ;
- `flex: 1` : chaque carte prend une part égale de l'espace libre, sans calcul de largeur. Les cartes ont toutes la même hauteur, car `align-items` vaut `stretch` par défaut.

**À savoir :** dans du code plus récent qui utilise encore `float`, on trouve parfois `display: flow-root` sur le conteneur à la place du clearfix : c'est la solution moderne à l'effondrement du conteneur, selon MDN.

Références : [Les boîtes flottantes](https://developer.mozilla.org/fr/docs/Learn_web_development/Core/CSS_layout/Floats) et [Méthodes de mises en page traditionnelles](https://developer.mozilla.org/fr/docs/Learn_web_development/Core/CSS_layout/Legacy_layout_methods) (MDN).

---

## Pratiquer en jouant

Deux jeux gratuits permettent de s'entraîner à Flexbox en situation. Fais-les après avoir lu le chapitre.

- [Flexbox Froggy](https://flexboxfroggy.com/#fr) : en français, tu guides des grenouilles vers leur nénuphar en écrivant du CSS. Idéal pour `justify-content`, `align-items` et `flex-direction`. Le site affiche des encarts publicitaires.
- [Flexbox Zombies](https://mastery.games/flexboxzombies/) : un cours en forme de jeu, plus complet, en anglais. Il demande de créer un compte. Les conditions d'accès peuvent évoluer : vérifie sur le site si l'accès est toujours gratuit.

---

## À toi de jouer

Les exercices se font dans le projet de recettes, tel qu'il est à la fin de la section 7. Chaque exercice indique la section du chapitre à relire en cas de blocage. Les solutions sont dans le fichier [corrigés du chapitre 11](./corriges/11-flexbox.md) : essaie d'abord sans.

### Exercice 1 : le pied de page

*Sections associées : [4. Aligner et répartir](#4-aligner-et-répartir) et [5. Espacer avec `gap`](#5-espacer-avec-gap).*

Dans `index.html`, ajoute à la suite du paragraphe du pied de page un lien « Haut de page » qui renvoie vers `#crepes`. Si tu as déjà ce lien dans le paragraphe (chapitre 10), déplace-le à côté du paragraphe. Place ensuite le texte du pied de page et ce lien à droite, séparés par un espace, sur la même ligne et centrés verticalement.

Critère : le texte et le lien sont regroupés à droite du pied de page, séparés par un espace, sur la même ligne, et la règle utilise les propriétés `display`, `justify-content`, `align-items` et `gap`.

### Exercice 2 : l'image et sa légende

*Sections associées : [3. Les deux axes](#3-les-deux-axes) et [4. Aligner et répartir](#4-aligner-et-répartir).*

Dans l'article « Crêpes », centre l'image et sa légende au milieu de l'article, l'une sous l'autre.

Critère : la règle vise l'élément qui contient l'image et sa légende, elle utilise les propriétés `flex-direction` et `align-items`, et l'image et la légende sont centrées horizontalement.

### Exercice 3 : une carte plus large

*Section associée : [7. Régler la taille : `flex`](#7-régler-la-taille--flex).*

Dans la galerie, on veut que l'article « Crêpes » grandisse deux fois plus que l'article « Notes » quand la fenêtre s'élargit.

Critère : la règle ne concerne que l'article « Crêpes », elle utilise la propriété `flex-grow` ou la propriété `flex`, avec une valeur double de celle de « Notes », et sur une fenêtre large la différence de largeur entre les deux articles est visible.

### Exercice 4 : trouver l'erreur

*Sections associées : [2. Conteneur et éléments flexibles](#2-conteneur-et-éléments-flexibles) et [6. Passer à la ligne : `flex-wrap`](#6-passer-à-la-ligne--flex-wrap).*

Dans le projet de recettes, on veut les articles « Crêpes » et « Notes » côte à côte, mais ils restent l'un sous l'autre malgré cette règle :

```css
.gallery {
  flex-wrap: wrap;
  gap: 1rem;
}
```

Pour tester, remplace la règle `.gallery` de ton projet par celle-ci. Le code ci-dessus n'est pas figé : tu peux le modifier ou en supprimer des parties pour corriger le problème.

Explique pourquoi, puis corrige.

Critère : l'explication nomme la propriété qui manque et l'élément sur lequel elle doit figurer, et la correction place les deux articles côte à côte.

### Exercice 5 : réécrire une mise en page ancienne

*Sections associées : [8. Reconnaître `float` dans du code ancien](#8-reconnaître-float-dans-du-code-ancien) et [4. Aligner et répartir](#4-aligner-et-répartir).*

Crée un fichier `ancien.html` à côté de `index.html`, avec ce code qui utilise `float` :

```html
<!DOCTYPE html>
<html lang="fr">
  <head>
    <meta charset="utf-8">
    <title>Mise en page ancienne</title>
    <style>
      .contenu {
        float: left;
        width: 70%;
        background: lightgray;
      }

      .menu {
        float: right;
        width: 25%;
        background: gainsboro;
      }

      .page::after {
        content: "";
        display: block;
        clear: both;
      }
    </style>
  </head>
  <body>
    <div class="page">
      <section class="contenu">
        <h1>Crêpes</h1>
        <p>Une pâte souple, prête en dix minutes.</p>
        <p>Laisse reposer la pâte une heure, puis fais cuire les crêpes dans une poêle chaude.</p>
      </section>
      <aside class="menu">
        <h2>Recettes</h2>
        <p>Crêpes</p>
      </aside>
    </div>
    <p>Texte après la page.</p>
  </body>
</html>
```

Ouvre le fichier dans le navigateur : le contenu est à gauche et le menu à droite, avec des hauteurs différentes. Réécris la mise en page avec Flexbox, sans `float` ni `clear`, pour obtenir le même placement avec des hauteurs égales. Tu peux modifier ce code et supprimer ce qui n'est plus utile.

Critère : le code ne contient plus `float` ni `clear`, la règle du conteneur utilise la propriété `display`, le contenu et le menu gardent leurs largeurs, ils sont côte à côte avec la même hauteur, et le texte qui suit ne passe pas sous eux.

---

## Erreurs fréquentes

| Symptôme | Cause probable | Vérification |
|---|---|---|
| Rien ne change | `display: flex` est écrit sur les éléments au lieu de leur parent | applique-le au conteneur |
| `justify-content`, `align-items`, `flex-wrap`, `flex-direction` ou `gap` n'ont aucun effet | le conteneur n'a pas `display: flex` | ajoute `display: flex` sur le conteneur |
| `justify-content` n'a pas l'effet attendu | l'axe principal est vertical (`flex-direction: column`) | `justify-content` suit l'axe principal : essaie `align-items` |
| Les éléments se serrent ou dépassent du conteneur | `flex-wrap` vaut `nowrap`, sa valeur initiale | ajoute `flex-wrap: wrap` sur le conteneur |
| Les éléments ne passent pas à la ligne avec `flex: 1` | `flex: 1` donne une taille de départ de `0%` : tout tient sur une ligne | écris une taille de départ, par exemple `flex: 1 1 250px` |
| Les éléments flexibles ont des largeurs inégales | sans `flex`, chaque élément garde la taille de son contenu | sur une fenêtre assez large, utilise `flex: 1 1 250px` |
| `flex` n'a aucun effet | `flex` est écrit sur le conteneur | écris-le sur les éléments flexibles, enfants directs du conteneur |
| Un élément placé à l'intérieur d'un élément flexible n'est pas disposé comme les autres | seuls les enfants directs deviennent des éléments flexibles | fais de l'enfant lui-même un conteneur flexible |

---

## Récapitulatif et auto-évaluation

À retenir :

- `display: flex` s'écrit sur le parent, appelé conteneur flexible ; ses enfants directs deviennent des éléments flexibles ;
- `flex-direction` choisit l'axe principal ; l'axe croisé lui est perpendiculaire ;
- `justify-content` répartit les éléments sur l'axe principal, `align-items` les aligne sur l'axe croisé ;
- `gap` espace les éléments, uniquement entre eux ; avec deux valeurs, la première règle l'espace entre les lignes et la seconde l'espace entre les colonnes ;
- `flex-wrap: wrap` autorise le passage à la ligne ;
- `flex` règle comment un élément grandit, rétrécit, et de quelle taille il part ; `flex: 1 1 250px` donne des éléments qui se partagent l'espace libre à partir de `250px` ;
- `flex-direction`, `justify-content`, `align-items`, `flex-wrap` et `gap` s'écrivent sur le conteneur flexible et ne fonctionnent qu'avec `display: flex` ; `flex` s'écrit sur les éléments flexibles ;
- un élément flexible peut devenir à son tour un conteneur flexible ;
- `float` fait entourer un élément par du texte ; on le rencontre dans du code ancien pour placer des éléments côte à côte, avec des largeurs calculées, des hauteurs inégales et un conteneur qui ne les englobe pas (clearfix ou `display: flow-root`). Flexbox le remplace pour cet usage.

Questions pour t'auto-évaluer (réponses dans le fichier de corrigés) :

1. Sur quel élément écrit-on `display: flex`, et que deviennent ses enfants directs ?
2. Quelle est la valeur initiale de `flex-direction`, et que fait la valeur `column` ?
3. Quelle propriété répartit les éléments sur l'axe principal ? Et sur l'axe croisé ?
4. Que se passe-t-il pour `justify-content` si `flex-direction` vaut `column` ?
5. Quelle différence y a-t-il entre `space-between` et `space-around` ?
6. À quoi sert `flex-wrap: wrap` ?
7. Que signifie `flex: 1 1 250px` ?
8. Même avec `flex-wrap: wrap`, pourquoi `flex: 1` ne fait-il pas passer les éléments à la ligne ?
9. Que se passe-t-il si on écrit `justify-content: center` sur un parent qui n'a pas `display: flex` ?
10. Que fait `gap: 2rem 1rem` sur un conteneur flexible dont les éléments passent à la ligne ?
11. À quoi sert `float` à l'origine, et pourquoi pose-t-il problème quand on l'utilise pour placer des éléments côte à côte ?

---

Chapitre suivant : 12, CSS Grid.
