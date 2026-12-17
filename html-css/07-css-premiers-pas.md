# 07. CSS : premiers pas

Durée estimée : 45 minutes
Prérequis : chapitres 01 à 06 (un projet de recettes avec une page d'accueil, une page de contact et une image)

## Objectifs

À la fin de ce chapitre, tu sais :

- expliquer à quoi sert le CSS et dans quel besoin il est né ;
- lier une feuille de style à une page et vérifier qu'elle est bien chargée ;
- écrire une règle CSS (sélecteur, propriété, valeur) ;
- choisir entre un sélecteur de balise, de classe, d'identifiant, descendant et universel ;
- écrire une couleur de trois façons différentes ;
- choisir une unité de taille adaptée ;
- définir et utiliser une variable CSS.

---

## 1. Qu'est-ce que le CSS ?

Au chapitre 01, tu as vu que le HTML est le squelette de la page : il donne sa structure au contenu (titres, paragraphes, listes, liens, images, formulaires, tableaux). Le CSS l'habille : il décide de son apparence. Sans CSS, ta page garde l'apparence par défaut du navigateur (texte noir sur fond blanc, titres en gras, liens bleus soulignés). Elle est lisible, mais elle ne ressemble pas à ce que tu as choisi.

CSS signifie *Cascading Style Sheets*, en français « feuilles de style en cascade ». Il sert à décrire la mise en forme d'une page : couleurs, polices, tailles, espaces, disposition des éléments. Le mot « cascade » vient du fait que plusieurs règles peuvent s'appliquer au même élément ; tu verras au chapitre 10 comment le navigateur choisit celle qui l'emporte.

Le CSS a été proposé en 1994 par Håkon Wium Lie, qui travaillait au CERN, là où le Web est né. À cette époque, le Web n'offrait aucun moyen de décrire l'apparence des documents, alors que les auteurs voulaient mieux contrôler les polices et les couleurs de leurs pages. Le HTML était pensé pour décrire la structure d'un document, pas sa mise en page : c'est ce manque que le CSS comble. Sa première version, CSS1, est devenue une recommandation du W3C, l'organisme qui publie des standards du Web (voir le chapitre 01), en décembre 1996.

Concrètement, le CSS s'écrit sous forme de règles (« les titres en rouge », « les liens sans soulignement »), rangées dans un fichier `.css` séparé que tu relies à ta page. Ainsi, tu peux changer l'apparence de tout un site en modifiant un seul fichier. Les sections suivantes détaillent chaque étape.

Référence : [A brief history of CSS until 2016](https://www.w3.org/Style/CSS20/history.html) (W3C, en anglais).

---

## 2. Ta page avant le CSS

Avant d'écrire du CSS, vérifie l'état de ton projet. Tu pars de la page `index.html` de ton projet de recettes, telle que tu l'as construite dans les chapitres 01 à 06. Tu la modifieras avec le CSS, après avoir ajouté deux classes dans le HTML. Les exemples s'appuient sur une page de ce type. Vérifie que la tienne contient :

- un `<header>` avec le titre `<h1>` et une navigation `<nav>` qui contient des liens ;
- un `<main>` avec au moins deux `<article>`, chacun avec un `id` (par exemple `crepes` et `notes`) ;
- dans ces articles, des paragraphes, une liste, et un lien « Retour aux crêpes » qui pointe vers `#crepes`.

Si ta page est incomplète ou trop différente, repars de l'[état du projet à la fin du chapitre 06](./corriges/etat-du-projet-fin-chapitre-06.md) : copie les deux fichiers dans ton dossier `recipes/`, avec l'image.

Ajoute ensuite deux classes (chapitre 04), pour pouvoir cibler ces éléments en CSS :

- `class="site-header"` sur le `<header>` ;
- `class="note"` sur le paragraphe de conseil de l'article « Crêpes » (« Laisse reposer la pâte une heure ») et sur le paragraphe de l'article « Notes » (« Une pincée de sel suffit »).

Ouvre la page dans le navigateur : c'est l'apparence de ton projet avant le CSS. Dans la section suivante, tu vas la relier à une feuille de style.

---

## 3. Écrire du CSS : trois emplacements possibles

Le CSS peut s'écrire à trois endroits. On les découvre dans l'ordre, du plus simple au plus utilisé, parce que chacun corrige une limite du précédent. Tu en profites pour apprendre la syntaxe pas à pas.

### Dans l'attribut `style` (CSS en ligne)

Tout élément HTML peut recevoir un attribut `style`. On y écrit des déclarations CSS qui ne concernent que cet élément. Une déclaration associe une propriété (ce qu'on veut changer, par exemple la couleur du texte) à une valeur (ce qu'on lui donne). On les sépare par deux-points, et chaque déclaration se termine par un point-virgule.

```html
<h1 style="color: red; text-align: center;">Mes recettes préférées</h1>
```

Ici, `color` et `text-align` sont des propriétés, `red` et `center` leurs valeurs. Tu obtiens un titre rouge, centré.

**Essaie :** ajoute cet attribut au `<h1>` de `index.html` et recharge la page.

Cette écriture a deux limites. Elle ne s'applique qu'à un seul élément : pour colorer trois titres `<h2>`, il faudrait recopier l'attribut trois fois, puis retrouver chaque copie pour changer la couleur. Elle mélange aussi la mise en forme et la structure dans le HTML, ce qui rend le code plus difficile à lire. MDN la déconseille, sauf cas particuliers. On l'utilise ici seulement pour apprendre la syntaxe.

### Dans l'élément `<style>` (CSS interne)

Pour écrire des règles qui s'appliquent à plusieurs éléments à la fois, on utilise l'élément `<style>`, placé dans le `<head>`. Il contient des règles. Une règle associe un sélecteur, qui dit quels éléments sont concernés, à des accolades `{ }` qui entourent les déclarations.

> À retenir : un style écrit dans l'attribut `style` l'emporte sur les règles de l'élément `<style>` (et sur celles d'un fichier séparé, que tu verras plus bas). Si une règle de ta feuille de style semble ignorée, cherche d'abord un attribut `style` sur l'élément. Le chapitre 10 explique ce mécanisme.

```html
<head>
  <meta charset="utf-8">
  <title>Recettes</title>
  <style>
    h2 {
      color: red;
    }

    .note {
      font-style: italic;
    }
  </style>
</head>
```

- `h2` est un sélecteur de balise : la règle s'applique à tous les titres `<h2>`.
- `.note` est un sélecteur de classe : le point précède le nom d'une classe, et la règle s'applique à tous les éléments qui portent `class="note"`, quelle que soit leur balise. C'est pour cela que tu as ajouté cette classe à la section précédente. Une même classe peut servir sur autant d'éléments que tu veux.

Pour écrire un commentaire dans du CSS, utilise `/* ... */` : le navigateur l'ignore.

Tu obtiens des titres `<h2>` rouges, et les deux paragraphes de classe `note` en italique.

**Essaie :** ajoute `class="note"` à un troisième paragraphe de ton choix. Il passe en italique sans que tu modifies le CSS.

Cette fois, une seule règle agit sur plusieurs éléments. Mais l'élément `<style>` appartient à une seule page. Ton projet en compte deux (`index.html` et `contact.html`) : pour qu'elles aient la même apparence, il faudrait recopier le bloc dans chacune, puis le modifier deux fois à chaque changement. MDN signale la même limite : on doit répéter la feuille de style interne dans chaque page.

### Dans un fichier séparé (CSS externe)

La solution est d'écrire les règles dans un fichier `.css`, que toutes les pages relient. Un seul fichier suffit alors pour changer l'apparence de tout un site, et il est plus simple à maintenir. C'est la méthode la plus courante, et c'est celle qu'on utilise dans la suite du cours. Le fichier contient uniquement des règles, sans balise `<style>`.

Référence : [Commencer avec le CSS](https://developer.mozilla.org/fr/docs/Learn_web_development/Core/Styling_basics/Getting_started) (MDN).

---

## 4. Lier la feuille de style

Voici comment mettre en place le fichier séparé, en y déplaçant tes essais.

1. Crée un dossier `css/` et, dedans, un fichier `style.css`.
2. Copie dans `style.css` les règles de ton élément `<style>`, sans les balises `<style>` et `</style>`.
3. Supprime l'élément `<style>` de `index.html`, ainsi que l'attribut `style` du `<h1>`. Sinon, ils continuent de s'appliquer et peuvent masquer ton fichier.
4. Relie le fichier à la page avec l'élément `<link>`, placé dans le `<head>`. Il a deux attributs :
   - `rel="stylesheet"` indique la nature du fichier lié ;
   - `href` donne son chemin, relatif au fichier HTML (voir le chapitre 03 sur les chemins).

```html
<link rel="stylesheet" href="css/style.css">
```

Teste tout de suite, avec une première règle dans `style.css` :

```css
body {
  background-color: lightyellow;
}
```

Enregistre et recharge la page : le fond doit devenir jaune très pâle. Si rien ne bouge, ouvre les outils de développement (touche `F12`), onglet Réseau, recharge la page et cherche `style.css`. Un code 200 signifie que le fichier est trouvé. Un code 404 signifie que le chemin est faux.

### Plusieurs feuilles de style

Une page peut relier plusieurs feuilles de style : il suffit d'écrire plusieurs éléments `<link rel="stylesheet">` dans le `<head>`. Les règles de toutes ces feuilles s'appliquent à la page. On rencontre cette situation dans deux cas :

- une feuille fournie par un service extérieur, en plus de la tienne : par exemple, le lien d'un service de polices, que tu verras à la section 9 ;
- un site qui range son CSS dans plusieurs fichiers pour s'y retrouver : par exemple, un fichier pour les réglages communs à toutes les pages, et un autre pour une page particulière.

Si deux règles de feuilles différentes se contredisent, le navigateur départage selon des critères que tu verras au chapitre 10. L'un d'eux est l'ordre : à spécificité égale, c'est la feuille reliée en dernier qui l'emporte.

Référence : [élément `<link>`](https://developer.mozilla.org/fr/docs/Web/HTML/Element/link) et [Commencer avec le CSS](https://developer.mozilla.org/fr/docs/Learn_web_development/Core/Styling_basics/Getting_started).

---

## 5. Cibler des éléments : les sélecteurs

Une règle CSS commence toujours par un **sélecteur** : c'est lui qui désigne les éléments à mettre en forme. Tout l'enjeu est de viser juste. Si tu écris `p`, tous les paragraphes changent. Mais parfois tu ne veux changer qu'un seul paragraphe, ou seulement les liens d'une zone. Les sélecteurs répondent à ces besoins, du plus large au plus précis. Tu en as déjà utilisé deux, `h2` et `.note`. Ajoute les règles suivantes une par une dans `style.css`, et observe après chacune quels éléments changent.

### Viser tous les éléments d'un même type : la balise

Tu veux souvent appliquer le même style à tous les éléments d'un même type, sans les viser un par un. Sur ta page, par exemple, tu veux donner la même couleur de texte à tous les paragraphes.

Le plus simple est d'écrire le nom de la balise : c'est un **sélecteur de balise**. Voici la règle pour les paragraphes :

```css
p {
  color: gray;
}
```

Tu obtiens des paragraphes tous gris, y compris celui qui a la classe `note`.

**Essaie :** remplace `p` par `li` et regarde quels éléments changent.

### Viser quelques éléments seulement : la classe

Tu veux parfois mettre en forme quelques éléments seulement, sans toucher aux autres éléments du même type. Sur ta page, la remarque sur la pâte doit se démarquer, mais pas les autres paragraphes : un sélecteur de balise ne convient plus, puisqu'il touche tous les `p`.

La solution est de repérer les éléments voulus avec un attribut `class` dans le HTML, puis de les cibler avec un **sélecteur de classe** : un point devant le nom de la classe. C'est ce que tu as fait avec `.note`. Une classe peut être placée sur autant d'éléments que tu veux, quelle que soit leur balise.

```css
.note {
  font-style: italic;
}
```

Tu obtiens en italique seulement les éléments qui portent `class="note"`.

**Essaie :** ajoute `class="note"` sur un autre élément de ta page, par exemple un élément de liste, et constate qu'il change aussi.

### Viser un élément précis et unique : l'identifiant

Tu veux parfois mettre en forme un seul élément précis de la page. Sur ta page, par exemple, tu veux donner un fond coloré à la section des notes, et à elle seule.

Tu as déjà donné un `id` à cette section dans le HTML (`id="notes"`). Un identifiant est unique dans la page : il désigne un seul élément. On le cible avec un **sélecteur d'identifiant**, un dièse devant le nom.

```css
#notes {
  background-color: lightyellow;
}
```

Tu obtiens un fond jaune très pâle sur la section des notes, et rien d'autre ne change.

Dans la pratique, on stylise surtout avec des classes, parce qu'on peut les réutiliser. Les identifiants servent plutôt aux ancres de navigation, comme au chapitre 03.

**Essaie :** remplace `lightyellow` par `lightblue`, puis recharge la page.

### Viser une zone : le sélecteur descendant

Tu veux parfois viser les éléments d'une zone de la page, sans toucher aux éléments du même type situés ailleurs. Sur ta page, tu veux colorer en bleu les liens du menu de navigation, mais pas le lien « Retour aux crêpes » qui est dans le contenu. Les sélecteurs `a` ou `.classe` seraient trop larges, ou t'obligeraient à ajouter une classe sur chaque lien.

Un **sélecteur descendant** cible les éléments situés à l'intérieur d'un autre. On écrit les deux sélecteurs séparés par une espace.

```css
nav a {
  color: blue;
  text-decoration: none;
}
```

`nav a` se lit « les `a` situés à l'intérieur d'un `nav` ». La déclaration `text-decoration: none` supprime la décoration du texte, ici le soulignement des liens.

Tu obtiens des liens du menu bleus et sans soulignement. Le lien « Retour aux crêpes », qui est dans le `main`, ne change pas.

**Essaie :** remplace `nav a` par `main a` et regarde quels liens changent.

### Éviter les répétitions : plusieurs sélecteurs à la fois

Tu veux parfois que plusieurs sélecteurs reçoivent exactement la même mise en forme. Tu pourrais écrire une règle identique pour chacun, mais c'est long, et si tu changes d'avis il faudra modifier chaque règle. Sur ta page, tu veux par exemple donner la même police (la forme des lettres) aux titres `h1` et `h2`.

Il suffit de séparer les sélecteurs par une virgule : les déclarations s'appliquent à chacun.

```css
h1,
h2 {
  font-family: Georgia, serif;
}
```

Tu obtiens des titres `h1` et `h2` dans la même police à empattements. La propriété `font-family`, qui règle la police, est détaillée à la section 8.

**Essaie :** ajoute `h3` à la liste.

### Viser tous les éléments : le sélecteur universel

Parfois, une règle doit s'appliquer à tous les éléments de la page, quel que soit leur type. Pour cela, on utilise le **sélecteur universel**, écrit avec une astérisque : `*`.

Sur ta page, tu veux par exemple essayer une même police pour tous les textes :

```css
* {
  font-family: monospace;
}
```

Tu obtiens une page entièrement écrite dans une police à chasse fixe (`monospace`, une famille générique : chaque lettre occupe la même largeur). La propriété `font-family` est détaillée à la section 8.

**Essaie :** remplace `monospace` par `serif`, puis supprime la règle pour retrouver l'apparence d'origine.

Référence : [sélecteur universel](https://developer.mozilla.org/fr/docs/Web/CSS/Universal_selectors).

### Comment choisir ?

Pose-toi la question : « qu'est-ce que je veux changer ? »

- tous les éléments d'un type : la balise ;
- quelques éléments choisis : une classe ;
- un élément unique : un identifiant ;
- les éléments d'une zone : un sélecteur descendant ;
- tous les éléments de la page : le sélecteur universel.

| Sélecteur | Cible | Exemple |
|---|---|---|
| balise | tous les éléments de ce type | `p` |
| `.classe` | les éléments qui ont cette classe | `.note` |
| `#id` | l'élément qui a cet identifiant | `#notes` |
| `a b` | les `b` à l'intérieur d'un `a` | `nav a` |
| `a, b` | les `a` et les `b` | `h1, h2` |
| `*` | tous les éléments | `*` |

Références : [vue d'ensemble des sélecteurs](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_selectors) (en anglais), [sélecteurs de type](https://developer.mozilla.org/fr/docs/Web/CSS/Type_selectors), [sélecteurs de classe](https://developer.mozilla.org/en-US/docs/Web/CSS/Class_selectors) (en anglais), [sélecteurs d'ID](https://developer.mozilla.org/fr/docs/Web/CSS/ID_selectors), [sélecteur descendant](https://developer.mozilla.org/fr/docs/Web/CSS/Descendant_combinator).

---

## 6. Couleurs

Deux propriétés reviennent tout le temps : `color` (la couleur du texte) et `background-color` (la couleur de fond). Jusqu'ici, tu as donné des couleurs par leur nom. Il existe trois façons d'écrire une couleur : par son nom, avec `rgb()` ou en hexadécimal. Voyons pourquoi on en a besoin de plusieurs.

### Par son nom

La façon la plus simple : un mot en anglais, comme `red`, `blue`, `gray` ou `lightyellow`. CSS connaît seize couleurs de base et environ cent cinquante autres noms.

```css
.note {
  color: red;
  background-color: lightyellow;
}
```

C'est pratique pour tester, mais limité : si tu veux un bleu un peu plus foncé que `blue`, aucun nom ne correspond forcément. Les deux autres notations permettent de choisir n'importe quelle couleur.

Attention aux noms trompeurs : `green` n'est pas le vert pur, c'est un vert assez sombre. Le vert pur s'appelle `lime`.

### Avec `rgb()` : doser la lumière

Un écran fabrique chaque couleur en mélangeant trois lumières : du **r**ouge, du **v**ert et du **b**leu (en anglais *red*, *green*, *blue*, d'où RGB). Avec `rgb()`, tu indiques la quantité de chacune, de 0 (aucune) à 255 (le maximum), dans cet ordre.

```css
color: rgb(255, 0, 0);      /* rouge au maximum, ni vert ni bleu : rouge pur */
color: rgb(0, 0, 0);        /* aucune lumière : noir */
color: rgb(255, 255, 255);  /* toutes les lumières au maximum : blanc */
color: rgb(128, 128, 128);  /* quantités égales : un gris */
```

Quand les trois valeurs sont égales, tu obtiens un gris, plus ou moins clair. Pour les autres couleurs, c'est un dosage : `rgb(255, 255, 0)` mélange du rouge et du vert au maximum, ce qui donne du jaune.

Tu verras aussi des écritures sans virgules, comme `rgb(255 0 0)` : le résultat est identique.

**Essaie :** écris `color: rgb(0, 0, 255);` sur `.note`, puis remplace les trois valeurs par d'autres nombres entre 0 et 255 et observe la couleur obtenue.

### En hexadécimal : une écriture plus courte

L'hexadécimal dose exactement les mêmes trois lumières que `rgb()`, mais il écrit les nombres autrement : chaque nombre de 0 à 255 tient en **deux caractères**. Une couleur complète s'écrit donc avec un dièse `#` suivi de six caractères.

```css
color: #ff0000;
```

#### Lire une couleur hexadécimale

Les six caractères se lisent **par paires**, dans le même ordre que `rgb()` :

- les deux premiers dosent le rouge ;
- les deux suivants dosent le vert ;
- les deux derniers dosent le bleu.

Pour `#ff0000`, on lit donc :

| Rouge | Vert | Bleu |
|---|---|---|
| `ff` | `00` | `00` |

Il reste à comprendre ce que valent ces paires. Retiens d'abord deux repères :

- `00` veut dire « aucune lumière » ;
- `ff` veut dire « le maximum de lumière ».

Avec ça, tu sais déjà lire `#ff0000` : rouge au maximum, pas de vert, pas de bleu, donc du rouge pur. Et `#ffff00` : rouge et vert au maximum, pas de bleu, donc du jaune.

#### Et entre `00` et `ff` ?

Les valeurs intermédiaires, comme `80`, dosent une lumière à moitié. Ainsi `#808080` donne du rouge, du vert et du bleu à moitié : un gris moyen.

Tu te demandes peut-être pourquoi on trouve des lettres dans ces nombres. Dans l'écriture habituelle, chaque chiffre va de 0 à 9. Ici, chaque caractère a besoin de seize valeurs possibles : les chiffres de 0 à 9, puis les lettres de `a` à `f` pour les six suivantes.

| Caractère | `0` à `9` | `a` | `b` | `c` | `d` | `e` | `f` |
|---|---|---|---|---|---|---|---|
| Valeur | 0 à 9 | 10 | 11 | 12 | 13 | 14 | 15 |

Avec deux caractères de seize valeurs possibles, on obtient 16 × 16 = 256 valeurs, de 0 à 255. C'est exactement la plage de `rgb()`, et c'est pour cela que `ff` correspond à 255. Cette façon de compter avec seize symboles s'appelle l'**hexadécimal**.

Tu n'auras presque jamais à convertir toi-même : on copie le code d'une couleur depuis un outil de design, ou depuis un tableau comme celui plus bas.

#### Deux précisions

- les majuscules et les minuscules sont équivalentes : `#00ff00` et `#00FF00` donnent la même couleur ;
- quand chaque paire est formée de deux caractères identiques, on peut abréger : `#f00` équivaut à `#ff0000`.

**Essaie :** écris `color: #0000ff;` sur `.note` : c'est du bleu pur. Change ensuite la première paire (`00`) en `ff` et observe la couleur obtenue.

### Les mêmes couleurs, écrites trois fois

| Nom | `rgb()` | Hexadécimal |
|---|---|---|
| `red` | `rgb(255, 0, 0)` | `#ff0000` |
| `lime` | `rgb(0, 255, 0)` | `#00ff00` |
| `blue` | `rgb(0, 0, 255)` | `#0000ff` |
| `black` | `rgb(0, 0, 0)` | `#000000` |
| `white` | `rgb(255, 255, 255)` | `#ffffff` |
| `darkred` | `rgb(139, 0, 0)` | `#8b0000` |

Toutes ces écritures sont équivalentes : le navigateur affiche le même résultat. Dans la pratique, on rencontre surtout l'hexadécimal, par exemple dans les outils de design qui donnent une couleur sous la forme `#2563eb`. À partir de maintenant, ce cours l'utilisera.

Voici le même exemple que plus haut, avec des couleurs précises :

```css
.note {
  color: #92400e;
  background-color: #fef3c7;
}
```

Tu obtiens un texte brun sur un fond jaune pâle. Il existe aussi `hsl()`, que tu pourras découvrir dans la documentation.

> Remarque : le choix d'un texte et d'un fond doit laisser un contraste suffisant pour rester lisible. Le chapitre 16 explique comment le mesurer.

Références : [propriété `color`](https://developer.mozilla.org/fr/docs/Web/CSS/color), [propriété `background-color`](https://developer.mozilla.org/fr/docs/Web/CSS/background-color), [type `<color>`](https://developer.mozilla.org/fr/docs/Web/CSS/color_value), [couleurs nommées](https://developer.mozilla.org/en-US/docs/Web/CSS/named-color), [fonction `rgb()`](https://developer.mozilla.org/en-US/docs/Web/CSS/color_value/rgb) et [notation hexadécimale](https://developer.mozilla.org/en-US/docs/Web/CSS/hex-color) (en anglais).

---

## 7. Unités de taille

Pour donner une taille en CSS (celle du texte, d'un espace, d'une largeur), on écrit un nombre suivi d'une **unité**, par exemple `20px` ou `2rem`. Le nombre seul ne suffit pas : c'est l'unité qui dit à quoi il se rapporte. Il en existe plusieurs, parce qu'une taille peut être fixe ou dépendre d'autre chose. Voyons les quatre que tu utiliseras le plus.

### Le pixel : `px`

Un écran est une grille de petits points lumineux, les **pixels**, qui forment l'image par leur nombre. L'unité `px` s'en inspire : traditionnellement, `1px` correspond à un de ces points. Sur les écrans à haute définition, `1px` peut en couvrir plusieurs, mais la taille reste à peu près la même à l'œil d'un écran à l'autre.

Le pixel est une taille **fixe** : `20px` fait toujours 20 px, quoi qu'il arrive autour. On le réserve plutôt aux petits détails, comme les bordures fines.

```css
h2 {
  font-size: 20px;
}
```

Tu obtiens des titres `h2` de 20 pixels.

**Essaie :** remplace `20px` par `40px` et recharge la page.

### Le `rem` : un multiple de la taille de texte de la page

`rem` est l'abréviation de *root em*, « em de la racine ». La **racine** de la page est l'élément `<html>`, celui qui contient tout le reste. Avec `rem`, tu ne donnes pas une taille en pixels : tu donnes un **multiple de la taille de texte de `<html>`**.

La base de calcul est donc cette taille de texte. Dans la plupart des navigateurs, elle vaut 16 px par défaut, mais la personne qui consulte la page peut la modifier dans les réglages de son navigateur. Le calcul est une simple multiplication :

- `1rem` = 1 × 16 px = 16 px ;
- `2rem` = 2 × 16 px = 32 px ;
- `0.5rem` = 0,5 × 16 px = 8 px.

L'avantage sur `px` : si une personne règle une taille de texte plus grande dans son navigateur, la base augmente, et tout ce qui est en `rem` s'agrandit avec elle. Une taille en `px`, elle, ne bouge pas.

Cette base n'est pas figée : tu peux la changer en donnant toi-même une taille de texte à `<html>`. Avec `html { font-size: 10px; }`, `1rem` vaut 10 px et `2rem` vaut 20 px. Le calcul reste le même, seule la base change.

Fixer cette taille en `px` a toutefois un inconvénient : elle ne suit plus le réglage de taille de texte choisi par la personne dans son navigateur, et tu perds l'avantage de `rem`. Cela pose un problème d'accessibilité : si quelqu'un a réglé volontairement son navigateur sur une grande taille de texte pour mieux lire, une base fixée en `px` ignore ce réglage. La personne peut encore zoomer, mais elle part d'une base plus petite et doit fournir un effort supplémentaire : ce n'est pas compatible avec un site accessible. Laisse donc la base par défaut.

Pour obtenir une base de 10 px sans perdre ce réglage, on peut passer par un pourcentage : `html { font-size: 62.5%; }`. Pour la propriété `font-size`, un pourcentage se calcule à partir de la taille de texte du parent (tu le retrouveras plus bas, dans « Le pourcentage »). `<html>` n'a pas de parent : c'est la taille de texte par défaut du navigateur qui sert de base. Avec 16 px, 62,5 % donne 10 px. Et si la personne a choisi une taille de texte de 24 px dans son navigateur, 62,5 % donne 15 px : tout ce qui est en `rem` suit son réglage.

```css
h1 {
  font-size: 2rem;
}
```

Tu obtiens un titre `h1` deux fois plus grand que le texte de base de la page, soit 32 px par défaut.

**Essaie :** remplace `2rem` par `3rem`, puis par `0.5rem`, et observe la différence.

**Essaie aussi :** avec `h1` à `3rem`, ajoute `html { font-size: 10px; }` : le titre passe de 48 px à 30 px. Remplace-la par `html { font-size: 62.5%; }` : le titre fait aussi 30 px. Supprime ensuite cette règle pour revenir à la base par défaut.

### L'`em` : un multiple de la taille de texte de l'élément

`em` fonctionne comme `rem`, mais sa base change : c'est la taille de texte de **l'élément lui-même**. Une exception : quand on l'utilise pour la propriété `font-size` elle-même, la base est la taille de texte du **parent** de l'élément. L'élément ne peut évidemment pas se prendre lui-même comme référence pour calculer sa propre taille.

Cette unité sert à garder des proportions à l'intérieur d'un élément. Par exemple, `padding` est l'espace entre le contenu d'un élément et son bord :

```css
.note {
  font-size: 1.5rem;
  padding: 1em;
}
```

La note a une taille de texte de 1,5 × 16 = 24 px. Son `padding` vaut `1em`, c'est-à-dire 1 fois la taille de texte de la note : 24 px. Si tu agrandis le texte de la note, l'espace autour s'agrandit proportionnellement.

Tu obtiens une note au texte plus grand, avec un espace de 24 px entre le texte et le bord de son fond coloré.

**Essaie :** remplace `1em` par `2em` et observe l'espace autour du texte.

### Le pourcentage : `%`

Un pourcentage exprime une **part d'une valeur du parent**. À proprement parler, ce n'est pas une unité de longueur, mais on l'écrit au même endroit. Selon la propriété, la valeur de référence change :

- pour `width` (la largeur), `50%` est la moitié de la largeur du parent ;
- pour `font-size`, `150%` est une fois et demie la taille de texte du parent.

```css
img {
  width: 50%;
}
```

Tu obtiens une image dont la largeur est la moitié de celle de son parent.

**Essaie :** change `50%` en `25%`, puis supprime la règle pour retrouver ton image à sa taille d'origine.

### Récapitulatif

| Unité | Signification | Usage courant |
|---|---|---|
| `px` | pixel, taille fixe | bordures fines, petits détails |
| `rem` | multiple de la taille de texte de la page (celle de `<html>`) | tailles de texte, espacements |
| `em` | multiple de la taille de texte de l'élément (du parent pour `font-size`) | ajustements locaux |
| `%` | part de la valeur du parent | largeurs |

Références : [valeurs et unités](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Styling_basics/Values_and_units) et [type `<length>`](https://developer.mozilla.org/en-US/docs/Web/CSS/length), ainsi que le critère [Redimensionnement du texte](https://www.w3.org/WAI/WCAG22/Understanding/resize-text.html) des règles d'accessibilité du W3C (en anglais).

---

## 8. Mettre le texte en forme

Une page web, c'est avant tout du texte, et sa lisibilité dépend de trois choix : la **police** (la forme des lettres), la **taille** et l'**espace entre les lignes**. Le navigateur les choisit pour toi par défaut, et tu en as déjà modifié deux sans t'y arrêter : `font-family` à la section 5 et `font-size` à la section 7. Cette section reprend les trois propriétés une par une.

### Choisir la police : `font-family`

Pour changer l'aspect des lettres, on change de **police**. Une police est un dessin de lettres : tu en connais déjà dans un traitement de texte comme Word, avec Arial ou Times New Roman. La propriété qui la règle s'appelle `font-family`.

On l'écrit en donnant une **liste** de polices séparées par des virgules :

```css
body {
  font-family: Arial, sans-serif;
}
```

Pourquoi une liste ? Tu ne sais pas quelles polices sont installées sur l'appareil de la personne qui consulte ta page. Le navigateur prend **la première police de la liste qui est disponible**. Les suivantes sont des solutions de repli.

Le dernier élément de la liste est toujours une **famille générique** : une catégorie de polices, qui garantit un résultat acceptable si aucune police nommée n'est disponible. Les trois principales :

- `serif` : les lettres ont des empattements, c'est-à-dire de petits traits aux extrémités (comme dans Times New Roman) ;
- `sans-serif` : les lettres ont des terminaisons simples, sans empattements (comme dans Arial) ;
- `monospace` : toutes les lettres ont la même largeur (comme dans Courier New).

Quand le nom d'une police contient une espace, on le met entre guillemets. Les familles génériques, elles, n'en prennent jamais.

```css
body {
  font-family: "Times New Roman", serif;
}
```

Voici des polices que tu connais probablement, disponibles sur presque tous les systèmes :

| Police | Famille générique |
|---|---|
| `Arial` | `sans-serif` |
| `Verdana` | `sans-serif` |
| `Trebuchet MS` (moins répandue sur mobile) | `sans-serif` |
| `Georgia` | `serif` |
| `Times New Roman` | `serif` |
| `Courier New` | `monospace` |

> À savoir : la famille générique `system-ui` désigne la police d'interface du système de la personne, celle de ses menus et de ses boutons. Elle est pensée pour les éléments d'interface plus que pour de longs paragraphes.

Tu obtiens tout le texte de la page dans la police choisie.

**Essaie :** écris `font-family: Arial, sans-serif;` sur `body`, puis remplace-la par `"Times New Roman", serif`, puis par `"Courier New", monospace`. Observe les petits traits au bout des lettres dans le deuxième cas, et la largeur identique des lettres dans le troisième.

### Choisir la taille : `font-size`

Pour qu'un élément ressorte, on peut jouer sur la taille de ses caractères. Sur ta page, les titres doivent être plus grands que le texte.

La propriété `font-size` règle la taille des caractères. Tu y mets une valeur avec une unité, comme celles de la section 7. Si tu as gardé la règle `h2` de cette section, remplace-la par celle-ci :

```css
h2 {
  font-size: 1.5rem;
}
```

Tu obtiens des titres `h2` de 1,5 fois la taille de texte de la page, soit 24 px avec la base par défaut.

**Essaie :** remplace `1.5rem` par `2rem` et regarde l'effet.

### Aérer les lignes : `line-height`

Un texte est plus agréable à lire quand ses lignes ne sont pas trop serrées : sinon, l'œil passe difficilement de l'une à l'autre. Sur ta page, tu veux aérer les paragraphes.

La propriété `line-height` règle la hauteur d'une ligne, ce qui détermine la distance entre deux lignes de texte. Si tu écris un nombre sans unité, c'est un multiple de la taille de texte de l'élément : `1.6` donne des lignes de 1,6 fois la taille du texte.

```css
body {
  line-height: 1.6;
}
```

La valeur sans unité est celle que recommande MDN, car elle se comporte bien quand les éléments se transmettent leurs réglages. MDN conseille aussi un minimum de `1.5` pour le texte principal, afin d'aider les personnes malvoyantes ou dyslexiques. Notre `1.6` respecte cette recommandation.

Tu obtiens des lignes plus espacées qu'avec la valeur par défaut du navigateur.

**Essaie :** compare avec `line-height: 1` puis `line-height: 2.5` sur `body`, et reviens à `1.6`.

### Tout ensemble

| Propriété | Ce qu'elle règle | Exemple |
|---|---|---|
| `font-family` | la police, avec des solutions de repli | `Arial, sans-serif` |
| `font-size` | la taille du texte | `1.5rem` |
| `line-height` | l'espace entre les lignes | `1.6` |

Voici l'ensemble dans ta feuille de style :

```css
body {
  font-family: Arial, sans-serif;
  line-height: 1.6;
  color: #333333;
}

h2 {
  font-size: 1.5rem;
}
```

Références : [`font-family`](https://developer.mozilla.org/en-US/docs/Web/CSS/font-family), [`line-height`](https://developer.mozilla.org/en-US/docs/Web/CSS/line-height) et [les bases du texte en CSS](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Text_styling/Fundamentals) (en anglais), [`font-size`](https://developer.mozilla.org/fr/docs/Web/CSS/font-size).

---

## 9. Utiliser une autre police

Si tu veux une typographie précise pour ton site, il ne suffit pas de nommer une police : celles de la section 8 sont installées sur l'appareil de la personne, et rien ne garantit qu'elle possède la tienne. Il faut que le navigateur aille **chercher la police** lui-même. On parle de **police web**. Il y a deux façons de faire : passer par un service qui héberge des polices, ou ranger le fichier de la police dans ton projet. Dans les deux cas, tu garderas une famille générique à la fin de `font-family`, pour le cas où la police ne se charge pas.

### Méthode 1 : un service de polices

Un service comme Google Fonts héberge des polices et te donne un lien à coller dans ta page. Dans le `<head>` de `index.html` et de `contact.html`, ajoute ce lien **avant** la balise `<link>` qui charge `style.css` :

```html
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Lora">
<link rel="stylesheet" href="css/style.css">
```

Le lien charge la police `Lora` depuis les serveurs du service. Il ne reste plus qu'à l'utiliser dans `style.css`, comme n'importe quelle police, avec une famille générique de repli :

```css
body {
  font-family: Lora, serif;
}
```

Tu obtiens le texte de la page dans la police Lora, une police à empattements.

**Essaie :** remplace `serif` par `sans-serif` dans la règle, puis déconnecte-toi d'internet et recharge la page. La police n'est plus chargée et le navigateur utilise la famille générique.

Cette méthode est rapide, mais ta page dépend d'un service extérieur et d'une connexion internet. Chaque page qui utilise la police doit aussi contenir le lien dans son `<head>`.

### Méthode 2 : la police dans ton projet

Tu peux aussi livrer la police avec ton site, sans dépendre d'un service. Il faut alors un fichier de police et une règle CSS qui le déclare.

**1. Récupère le fichier.** Le cours fournit la police Lora : [télécharge le fichier de police](./ressources/lora-regular.woff2) et [sa licence](./ressources/lora-licence.txt). Le fichier est au format **WOFF2**, un format de police conçu pour le Web et pris en charge par tous les navigateurs modernes.

**2. Range-le dans ton projet.** Crée un dossier `fonts/` à côté de `css/` et de `images/` :

```text
recipes/
├── index.html
├── contact.html
├── css/
│   └── style.css
├── fonts/
│   └── lora-regular.woff2
└── images/
    └── crepes.jpg
```

**3. Déclare la police avec `@font-face`.** Au début de `style.css`, ajoute :

```css
@font-face {
  font-family: "Lora";
  src: url("../fonts/lora-regular.woff2") format("woff2");
}
```

Cette règle contient deux déclarations :

- `font-family` donne **le nom que tu choisis** pour cette police. C'est ce nom que tu écriras ensuite dans tes règles ;
- `src` indique **où se trouve le fichier**. `url()` contient son chemin, et `format("woff2")` précise son format, ce qui aide le navigateur à savoir s'il peut le lire.

Le chemin dans `url()` part du fichier CSS, et non de la page HTML. Comme `style.css` est dans le dossier `css/`, il faut remonter d'un niveau avec `../` (tu as vu cette notation au chapitre 03) pour atteindre `fonts/`.

**4. Utilise-la.** Comme avec la méthode 1 :

```css
body {
  font-family: Lora, serif;
}
```

Tu obtiens le texte de la page dans la police Lora, sans aucune requête vers un service extérieur.

**Essaie :** ouvre les outils de développement (touche `F12`), onglet Réseau, recharge la page et cherche `lora-regular.woff2` : un code 200 signifie que la police est trouvée. Remplace ensuite `../fonts/` par `fonts/` et recharge : le fichier n'est plus trouvé et la page revient à la famille générique `serif`.

Ce fichier contient seulement la version normale de la police, sans le gras ni l'italique. Pour chaque version supplémentaire, il faut un fichier et une règle `@font-face`.

### Où trouver des polices ?

Plusieurs sites proposent des polices gratuites :

- **Google Fonts** est à la fois un catalogue et un service d'hébergement : c'est celui de la méthode 1. Tu peux aussi télécharger ses polices pour les ranger dans ton projet (méthode 2) ;
- **Font Squirrel** est un site de polices gratuites. Il propose un *Webfont Generator*, un outil qui transforme un fichier de police en fichiers utilisables sur le Web ;
- **Fontsource** propose des polices libres prêtes à être hébergées dans ton projet, sans passer par un service extérieur (il s'utilise avec un outil appelé npm, que ce cours ne traite pas).

> À savoir : Font Awesome, que tu entendras souvent citer, n'est pas un catalogue de polices de texte. Il fournit des **icônes**, sous forme de police ou d'images SVG.

### Les droits d'utilisation

Une police est le travail d'un auteur, et c'est lui qui décide ce que tu as le droit d'en faire. Ces conditions sont écrites dans une **licence**, un texte qui précise les usages autorisés. Elles varient d'une police à l'autre. Avant d'en utiliser une, vérifie en particulier :

- si tu peux l'utiliser dans un **projet commercial**, comme le site d'un client ;
- si tu peux l'utiliser **sur le Web**, c'est-à-dire la charger avec `@font-face` ;
- si tu dois **citer l'auteur** ;
- si tu as le droit de **redistribuer le fichier** de la police, par exemple en le publiant avec ton site.

Les sites de polices ne se valent pas sur ce point :

- **Google Fonts.** Sa documentation indique que toutes ses polices sont open source et gratuites, qu'elles peuvent servir dans des projets commerciaux, et que la licence la plus courante est la SIL Open Font License, quelques polices étant sous licence Apache ou Ubuntu Font License.
- **Font Squirrel.** Le site indique que ses polices sont, à sa connaissance, gratuites pour un usage commercial, sans le garantir. Il demande de lire la licence de chaque police, car certaines autorisent plus d'usages que d'autres, et il signale par des symboles si une police peut être utilisée avec `@font-face`.
- **Une police trouvée ailleurs,** comme celles installées avec ton ordinateur ou ton traitement de texte : ne copie pas ces fichiers dans ton projet pour les publier. Tu n'as pas forcément le droit de les redistribuer.

La licence de Lora, la police fournie avec ce cours, est la SIL Open Font License : son texte est dans `lora-licence.txt`. Garde toujours le fichier de licence à côté d'une police que tu utilises.

| | Service de polices | Fichier dans le projet |
|---|---|---|
| Où est la police ? | sur les serveurs du service | dans ton dossier `fonts/` |
| Ce que tu écris | un `<link>` dans chaque page | une règle `@font-face` dans le CSS |
| Dépendance | un service extérieur et internet | aucune |

Références : [polices web](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Text_styling/Web_fonts), [`@font-face`](https://developer.mozilla.org/en-US/docs/Web/CSS/@font-face), [Google Fonts : démarrage](https://developers.google.com/fonts/docs/getting_started), [Google Fonts : questions fréquentes](https://developers.google.com/fonts/faq), [Font Squirrel : questions fréquentes](https://www.fontsquirrel.com/faq) et [Fontsource](https://fontsource.org/docs/getting-started/introduction) (en anglais).

---

## 10. Variables CSS

Une même valeur revient souvent dans une feuille de style, et la changer oblige à la modifier partout. Imagine que le même bleu, `#2563eb`, soit écrit à plusieurs endroits : sur les titres, sur les liens, sur une bordure.

```css
h1 {
  color: #2563eb;
}

nav a {
  color: #2563eb;
}

/* ... et ainsi de suite, dans toute la feuille de style */
```

Un jour, tu veux changer ce bleu. Il faut retrouver chaque occurrence dans tous les fichiers, sans en oublier une, sinon ton site se retrouve avec deux bleus différents. Plus la feuille de style grandit, plus c'est long et risqué. On dit qu'un code est **maintenable** quand on peut le modifier plus tard facilement, sans erreur ni oubli. Les variables CSS servent à cela : on définit la valeur à un seul endroit, et on la réutilise partout ailleurs.

Elles ont un deuxième avantage : un nom parlant se comprend mieux qu'un code. `--color-primary` en dit plus que `#2563eb`.

### Déclarer et lire une variable

Une **variable CSS** est un nom que tu donnes à une valeur. Pour la déclarer, tu écris son nom, qui commence toujours par **deux tirets**, puis sa valeur :

```css
--color-primary: #2563eb;
```

Pour l'utiliser, tu écris `var(--color-primary)` à la place de la valeur.

Il reste à choisir où la déclarer. On la place habituellement dans `:root`, un sélecteur qui désigne la racine du document, c'est-à-dire la balise `<html>`. La variable est alors utilisable partout dans la feuille de style.

```css
:root {
  --color-primary: #2563eb;
}

h1 {
  color: var(--color-primary);
}

nav a {
  color: var(--color-primary);
}
```

Une variable peut se lire dans n'importe quelle valeur : par exemple `border-left: 4px solid var(--color-primary);`.

Tu obtiens le même aspect de page : titres et liens du menu restent bleus. Mais la valeur n'est plus écrite qu'une fois.

**Essaie :** dans `:root`, remplace `#2563eb` par `#16a34a`, puis recharge la page. Le titre et les liens du menu passent au vert en même temps.

### Bien nommer ses variables

Après les deux tirets, tu es libre du nom. Quelques conventions rendent pourtant la feuille de style plus facile à lire :

- **un préfixe par catégorie :** `--color-` pour les couleurs, et plus tard `--space-` pour les espacements, par exemple ;
- **un nom qui décrit le rôle, pas l'apparence :** `--color-primary` reste juste si tu passes du bleu au vert, alors que `--color-blue` deviendrait faux.

Les mots **primary** (principal) et **secondary** (secondaire) sont une convention courante pour nommer des couleurs par leur rôle :

- `primary` est la couleur principale du site, celle qu'on voit le plus, comme celle des liens ou des titres importants ;
- `secondary` est une couleur d'appoint, moins mise en avant.

Ce n'est pas une règle du CSS : tu pourrais tout aussi bien appeler ta variable `--color-brand` (la couleur de la marque). Le plus important est de choisir des noms clairs et de t'y tenir dans toute la feuille de style. D'autres noms existent selon l'usage, comme `--color-text` pour la couleur du texte ou `--color-background` pour celle du fond.

Dernier point : les noms de variables sont **sensibles à la casse**. `--color-primary` et `--Color-Primary` sont deux variables différentes.

Voici un exemple complet, avec trois variables :

```css
:root {
  --color-primary: #2563eb;
  --color-secondary: #92400e;
  --color-text: #333333;
}

body {
  color: var(--color-text);
}

h1,
nav a {
  color: var(--color-primary);
}

.note {
  color: var(--color-secondary);
}
```

Tu obtiens le texte en gris foncé, les titres et les liens du menu en bleu, et les notes en brun. Pour changer l'une de ces couleurs partout, il suffit de modifier la ligne correspondante dans `:root`.

**Essaie :** remplace les valeurs des règles de ta feuille de style par ces variables, puis change `--color-secondary` et observe l'effet sur les notes.

Références : [utiliser des propriétés personnalisées CSS](https://developer.mozilla.org/en-US/docs/Web/CSS/Using_CSS_custom_properties) (en anglais) et [pseudo-classe `:root`](https://developer.mozilla.org/fr/docs/Web/CSS/:root).

---

## À toi de jouer

Utilise ton projet `recipes/`, avec la feuille de style construite dans ce chapitre. Si ton projet n'est pas dans cet état, repars de l'[état du projet à la fin du chapitre 06](./corriges/etat-du-projet-fin-chapitre-06.md) : ce fichier, nommé `etat-du-projet-fin-chapitre-06.md`, se trouve dans le dossier `corriges/` du cours. Il contient la structure du projet, le code de `index.html` et de `contact.html`, et le lien pour télécharger l'image des crêpes. Ajoute ensuite les deux classes de la section 2 et crée ta feuille de style (section 4). Les critères de réussite te permettent de te corriger toi-même. Les solutions sont dans le fichier [corrigés du chapitre 07](./corriges/07-css-premiers-pas.md) : essaie d'abord sans.

### Exercice 1 : le style en ligne l'emporte

Dans `style.css`, vérifie que le `h1` a une couleur : ajoute la règle `h1 { color: blue; }` si besoin. Ajoute ensuite sur le `<h1>` de `index.html` un attribut `style` qui le colore en rouge. Observe la couleur affichée, puis supprime l'attribut `style`.

Critère : le titre est rouge tant que l'attribut `style` est présent, et redevient bleu quand tu le supprimes.

### Exercice 2 : réutiliser une feuille de style

Ta page `contact.html` existe déjà depuis le chapitre 05. Applique-lui la feuille de style existante.

Critère : les deux pages ont le même fond.

### Exercice 3 : classe, identifiant et plusieurs sélecteurs

Dans `style.css` et `index.html`, réalise ces trois réglages :

1. donne à un paragraphe de ton choix la classe `important`, puis écris une règle qui met en rouge le texte des éléments de cette classe ;
2. donne un fond `lightgray` à la section qui a l'identifiant `temps` ;
3. donne la couleur `gray` aux titres `h2` et `h3` avec une seule règle.

Critère : seul le paragraphe choisi devient rouge, seule la section `temps` change de fond, et les `h2` comme les `h3` sont gris.

### Exercice 4 : viser seulement la navigation

Colore en rouge foncé (`#991b1b`) les liens de la navigation, sans changer le lien « Retour aux crêpes ».

Critère : seuls les deux liens du `<nav>` changent de couleur.

### Exercice 5 : écrire une couleur de trois façons

Écris trois déclarations équivalentes pour un vert pur : par son nom, en hexadécimal et avec `rgb()`.

Critère : les trois lignes donnent exactement la même couleur à l'écran.

### Exercice 6 : choisir une unité

Le texte courant fait 16 px. Donne au `<h1>` une taille deux fois plus grande, avec une unité qui suit le réglage de texte du navigateur.

Critère : la valeur est exprimée en `rem`, et le titre est visiblement deux fois plus grand que le texte.

### Exercice 7 : régler la typographie

Remplace la police du `body` par Times New Roman, avec une solution de repli, et règle l'espace entre les lignes à 1,6 fois la taille du texte.

Critère : le texte s'affiche avec des empattements, le nom de la police est entre guillemets, la liste se termine par une famille générique, et `line-height` est écrit sans unité.

### Exercice 8 : charger une police web

Utilise la police Lora fournie avec le cours pour les titres `h1` et `h2` : range le fichier dans un dossier `fonts/`, déclare-le avec `@font-face`, puis utilise la police avec une famille générique de repli.

Critère : dans l'onglet Réseau des outils de développement, `lora-regular.woff2` a le code 200, et les titres s'affichent dans la police Lora.

### Exercice 9 : factoriser avec une variable

Ce code répète la même couleur trois fois :

```css
h1 {
  color: #2563eb;
}

a {
  color: #2563eb;
}

.note {
  color: #2563eb;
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
| Une règle correcte est ignorée | un attribut `style` ou un élément `<style>` laissé dans la page lors de tes essais | dans l'inspecteur, cherche l'attribut `style` sur l'élément et un élément `<style>` dans le `<head>` |
| Ta police web ne s'affiche pas | le chemin de `url()` est faux : il part du fichier CSS, pas de la page HTML | onglet Réseau : un code 404 sur le fichier de police indique un chemin à corriger (`../fonts/...`) |
| Une couleur hexadécimale n'a aucun effet | le `#` est oublié (`color: ff0000;`) : la valeur n'est pas valide et la déclaration est ignorée | relis la valeur, l'inspecteur signale la déclaration invalide |
| La police choisie n'apparaît pas | elle n'est pas installée sur l'appareil, et le navigateur passe à la suivante de la liste | charge-la avec `@font-face` ou un service de polices (section 9) |
| Une taille n'a aucun effet | unité oubliée (`font-size: 2` au lieu de `2rem`) | une longueur non nulle exige une unité (`line-height` accepte un nombre seul) |

---

## Pratiquer en jouant

CSS Diner est un jeu gratuit, en anglais, où tu écris des sélecteurs pour désigner les bons éléments d'une table de restaurant. Il s'adresse exactement à ce chapitre : [flukeout.github.io](https://flukeout.github.io/). Les premiers niveaux (balise, classe, identifiant, descendant) suffisent pour consolider les notions de ce chapitre.

---

## Récapitulatif et auto-évaluation

À retenir :

- une règle CSS associe un sélecteur à des déclarations (propriété et valeur) ;
- le CSS s'écrit dans l'attribut `style` (en ligne), dans un élément `<style>` (interne) ou dans un fichier `.css` séparé (externe) : le fichier séparé est la méthode de référence, et un style en ligne l'emporte sur les deux autres ;
- on lie la feuille de style avec `<link rel="stylesheet" href="...">` dans le `<head>` ;
- on cible par balise, par classe (`.`), par identifiant (`#`), avec un sélecteur descendant, ou tous les éléments avec le sélecteur universel (`*`) ;
- une couleur s'écrit avec un nom, en hexadécimal (un `#` suivi de trois paires rouge, vert, bleu, de `00` à `ff`) ou avec `rgb()` (trois valeurs de 0 à 255) ;
- `px` est une taille fixe, `rem` un multiple de la taille de texte de la page (l'unité de référence pour le texte), `em` un multiple de celle de l'élément, et `%` une part de la valeur du parent ;
- `font-family` reçoit une liste de polices terminée par une famille générique, `font-size` règle la taille du texte et `line-height`, sans unité et d'au moins 1,5, l'espace entre les lignes ;
- une police absente de l'appareil se charge avec un `<link>` vers un service de polices ou avec une règle `@font-face` qui pointe vers un fichier du projet, après avoir vérifié la licence de la police ;
- une variable se déclare dans `:root` et se lit avec `var()` : elle permet de modifier une valeur à un seul endroit, et on la nomme par son rôle (`--color-primary`) plutôt que par son apparence.

Questions pour t'auto-évaluer (réponses dans le fichier de corrigés) :

1. Quelle différence y a-t-il entre `p` et `.note` comme sélecteurs ?
2. Que cible exactement `nav a` ?
3. Pourquoi préfère-t-on `rem` à `px` pour la taille du texte ?
4. Comment lit-on la variable `--color-primary` dans une règle ?
5. Ta feuille de style ne s'applique pas : cite deux vérifications.
6. Quels sont les trois emplacements possibles pour écrire du CSS, lequel utilise-t-on en pratique, et lequel l'emporte sur les autres ?
7. Que signifie la couleur `#ff0000` ?
8. Pourquoi termine-t-on une liste `font-family` par une famille générique, et quand met-on un nom de police entre guillemets ?
9. Dans une règle `@font-face`, à partir de quoi se lit le chemin de `url()`, et que vérifie-t-on avant d'utiliser une police ?

---

Chapitre suivant : 08, le box model (la boîte que le navigateur dessine autour de chaque élément).
