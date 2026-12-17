# 13. Le responsive

Durée estimée : 75 minutes
Prérequis : chapitres 08, 09, 11 et 12

## Objectifs

À la fin de ce chapitre, tu sais :

- expliquer pourquoi une page doit s'adapter à la largeur de l'écran ;
- rendre les images fluides ;
- concevoir une page d'abord pour le smartphone (approche mobile first) ;
- écrire une media query et choisir des points d'arrêt ;
- tester l'affichage, jusqu'à 320 px de large.

---

## 1. Le point de départ : la page n'est pas adaptée aux petites fenêtres

Un écran de téléphone fait environ 320 à 430 px de large selon le modèle, contre 1 200 px et plus pour un ordinateur. Une page construite pour une grande fenêtre doit donc aussi se lire sur des fenêtres bien plus étroites.

Ouvre `index.html` du projet de recettes dans ton navigateur, avec une fenêtre d'au moins 1 200 px de large, puis réduis progressivement sa largeur. À partir d'environ 620 px, une barre de défilement horizontale apparaît : la galerie a besoin d'au moins 380 px et le sommaire occupe 220 px, donc le contenu ne tient plus. Cette barre signale que le contenu déborde de la page (la notion de débordement est présentée avec `overflow`, au chapitre 09). Plus la fenêtre rétrécit, plus la page déborde.

Ce chapitre apprend à adapter la mise en page à la largeur disponible : c'est le **responsive design** (conception adaptative).

Référence : [Conception web adaptative](https://developer.mozilla.org/fr/docs/Learn_web_development/Core/CSS_layout/Responsive_Design) (MDN).

---

## 2. Voir la page comme sur un téléphone : le mode appareil

Pour voir ce que donne une page sur un petit écran, on peut réduire la largeur de la fenêtre du navigateur, comme à la section 1. C'est utile, mais peu pratique : il faut déplacer le bord de la fenêtre à la main, sans pouvoir viser une largeur exacte comme 375 px.

Les outils de développement du navigateur (chapitre 01) offrent une solution plus pratique : le **mode appareil** (*Responsive Design Mode* dans Firefox). Il affiche la page dans une zone dont on choisit la largeur et la hauteur, sans toucher à la fenêtre.

Pour l'ouvrir dans Firefox, on utilise le menu *Outils du navigateur*, le bouton du mode appareil dans les outils de développement, ou le raccourci `Ctrl + Maj + M` (Windows et Linux) ou `Cmd + Option + M` (macOS).

> **[CAPTURE ch13-1]** Firefox : gros plan sur le bouton du mode appareil dans la barre des outils de développement (son logo).

Les autres navigateurs proposent un outil équivalent, dont le nom et l'emplacement varient, avec un bouton au logo similaire.

La barre du mode appareil propose notamment :

- une liste d'appareils, pour choisir un modèle prédéfini ;
- des champs de largeur et de hauteur, pour saisir une taille précise en pixels ;
- un réglage d'orientation, pour passer du portrait au paysage.

D'autres réglages existent (rapport de pixels, limitation du débit, simulation du toucher) ; ils sont décrits dans la documentation de Firefox.

> **[CAPTURE ch13-2]** Firefox, mode appareil ouvert sur `index.html` : la barre avec la liste d'appareils, les champs de largeur et de hauteur et le réglage d'orientation.

**Essaie :** ouvre le mode appareil sur `index.html`, puis saisis successivement 1 024, 768, 375 et 320 dans le champ de largeur. À chaque taille, repère la disposition des blocs et la barre de défilement horizontale. Ferme ensuite le mode appareil avec le même raccourci.

Ce mode simule la largeur de l'écran, mais pas toujours le comportement exact d'un téléphone réel : si tu en as un, teste aussi dessus.

Référence : [Responsive Design Mode](https://firefox-source-docs.mozilla.org/devtools-user/responsive_design_mode/index.html) (documentation Firefox, en anglais).

---

## 3. Le viewport

Sur un ordinateur, le navigateur affiche la page à l'intérieur de sa fenêtre. Cette zone dans laquelle la page est affichée s'appelle le **viewport** (zone d'affichage).

Sur un téléphone, une page peut s'afficher comme une version réduite de la page d'ordinateur : trop petite pour être lue sans zoomer.

Voici pourquoi. Beaucoup de pages ont été conçues pour des écrans d'ordinateur ; pour ne pas les déformer, certains navigateurs de téléphone créent un **viewport virtuel**, plus large que l'écran. Ils y affichent la page, puis réduisent le résultat pour qu'il tienne sur l'écran. D'après MDN, sur un écran de 640 px de large, une page peut ainsi être affichée dans un viewport de 980 px, puis réduite.

Cela a une conséquence pour le CSS : les règles prévues pour des largeurs de 640 px ou moins ne s'appliquent jamais, puisque le navigateur considère que la largeur du viewport est de 980 px.

Pour que le navigateur utilise la vraie largeur de l'écran, la page doit le lui demander dans son code HTML. Pour cela, on va ajouter un élément `<meta name="viewport">` dans le `<head>`. On l'écrit ainsi :

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

- `name="viewport"` : indique que l'élément `<meta>` concerne le viewport ;
- `width=device-width` : la largeur du viewport est celle de l'écran de l'appareil, comptée en pixels CSS ;
- `initial-scale=1.0` : le zoom de départ est de 100 %, sans agrandissement ni réduction.

Un pixel CSS n'est pas toujours un pixel physique de l'écran : un iPhone 12 Pro compte 1 170 pixels physiques de large, mais 390 pixels CSS. Les `px` du CSS et les largeurs de ce chapitre sont en pixels CSS.

Cette ligne figure déjà dans le modèle de page du chapitre 1 : vérifie qu'elle est présente dans `index.html` et `contact.html`. Dans une fenêtre d'ordinateur, même étroite, elle ne change rien à l'affichage : son effet se voit sur un téléphone ou en mode appareil (section 2).

**Essaie :** ouvre le mode appareil sur `index.html` avec une largeur de 375 px. Retire la ligne `<meta name="viewport" …>`, enregistre et recharge la page : observe la taille du texte et de la mise en page. Remets ensuite la ligne.

On trouve parfois, dans des exemples sur internet, `user-scalable=no` ou `maximum-scale=1`. D'après MDN, empêcher le zoom empêche les personnes à basse vision de lire le contenu de la page : on ne l'utilise pas.

Référence : [Élément meta viewport](https://developer.mozilla.org/fr/docs/Web/HTML/Guides/Viewport_meta_element) (MDN).

---

## 4. Penser mobile first

Aujourd'hui, une page web se consulte plus souvent sur un téléphone que sur un ordinateur. En novembre 2026, selon StatCounter, le mobile représente 60,9 % des visites dans le monde et 52,54 % en France, contre 37,52 % et 44,66 % pour les ordinateurs ; les tablettes pèsent 1,58 % et 2,8 %. De plus, Google utilise la version mobile d'un site pour l'indexer et le classer.

Il est donc préférable de concevoir d'abord la page pour le format smartphone, puis de l'adapter aux écrans plus larges : c'est l'approche **mobile first** (« le mobile d'abord »). C'est une pratique répandue, pas une règle du langage CSS.

En CSS, cela revient à écrire d'abord les règles de base, qui valent pour tous les écrans et visent le smartphone, puis à ajouter des règles supplémentaires pour les écrans plus larges (section 5). Les règles de base ne sont jamais défaites : les ajouts les complètent.

Dans le projet de recettes, la mise en page évoluera ainsi :

> **[ILLUSTRATION ch13-1]** Trois schémas côte à côte avec les trois blocs du projet (« Sommaire », « Galerie », « Temps de préparation »). Smartphone : les trois blocs empilés. Tablette : « Sommaire » à gauche, « Galerie » et « Temps de préparation » l'un sous l'autre à droite. Ordinateur portable : comme la tablette, avec deux colonnes dans « Galerie ».

- sur un smartphone, les trois blocs sont empilés, dans l'ordre du HTML : le sommaire, la galerie, puis les temps de préparation ;
- sur une tablette (à partir de 768 px de large), le sommaire se place à gauche, la galerie et les temps de préparation à droite ;
- sur un ordinateur portable (à partir de 1 024 px de large), la galerie passe sur deux colonnes.

Ces largeurs sont des repères courants, pas des valeurs imposées.

Références : [StatCounter, parts de plateformes](https://gs.statcounter.com/platform-market-share/desktop-mobile-tablet) ; [Google, bonnes pratiques mobile-first](https://developers.google.com/search/mobile-sites/faq).

---

## 5. Les media queries et les points d'arrêt

Pour qu'une règle ne s'applique qu'à partir d'une certaine largeur d'écran, par exemple pour placer le sommaire à gauche seulement quand il y a assez de place, il faut écrire une condition sur la largeur. Une **media query** (requête média) sert à cela : les règles qu'elle contient ne s'appliquent que si sa condition est vraie. On l'écrit avec la règle `@media` :

```css
@media (min-width: largeur) {
  sélecteur {
    propriété: valeur;
  }
}
```

- `@media` : ouvre la media query ;
- `(min-width: largeur)` : la condition, entre parenthèses. Elle est vraie quand la largeur du viewport est supérieure ou égale à `largeur` ;
- les accolades de la media query contiennent des règles CSS ordinaires (sélecteur, puis déclarations), qui ne s'appliquent que si la condition est vraie.

Il existe aussi `max-width`, qui est vraie quand la largeur est inférieure ou égale à la valeur. Dans l'approche mobile first, on utilise surtout `min-width`.

On peut combiner plusieurs conditions avec `and` : la media query s'applique alors quand toutes les conditions sont vraies. Par exemple, pour cibler les largeurs comprises entre 768 px et 1 023 px :

```css
@media (min-width: 768px) and (max-width: 1023px) {
  sélecteur {
    propriété: valeur;
  }
}
```

Une media query peut aussi commencer par un **type de média** (*media type*), qui précise sur quel genre de support elle s'applique :

- `screen` : les écrans ;
- `print` : l'impression ;
- `all` : tous les types de média.

Le type `print` s'applique quand on imprime la page ou qu'on l'enregistre en PDF : on peut par exemple y retirer un fond coloré, pour économiser l'encre.

Le type de média est facultatif : sans type, la media query s'applique à tous les médias, comme avec `all`. Quand on le précise, on le place avant les conditions, relié par `and` :

```css
@media screen and (min-width: 768px) {
  sélecteur {
    propriété: valeur;
  }
}
```

Dans le projet de recettes, on précise `screen` pour la mise en page, puisqu'elle concerne l'affichage à l'écran. Pour un simple test de largeur, comme l'« Essaie » ci-dessous, on peut omettre le type : la media query s'applique alors à tous les médias, impression comprise si la largeur de la page imprimée est suffisante.

La largeur à partir de laquelle la mise en page change s'appelle un **point d'arrêt**. En anglais, on dit *breakpoint* : c'est le terme que tu rencontreras le plus souvent dans le jargon des développeurs. Dans le projet de recettes, on choisira 768 px et 1 024 px. Ce sont des repères courants. MDN conseille plutôt de placer un point d'arrêt quand le contenu devient mal agencé : à 620 px environ, la galerie dépassait déjà de la page (section 1).

**Essaie :** ajoute à la fin de `style.css` la règle ci-dessous. Dans le mode appareil (section 2), règle la largeur sur 767 px, puis sur 768 px : le fond de la page change de couleur à partir de 768 px. Retire ensuite la règle.

```css
@media (min-width: 768px) {
  body {
    background-color: #fef3c7;
  }
}
```

Référence : [`@media`](https://developer.mozilla.org/fr/docs/Web/CSS/Reference/At-rules/@media) (MDN).

### Réorganiser le CSS du projet en trois niveaux

Le CSS de mise en page du projet (chapitres 11 et 12) est pensé pour une grande fenêtre. On le réorganise en trois niveaux, du plus petit écran au plus grand : les règles de base pour le smartphone, puis une media query à 768 px, puis une à 1 024 px.

**Les règles de base (smartphone)**

Dans `style.css`, remplace tout le bloc « Mise en page (chapitres 11 et 12) » par les règles ci-dessous. Elles valent pour toutes les largeurs.

```css
/* Mise en page : mobile first */
nav {
  display: flex;
  flex-direction: column;
  align-items: center;
}

main,
.gallery {
  display: grid;
  gap: 1rem;
}
```

- `nav` devient un conteneur flex (chapitre 11) dont les liens s'empilent (`flex-direction: column`) et se centrent (`align-items: center`) ;
- `main` et `.gallery` deviennent des grilles (chapitre 12), avec 1 rem d'écart entre leurs éléments (`gap: 1rem`).

Tu n'as déclaré aucune colonne : chaque grille a une seule colonne, et ses éléments s'empilent dans l'ordre du HTML, c'est-à-dire le sommaire, la galerie, puis les temps de préparation. Aucune règle de placement n'est nécessaire.

Tu obtiens la disposition d'un smartphone : l'en-tête, les liens de navigation les uns sous les autres, puis les trois blocs empilés. Cette disposition s'affiche pour l'instant à toutes les largeurs.

Sur beaucoup de sites, ce menu est remplacé sur mobile par un bouton « burger », qui ouvre et ferme la liste des liens. Il demande du JavaScript, qui n'est pas l'objet de ce cours : ici, on se contente d'empiler les liens.

**À partir de 768 px (tablette)**

Ajoute ensuite, après les règles de base, la media query suivante :

```css
@media screen and (min-width: 768px) {
  .site-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
  }

  nav {
    flex-direction: row;
    gap: 1rem;
  }

  main {
    grid-template-columns: 220px 1fr;
    grid-template-areas:
      "sommaire galerie"
      "sommaire temps";
  }

  aside {
    grid-area: sommaire;
  }

  .gallery {
    grid-area: galerie;
  }

  #temps {
    grid-area: temps;
  }
}
```

- `.site-header` : le titre et la navigation se placent côte à côte, aux deux extrémités de l'en-tête ;
- `nav` : les liens repassent sur une ligne (`flex-direction: row`), avec 1 rem entre eux ;
- `main` : deux colonnes, de `220px` et d'une fraction (`1fr`), et les zones « sommaire », « galerie » et « temps » (chapitre 12) ;
- `aside`, `.gallery` et `#temps` : chaque bloc rejoint sa zone.

Place cette media query après les règles de base : à spécificité égale, la dernière règle l'emporte (chapitre 10), donc `flex-direction: row` surcharge `flex-direction: column`.

Tu obtiens, à partir de 768 px, le sommaire à gauche, la galerie et les temps de préparation à droite, et le menu sur une ligne.

**À partir de 1 024 px (ordinateur portable)**

Ajoute enfin la media query suivante, après la précédente :

```css
@media screen and (min-width: 1024px) {
  .gallery {
    grid-template-columns: repeat(2, 1fr);
  }
}
```

- `.gallery` : la galerie passe sur deux colonnes de même largeur.

On fixe ici deux colonnes plutôt que de réutiliser `auto-fit` avec une largeur minimale de 380 px (section 4 du chapitre 12) : à 1 024 px, la galerie mesure environ 772 px, et deux colonnes de 380 px avec leur écart demandent 776 px, donc une seule colonne tiendrait.

**Essaie :** remplace `768px` par `900px` dans la première media query, puis règle le mode appareil sur 800 px : la disposition « smartphone » reste affichée. Remets ensuite `768px`.

À 375 px puis 320 px, la page déborde encore un peu : on la corrige à la section suivante.

---

## 6. Des images fluides

Avec la mise en page smartphone, la page déborde encore sous 388 px environ : en réglant le mode appareil sur 375 px, puis 320 px, une barre de défilement horizontale apparaît. La cause est l'image des crêpes, fixée à `300px` de large, qui avec les marges du `<figure>` (40 px de chaque côté par défaut) demande plus de place que n'en offre l'écran.

Pour qu'une image ne dépasse jamais la largeur du bloc qui la contient, on utilise `max-width`, déjà vue au chapitre 08. On la déclare ainsi :

```css
max-width: 100%;
```

- `max-width` : la largeur maximale de l'élément ;
- `100%` : 100 % de la largeur de son conteneur, le bloc qui le contient.

Dans le projet de recettes, ajoute cette déclaration à la règle `figure img` :

```css
figure img {
  width: 300px;
  height: 300px;
  object-fit: cover;
  max-width: 100%;
}
```

- `max-width: 100%` : l'image garde sa largeur de `300px` quand il y a la place, et se réduit à la largeur de son `<figure>` sinon.

Tu obtiens une page sans barre de défilement horizontale à 375 px comme à 320 px : l'image se rétrécit pour tenir dans l'écran. Sa hauteur reste de `300px` : grâce à `object-fit: cover` (chapitre 09), elle est recadrée au lieu d'être déformée.

Si une image n'a pas de hauteur fixée dans le CSS, on ajoute aussi `height: auto` : la hauteur suit alors la largeur, et les proportions sont conservées. Ce n'est pas nécessaire ici, puisque la règle `figure img` fixe déjà `height: 300px`.

**Essaie :** règle le mode appareil sur 320 px, puis retire `max-width: 100%` : la barre de défilement horizontale réapparaît. Remets la déclaration, puis remplace `100%` par `50%` : l'image occupe la moitié de la largeur du `<figure>`. Remets enfin `100%`.

---

## 7. Tester les autres pages

Une mise en page se teste sur toutes les pages d'un site, pas seulement sur celle qu'on vient de modifier. Dans le projet de recettes, ouvre `contact.html`, en cliquant sur le lien « Contact » du menu.

Règle le mode appareil sur 375 px : le titre « Contact » est au-dessus du formulaire, tout va bien. Règle-le ensuite sur 768 px : le titre se retrouve dans une colonne étroite à gauche, et le formulaire à droite.

La cause vient de la media query à 768 px. Sa règle sur `main` (deux colonnes, avec les zones « sommaire », « galerie » et « temps ») s'applique à tous les éléments `<main>` du site, donc aussi à celui de `contact.html`. Les deux enfants de ce `<main>`, le titre et le formulaire, sont placés dans les deux premières cellules de la grille.

Pour limiter ces règles à la page d'accueil, on donne une classe au `<main>` de `index.html` (chapitre 07) :

```html
<main class="accueil">
```

Dans `style.css`, remplace ensuite le sélecteur `main` par `.accueil`, dans la règle de base `main, .gallery` et dans la règle `main` de la media query à 768 px :

```css
.accueil,
.gallery {
  display: grid;
  gap: 1rem;
}
```

```css
@media screen and (min-width: 768px) {
  .accueil {
    grid-template-columns: 220px 1fr;
    grid-template-areas:
      "sommaire galerie"
      "sommaire temps";
  }
}
```

Les autres règles de la media query (`.site-header`, `nav`, `aside`, `.gallery`, `#temps`) ne changent pas.

Tu obtiens une page de contact avec le titre au-dessus du formulaire à toutes les largeurs, sans défilement horizontal, et une page d'accueil inchangée.

**Essaie :** retire `class="accueil"` du `<main>` de `index.html`, puis règle le mode appareil sur 1 024 px : la page d'accueil perd sa mise en page en colonnes, puisque les règles ne trouvent plus leur élément. Remets la classe.

---

## 8. Desktop first : l'approche inverse

Avec l'approche mobile first, on part du smartphone. L'approche inverse existe aussi : **desktop first**. On écrit d'abord le CSS pour un grand écran, puis on le simplifie pour les écrans plus étroits, avec des media queries en `max-width`. Tu rencontreras des feuilles de style écrites ainsi ; c'était d'ailleurs la logique des chapitres 11 et 12, où la mise en page était pensée pour une fenêtre d'au moins 1 200 px.

Voici, pour comparer, la mise en page du projet de recettes écrite en desktop first. Il ne s'agit pas de la recopier :

```css
.site-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

nav {
  display: flex;
  gap: 1rem;
}

.accueil {
  display: grid;
  grid-template-columns: 220px 1fr;
  grid-template-areas:
    "sommaire galerie"
    "sommaire temps";
  gap: 1rem;
}

aside {
  grid-area: sommaire;
}

.gallery {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 1rem;
  grid-area: galerie;
}

#temps {
  grid-area: temps;
}

@media screen and (max-width: 1023px) {
  .gallery {
    grid-template-columns: 1fr;
  }
}

@media screen and (max-width: 767px) {
  .site-header {
    flex-direction: column;
  }

  nav {
    flex-direction: column;
    align-items: center;
  }

  .accueil {
    grid-template-columns: 1fr;
    grid-template-areas:
      "sommaire"
      "galerie"
      "temps";
  }
}
```

Les deux écritures donnent la même mise en page des blocs ; seul l'espace autour de l'en-tête diffère légèrement sous 768 px. Elles se distinguent par leur construction :

- en desktop first, les media queries défont ce que les règles de base ont posé : elles redéclarent `flex-direction`, `grid-template-columns` et `grid-template-areas` ;
- en mobile first, rien n'est défait : les règles de base servent à toutes les largeurs, et chaque media query les complète ;
- pour cette mise en page, il faut 16 déclarations en mobile first, contre 21 en desktop first.

Les deux approches fonctionnent. Dans ce cours, on retient mobile first, pour les raisons vues à la section 4. Dans une même feuille de style, choisis une approche et garde-la : mélanger `min-width` et `max-width` rend les règles plus difficiles à suivre.

---

## À toi de jouer

Les solutions sont dans le fichier [corrigés du chapitre 13](./corriges/13-responsive.md) : essaie d'abord sans.

Tu pars du projet tel qu'il est à la fin de la section 7 : `index.html`, `contact.html` et `css/style.css`, avec la mise en page mobile first, les images fluides et la classe `accueil`.

### Exercice 1 : une bannière plus basse sur smartphone

*Section(s) associée(s) : [4. Penser mobile first](#4-penser-mobile-first) et [5. Les media queries et les points d'arrêt](#5-les-media-queries-et-les-points-darrêt).*

Sur un smartphone, la bannière de la page d'accueil occupe une grande partie de l'écran. On souhaite qu'elle soit moins haute sur smartphone, et qu'elle garde sa hauteur actuelle à partir de la tablette. Voici une écriture desktop first de ce comportement :

```css
.banner {
  height: 200px;
}

@media screen and (max-width: 767px) {
  .banner {
    height: 100px;
  }
}
```

Dans `style.css`, applique ce comportement à la règle `.banner`, mais écrit en mobile first, avec le même résultat à toutes les largeurs.

Le code ci-dessus n'est pas figé : tu peux le modifier ou en supprimer des parties pour obtenir une écriture mobile first.

Critère : la règle de base de `.banner` concerne le smartphone, la media query utilise `min-width`, et la bannière a la même hauteur qu'avec le code d'origine à toutes les largeurs.

### Exercice 2 : un titre qui tient sur une ligne

*Section(s) associée(s) : [2. Voir la page comme sur un téléphone : le mode appareil](#2-voir-la-page-comme-sur-un-téléphone--le-mode-appareil) et [5. Les media queries et les points d'arrêt](#5-les-media-queries-et-les-points-darrêt).*

Dans le projet de recettes, le titre « Mes recettes préférées » de la page d'accueil s'affiche sur deux lignes sur les écrans étroits. On souhaite qu'il tienne sur une seule ligne à toutes les largeurs, jusqu'à 320 px, et qu'il garde son aspect actuel sur les écrans larges.

Dans le mode appareil, repère la largeur à partir de laquelle le titre passe sur deux lignes, puis écris la règle en mobile first.

Critère : à toutes les largeurs de 320 px à 1 200 px, le titre tient sur une ligne ; à 1 200 px, il a le même aspect qu'avant ; la media query utilise `min-width`, avec une largeur que tu as relevée dans le mode appareil.

### Exercice 3 : une page sans navigation à l'impression

*Section(s) associée(s) : [5. Les media queries et les points d'arrêt](#5-les-media-queries-et-les-points-darrêt).*

Quand on imprime la page d'accueil, le menu de navigation n'a pas d'utilité sur le papier. On souhaite que la page s'imprime sans la navigation, tout en la gardant à l'écran.

Pour vérifier le résultat, utilise l'aperçu avant impression du navigateur (`Ctrl + P`) ou, dans Firefox, le bouton de simulation d'impression du volet des règles de l'inspecteur.

Critère : à l'écran, la navigation reste affichée à toutes les largeurs ; dans l'aperçu avant impression, elle est absente ; la règle se trouve dans une media query.

### Exercice 4 : une colonne latérale plus étroite sur tablette

*Section(s) associée(s) : [5. Les media queries et les points d'arrêt](#5-les-media-queries-et-les-points-darrêt).*

Sur la page d'accueil, on souhaite laisser plus de place à la galerie sur les largeurs de tablette. Pour cela, la colonne du sommaire doit être plus étroite uniquement de 768 px à 1 023 px ; à partir de 1 024 px, elle garde sa largeur actuelle.

Dans le mode appareil, vérifie la largeur de la colonne à 768 px, à 1 023 px, puis à 1 024 px.

Critère : à 768 px et à 1 023 px, la colonne du sommaire est plus étroite qu'avant ; à 1 024 px et au-delà, elle a sa largeur actuelle ; sous 768 px, la page reste sur une colonne ; une seule media query est ajoutée.

---

## Erreurs fréquentes

| Symptôme | Cause probable | Vérification |
|---|---|---|
| La page est minuscule sur un téléphone | la balise viewport est absente ou mal écrite | regarde le `<head>` de la page |
| Un défilement horizontal apparaît | une image ou un bloc dépasse la largeur disponible | réduis la largeur dans le mode appareil et repère l'élément qui dépasse |
| La media query ne change rien | elle est écrite avant la règle de base qu'elle modifie, avec le même sélecteur | place-la après cette règle |
| La media query est ignorée | il manque `and` entre le type de média et la condition (`@media screen (min-width: …)`), ou une parenthèse ou une accolade | relis la syntaxe |
| La mise en page change à une largeur inattendue | `min-width` et `max-width` sont inclusifs : `min-width: 768px` s'applique à 768 px, `max-width: 767px` à 767 px | vérifie la page aux deux largeurs de part et d'autre du point d'arrêt |
| La page d'accueil et `contact.html` ne se comportent pas pareil | une règle sur `main` s'applique à toutes les pages qui contiennent un `<main>` | cible une classe, comme `.accueil` |

---

## Récapitulatif et auto-évaluation

À retenir :

- le viewport : sans la balise `<meta name="viewport">`, le téléphone affiche la page comme un écran d'ordinateur réduit ;
- le mode appareil des outils de développement permet de tester la page à différentes largeurs ;
- mobile first : on écrit d'abord le CSS du smartphone, puis on ajoute des règles avec `min-width` à partir des points d'arrêt (768 px et 1 024 px) ;
- une media query applique des règles selon les conditions du média : un type (`screen`, `print`) relié à des conditions de largeur par `and` ;
- on peut combiner `min-width` et `max-width` pour cibler une plage de largeurs ;
- `max-width: 100%` sur une image l'empêche de dépasser son conteneur ;
- on teste aussi les autres pages du site ;
- desktop first part de l'écran large et utilise `max-width`, ce qui demande plus de déclarations.

Questions pour t'auto-évaluer (réponses dans le fichier de corrigés) :

1. Que se passe-t-il sur un téléphone sans la balise viewport ?
2. Pourquoi écrit-on d'abord le CSS du smartphone en mobile first ?
3. Que signifie `@media screen and (min-width: 768px)` ?
4. Que fait `max-width: 100%` sur une image ?
5. Comment cibler uniquement les largeurs entre 768 px et 1 023 px ?

---

Chapitre suivant : 14, transitions et animations.
