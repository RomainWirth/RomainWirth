# 09. Les propriétés CSS courantes

Durée estimée : 60 minutes (section 2 : 35 minutes, section 3 : 25 minutes)
Prérequis : chapitres 07 et 08 (un projet de recettes relié à une feuille de style)

## Objectifs

À la fin de ce chapitre, tu sais :

- retrouver les propriétés déjà rencontrées dans le cours et savoir où chacune est expliquée ;
- **section 2, l'apparence** : mettre en forme du texte (style, graisse, alignement, trait, casse, espacement, ombre), gérer les fonds (image de fond, répétition, taille, position, transparence), adapter une `<img>` à son cadre, changer les puces d'une liste et la forme du curseur ;
- **section 3, l'affichage et la position** : choisir comment un élément s'affiche (en bloc, en ligne, masqué), gérer ce qui dépasse d'une boîte, et positionner un élément (décalé, collé, fixe, superposé) ;
- lire la page MDN d'une propriété que tu ne connais pas encore.

---

## 1. Le point de départ

Le CSS compte un grand nombre de propriétés, que MDN recense dans un [index alphabétique](https://developer.mozilla.org/fr/docs/Web/CSS/Reference/Properties). Ce chapitre s'attarde sur quelques-unes que l'on croise couramment, avant d'aborder la cascade (chapitre 10) et les mises en page (chapitres 11 à 13).

### Ce que tu as déjà rencontré dans ce cours

Dans les chapitres précédents, tu as déjà croisé plusieurs propriétés, certaines au passage dans un exemple, sans t'y arrêter. Voici un rappel, avec la section où chacune est expliquée.

| Propriété | Ce qu'elle règle | Où l'étudier |
|---|---|---|
| `color` | la couleur du texte | [chapitre 07, section 6](./07-css-premiers-pas.md#6-couleurs) |
| `background-color` | la couleur de fond | [chapitre 07, section 6](./07-css-premiers-pas.md#6-couleurs) |
| `font-family` | la police, avec des solutions de repli | [chapitre 07, section 8](./07-css-premiers-pas.md#choisir-la-police--font-family) |
| `font-size` | la taille du texte | [chapitre 07, section 8](./07-css-premiers-pas.md#choisir-la-taille--font-size) |
| `line-height` | l'espace entre les lignes | [chapitre 07, section 8](./07-css-premiers-pas.md#aérer-les-lignes--line-height) |
| `font-style` | le style du texte (par exemple l'italique) | [ce chapitre, section 2.1](#italique-ou-non--font-style) |
| `text-align` | l'alignement horizontal du texte | [ce chapitre, section 2.1](#aligner-le-texte--text-align) |
| `text-decoration` | le soulignement et les autres traits | [ce chapitre, section 2.1](#souligner-barrer--text-decoration) |
| `width` | la largeur d'un élément | [chapitre 08, section 2](./08-box-model.md#2-les-quatre-couches-dune-boîte) et [section 4](./08-box-model.md#4-box-sizing--la-largeur-réelle) |
| `padding` | l'espace entre le contenu et le bord | [chapitre 08, section 3](./08-box-model.md#3-padding-border-et-margin) |

Voici comment elles se déclarent, regroupées dans une feuille de style :

```css
body {
  font-family: Arial, sans-serif; /* la police */
  font-size: 1rem;                /* la taille du texte */
  line-height: 1.6;               /* l'espace entre les lignes */
  color: #333333;                 /* la couleur du texte */
  background-color: #ffffff;      /* la couleur de fond */
}

h1 {
  text-align: center;             /* l'alignement du texte */
}

a {
  text-decoration: none;          /* le soulignement */
}

.note {
  font-style: italic;             /* l'italique */
  width: 50%;                     /* la largeur */
  padding: 1em;                   /* l'espace intérieur */
}
```

Les cinq premières sont expliquées au chapitre 07. `font-style`, `text-align` et `text-decoration` ne sont apparues que dans des exemples : elles sont expliquées dans ce chapitre. `width` et `padding` sont expliquées au chapitre 08.

### Ce que ce chapitre ajoute

Les sections suivantes expliquent chaque propriété avec son propre exemple, sur le projet de recettes. Le chapitre est découpé en deux grandes sections :

| Section | Sous-section | Propriétés |
|---|---|---|
| 2. L'apparence | 2.1 Le texte | `font-style`, `font-weight`, `text-align`, `text-decoration`, `text-transform`, `letter-spacing`, `text-shadow` |
| | 2.2 Fonds et images | `background-image`, `background-repeat`, `background-size`, `background-position`, `opacity`, `object-fit` |
| | 2.3 Les listes et le curseur | `list-style`, `cursor` |
| 3. L'affichage et la position | 3.1 L'affichage | `display`, `visibility`, `overflow` |
| | 3.2 La position | `position`, `top`, `right`, `bottom`, `left`, `z-index` |

Les deux sections 2 et 3 sont indépendantes : tu peux les suivre dans l'ordre que tu préfères.

### Ce qui est expliqué ailleurs

Les propriétés qui décrivent la boîte d'un élément (`width`, `height`, `padding`, `margin`, `border`, `border-radius`, `box-shadow`) ont été expliquées au chapitre 08.

### Comment lire les fiches de ce chapitre

Pour chaque propriété, la fiche MDN indique notamment sa **valeur initiale** : la valeur que prend la propriété quand tu ne l'écris pas.

Chaque section se termine par un tableau qui reprend cette information, relevée sur les pages MDN.

### Prépare ton projet

Tu pars du projet tel qu'il est à la fin du chapitre 08 : `index.html`, `contact.html` et `css/style.css`, avec la règle `box-sizing` ajoutée au début de la feuille de style. S'il est incomplet, repars de l'[état du projet à la fin du chapitre 08](./corriges/08-box-model.md#état-du-projet-à-la-fin-du-chapitre). Ouvre `index.html` dans le navigateur et garde le fichier `css/style.css` ouvert dans l'éditeur : tu y ajouteras les règles au fur et à mesure.

---

## 2. L'apparence

Cette section regroupe les propriétés qui règlent ce que l'on voit : le texte, les fonds, les puces et le curseur.

---

### 2.1 Le texte

Le chapitre 07 t'a appris à choisir la police, la taille et l'interligne. Le texte a d'autres réglages courants : l'italique, l'épaisseur des lettres, l'alignement, les traits, les majuscules, l'espacement et l'ombre.

#### Italique ou non : `font-style`

De manière générale, pour faire ressortir un mot étranger, le titre d'une œuvre ou une remarque, on applique un style italique. Dans le projet de recettes, les notes sont déjà en italique depuis le chapitre 07 : la règle `.note` que tu as écrite à ce moment-là le fait, et c'est elle que tu regardes ici de plus près.

Pour appliquer un style sur du texte, on utilise la propriété `font-style`. Cette propriété peut prendre trois mots-clés possibles :

- `normal` : la variante normale ;
- `italic` : la variante italique ; à défaut, le navigateur utilise une variante oblique, et si aucune n'existe, il fabrique l'effet ;
- `oblique` : la variante oblique. Elle peut prendre un angle facultatif lors de sa déclaration (`font-style: oblique 10deg`) ; sans angle, l'angle par défaut est de `14deg`. Si la police n'a pas de variante oblique, une variante italique est utilisée à la place.

Une police italique est en général cursive et occupe moins de place en largeur, alors qu'une police oblique est le plus souvent la police normale penchée.

```css
.note {
  font-style: italic;
}
```

Tu obtiens des notes en italique. C'est la règle de ton projet depuis le chapitre 07.

Une remarque d'accessibilité : selon MDN, l'utilisation de grandes portions de texte en italique peut rendre la lecture difficile pour les personnes dyslexiques ou ayant des troubles cognitifs. On réserve donc l'italique à de courts passages.

**Essaie :** remplace `italic` par `oblique`, puis par `oblique 10deg`, puis par `normal` : les notes redeviennent droites.

Référence : [`font-style`](https://developer.mozilla.org/fr/docs/Web/CSS/font-style) (MDN).

#### L'épaisseur des lettres : `font-weight`

Pour faire ressortir un mot ou un titre, on peut épaissir ses lettres. Pour cela, on utilise la propriété `font-weight`, qui règle la graisse du texte. Elle accepte des mots-clés et des nombres.

Les mots-clés :

- `normal` : la graisse normale, équivalente à `400` ;
- `bold` : le gras, équivalent à `700` ;
- `bolder` : un niveau plus gras que celui de l'élément parent ;
- `lighter` : un niveau plus léger que celui de l'élément parent.

Les nombres : la propriété accepte un nombre de 1 à 1000, et plus il est élevé, plus le texte est gras. En pratique, on utilise les valeurs de 100 à 900, par pas de 100 : `400` équivaut à `normal` et `700` à `bold`. Utiliser cette nomenclature numérique permet de mieux contrôler et nuancer l'épaisseur du texte, par exemple avec `300` pour un texte léger ou `600` pour un texte un peu plus appuyé que la graisse normale. La page MDN de `font-weight` donne les noms courants de ces graisses (par exemple `Light` pour `300`, `Medium` pour `500`) dans sa section « Correspondance des noms courants des poids ».

Si on souhaite faire ressortir les liens de la navigation en les passant en gras, on pourra déclarer ainsi :

```css
nav a {
  font-weight: bold;
}
```

Tu obtiens des liens de navigation en gras.

Les graisses réellement disponibles dépendent de la police choisie avec `font-family` : une police qui n'existe qu'en deux graisses ne peut pas en afficher neuf.

**Essaie :** remplace `bold` par `700`, puis par `400`. Ajoute ensuite `h2 { font-weight: 400; }` : les titres `h2`, en gras par défaut, passent en graisse normale.

Référence : [`font-weight`](https://developer.mozilla.org/fr/docs/Web/CSS/font-weight) (MDN).

#### Aligner le texte : `text-align`

L'alignement d'un texte peut se faire à gauche, au centre ou à droite. Dans un traitement de texte, des boutons permettent de choisir cet alignement pour un paragraphe : en CSS, c'est la propriété `text-align` qui joue ce rôle. Dans le projet de recettes, on pourrait par exemple centrer le titre principal.

Elle règle l'alignement horizontal du contenu en ligne (le texte, les liens, les images insérées dans une ligne) à l'intérieur d'un élément de bloc :

- `left` : sur le bord gauche ;
- `right` : sur le bord droit ;
- `center` : centré ;
- `justify` : étiré pour que les bords gauche et droit soient alignés, sauf sur la dernière ligne ;
- `start` et `end` : le début et la fin de la ligne, selon le sens d'écriture. En français, `start` équivaut à `left` et `end` à `right`.

```css
h1 {
  text-align: center;
}
```

Tu obtiens le titre `h1` centré. La propriété s'écrit sur l'élément qui contient le texte (ici le titre), pas sur le texte lui-même.

Une limite : `text-align` s'applique à un élément de type bloc (MDN parle de « conteneurs de type bloc »). Sur un élément en ligne, comme un lien `<a>` ou un `<span>`, elle ne le déplace pas : c'est l'alignement du bloc qui le contient qui décide de sa position sur la ligne. Pour centrer les liens du `<nav>`, on écrit donc `text-align: center` sur le `<nav>`, et non sur les `<a>`. La section 3.1 explique comment changer le type d'un élément.

**Essaie :** remplace `center` par `right`, puis par `left`. Ajoute ensuite `p { text-align: justify; }` : sur un paragraphe assez long pour occuper plusieurs lignes (recopie une phrase plusieurs fois), les deux bords du texte s'alignent. Écris enfin `nav a { text-align: center; }` : les liens ne bougent pas ; déplace cette déclaration sur `nav` et ils se centrent.

Référence : [`text-align`](https://developer.mozilla.org/fr/docs/Web/CSS/text-align) (MDN).

#### Souligner, barrer : `text-decoration`

On souligne ou on barre du texte pour attirer l'attention ou, au contraire, indiquer qu'il est dépassé. Pour cela, on utilise la propriété `text-decoration`, qui règle les traits tracés sur le texte. Les valeurs les plus courantes sont :

- `none` : aucun trait (c'est ce que tu as écrit sur `nav a` au chapitre 07) ;
- `underline` : un trait sous le texte ;
- `overline` : un trait au-dessus ;
- `line-through` : un trait au milieu, qui barre le texte.

Si on souhaite souligner les titres de rubrique `h3` du projet de recettes, on pourra déclarer ainsi :

```css
h3 {
  text-decoration: underline;
}
```

Tu obtiens les titres « Ingrédients » et « Préparation » soulignés.

C'est une propriété raccourcie, qui regroupe quatre réglages : le type de trait (`text-decoration-line`), sa couleur (`text-decoration-color`), son style (`text-decoration-style`) et son épaisseur (`text-decoration-thickness`). Tu peux donc écrire plusieurs valeurs à la suite : `text-decoration: underline wavy red;` donne un trait ondulé rouge.

> À savoir : un lien qui ne se distingue du texte qui l'entoure que par sa couleur pose un problème d'accessibilité, car certaines personnes ne perçoivent pas toutes les couleurs ou les voient différemment (par exemple les personnes daltoniennes). Le soulignement par défaut des liens permet de les repérer sans dépendre de la couleur : ne le retire que si autre chose distingue clairement le lien. Dans ta navigation, les liens sont rassemblés dans un `<nav>`, ce qui les distingue déjà.

**Essaie :** remplace `underline` par `line-through`, puis par `overline`, puis écris `underline wavy red`. Retire enfin `text-decoration: none;` de la règle `nav a` : le soulignement par défaut des liens réapparaît.

Références : [`text-decoration`](https://developer.mozilla.org/fr/docs/Web/CSS/text-decoration) (MDN) et [critère « Utilisation de la couleur »](https://www.w3.org/WAI/WCAG22/Understanding/use-of-color.html) des règles d'accessibilité du W3C (en anglais).

#### Changer les majuscules : `text-transform`

On met parfois un titre ou un menu en capitales sans vouloir réécrire le texte dans le HTML. Le texte affiché peut aussi venir d'un serveur, par exemple d'une base de données : sa casse n'est alors pas toujours celle qu'on veut montrer (un nom de famille reçu en minuscules, qu'on veut afficher en capitales). Plutôt que de modifier la donnée, on règle son affichage en CSS. Pour cela, on utilise la propriété `text-transform` :

- `none` : le texte reste tel qu'il est écrit ;
- `uppercase` : tout en majuscules ;
- `lowercase` : tout en minuscules ;
- `capitalize` : la première lettre de chaque mot en majuscule.

Si on souhaite afficher la navigation en majuscules, on pourra déclarer ainsi :

```css
nav a {
  text-transform: uppercase;
}
```

Tu obtiens « ACCUEIL » et « CONTACT » à l'écran, alors que le HTML contient toujours « Accueil » et « Contact ».

Deux remarques de MDN. D'une part, de grandes portions de texte en `uppercase` peuvent être difficilement lisibles pour les personnes dyslexiques ou ayant des troubles cognitifs : on réserve donc les majuscules à de courts textes, comme des titres ou des menus. D'autre part, dans de nombreuses langues, mettre une majuscule à chaque mot est incorrect, même dans les titres et les noms : si on ne connaît pas la langue du texte, on évite `capitalize`.

**Essaie :** remplace `uppercase` par `capitalize`, puis par `lowercase`. Applique `capitalize` à `h2` : chaque mot du titre commence par une majuscule.

Référence : [`text-transform`](https://developer.mozilla.org/fr/docs/Web/CSS/text-transform) (MDN).

#### Espacer les lettres : `letter-spacing`

Un titre paraît plus aéré quand ses lettres sont un peu écartées. Pour régler cet écart, on utilise la propriété `letter-spacing`, qui ajoute de l'espace entre les lettres, en plus de l'espacement naturel de la police. Sa valeur initiale est `normal`. On la déclare ainsi :

```css
letter-spacing: valeur;
```

La valeur peut être :

- `normal` : l'espacement habituel de la police ;
- une valeur avec une unité (par exemple `3px` ou `0.1em`) : l'espace ajouté entre les lettres. Une valeur positive écarte les lettres, une valeur négative les rapproche.

Si on souhaite aérer le titre principal, on pourra déclarer ainsi :

```css
h1 {
  letter-spacing: 0.1em;
}
```

Tu obtiens un titre dont chaque lettre est écartée d'un dixième de la taille du texte, puisque `em` est relatif à la taille de texte de l'élément (chapitre 07).

MDN prévient qu'une valeur trop grande, positive ou négative, rend le texte illisible, et qu'aucune valeur ne convient à toutes les polices : il faut ajuster au cas par cas.

**Essaie :** compare `0.1em`, `0.5em` et `-0.05em`, puis reviens à `0.1em`.

Référence : [`letter-spacing`](https://developer.mozilla.org/fr/docs/Web/CSS/letter-spacing) (MDN).

#### Ajouter une ombre au texte : `text-shadow`

Une ombre peut détacher un titre de son fond. Pour ajouter une ombre au texte, on utilise la propriété `text-shadow`. Sa valeur initiale est `none`. On la déclare ainsi :

```css
text-shadow: décalage-horizontal décalage-vertical flou couleur;
```

- **Le décalage horizontal et le décalage vertical** (obligatoires) placent l'ombre par rapport au texte. Un décalage horizontal négatif la place à gauche du texte, un décalage vertical négatif au-dessus.
- **Le flou** (facultatif, `0` par défaut) adoucit l'ombre : plus il est grand, plus l'ombre est étendue et légère. Il ne peut pas être négatif.
- **La couleur** (facultative) est celle de l'ombre. Si on ne l'indique pas, le navigateur choisit la couleur. Elle peut aussi s'écrire avant les décalages.

On peut écrire plusieurs ombres, séparées par des virgules : la première est au-dessus des autres.

Si on souhaite ajouter une ombre légère au titre principal, on pourra déclarer ainsi :

```css
h1 {
  text-shadow: 2px 2px 4px #94a3b8;
}
```

Tu obtiens une ombre grise décalée de 2 px vers la droite et de 2 px vers le bas, adoucie par un flou de 4 px.

Garde un texte lisible : une ombre ne doit pas réduire le contraste entre les lettres et le fond.

**Essaie :** passe le flou à `0` (ombre nette), puis écris `text-shadow: 0 0 8px #2563eb;` (sans décalage : une lueur autour des lettres).

Référence : [`text-shadow`](https://developer.mozilla.org/fr/docs/Web/CSS/text-shadow) (MDN).

#### Ce qu'il faut retenir sur le texte

- `font-style` choisit l'inclinaison du texte (`normal`, `italic` ou `oblique`) et `font-weight` son épaisseur (`normal`, `bold`, ou un nombre de `100` à `900`) ;
- `text-align` règle l'alignement horizontal du texte dans un conteneur de type bloc ;
- `text-decoration` ajoute ou retire un trait (soulignement, trait au-dessus, texte barré) et `text-transform` change la casse à l'affichage, sans modifier le texte du HTML ;
- `letter-spacing` règle l'espace entre les lettres et `text-shadow` ajoute une ombre au texte.

| Propriété | Valeur initiale |
|---|---|
| `font-style` | `normal` |
| `font-weight` | `normal` |
| `text-align` | `start` |
| `text-decoration` | `none` (trait) |
| `text-transform` | `none` |
| `letter-spacing` | `normal` |
| `text-shadow` | `none` |

---

### 2.2 Fonds et images

Comme vu au chapitre 07, la propriété `background-color` permet de colorer le fond d'un élément. Le CSS permet aussi d'y placer une image, sans utiliser l'élément `<img>`. Dans cette section, on voit comment choisir cette image (`background-image`), la répéter ou non (`background-repeat`), régler sa taille (`background-size`) et sa position (`background-position`).

On voit ensuite deux propriétés qui ne règlent pas un fond, mais qui s'emploient souvent avec des images : `opacity`, qui rend un élément transparent, et `object-fit`, qui adapte une image `<img>` à son cadre.

#### Prépare ton projet

Dans ton fichier `index.html`, ajoute un élément `<div>` vide juste après la fermeture du `<header>`, avec la classe `banner` pour pouvoir le cibler en CSS :

```html
<div class="banner"></div>
```

Cet élément ne contient rien : il sert uniquement de cadre à une image décorative.

#### Une image en fond : `background-image`

Pour décorer une zone avec une image sans qu'elle fasse partie du contenu de la page, c'est-à-dire sans ajouter d'élément `<img>` au DOM, on utilise la propriété `background-image`. Elle définit une ou plusieurs images comme arrière-plan d'un élément. On la déclare ainsi :

```css
background-image: url("chemin-de-l-image");
```

Le chemin relatif de l'image (voir le [chapitre 03, section 3](./03-liens-et-images.md#3-les-chemins-relatifs)) se place dans `url()`. Comme pour la police du chapitre 07, il se lit à partir du fichier CSS : `style.css` est dans `css/`, donc l'image `images/crepes.jpg` s'écrit `../images/crepes.jpg`.

Si on souhaite afficher la photo des crêpes dans le bandeau, on pourra déclarer ainsi :

```css
.banner {
  height: 200px;
  background-color: #fef3c7;
  background-image: url("../images/crepes.jpg");
}
```

Cette règle contient trois déclarations :

- `height: 200px;` donne une hauteur au bandeau. Sans hauteur, un élément vide n'occupe aucune place : le bandeau resterait invisible, même avec une image de fond. La propriété `height` (la hauteur) est présentée au chapitre 08 ;
- `background-color: #fef3c7;` définit une couleur de fond. Ici, elle sert de couleur de repli : elle s'affiche si l'image ne charge pas, et sur les zones que l'image ne couvre pas ;
- `background-image: url("../images/crepes.jpg");` définit l'image de fond.

Tu obtiens un bandeau de 200 px de haut, avec l'image affichée à sa taille d'origine à partir du coin supérieur gauche, répétée si le bandeau est plus large qu'elle.

MDN donne trois recommandations pour les images de fond :

- les navigateurs ne transmettent aucune information sur les images de fond aux lecteurs d'écran : si l'image porte une information essentielle, décris-la dans le document ;
- vérifie que le texte placé sur l'image reste lisible, c'est-à-dire que son contraste avec l'image est suffisant ;
- définis toujours une `background-color` de repli, comme dans l'exemple ci-dessus.

La photo des crêpes est ici décorative, et ta page n'a pas de texte par-dessus.

**Essaie :** remplace `../images/crepes.jpg` par `images/crepes.jpg` : le chemin est faux, l'image disparaît et la couleur de repli s'affiche. Remets ensuite le bon chemin.

Référence : [`background-image`](https://developer.mozilla.org/fr/docs/Web/CSS/background-image) (MDN).

#### Répéter ou non : `background-repeat`

Une image de fond plus petite que sa zone est répétée pour la couvrir, comme un carrelage. Pour choisir si l'image se répète, et dans quel sens, on utilise la propriété `background-repeat`. On la déclare ainsi :

```css
background-repeat: valeur;
```

Les valeurs courantes :

- `repeat` : répétition horizontale et verticale. C'est la valeur initiale, d'où la répétition de l'image dans l'exemple précédent quand la fenêtre est plus large qu'elle ;
- `no-repeat` : une seule image ;
- `repeat-x` : répétition horizontale seulement ;
- `repeat-y` : répétition verticale seulement.

D'autres valeurs existent ; elles sont décrites sur la page MDN de la propriété.

Si on souhaite n'afficher la photo des crêpes qu'une seule fois dans le bandeau, on pourra déclarer ainsi :

```css
.banner {
  height: 200px;
  background-color: #fef3c7;
  background-image: url("../images/crepes.jpg");
  background-repeat: no-repeat;
}
```

Tu obtiens une seule photo dans le coin supérieur gauche du bandeau, avec la couleur de fond sur le reste de la surface.

**Essaie :** remplace `no-repeat` par `repeat-x`, puis par `repeat`. Pour voir la répétition verticale, passe ensuite la hauteur du bandeau à `1000px` et essaie `repeat-y`.

Référence : [`background-repeat`](https://developer.mozilla.org/fr/docs/Web/CSS/background-repeat) (MDN).

#### Adapter la taille : `background-size`

Par défaut, une image de fond garde sa taille naturelle, qui ne correspond pas forcément à celle de la zone qu'elle décore : trop petite, elle laisse du vide ou se répète ; trop grande, elle est rognée. Pour régler la taille de l'image de fond, on utilise la propriété `background-size`. On peut la déclarer de trois façons.

Première façon, avec une largeur et une hauteur :

```css
background-size: largeur hauteur;
```

La largeur et la hauteur peuvent être :

- une valeur avec une unité (par exemple `300px`) ;
- un pourcentage de la zone du fond (par exemple `50%`). Par défaut, cette zone est celle du contenu de l'élément avec son padding, sans la bordure : avec `50%` en largeur, l'image occupe la moitié de la largeur de cette zone ;
- `auto` : la dimension se calcule automatiquement afin de conserver les proportions de l'image.

Deuxième façon, avec une seule valeur. Dans ce cas, c'est la largeur qui est réglée, et la hauteur sera `auto` : `background-size: largeur;`.

Troisième façon, avec un mot-clé : `cover` ou `contain`.

- `cover` : l'image est agrandie ou réduite, sans déformation, jusqu'à couvrir entièrement la zone, sans laisser de vide. Un seul côté de l'image colle alors à la zone, et l'autre dépasse : ce qui dépasse est rogné. Si la zone est plus allongée que l'image, la largeur colle et la hauteur est rognée ; si elle est plus haute, c'est l'inverse. La partie conservée se choisit avec `background-position`, vu juste après (par défaut, le coin supérieur gauche) ;
- `contain` : l'image est agrandie ou réduite, sans déformation, jusqu'à tenir entièrement dans la zone ; si la zone est plus grande, l'image est répétée, sauf avec `no-repeat`.

Si on ne la déclare pas, la propriété `background-size` prend par défaut sa valeur initiale, `auto auto` : l'image garde alors sa taille naturelle.

Si on souhaite que la photo remplisse tout le bandeau, on pourra déclarer ainsi :

```css
.banner {
  height: 200px;
  background-color: #fef3c7;
  background-image: url("../images/crepes.jpg");
  background-repeat: no-repeat;
  background-size: cover;
}
```

Tu obtiens une photo qui occupe toute la largeur du bandeau. Le bandeau est beaucoup plus large que haut : la photo, agrandie pour couvrir la largeur, dépasse en hauteur et elle est rognée en bas. Tu vois donc le haut de la photo, puisque la position par défaut est le coin supérieur gauche. La section suivante règle ce point.

**Essaie :** remplace `cover` par `contain` : toute la photo est visible, à la hauteur du bandeau, avec la couleur de fond sur le reste de la largeur. Essaie ensuite `300px`, puis `50% auto`.

Référence : [`background-size`](https://developer.mozilla.org/fr/docs/Web/CSS/background-size) (MDN).

#### Choisir la partie visible : `background-position`

Par défaut, une image de fond se place dans le coin supérieur gauche de sa zone. Si elle est plus grande que la zone, on n'en voit qu'une partie ; si elle est plus petite, elle laisse du vide autour. Pour choisir où l'image se place dans sa zone, et donc quelle partie on garde, on utilise la propriété `background-position`. On la déclare ainsi :

```css
background-position: horizontale verticale;
```

La première valeur règle la position horizontale, la seconde la position verticale. Chacune peut être :

- un mot-clé : `left`, `center` ou `right` pour l'horizontale ; `top`, `center` ou `bottom` pour la verticale ;
- une valeur avec une unité (par exemple `20px`) : l'image est décalée de cette distance depuis le bord gauche (horizontale) ou le bord haut (verticale) de la zone ;
- un pourcentage (par exemple `25%`) : `0%` aligne le bord gauche (ou haut) de l'image avec celui de la zone, `50%` centre l'image et `100%` aligne son bord droit (ou bas) avec celui de la zone.

Avec une seule valeur déclarée, l'autre direction vaut `50%` : elle est centrée. Par exemple, `top` équivaut à `top center`. En déclarant `center` tout seul, on centre l'image dans les deux directions, ce qui équivaut à `background-position: center center`. D'autres écritures existent (avec trois ou quatre valeurs) ; elles sont décrites sur la page MDN de la propriété.

Si on ne la déclare pas, la propriété `background-position` prend par défaut sa valeur initiale, `0% 0%` (écrite aussi `left top`) : l'image est placée dans le coin supérieur gauche de sa zone.

Si on souhaite garder le centre de la photo dans le bandeau, on pourra déclarer ainsi :

```css
.banner {
  height: 200px;
  background-color: #fef3c7;
  background-image: url("../images/crepes.jpg");
  background-repeat: no-repeat;
  background-size: cover;
  background-position: center;
}
```

Tu obtiens le centre de la photo dans le bandeau : la partie rognée se répartit entre le haut et le bas.

**Essaie :** remplace `center` par `top`, puis par `bottom`, puis par `25% 75%`.

Référence : [`background-position`](https://developer.mozilla.org/fr/docs/Web/CSS/background-position) (MDN).

#### Rendre un élément transparent : `opacity`

Pour atténuer un élément, par exemple pour le rendre moins marquant ou laisser voir ce qui se trouve derrière lui, on le rend partiellement transparent. Pour cela, on utilise la propriété `opacity`. On la déclare ainsi :

```css
opacity: valeur;
```

La valeur peut être :

- un nombre de `0` (totalement transparent, donc invisible) à `1` (totalement opaque) ;
- un pourcentage de `0%` à `100%`, sur la même échelle.

Une valeur en dehors de cet intervalle est ramenée à la limite la plus proche. Si on ne la déclare pas, la propriété `opacity` prend par défaut sa valeur initiale, `1` : l'élément est opaque.

L'opacité s'applique à l'élément dans son ensemble, avec tout son contenu : l'élément et ce qu'il contient sont atténués ensemble. Un élément à `opacity: 0` est invisible, mais il reste dans le DOM : on peut toujours cliquer dessus. Pour retirer vraiment un élément de la page, on utilise `display: none`, vu plus bas.

Si on souhaite adoucir le bandeau, on ajoute la déclaration `opacity: 0.6;` à sa règle :

```css
.banner {
  height: 200px;
  background-color: #fef3c7;
  background-image: url("../images/crepes.jpg");
  background-repeat: no-repeat;
  background-size: cover;
  background-position: center;
  opacity: 0.6;
}
```

Tu obtiens un bandeau à 60 % d'opacité : le fond blanc de la page transparaît à travers la photo.

Si on réduit l'opacité d'un texte, il faut vérifier qu'il reste lisible sur son fond.

**Essaie :** applique `opacity: 0.5;` à `figure` : l'image et sa légende deviennent semi-transparentes ensemble, parce que l'opacité s'applique à l'élément avec tout son contenu. Retire ensuite cette règle.

Référence : [`opacity`](https://developer.mozilla.org/fr/docs/Web/CSS/opacity) (MDN).

#### Adapter une image HTML à son cadre : `object-fit`

Quand on impose une largeur et une hauteur à un élément `<img>`, les proportions de l'image peuvent ne plus correspondre à celles du fichier : elle est alors étirée et déformée. Pour choisir comment l'image s'adapte à son cadre, on utilise la propriété `object-fit`. On la déclare ainsi :

```css
object-fit: valeur;
```

La valeur est l'un de ces mots-clés :

- `fill` : l'image est étirée pour remplir tout le cadre, sans conserver ses proportions ;
- `contain` : les proportions sont conservées et l'image tient entièrement dans le cadre ;
- `cover` : les proportions sont conservées, le cadre est entièrement rempli et ce qui dépasse est rogné ;
- `none` : l'image n'est pas redimensionnée ;
- `scale-down` : l'image est redimensionnée comme avec `none` ou avec `contain`, selon ce qui donne le résultat le plus petit.

Si on ne la déclare pas, la propriété `object-fit` prend par défaut sa valeur initiale, `fill` : l'image est étirée pour remplir son cadre.

Cette propriété s'applique à l'élément `<img>`, alors que `background-size` s'applique à une image de fond : `cover` et `contain` ont un sens proche dans les deux cas. Elle s'applique aussi à d'autres éléments, comme `<video>` ; pour en savoir plus, voir la page MDN de la propriété.

Si on souhaite afficher la photo des crêpes dans un cadre carré, on commence par donner une largeur et une hauteur à l'image, sans `object-fit` :

```css
figure img {
  width: 300px;
  height: 300px;
}
```

Tu obtiens une photo étirée dans un carré, donc déformée : c'est le comportement de `fill`. Ajoute `object-fit` :

```css
figure img {
  width: 300px;
  height: 300px;
  object-fit: cover;
}
```

Tu obtiens un carré de 300 px rempli par la photo, sans déformation, rognée sur les côtés.

**Essaie :** remplace `cover` par `contain`, puis par `none`, puis par `scale-down`.

Référence : [`object-fit`](https://developer.mozilla.org/fr/docs/Web/CSS/object-fit) (MDN).

#### Ce qu'il faut retenir sur les fonds

- `background-image` ajoute une image de fond, sans élément `<img>` ; `background-repeat`, `background-size` et `background-position` règlent sa répétition, sa taille et sa place ;
- la propriété `background-color` sert de couleur de repli quand l'image ne se charge pas ;
- `opacity` rend un élément partiellement transparent, avec tout son contenu ;
- `object-fit` règle la façon dont l'image d'un élément `<img>` s'adapte à son cadre.

| Propriété | Valeur initiale |
|---|---|
| `background-image` | `none` |
| `background-repeat` | `repeat` |
| `background-size` | `auto auto` |
| `background-position` | `0% 0%` |
| `opacity` | `1` |
| `object-fit` | `fill` |

---

### 2.3 Les listes et le curseur

#### Les puces : `list-style`

Par défaut, une liste affiche des puces rondes (liste à puces) ou des numéros (liste numérotée). Pour changer l'apparence de ces marqueurs, on utilise la propriété `list-style`. On la déclare ainsi :

```css
list-style: type position image;
```

- `type` : la forme du marqueur, par exemple `disc` (disque plein), `circle` (cercle vide), `square` (carré plein), `decimal` (nombres décimaux, à partir de 1), `lower-roman` (chiffres romains en minuscules) ou `none` (aucun marqueur) ;
- `position` : `outside` (le marqueur se place à l'extérieur du texte) ou `inside` (le marqueur se place à l'intérieur du bloc de texte) ;
- `image` : une image à la place du marqueur, écrite `url("chemin-de-l-image")`.

La propriété accepte une, deux ou trois valeurs, dans n'importe quel ordre. Une valeur omise reprend son défaut : `disc` pour le type, `outside` pour la position, `none` pour l'image. Si on ne la déclare pas, la propriété `list-style` prend par défaut ses valeurs initiales : `disc`, `outside` et `none`.

Si on souhaite des puces carrées pour les ingrédients et des chiffres romains pour les étapes, on pourra déclarer ainsi :

```css
ul {
  list-style: square;
}

ol {
  list-style: lower-roman;
}
```

Tu obtiens des puces carrées pour la liste des ingrédients, et les étapes de la recette numérotées i, ii, iii, iv.

> À savoir : `list-style: none` supprime les puces, mais sur Safari, un lecteur d'écran peut alors cesser d'annoncer l'élément comme une liste. L'accessibilité est traitée au chapitre 15.

**Essaie :** pour la liste des ingrédients, remplace `square` par `disc`, par `circle`, puis par `none`. Pour la liste des étapes, remplace `lower-roman` par `decimal`, puis par `square`. Écris ensuite `list-style: square inside;` sur l'une des deux listes : les puces se placent à l'intérieur du bloc de texte. Compare chaque résultat avec le précédent.

Référence : [`list-style`](https://developer.mozilla.org/fr/docs/Web/CSS/list-style) (MDN).

#### Le curseur : `cursor`

Le pointeur de la souris change de forme selon ce qu'il survole : une flèche, une main sur un lien, un trait vertical sur du texte. Pour choisir la forme du pointeur au survol d'un élément, on utilise la propriété `cursor`. On la déclare ainsi :

```css
cursor: mot-clé;
```

Parmi les mots-clés possibles, on rencontre couramment :

- `auto` : le navigateur détermine le curseur à afficher en fonction du contexte ;
- `default` : le curseur par défaut de la plateforme, généralement une flèche ;
- `pointer` : un pointeur qui indique un lien, généralement une main ;
- `text` : le pointeur indique que le texte peut être sélectionné ;
- `help` : le pointeur indique qu'une aide est disponible ;
- `wait` : le programme est occupé, ce qui empêche toute interaction ;
- `not-allowed` : le pointeur indique que quelque chose ne peut pas être fait ;
- `grab` : le pointeur indique que le contenu peut être attrapé.

D'autres valeurs existent, dont une image personnalisée écrite avec `url()` ; elles sont décrites sur la page MDN de la propriété. Si on ne la déclare pas, la propriété `cursor` prend par défaut sa valeur initiale, `auto` : le navigateur choisit selon le contexte.

Si on souhaite signaler qu'une aide est disponible quand le pointeur survole les notes, on pourra déclarer ainsi :

```css
.note {
  cursor: help;
}
```

Tu obtiens un pointeur d'aide au survol des paragraphes qui ont la classe `note`.

La propriété ne change que l'apparence du pointeur : elle ne rend pas un élément cliquable. MDN indique que le curseur doit informer des opérations possibles avec la souris à l'emplacement actuel. Par cohérence, on évite donc d'afficher une main (`pointer`) sur un élément qui ne réagit pas au clic.

**Essaie :** remplace `help` par `not-allowed`, puis par `grab`, puis par `wait`, en survolant la note avec la souris.

Référence : [`cursor`](https://developer.mozilla.org/fr/docs/Web/CSS/cursor) (MDN).

#### Ce qu'il faut retenir sur les listes et le curseur

- `list-style` règle l'apparence des marqueurs d'une liste : leur type, leur position et une éventuelle image ;
- `cursor` règle la forme du pointeur de la souris au survol d'un élément ; il ne rend pas l'élément cliquable.

| Propriété | Valeur initiale |
|---|---|
| `list-style` | `disc` (type), `outside` (position), `none` (image) |
| `cursor` | `auto` |

---

## 3. L'affichage et la position

Cette section regroupe les propriétés qui règlent comment les éléments s'affichent et où ils se placent.

---

### 3.1 L'affichage

Au chapitre 08, tu as vu que le navigateur place chaque élément dans une boîte, et qu'il existe deux familles de boîtes : les boîtes en bloc, qui commencent sur une nouvelle ligne, et les boîtes en ligne, qui s'insèrent dans le texte (voir le [chapitre 08, section 1](./08-box-model.md#une-page-est-un-ensemble-de-boîtes-emboîtées)).

Cette section présente les propriétés qui règlent l'affichage de ces boîtes : `display`, qui permet de changer leur famille et de retirer complètement un élément de la page, `visibility`, qui masque un élément en gardant sa place, et `overflow`, qui règle ce qui se passe quand un contenu dépasse la zone qui lui est réservée.

#### Bloc, ligne et bloc en ligne : `display`

Un élément se comporte selon son type d'affichage : une boîte en bloc passe à la ligne, une boîte en ligne reste dans le texte. Par exemple, un paragraphe est une boîte en bloc, alors qu'un lien est une boîte en ligne. On a pourtant parfois besoin de changer ce comportement : afficher côte à côte des éléments qui passent normalement à la ligne, ou empiler des éléments qui se placent normalement sur la même ligne. Pour changer le type d'affichage d'un élément, on utilise la propriété `display`. On la déclare ainsi :

```css
display: valeur;
```

Parmi les valeurs possibles, on rencontre couramment :

- `block` : l'élément génère une boîte de bloc, avec des retours à la ligne avant et après ;
- `inline` : l'élément génère une boîte en ligne, sans retour à la ligne : l'élément suivant se place sur la même ligne s'il y a de la place ;
- `inline-block` : l'élément génère une boîte de bloc qui s'insère dans le contenu environnant comme une seule boîte en ligne : elle reste à côté de ses voisines, tout en se comportant comme une boîte de bloc ;
- `none` : l'élément n'est pas affiché (voir la sous-section suivante).

`display` accepte d'autres valeurs, qui seront abordées plus loin dans le cours. Si on ne la déclare pas, la propriété `display` prend par défaut sa valeur initiale, `inline`. Le navigateur applique toutefois ses propres styles par défaut à de nombreux éléments : un paragraphe, par exemple, s'affiche déjà en bloc.

Si on souhaite empiler les deux liens de la navigation, on pourra déclarer ainsi :

```css
nav a {
  display: block;
}
```

Tu obtiens les deux liens l'un sous l'autre, chacun sur sa ligne.

Si on souhaite que les liens restent côte à côte tout en se comportant comme des boîtes, avec de l'espace autour du texte (le `padding` est expliqué au [chapitre 08, section 3](./08-box-model.md#3-padding-border-et-margin)), on pourra déclarer ainsi :

```css
nav a {
  display: inline-block;
  padding: 0.5rem 1rem;
  background-color: #dbeafe;
}
```

Tu obtiens deux boutons bleu clair côte à côte, avec de l'espace autour du texte.

Une boîte `inline-block` se place dans la ligne comme du texte : `text-align: center` appliqué à `<nav>`, vu plus haut, la centre donc aussi.

**Essaie :** remplace `inline-block` par `block`, puis par `inline`, et compare l'effet du fond bleu clair dans les trois cas. Ajoute ensuite `text-align: center;` dans une règle `nav`, et observe la position des liens dans les trois cas. Retire enfin ces règles.

Référence : [`display`](https://developer.mozilla.org/fr/docs/Web/CSS/display) (MDN).

#### Retirer un élément de l'affichage : `display: none`

Pour qu'un élément n'apparaisse pas sur la page, on pourrait supprimer son code HTML. Mais on peut préférer le masquer en CSS, car son code reste dans le fichier HTML et il peut être réaffiché plus tard sans toucher au HTML : il suffit de retirer ou de modifier une règle CSS. C'est ce qu'on fait, par exemple, pour un menu qui ne s'affiche qu'après un clic, une fenêtre qui s'ouvre ou un message d'erreur qui n'apparaît qu'en cas de saisie incorrecte. Le HTML contient alors tous ces éléments dès le départ, et le CSS choisit ce qui est visible.

Pour retirer complètement un élément de l'affichage, sans qu'il occupe de place, on donne la valeur `none` à la propriété `display`, vue juste avant :

```css
display: none;
```

Avec cette valeur, l'élément n'a aucun effet sur la mise en page : le document est rendu comme si l'élément n'existait pas. Tous ses descendants sont également masqués, et les lecteurs d'écran ne les annoncent plus. Pour qu'un élément garde sa place sans rien afficher, on utilise plutôt la propriété `visibility`, présentée plus bas.

Si on souhaite masquer les notes, on pourra déclarer ainsi :

```css
.note {
  display: none;
}
```

Tu obtiens une page sans les deux paragraphes de classe `note`, et sans le vide qu'ils laissaient.

**Essaie :** retire la règle pour faire réapparaître les notes.

#### Masquer en gardant la place : `visibility`

Parfois, un élément doit être caché sans que le reste de la page ne bouge : sa place reste réservée. Pour cela, on utilise la propriété `visibility`. On la déclare ainsi :

```css
visibility: valeur;
```

Parmi les valeurs possibles :

- `visible` : la boîte est visible ;
- `hidden` : la boîte est invisible, mais continue d'affecter la disposition comme d'habitude : l'espace qu'elle occupait est conservé.

D'autres valeurs existent, comme `collapse`, qui concerne surtout les lignes et les colonnes d'un tableau ; elles sont décrites sur la page MDN de la propriété. Si on ne la déclare pas, la propriété `visibility` prend par défaut sa valeur initiale, `visible`.

Si on souhaite cacher les notes tout en conservant la mise en page, on pourra déclarer ainsi :

```css
.note {
  visibility: hidden;
}
```

Tu obtiens des notes invisibles, mais un vide à leur place : les éléments qui suivent ne remontent pas.

La différence avec `display: none` tient donc à la place de l'élément. Avec `display: none`, l'élément disparaît de la mise en page et les éléments qui suivent prennent sa place. Avec `visibility: hidden`, l'élément est invisible mais garde sa place, et les éléments qui suivent restent où ils étaient. Dans les deux cas, les lecteurs d'écran n'annoncent plus l'élément caché ni ses descendants.

**Essaie :** compare `visibility: hidden` et `display: none` sur `.note` en observant si le texte « Une pincée de sel suffit » laisse un vide. Retire ensuite la règle.

Référence : [`visibility`](https://developer.mozilla.org/fr/docs/Web/CSS/visibility) (MDN).

#### Limiter la zone : `overflow`

Quand on donne une hauteur fixe à une boîte, son contenu peut être plus grand que la zone réservée : un texte long dans une boîte trop basse, par exemple, dépasse vers le bas. C'est le cas d'une zone de conditions d'utilisation, ou d'une liste de messages, qui occupe une hauteur donnée alors que son contenu est bien plus long. On dit alors que le contenu déborde. Pour choisir ce qui se passe quand un contenu dépasse la boîte de son élément, on utilise la propriété `overflow`. On la déclare ainsi :

```css
overflow: valeur;
```

Parmi les valeurs possibles :

- `visible` : le contenu qui déborde n'est pas coupé et peut être visible en dehors de la boîte de l'élément ;
- `hidden` : le contenu qui déborde est coupé à la bordure de l'élément (le padding reste visible) et masqué, sans barre de défilement ;
- `scroll` : le contenu est coupé, et les barres de défilement sont toujours affichées, que le contenu déborde ou non ;
- `auto` : le contenu est coupé, et des barres de défilement apparaissent lorsqu'il déborde ;
- `clip` : le contenu qui déborde est coupé et n'est pas visible, sans défilement.

Avec une seule valeur, elle s'applique dans les deux directions ; avec deux valeurs, la première concerne l'horizontale et la seconde la verticale. Si on ne la déclare pas, la propriété `overflow` prend par défaut sa valeur initiale, `visible`.

Si on souhaite réserver une hauteur fixe à l'article « Notes » et y faire défiler le contenu, on pourra déclarer ainsi :

```css
#notes {
  height: 5rem;
  overflow: auto;
}
```

La ligne `height` fixe la hauteur de la zone (voir le chapitre 08). Tu obtiens une zone de 5 rem de haut, avec une barre de défilement pour atteindre ce qui dépasse.

Une remarque sur l'accessibilité : dans certains navigateurs, les zones de contenu défilantes ne sont pas atteignables au clavier, donc une personne qui n'utilise que le clavier ne peut pas les faire défiler. L'accessibilité est traitée au chapitre 15. Avec `clip`, un champ de formulaire ou un lien coupé reste atteignable au clavier sans être défilé dans la vue, ce qui le rend inaccessible : on évite donc `clip` pour ce type de contenu.

**Essaie :** remplace `auto` par `hidden` (la fin de l'article est rognée), puis par `scroll`, puis par `visible` (le contenu déborde sur ce qui suit). Retire ensuite la règle.

Référence : [`overflow`](https://developer.mozilla.org/fr/docs/Web/CSS/overflow) (MDN).

#### Ce qu'il faut retenir sur l'affichage

- `display` change le type d'affichage d'un élément : `block`, `inline`, `inline-block` ou `none` ;
- `display: none` retire l'élément de la mise en page ; `visibility: hidden` le cache mais conserve sa place ;
- `overflow` règle ce qui se passe quand un contenu dépasse la boîte de son élément : `visible`, `hidden`, `scroll`, `auto` ou `clip`.

| Propriété | Valeur initiale |
|---|---|
| `display` | `inline` |
| `visibility` | `visible` |
| `overflow` | `visible` |

---

### 3.2 La position

Le **flux normal** d'une page HTML place les éléments les uns après les autres, dans l'ordre du code : les boîtes en bloc se suivent de haut en bas, et les boîtes en ligne s'insèrent dans le texte (voir la [section 3.1](#31-laffichage)). C'est le comportement par défaut, mais on a parfois besoin d'un autre : poser une petite étiquette, comme la mention « Facile » d'une recette, dans le coin d'un article, garder un en-tête visible quand la page défile, ou décaler légèrement un élément. Pour cela, on utilise la propriété `position`, qui permet de décaler un élément par rapport à sa place normale ou de le sortir du flux.

#### Prépare ton projet

Pour tester la position, la page doit pouvoir défiler. Réduis la hauteur de la fenêtre ou agrandis le zoom du navigateur (Ctrl et + sous Windows et Linux, Cmd et + sous macOS), jusqu'à ce que la page défile. Si tu as gardé des règles d'essai de la section 3.1 (par exemple sur `nav a`, `.note` ou `#notes`), retire-les.

Dans ton fichier `index.html`, ajoute un élément `<span>` avec la classe `badge`, pour pouvoir le cibler en CSS. Place-le à l'intérieur de l'article « Crêpes », juste après la balise ouvrante `<article id="crepes">` :

```html
<span class="badge">Facile</span>
```

#### Les valeurs de `position`

Dans le flux normal, la place d'un élément dépend de celle des éléments qui le précèdent : on ne choisit pas où il apparaît. Pour changer cela, on utilise la propriété `position`. Elle définit comment un élément est placé : à sa place habituelle, décalé par rapport à elle, ou à un endroit choisi, par rapport à la fenêtre ou à un élément qui le contient, avec ou sans espace réservé dans la page. On la déclare ainsi :

```css
position: valeur;
```

Parmi les valeurs possibles :

- `static` : l'élément est placé selon le flux normal. C'est la valeur par défaut : tant qu'on ne déclare pas `position`, tous les éléments sont `static` ;
- `relative` : l'élément est d'abord placé selon le flux normal, puis on peut le décaler par rapport à cette place. Les autres éléments ne bougent pas : l'espace d'origine reste réservé ;
- `absolute` : l'élément est retiré du flux normal et n'occupe plus de place : les éléments suivants se placent comme s'il n'existait pas. Il est ensuite placé par rapport à un élément de référence, expliqué plus bas ;
- `fixed` : l'élément est lui aussi retiré du flux normal, mais il est placé par rapport à la zone d'affichage, c'est-à-dire la partie de la page visible dans la fenêtre du navigateur. Il reste donc au même endroit de la fenêtre quand on fait défiler la page ;
- `sticky` : l'élément est d'abord placé selon le flux normal. Quand on fait défiler la page, il reste ensuite collé à un bord de la fenêtre qu'on choisit, au lieu de disparaître en défilant.

Pour la suite, trois termes sont utiles. Le **parent** d'un élément est l'élément qui le contient directement ; ses **ancêtres** sont son parent, le parent de son parent, et ainsi de suite jusqu'à `<html>`. Un élément est dit **positionné** quand sa propriété `position` a une valeur autre que `static`.

Un élément `absolute` est placé par rapport à son plus proche ancêtre positionné. Par exemple, si un `<span>` se trouve dans un `<article>`, lui-même dans un `<main>`, le navigateur regarde d'abord l'`<article>`, puis le `<main>`, puis le `<body>`, et retient le premier qui est positionné. Si aucun ne l'est, l'élément est placé par rapport à la zone d'affichage située tout en haut de la page.

On procède donc le plus souvent en deux temps : on donne `position: relative` à l'élément qui doit servir de repère (sans le décaler, il reste à sa place normale), puis `position: absolute` à l'élément à placer à l'intérieur de celui-ci. Les décalages de l'élément `absolute` se mesurent alors depuis les bords du repère.

Pour toutes les valeurs sauf `static`, ce sont les propriétés `top`, `right`, `bottom` et `left` qui indiquent le décalage ; elles sont présentées juste après.

#### Les décalages : `top`, `right`, `bottom`, `left`

Une fois qu'un élément est positionné, on indique de combien le décaler avec quatre propriétés, une par bord. Chacune règle la distance entre un bord de l'élément et le même bord de sa référence, c'est-à-dire l'endroit par rapport auquel il est placé :

- `top` : la distance par rapport au bord haut ;
- `right` : la distance par rapport au bord droit ;
- `bottom` : la distance par rapport au bord bas ;
- `left` : la distance par rapport au bord gauche.

On les déclare ainsi :

```css
top: valeur;
right: valeur;
bottom: valeur;
left: valeur;
```

Chacune accepte :

- une valeur avec une unité, négative, nulle ou positive, par exemple `1rem`, `20px` ou `-40px` ;
- un pourcentage de la hauteur du bloc englobant (pour `top` et `bottom`), ou de sa largeur (pour `left` et `right`) ;
- `auto` : aucun décalage n'est imposé de ce côté.

Si on ne les déclare pas, chaque propriété prend par défaut sa valeur initiale, `auto`.

Le signe de la valeur change le sens du décalage. Une valeur positive éloigne le bord de l'élément du bord de la référence, vers l'intérieur de celle-ci. Une valeur négative le déplace dans l'autre sens, vers l'extérieur. Par exemple, `top: 1rem` place le bord haut de l'élément à 1 rem sous le bord haut de la référence, et `top: -40px` le place 40 px au-dessus.

Ces propriétés n'ont d'effet que sur un élément positionné : sur un élément `static`, elles n'ont aucun effet. La référence dépend de la valeur de `position` :

- avec `relative`, la référence est la place normale de l'élément, et le décalage se mesure à partir de cette position : `top: 1rem` descend l'élément de 1 rem, `bottom: 1rem` le remonte de 1 rem, `left: 1rem` le décale de 1 rem vers la droite, `right: 1rem` de 1 rem vers la gauche ;
- avec `absolute`, la référence est le repère de l'élément (son plus proche ancêtre positionné), et la distance se mesure entre le bord de l'élément et le bord intérieur correspondant du repère : `top: 0; right: 0;` colle le coin supérieur droit de l'élément au coin supérieur droit du repère ;
- avec `fixed`, c'est la même chose, mais la référence est la zone d'affichage de la fenêtre ;
- avec `sticky`, ces propriétés indiquent la distance à partir de laquelle l'élément se colle : elles sont expliquées dans la sous-section de `sticky`.

#### Décaler : `position: relative`

Pour décaler légèrement un élément par rapport à sa place normale, sans que les éléments voisins bougent, on lui donne `position: relative`, puis on indique le décalage avec `top`, `right`, `bottom` ou `left`.

Si on souhaite décaler les notes de 0,5 rem vers le bas et de 1 rem vers la droite, on pourra déclarer ainsi :

```css
.note {
  position: relative;
  top: 0.5rem;
  left: 1rem;
}
```

- `position: relative` : l'élément est placé selon le flux normal, et peut maintenant être décalé ;
- `top: 0.5rem` : le bord haut de l'élément se place à 0,5 rem sous sa position normale ;
- `left: 1rem` : le bord gauche de l'élément se place à 1 rem à droite de sa position normale.

Tu obtiens les notes décalées de 0,5 rem vers le bas et de 1 rem vers la droite, par rapport à l'endroit où elles s'afficheraient normalement. L'espace d'origine reste réservé : les éléments voisins ne bougent pas.

**Essaie :** remplace `top: 0.5rem` par `bottom: 0.5rem` : le décalage se fait vers le haut. Mets ensuite `top: -0.5rem` et compare. Remplace enfin `left: 1rem` par `right: 1rem` : le décalage se fait vers la gauche. Retire la règle quand tu as terminé.

#### Sortir du flux : `position: absolute`

Pour poser un élément à un endroit précis d'une zone, par exemple une petite étiquette dans un coin, on le sort du flux avec `position: absolute`, puis on indique sa place avec `top`, `right`, `bottom` ou `left`. Ces décalages se mesurent depuis les bords de son repère, le plus proche ancêtre positionné. On donne donc d'abord `position: relative` au repère, puis `position: absolute` à l'élément à placer.

Si on souhaite placer l'étiquette « Facile » en haut à droite de l'article « Crêpes », on pourra déclarer ainsi :

```css
#crepes {
  position: relative;
}

.badge {
  position: absolute;
  top: 0;
  right: 0;
  padding: 0.25rem 0.5rem;
  background-color: #fde68a;
}
```

La règle `#crepes` :

- `position: relative` : l'article devient le repère de l'étiquette. Sans décalage, il reste à sa place normale.

La règle `.badge` :

- `position: absolute` : l'étiquette est retirée du flux et se place par rapport à son repère, l'article ;
- `top: 0` : le bord haut de l'étiquette colle au bord haut de l'article ;
- `right: 0` : le bord droit de l'étiquette colle au bord droit de l'article ;
- `padding: 0.25rem 0.5rem` : de l'espace autour du texte (voir le [chapitre 08, section 3](./08-box-model.md#3-padding-border-et-margin)) ;
- `background-color: #fde68a` : un fond jaune clair, pour que l'étiquette se distingue.

Tu obtiens l'étiquette dans le coin supérieur droit de l'article.

La règle `#crepes` est essentielle. Sans elle, aucun ancêtre n'est positionné : l'étiquette se placerait alors par rapport à la zone d'affichage située tout en haut de la page, et non plus dans l'article. L'étiquette n'occupe plus de place dans l'article : le texte se place comme si elle n'existait pas. Quand deux éléments se chevauchent, la propriété `z-index`, présentée plus bas, décide lequel est devant.

**Essaie :** supprime la règle `#crepes` pour voir l'étiquette changer de place, puis remets-la. Teste ensuite `top: 0; left: 0;` et `bottom: 0; right: 0;`.

#### Coller en défilant : `position: sticky`

Quand on fait défiler une page, ses éléments montent et sortent de la fenêtre. Pour qu'un élément reste visible malgré le défilement, par exemple un en-tête, on utilise `position: sticky` (« collant », en anglais).

Un élément `sticky` se comporte en deux temps :

1. au départ, il est à sa place normale et défile avec la page ;
2. quand il arrive à une certaine distance du bord de la fenêtre, il se colle et ne bouge plus, pendant que le reste de la page continue de défiler derrière lui.

Cette distance s'appelle le **seuil**. On la règle avec `top` pour le bord haut de la fenêtre (ou `right`, `bottom`, `left` pour les autres bords). Par exemple, avec `top: 0`, l'élément se colle dès qu'il touche le bord haut de la fenêtre.

Un en-tête est déjà tout en haut de la page : il se colle dès qu'on commence à défiler. Un élément placé plus bas défile d'abord normalement, puis se colle en arrivant au seuil.

Si on souhaite garder l'en-tête visible en haut de la fenêtre, on pourra déclarer ainsi :

```css
.site-header {
  position: sticky;
  top: 0;
  background-color: white;
}
```

- `position: sticky` : l'en-tête se colle quand on fait défiler la page ;
- `top: 0` : le seuil. L'en-tête se colle quand son bord haut touche le bord haut de la fenêtre ;
- `background-color: white` : un fond blanc, pour que le contenu qui défile derrière l'en-tête ne se voie pas à travers.

Tu obtiens un en-tête qui reste collé en haut de la fenêtre quand on fait défiler la page.

Sans seuil, le comportement ne se déclenche pas : si `top`, `right`, `bottom` et `left` valent tous `auto`, `sticky` se comporte comme `relative`.

**Essaie :** fais défiler la page : l'en-tête reste collé en haut. Retire ensuite `top: 0` et fais de nouveau défiler la page : l'en-tête défile avec le reste. Remets `top: 0`.

#### Fixer à la fenêtre : `position: fixed`

Pour qu'un élément reste toujours au même endroit de la fenêtre, quel que soit le défilement, par exemple un bouton ou une étiquette, on utilise `position: fixed` (« fixe », en anglais). Comme avec `absolute`, l'élément est retiré du flux et n'occupe plus de place. Mais il se place par rapport à la fenêtre, et non plus par rapport à un élément qui le contient. On règle sa place avec `top`, `right`, `bottom` et `left`, mesurés depuis les bords de la fenêtre.

La différence avec `sticky` : un élément `sticky` garde sa place dans la page et défile avec elle jusqu'au seuil, alors qu'un élément `fixed` ne défile jamais.

Si on souhaite que l'étiquette reste affichée dans le coin inférieur droit de la fenêtre, on pourra remplacer la règle `.badge` de la sous-section précédente par :

```css
.badge {
  position: fixed;
  bottom: 1rem;
  right: 1rem;
  padding: 0.25rem 0.5rem;
  background-color: #fde68a;
}
```

- `position: fixed` : l'étiquette est retirée du flux et se place par rapport à la fenêtre ;
- `bottom: 1rem` : le bord bas de l'étiquette se place à 1 rem au-dessus du bord bas de la fenêtre ;
- `right: 1rem` : le bord droit de l'étiquette se place à 1 rem à gauche du bord droit de la fenêtre ;
- `padding` et `background-color` : comme dans la sous-section précédente.

Tu obtiens l'étiquette dans le coin inférieur droit de la fenêtre : elle ne bouge plus quand on fait défiler la page.

**Essaie :** fais défiler la page : l'étiquette reste en bas à droite de la fenêtre. Remplace ensuite `fixed` par `absolute` : l'étiquette retourne dans l'article et défile avec lui. Remets enfin les déclarations de la sous-section `absolute` (`position: absolute; top: 0; right: 0;`) pour la suite.

#### Gérer la superposition : `z-index`

Quand deux éléments se chevauchent, par exemple une étiquette posée sur un en-tête, le navigateur doit choisir lequel s'affiche devant. On peut se représenter les éléments comme des feuilles posées les unes sur les autres : la propriété `z-index` règle leur ordre dans la pile. On la déclare ainsi :

```css
z-index: valeur;
```

La valeur peut être :

- `auto` : le niveau d'empilement de l'élément est `0` ;
- un nombre entier, c'est-à-dire sans virgule, positif, nul ou négatif (par exemple `10`, `0` ou `-1`) : les éléments qui se chevauchent avec un `z-index` plus élevé recouvrent ceux avec un `z-index` plus faible.

Si on ne la déclare pas, la propriété `z-index` prend par défaut sa valeur initiale, `auto`. Elle s'applique aux éléments positionnés ; sur un élément `static`, elle n'a pas d'effet.

Si on souhaite que l'en-tête collé reste devant l'étiquette quand on fait défiler la page, on pourra ajouter `z-index: 10` à sa règle :

```css
.site-header {
  position: sticky;
  top: 0;
  background-color: white;
  z-index: 10;
}
```

Les trois premières déclarations sont celles de la sous-section `sticky`. La dernière, `z-index: 10`, donne à l'en-tête un niveau d'empilement plus élevé que l'étiquette (qui est à `auto`, donc au niveau 0).

Tu obtiens un en-tête qui reste devant l'étiquette pendant le défilement.

**Essaie :** fais défiler la page : l'en-tête passe devant l'étiquette. Retire `z-index: 10` : l'étiquette repasse devant l'en-tête. Ajoute ensuite `z-index: 20;` à la règle `.badge` : l'étiquette est de nouveau devant, parce que 20 est plus grand que 10.

Références : [`position`](https://developer.mozilla.org/fr/docs/Web/CSS/position), [`top`](https://developer.mozilla.org/fr/docs/Web/CSS/top) et [`z-index`](https://developer.mozilla.org/fr/docs/Web/CSS/z-index) (MDN).

#### Ce qu'il faut retenir sur la position

- `position` définit comment un élément est placé : `static` (flux normal, valeur par défaut), `relative` (décalé par rapport à sa place normale, avec son espace d'origine réservé), `absolute` (retiré du flux, placé par rapport à son plus proche ancêtre positionné), `fixed` (retiré du flux, placé par rapport à la fenêtre) et `sticky` (se colle quand il atteint le seuil, au défilement) ;
- `top`, `right`, `bottom` et `left` règlent la distance entre un bord de l'élément et le même bord de sa référence ; ils n'ont aucun effet sur un élément `static` ;
- pour placer un élément `absolute` dans une zone, on donne `position: relative` à la zone, puis `position: absolute` à l'élément ;
- `z-index` règle l'ordre d'empilement des éléments positionnés qui se chevauchent : le niveau le plus élevé est devant.

| Propriété | Valeur initiale |
|---|---|
| `position` | `static` |
| `top`, `right`, `bottom`, `left` | `auto` |
| `z-index` | `auto` |

---

## 4. Pour aller plus loin

### Les propriétés du cours, par chapitre

| Propriété | Rôle | Où la trouver |
|---|---|---|
| `color`, `background-color` | couleur du texte, du fond | [chapitre 07, section 6](./07-css-premiers-pas.md#6-couleurs) |
| `font-family`, `font-size`, `line-height` | police, taille, interligne | [chapitre 07, section 8](./07-css-premiers-pas.md#8-mettre-le-texte-en-forme) |
| `font-style`, `font-weight`, `text-align`, `text-decoration`, `text-transform`, `letter-spacing`, `text-shadow` | le style du texte | [section 2.1](#21-le-texte) |
| `background-image`, `background-repeat`, `background-size`, `background-position`, `opacity`, `object-fit` | fonds, transparence, images | [section 2.2](#22-fonds-et-images) |
| `list-style`, `cursor` | puces, curseur | [section 2.3](#23-les-listes-et-le-curseur) |
| `display`, `visibility`, `overflow` | affichage | [section 3.1](#31-laffichage) |
| `position`, `top`, `right`, `bottom`, `left`, `z-index` | positionnement | [section 3.2](#32-la-position) |
| `width`, `height`, `max-width`, `padding`, `margin`, `border`, `border-radius`, `box-shadow`, `box-sizing` | la boîte d'un élément | [chapitre 08](./08-box-model.md) |

### Il en existe beaucoup d'autres

Ce chapitre ne couvre pas toutes les propriétés CSS : il y en a beaucoup d'autres, que tu rencontreras selon tes besoins. La liste complète est dans l'[index alphabétique des propriétés CSS](https://developer.mozilla.org/fr/docs/Web/CSS/Reference/Properties) de MDN. Quand tu en croises une que tu ne connais pas, ou que tu cherches comment obtenir un effet, la référence est cette documentation.

Les pages de propriétés ont le plus souvent le même plan, que tu peux lire de haut en bas :

1. un exemple interactif ;
2. la syntaxe, avec la liste des valeurs possibles ;
3. une description, parfois suivie de remarques d'accessibilité ;
4. la définition formelle, avec la valeur initiale et les éléments concernés ;
5. des exemples ;
6. la compatibilité avec les navigateurs.

### Quelques pièges à connaître

- **`sticky` et ses ancêtres.** Un élément `sticky` se colle par rapport à son plus proche ancêtre qui a un mécanisme de défilement, c'est-à-dire un `overflow` à `hidden`, `scroll` ou `auto`. Si un de ses ancêtres a une telle règle, l'élément ne se colle plus à la fenêtre comme prévu. Un élément `sticky` reste aussi collé seulement tant que le bloc qui le contient est visible : quand le bas de ce bloc arrive, il repart avec lui.
- **`z-index` et les éléments contenus.** Quand on donne à un élément un `z-index` entier, il forme un groupe avec les éléments qu'il contient : leurs `z-index` ne sont comparés qu'entre eux, et non à ceux des éléments extérieurs au groupe. MDN appelle ce groupe un contexte d'empilement. Ainsi, un élément à `z-index: 999` dans un parent à `z-index: 1` reste derrière un élément extérieur à `z-index: 5`. Si un `z-index` élevé semble sans effet, regarde le `z-index` des éléments qui le contiennent.

---

## À toi de jouer

Les exercices partent du projet à la fin du chapitre 08. Les exercices 1 à 5 portent sur la section 2, les exercices 6 à 10 sur la section 3. Écris les règles CSS de chaque exercice dans le fichier `css/style.css`, et les modifications de HTML dans `index.html`. Les corrigés sont dans le fichier de corrigés.

### Exercice 1 : le texte

Dans `css/style.css`, mets en forme le texte de la page :

- centre le titre `h1`, écarte légèrement ses lettres et ajoute-lui une ombre légère ;
- mets les liens de la navigation en gras et en majuscules ;
- souligne les titres `h3`.

Critère : le titre est centré, `letter-spacing` a une valeur positive avec une unité, l'ombre a un décalage, un flou et une couleur, les liens sont en gras et en majuscules, les titres « Ingrédients » et « Préparation » sont soulignés, et le HTML contient toujours « Accueil » et « Contact » avec une majuscule initiale seulement.

### Exercice 2 : un bandeau

Crée un bandeau de 200 px de haut avec la photo des crêpes, qui remplit toute la largeur sans se répéter et dont on voit le centre. Si tu ne l'as pas déjà fait à la section 2, ajoute d'abord l'élément HTML nécessaire.

Critère : le HTML contient une `<div>` vide avec la classe `banner`, la règle `.banner` utilise `background-image`, `background-repeat`, `background-size` et `background-position`, et une `background-color` sert de repli.

### Exercice 3 : une image dans un cadre

Affiche la photo de la recette de crêpes dans un cadre de 250 px sur 250 px, sans la déformer, de façon que le cadre soit entièrement rempli.

Critère : la photo est rognée, pas étirée, le cadre mesure 250 px sur 250 px, et la règle utilise la propriété `object-fit`.

### Exercice 4 : les puces

Change les marqueurs des deux listes de la recette : des cercles vides pour les ingrédients, et des chiffres romains majuscules pour les étapes.

Critère : la liste d'ingrédients affiche des cercles vides, la liste d'étapes affiche I, II, III, IV, et les deux changements sont écrits avec la propriété `list-style` ou `list-style-type` (cherche la valeur des chiffres romains majuscules dans MDN).

### Exercice 5 : opacité et curseur

Rends le bandeau à moitié transparent. Change aussi le pointeur au survol des notes pour indiquer qu'une aide est disponible.

Critère : le bandeau est à moitié transparent, le fond de la page transparaît à travers la photo, la règle utilise la propriété `opacity`, et le pointeur prend la forme d'une aide au survol d'une note (propriété `cursor`).

### Exercice 6 : l'affichage des liens

Dans la navigation, affiche les deux liens l'un sous l'autre. Puis affiche-les côte à côte, avec un fond coloré et de l'espace autour du texte, pour qu'ils ressemblent à des boutons.

Critère : dans la première version, chaque lien occupe sa propre ligne ; dans la seconde, les deux liens sont côte à côte, ont un fond et un espace autour de leur texte. Les deux versions utilisent la propriété `display`, et la seconde utilise aussi `padding`.

### Exercice 7 : masquer sans décaler

Masque la note de l'article « Notes » (« Une pincée de sel suffit ») de façon que le lien « Retour aux crêpes » reste exactement à la même place. Explique ensuite pourquoi `display: none` ne convient pas ici.

Critère : la note n'est plus visible, le lien situé en dessous n'a pas bougé, et ton explication compare l'effet des deux propriétés sur la place de la note.

### Exercice 8 : une zone défilante

Limite l'article « Notes » à une hauteur de 5 rem, avec une barre de défilement seulement quand son contenu dépasse.

Critère : la hauteur de l'article est fixée à 5 rem, la règle utilise la propriété `overflow`, et la barre de défilement n'apparaît que si le contenu déborde.

### Exercice 9 : coller l'en-tête

Garde l'en-tête visible en haut de la fenêtre pendant le défilement. Le contenu qui défile, y compris l'étiquette « Facile », doit passer derrière lui et ne pas se voir à travers.

Critère : l'en-tête reste collé en haut de la fenêtre quand on fait défiler la page, le contenu défile derrière lui sans se voir à travers, et la règle utilise les propriétés `position`, `top`, `z-index` et `background-color`.

### Exercice 10 : une étiquette dans un coin

Place l'étiquette « Facile » en bas à gauche de l'article « Crêpes ». Si tu ne l'as pas déjà fait à la section 3.2, ajoute d'abord l'élément HTML nécessaire.

Critère : le HTML contient un `<span>` avec la classe `badge` dans l'article, l'étiquette est dans le coin inférieur gauche de l'article, elle reste dans l'article quand on fait défiler la page, et l'article et l'étiquette ont chacun une valeur de `position` adaptée.

---

## Erreurs fréquentes

| Symptôme | Cause probable | Vérification |
|---|---|---|
| L'image de fond n'apparaît pas | le chemin de `url()` est faux : il part du fichier CSS | onglet Réseau : un code 404 sur l'image |
| L'élément qui devait recevoir l'image est invisible | l'élément est vide et n'a pas de hauteur | donne-lui une hauteur (chapitre 08) |
| `text-align: center` ne centre pas un bloc | la propriété centre le contenu en ligne, pas le bloc lui-même | le centrage d'un bloc est expliqué au chapitre 08 |
| `z-index` n'a aucun effet | l'élément est resté en `position: static` | donne-lui une autre valeur de `position` |
| Un `z-index` élevé reste derrière un autre élément | un élément qui le contient a lui-même un `z-index` entier plus faible que celui de l'autre élément | compare les `z-index` des éléments qui le contiennent |
| `top` ou `left` n'a aucun effet | l'élément est en `position: static` (valeur par défaut) | l'inspecteur grise la déclaration |
| Un élément `sticky` ne colle pas | aucun décalage (`top`, par exemple) n'est défini, ou un ancêtre a un `overflow` à `hidden`, `scroll` ou `auto` | ajoute `top: 0`, ou retire le `overflow` des ancêtres |
| L'étiquette `absolute` se place dans un coin de la page | aucun ancêtre n'est positionné | ajoute `position: relative` sur le conteneur voulu |
| Du contenu masqué laisse un vide | `visibility: hidden` conserve la place | utilise `display: none` pour retirer aussi la place |
| Un texte devient illisible | opacité trop faible ou ombre trop forte | vérifie que le texte reste lisible sur son fond (l'accessibilité est traitée au chapitre 15) |

---

## Récapitulatif et auto-évaluation

À retenir :

L'apparence :

- `font-style` choisit l'italique, l'oblique ou le style normal ; `font-weight` règle la graisse (`normal`, `bold`, ou un nombre, en pratique de 100 à 900), dans la limite des graisses que la police propose ;
- `text-align` aligne le contenu en ligne d'un bloc ; `text-decoration` trace des traits sur le texte ; `text-transform` change les majuscules à l'affichage ; `letter-spacing` écarte les lettres ; `text-shadow` ajoute une ombre (`x y flou couleur`) ;
- `background-image` pose une image de fond (avec une `background-color` de repli), `background-repeat`, `background-size` et `background-position` règlent sa répétition, sa taille et sa position ;
- `opacity` rend un élément entier plus transparent, `object-fit` adapte une `<img>` à son cadre ;
- `list-style` règle les puces, et `cursor` la forme du pointeur.

L'affichage et la position :

- `display` choisit entre bloc, ligne, bloc en ligne et absence d'affichage (`none`) ; `visibility: hidden` masque en gardant la place ; `overflow` règle ce qui dépasse de la boîte (`visible`, `hidden`, `scroll`, `auto`, `clip`) ;
- `position` vaut `static` par défaut ; `relative` décale, `absolute` place par rapport à l'ancêtre positionné le plus proche, `fixed` par rapport à la fenêtre, `sticky` colle au défilement ; `top`, `right`, `bottom` et `left` indiquent les décalages ; `z-index` ordonne la superposition des éléments positionnés ;
- pour toute autre propriété, la page MDN de la propriété donne ses valeurs et sa valeur initiale.

Questions pour t'auto-évaluer (réponses dans le fichier de corrigés) :

1. Quelle différence y a-t-il entre `text-align: center` appliqué à un `<h1>` et le centrage de la boîte du `<h1>` ?
2. Pourquoi l'effet d'un `font-weight: 300` dépend-il de la police ?
3. Pourquoi faut-il toujours accompagner `background-image` d'une `background-color` ?
4. Quelle est la différence entre `background-size: cover` et `background-size: contain` ?
5. Quelle propriété utilises-tu pour adapter une `<img>` à son cadre, et laquelle pour une image de fond ?
6. Quelle différence y a-t-il entre `display: none` et `visibility: hidden` ?
7. Pourquoi mettre `position: relative` sur le conteneur d'un élément `position: absolute` ?
8. Dans quel cas `z-index` n'a-t-il aucun effet ?
9. Où trouves-tu la valeur initiale d'une propriété que tu ne connais pas ?
10. Quelle différence y a-t-il entre `overflow: hidden` et `overflow: auto` ?

---

Chapitre suivant : 10, la cascade et l'héritage (pourquoi une règle l'emporte sur une autre).
