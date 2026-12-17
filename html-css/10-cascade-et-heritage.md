# 10. Cascade et héritage

Durée estimée : 90 minutes
Prérequis : chapitres 04, 07, 08 et 09

## Objectifs

À la fin de ce chapitre, tu sais :

- lire dans les outils de développement quelle règle s'applique à un élément et lesquelles sont barrées ;
- expliquer pourquoi certaines propriétés passent d'un élément à ses enfants (l'héritage) et savoir si une propriété est héritée ;
- calculer la spécificité d'un sélecteur et prévoir quelle règle l'emporte ;
- expliquer le rôle de l'ordre des règles et de `!important` ;
- utiliser les pseudo-classes courantes (`:hover`, `:focus-visible`, `:first-child`, `:nth-child()`) dans le bon ordre ;
- ajouter du contenu décoratif avec les pseudo-éléments `::before` et `::after`.

---

## 1. Le point de départ

Il arrive qu'une règle CSS correcte ne produise pas l'effet attendu : l'élément garde son apparence, ou prend une autre apparence que celle demandée. Le CSS n'est pas en cause. Quand plusieurs règles visent le même élément et se contredisent, le navigateur doit en choisir une.

La **cascade** est ce mécanisme de choix : c'est le « Cascading » de *Cascading Style Sheets*. Le navigateur départage les règles avec trois critères, que tu vas voir dans ce chapitre : la **spécificité** (quel sélecteur est le plus précis), l'**ordre** d'écriture et l'**importance** (`!important`). Ils ne pèsent pas autant : l'importance passe avant la spécificité, qui passe avant l'ordre. Quand une règle l'emporte sur une autre, on dit qu'elle la **surcharge** : pour la propriété en conflit, sa valeur remplace celle de la règle qui perd. Les autres propriétés de la règle qui perd restent appliquées. Un mécanisme voisin, l'**héritage**, joue quand aucune règle ne vise une propriété d'un élément : celui-ci peut alors reprendre la valeur de son parent.

Pour le voir en action, tu vas provoquer un conflit dans le projet de recettes.

### Prépare ton projet

Utilise ton projet `recipes/` avec la feuille de style construite aux chapitres 07 à 09. Si ton projet n'est pas dans cet état, repars de l'[état du projet à la fin du chapitre 09](./corriges/09-proprietes-css-courantes.md#état-du-projet-à-la-fin-du-chapitre). Dans `index.html`, ajoute :

- `class="highlight"` sur le lien « Contact » du `<nav>` ;
- `class="site-footer"` sur le `<footer>`, avec un lien dans son paragraphe : `<a href="#crepes">Haut de page</a>`.

### Provoque un conflit

Ajoute cette règle à la fin de `css/style.css` :

```css
#notes p {
  color: green;
}
```

Tu obtiens un paragraphe « Une pincée de sel suffit » vert, alors que la règle `.note` le demandait brun. La note de l'article « Crêpes » reste brune. On dit que `#notes p` surcharge `.note` pour la propriété `color`.

**Essaie :** déplace la règle `#notes p` tout en haut de la feuille de style et recharge la page. Le paragraphe reste vert : l'ordre n'est donc pas ce qui décide ici. La section suivante montre comment observer ce conflit dans l'inspecteur, et les suivantes expliquent ce qui décide. Garde la règle `#notes p` à cet endroit : elle sert d'exemple dans la suite du chapitre.

Référence : [Gérer les conflits](https://developer.mozilla.org/fr/docs/Learn_web_development/Core/Styling_basics/Handling_conflicts) (MDN, en français).

---

## 2. Observer un conflit avec l'inspecteur

Tu viens de provoquer un conflit : le navigateur a choisi la règle `#notes p` et ignoré la déclaration de `.note`. Les outils de développement te montrent exactement ce choix. Tu les as découverts au chapitre 01 pour examiner le HTML ; ils servent aussi à comprendre le CSS. Quand un style ne s'applique pas, ne devine pas : regarde.

1. Clic droit sur l'élément, puis « Inspecter ».
2. Dans le panneau des règles, repère la propriété qui ne fonctionne pas. Si elle est barrée, une autre règle l'a emporté.
3. Les règles qui s'appliquent à l'élément sont listées de la plus spécifique à la moins spécifique. La première qui définit la propriété sans être barrée est la gagnante.
4. À droite de chaque règle, le nom du fichier et le numéro de ligne indiquent où elle est écrite.
5. Le panneau des valeurs calculées, dans le volet de droite, montre la valeur finale de chaque propriété pour l'élément. Clique sur la flèche à côté d'une propriété pour voir la règle qui lui a donné sa valeur.
6. Survole une déclaration : une case à cocher apparaît à côté, pour l'activer ou la désactiver. Tu peux aussi modifier sa valeur, pour tester une correction avant de l'écrire dans ton fichier.

**Essaie :** inspecte la note de l'article « Notes » (« Une pincée de sel suffit »). Tu obtiens, dans le panneau des règles, la règle `#notes p` avec `color: green`, et la règle `.note` avec sa déclaration `color` barrée. Décoche `color: green` dans `#notes p` : la déclaration de `.note` n'est plus barrée et la note redevient brune. Recoche-la ensuite.

Les modifications faites dans l'inspecteur ne changent pas ton fichier : elles disparaissent au rechargement de la page. Dans les sections suivantes, tu comprendras pourquoi le navigateur choisit telle règle plutôt que telle autre.

Références : [Déboguer du code CSS](https://developer.mozilla.org/fr/docs/Learn_web_development/Core/Styling_basics/Debugging_CSS) (MDN) et [Examine and edit CSS](https://firefox-source-docs.mozilla.org/devtools-user/page_inspector/how_to/examine_and_edit_css/index.html) (documentation Firefox, en anglais).

---

## 3. L'héritage

L'**héritage** désigne ce qui se transmet d'une génération à la suivante : un nom de famille, des traits physiques, des biens. Dans une famille, un enfant reçoit ainsi une partie de cet héritage de ses parents, et à travers eux de ses grands-parents.

> **Remarque :** tout ne se transmet pas. Par exemple, le diplôme d'un parent ne passe pas à son enfant.

Le CSS fonctionne de la même façon, parce qu'une page HTML est organisée comme une famille : le DOM, découvert au chapitre 01 et revu à plusieurs reprises au fil du cours, est un arbre d'éléments emboîtés les uns dans les autres.

### Parents et enfants dans une page

Un élément placé directement à l'intérieur d'un autre est son **enfant** ; l'élément qui le contient est son **parent**. Regarde un extrait du projet de recettes :

```html
<body>
  <main>
    <article id="notes">
      <h2>Notes</h2>
      <p class="note">Une pincée de sel suffit.</p>
    </article>
  </main>
</body>
```

- `<h2>` et `<p>` sont les enfants de `<article>`, qui est leur parent ;
- `<article>` est lui-même l'enfant de `<main>`, qui est l'enfant de `<body>`.

Comme dans une famille, la parenté se prolonge : pour le `<p>`, `<main>` est le grand-parent et `<body>` l'arrière-grand-parent. Les éléments situés plus haut dans l'arbre, quel que soit leur éloignement, sont ses **ancêtres**. Ce qui est transmis à un enfant l'est ensuite à ses propres enfants, de proche en proche.

### Ce qui se transmet : les propriétés héritées

Une propriété **héritée** passe du parent à ses enfants, tant que l'enfant n'a pas de règle à lui pour cette propriété. Tu l'as déjà utilisée : dans ta feuille de style, la police est réglée une seule fois, sur `body`.

```css
body {
  font-family: Arial, sans-serif;
  color: var(--color-text);
}
```

Tu obtiens toute la page en Arial et en gris foncé, alors qu'aucune règle ne vise les paragraphes, les titres ou les listes : chacun reçoit la valeur de son parent, qui l'a reçue du sien, en remontant jusqu'à `body`. Cela évite de répéter la même déclaration partout.

**Essaie :** remplace `Arial, sans-serif` par `Georgia, serif`. Toute la page change de police en une seule modification. Remets ensuite `Arial, sans-serif`.

### Ce qui ne se transmet pas : les propriétés non héritées

Comme le diplôme du parent, certaines propriétés ne passent pas aux enfants : un enfant sans règle pour cette propriété reçoit sa valeur par défaut. C'est le cas de `border`, qui trace un cadre autour d'un élément (elle est détaillée au chapitre 08).

```css
#notes {
  border: 1px solid gray;
}
```

`1px solid gray` se lit : un trait de 1 pixel, plein (`solid`), gris.

Tu obtiens un cadre autour de l'article « Notes » seulement. Le titre et le paragraphe qu'il contient n'ont pas leur propre cadre, car `border` n'est pas héritée.

**Essaie :** remplace `border: 1px solid gray;` par `color: red;`. Le titre « Notes » devient rouge, car `color` est héritée. Le paragraphe `.note` reste vert : la règle `#notes p` lui donne sa propre valeur, qui l'emporte sur celle de son parent. Le lien « Retour aux crêpes » reste bleu, pour une raison expliquée plus bas. Supprime ensuite la règle `#notes`.

### Quelles propriétés sont héritées ?

Quand tu règles une propriété sur un élément, ses enfants ne la reprennent que si cette propriété est héritée. Par exemple, avec `color: red` sur une `<div>`, tous les paragraphes qu'elle contient deviennent rouges ; avec `border: 1px solid black`, seule la `<div>` reçoit un cadre, et les paragraphes n'en ont pas. Les tableaux ci-dessous indiquent, pour chaque propriété, ce qui se passe.

Voici les propriétés vues aux chapitres 07 à 09.

| Propriété héritée | Ce qu'elle règle |
|---|---|
| `color` | Elle règle la couleur du texte. |
| `font-family`, `font-size` | Elles règlent la police et la taille du texte. |
| `font-weight`, `font-style` | Elles règlent la graisse (gras ou non) et le style (italique ou non). |
| `line-height` | Elle règle la hauteur des lignes. |
| `text-align`, `text-transform` | Elles règlent l'alignement horizontal du texte et sa casse (majuscules ou minuscules). |
| `letter-spacing`, `text-shadow` | Elles règlent l'espace entre les lettres et l'ombre du texte. |
| `list-style` | Elle règle le style des puces ou des numéros d'une liste. |
| `cursor`, `visibility` | Elles règlent la forme du pointeur au survol et la visibilité d'un élément. |

| Propriété non héritée | Ce qu'elle règle |
|---|---|
| `background-color`, `background-image`, `background-repeat`, `background-size`, `background-position` | Elles règlent le fond de l'élément. |
| `border`, `box-shadow` | Elles règlent le cadre et l'ombre de la boîte. |
| `margin`, `padding` | Elles règlent l'espace extérieur et l'espace intérieur (chapitre 08). |
| `width`, `height` | Elles règlent la largeur et la hauteur. |
| `text-decoration` | Elle règle le soulignement ou le barré du texte (voir plus bas). |
| `opacity`, `object-fit` | Elles règlent la transparence et l'adaptation d'une image à son cadre. |
| `display`, `overflow` | Elles règlent le type de boîte et le débordement. |
| `position`, `top`, `right`, `bottom`, `left`, `z-index` | Elles règlent la position d'un élément et son ordre d'empilement. |

Pour les propriétés vues jusqu'ici, on peut retenir que celles qui règlent le texte sont en général héritées, et que celles qui règlent la boîte de l'élément (fond, cadre, espaces, dimensions, position) ne le sont pas. Ce n'est qu'un repère, avec des exceptions : `text-decoration` règle le texte mais n'est pas héritée, alors que `list-style`, `cursor` et `visibility` sont héritées sans être des propriétés de texte. Pour en être sûr, consulte la page MDN de la propriété.

Pour vérifier une propriété, ouvre sa page sur MDN : dans la section « Définition formelle », la ligne « Héritée » indique `oui` ou `non`.

**Essaie :** ouvre la page MDN de [`font-style`](https://developer.mozilla.org/fr/docs/Web/CSS/font-style) et relève la valeur de la ligne « Héritée », puis fais de même pour [`opacity`](https://developer.mozilla.org/fr/docs/Web/CSS/opacity).

### Forcer l'héritage : `inherit`

Parfois, un élément ne reprend pas la valeur de son parent, parce que le navigateur lui en applique une lui-même. Les liens en sont un exemple : le navigateur leur donne sa propre couleur. Dans le projet de recettes, le lien « Haut de page » du pied de page est bleu, alors que le texte du pied de page est gris foncé. La valeur `inherit` demande à un élément de reprendre la valeur de son parent :

```css
.site-footer a {
  color: inherit;
}
```

Tu obtiens un lien « Haut de page » de la même couleur que le texte du pied de page.

**Essaie :** supprime la règle et observe le lien redevenir bleu.

D'autres valeurs de contrôle existent, comme `initial` (la valeur initiale de la propriété) et `unset` ; elles sont décrites dans la page MDN [Gérer les conflits](https://developer.mozilla.org/fr/docs/Learn_web_development/Core/Styling_basics/Handling_conflicts).

### Trois cas à connaître

L'héritage a quelques particularités, que l'on découvre souvent en se demandant pourquoi un style « ne marche pas ».

**Le soulignement ne se retire pas sur un enfant.** `text-decoration` n'est pas héritée, mais un soulignement posé sur un parent est tracé sur tout son contenu, y compris sur les éléments enfants. Un enfant ne peut donc pas le retirer :

```css
.note {
  text-decoration: underline;
}

.note strong {
  text-decoration: none;
}
```

Tu obtiens la note de l'article « Crêpes » entièrement soulignée, y compris « une heure », malgré `text-decoration: none` sur le `<strong>`. Pour que « une heure » ne soit pas souligné, il faut retirer le soulignement du parent.

**Essaie :** supprime la règle `.note strong`, puis la règle `.note` : le soulignement disparaît.

**Une propriété héritée peut ne pas passer.** `list-style` est héritée, mais le navigateur donne lui-même une valeur de `list-style` aux listes `<ul>` et `<ol>` : elles ne reprennent donc pas celle de leur parent.

```css
main {
  list-style: square;
}
```

Tu obtiens des listes qui ne changent pas : les puces restent celles de la règle `ul` écrite au chapitre 09. Pour modifier les puces, la règle doit viser les listes elles-mêmes (`ul`, `ol`).

**Essaie :** supprime provisoirement la règle `ul { list-style: square; }`, puis ajoute la règle `main` ci-dessus : les puces ne changent toujours pas. Remets ensuite la règle `ul` et supprime la règle `main`.

**Un descendant peut redevenir visible.** `visibility` est héritée : un élément caché cache aussi ses enfants. Mais un enfant peut recevoir sa propre valeur.

```css
#notes {
  visibility: hidden;
}

#notes .note {
  visibility: visible;
}
```

Tu obtiens l'article « Notes » invisible, à l'exception de la note « Une pincée de sel suffit », qui reste affichée. Le titre et le lien « Retour aux crêpes » sont cachés.

**Essaie :** supprime ces deux règles pour retrouver l'article complet.

Référence : [Inheritance](https://developer.mozilla.org/en-US/docs/Web/CSS/Inheritance) (MDN, en anglais) et [`text-decoration`](https://developer.mozilla.org/fr/docs/Web/CSS/text-decoration) (MDN).

---

## 4. La spécificité

Quand deux règles visent le même élément avec la même propriété, le navigateur doit en choisir une. Reprenons le conflit de la section 1, ici simplifié :

```html
<article id="notes">
  <p class="note">Une pincée de sel suffit.</p>
</article>
```

```css
.note {
  color: brown;
}

#notes p {
  color: green;
}
```

Le paragraphe est visé par deux règles qui donnent à `color` deux valeurs différentes : marron et vert. Le navigateur n'en applique qu'une, et c'est la verte. Pourtant, `.note` vise le paragraphe directement par sa classe, et on pourrait croire qu'elle gagne. Ni l'ordre d'écriture ni la longueur de la règle n'expliquent le résultat : le navigateur compare la **spécificité** des deux sélecteurs, un score qui mesure leur degré de précision. On l'écrit avec trois chiffres : (identifiants, classes, balises).

- les identifiants (`#notes`) comptent dans le premier chiffre ;
- les classes (`.note`) comptent dans le deuxième ;
- les balises (`p`) comptent dans le troisième.

On compare chiffre par chiffre, de gauche à droite : le premier chiffre le plus grand gagne, et les suivants ne servent qu'en cas d'égalité. Pour le comprendre, pense à un classement des médailles aux Jeux olympiques : on regarde d'abord les médailles d'or (les identifiants), puis, seulement en cas d'égalité, les médailles d'argent (les classes), puis celles de bronze (les balises). Un pays qui a une médaille d'or passe devant un pays qui a dix médailles d'argent. De même, un identifiant, (1, 0, 0), l'emporte toujours sur dix classes, (0, 10, 0). Le sélecteur universel `*` et l'espace du sélecteur descendant ne comptent pour rien.

| Sélecteur | Spécificité |
|---|---|
| `*` | (0, 0, 0) |
| `p` | (0, 0, 1) |
| `.note` | (0, 1, 0) |
| `#notes` | (1, 0, 0) |
| `#notes p` | (1, 0, 1) |
| `nav a` | (0, 0, 2) |
| `nav a.highlight` | (0, 1, 2) |

Pour notre exemple : `.note` vaut (0, 1, 0) et `#notes p` vaut (1, 0, 1). Le premier chiffre de `#notes p` est plus grand : elle l'emporte, donc le paragraphe est vert. Pour qu'il ne le soit plus, il suffit de donner à la règle qui vise la note une spécificité supérieure, par exemple `#notes .note` (1, 1, 0).

En pratique, on calcule rarement ce score à la main : on écrit des sélecteurs simples, et l'inspecteur indique quelle règle l'emporte (section 2). Mais il est utile de savoir qu'il existe, pour le jour où deux sélecteurs entrent en conflit et qu'une règle ne s'applique pas comme prévu : le score permet alors de comprendre laquelle gagne, et pourquoi.

**Essaie :** ajoute à la fin de la feuille de style la règle `#notes .note { color: orange; }`. Sa spécificité est (1, 1, 0), supérieure à (1, 0, 1) : la note devient orange. Supprime ensuite cette règle.

> Remarque : un style écrit dans l'attribut `style` d'une balise (`<p style="color: red">`) l'emporte sur toutes les règles d'une feuille de style, quelle que soit leur spécificité. On l'évite : il mélange contenu et présentation, et il est difficile à surcharger. Tu l'as vu au [chapitre 07, section 3](./07-css-premiers-pas.md#dans-lattribut-style-css-en-ligne).

Les pseudo-classes et les pseudo-éléments comptent aussi dans la spécificité : tu les verras aux sections 7 et 8, avec leur règle de calcul.

Référence : [Specificity](https://developer.mozilla.org/en-US/docs/Web/CSS/Specificity) (MDN, en anglais).

---

## 5. L'ordre des règles

Si deux règles ont exactement la même spécificité, la dernière écrite l'emporte.

```css
p {
  color: blue;
}

p {
  color: green;
}
```

Tous les paragraphes sont verts. À spécificité égale, la dernière règle écrite l'emporte. Cela vaut aussi entre feuilles de style : la feuille reliée en dernier l'emporte (voir le [chapitre 07, section 4](./07-css-premiers-pas.md#plusieurs-feuilles-de-style)).

Dans le projet de recettes, ajoute à la fin de la feuille de style une seconde règle `.note`, de même spécificité que la première :

```css
.note {
  color: purple;
}
```

Tu obtiens la note de l'article « Crêpes » en violet : les deux règles `.note` ont la même spécificité, (0, 1, 0), et la dernière l'emporte. La note de l'article « Notes » reste verte : `#notes p` est plus spécifique, et l'ordre n'y change rien.

**Essaie :** déplace cette règle `.note` violette au-dessus de la première règle `.note` : la note de l'article « Crêpes » redevient brune. Supprime ensuite la règle violette.

Conséquence pratique : écris les règles générales d'abord (réglages de base, balises), puis les règles plus spécifiques (classes, composants). Tu auras rarement besoin de forcer quoi que ce soit.

---

## 6. `!important` : à éviter

La spécificité et l'ordre suffisent presque toujours à décider quelle règle l'emporte. Mais on peut vouloir donner à une déclaration la priorité sur toutes les autres, sans rien changer à son sélecteur ni à sa place dans la feuille de style.

Pour cela, on ajoute le mot-clé `!important` à la fin de la déclaration, avant le point-virgule :

```css
propriété: valeur !important;
```

- `propriété: valeur` : la déclaration habituelle ;
- `!important` : marque la déclaration comme importante. Elle l'emporte alors sur les déclarations qui ne sont pas marquées, quelle que soit leur spécificité.

Si on souhaite, dans le projet de recettes, que les notes soient rouges, on pourra déclarer ainsi :

```css
.note {
  color: red !important;
}
```

Tu obtiens les deux notes en rouge, y compris celle de l'article « Notes », alors que `#notes p` a une spécificité supérieure : l'importance passe avant la spécificité. Pour que la note de « Notes » redevienne verte, il faudrait ajouter un autre `!important` :

```css
#notes p {
  color: green !important;
}
```

Les deux déclarations sont alors importantes : la spécificité les départage, et `#notes p` l'emporte.

**Essaie :** ajoute d'abord la règle `.note` avec `!important`, observe les deux notes rouges, puis ajoute la règle `#notes p` avec `!important` et observe la note de « Notes » repasser au vert. Supprime ensuite les deux `!important` : la feuille de style retrouve son comportement normal.

**Attention au piège de `!important`.** MDN le considère comme une mauvaise pratique et recommande de l'éviter. La raison tient à la maintenance : une déclaration `!important` ne peut être battue que par une autre déclaration `!important`, de spécificité supérieure. Chaque fois qu'on en ajoute une pour corriger un conflit, on en crée une de plus, et la feuille de style devient de plus en plus difficile à comprendre et à modifier : pour changer une couleur, il faut deviner quelle déclaration importante bloque les autres.

Quand une règle ne s'applique pas, n'ajoute pas `!important` : cherche d'abord à comprendre pourquoi. Une règle ignorée a presque toujours une cause identifiable : une autre règle plus spécifique, une règle écrite plus bas, une propriété mal orthographiée, ou un style en ligne. Ouvre l'inspecteur (section 2) : il montre quelle règle l'emporte et quelles déclarations sont barrées. Une fois la cause trouvée, ajuste la spécificité ou l'ordre : la correction est alors durable, et tu sais pourquoi elle fonctionne.

Il reste utile de savoir reconnaître `!important` dans le code d'autres personnes.

---

## 7. Les pseudo-classes

Une règle doit parfois s'appliquer à un élément seulement dans un certain état (quand on le survole, par exemple) ou à une certaine position (le premier d'une liste, par exemple). Un sélecteur de balise ou de classe ne le permet pas : il vise l'élément quel que soit son état.

Pour cela, on utilise une **pseudo-classe** : un mot-clé précédé de deux-points, ajouté à la fin d'un sélecteur. Contrairement à une classe, tu n'écris rien dans le HTML : c'est le navigateur qui décide, à chaque instant, si l'élément remplit la condition. On l'écrit ainsi :

```css
sélecteur:pseudo-classe {
  propriété: valeur;
}
```

- `sélecteur` : les éléments visés au départ, par exemple `a` ou `li` ;
- `:pseudo-classe` : la condition ajoutée, par exemple `:hover`. La règle ne s'applique qu'aux éléments qui remplissent cette condition.

Écris la pseudo-classe collée au sélecteur, sans espace : `a:hover` vise les liens survolés, alors que `a :hover` vise les éléments survolés placés à l'intérieur d'un lien.

Une pseudo-classe compte comme une classe dans la spécificité : `a:hover` vaut (0, 1, 1).

### Selon l'état : `:hover` et `:focus-visible`

Pour modifier l'apparence d'un élément quand le pointeur de la souris le survole (passe dessus), on utilise la pseudo-classe `:hover`. Par exemple, si on souhaite souligner les liens au survol, on pourra déclarer ainsi :

```css
a:hover {
  text-decoration: underline;
}
```

Tu obtiens les liens du menu soulignés quand tu les survoles, alors que la règle `nav a` du chapitre 09 leur retire le soulignement. `a:hover` vaut (0, 1, 1), supérieure à `nav a` (0, 0, 2) : le deuxième chiffre est plus grand, donc elle l'emporte.

**Essaie :** remplace `underline` par `overline`, puis survole les liens du menu. Remets ensuite `underline`.

`:hover` suppose une souris, et tout le monde n'en utilise pas. Sur un écran tactile, il n'y a pas de pointeur qui passe sur un élément : `:hover` n'est jamais actif, ou seulement un très court instant après un appui. Une personne qui navigue au clavier ne survole rien non plus. Pour ces personnes, une information ou une action réservée au survol est tout simplement inaccessible. N'utilise donc le survol que comme un complément visuel, jamais comme le seul moyen d'obtenir quelque chose.

Pour le clavier, le CSS propose une autre pseudo-classe. On passe d'un lien à l'autre avec la touche Tab, et l'élément qui reçoit alors les frappes du clavier est celui qui a le **focus**. Le navigateur dessine un contour autour de lui, pour que la personne sache où elle se trouve. La pseudo-classe `:focus-visible` permet de personnaliser ce contour : elle s'applique à un élément qui a le focus quand le navigateur juge qu'il doit être visible, notamment à la navigation au clavier. Si on souhaite un contour de 2 pixels, on pourra déclarer ainsi :

```css
a:focus-visible {
  outline: 2px solid currentColor;
  outline-offset: 2px;
}
```

- `outline: 2px solid currentColor` : trace un contour autour de l'élément, dans le même ordre de valeurs que `border` (épaisseur, style, couleur). Le contour est dessiné à l'extérieur de la bordure et ne prend pas de place dans la mise en page. `currentColor` est un mot-clé qui désigne la couleur du texte de l'élément (sa propriété `color`) : le contour a donc la même couleur que le lien ;
- `outline-offset: 2px` : laisse un espace de 2 pixels entre l'élément et son contour. La valeur initiale est `0`.

Tu obtiens, en appuyant sur la touche Tab, un contour de la couleur du lien autour du premier lien du menu, puis du suivant. Au clic de souris, en général, le contour n'apparaît pas.

**Essaie :** appuie plusieurs fois sur Tab pour parcourir les liens de la page. Remplace ensuite `currentColor` par `crimson` pour changer la couleur du contour.

Ne supprime jamais le contour de focus sans le remplacer par un autre indicateur : sans lui, une personne qui navigue au clavier ne sait plus où elle se trouve.

Références : [`:hover`](https://developer.mozilla.org/fr/docs/Web/CSS/:hover), [`:focus-visible`](https://developer.mozilla.org/fr/docs/Web/CSS/:focus-visible), [`outline`](https://developer.mozilla.org/fr/docs/Web/CSS/outline) et [`outline-offset`](https://developer.mozilla.org/fr/docs/Web/CSS/outline-offset) (MDN).

### Selon la position : `:first-child`, `:last-child` et `:nth-child()`

Dans une liste ou une série de paragraphes, on peut souhaiter distinguer le premier élément, ou donner un fond à un élément sur deux, sans ajouter de classe dans le HTML. Pour cela, on utilise des pseudo-classes de position. Elles numérotent les enfants d'un même parent, dans l'ordre du HTML : le premier est le n° 1, le deuxième le n° 2, etc.

#### Premier ou dernier enfant : `:first-child` et `:last-child`

`:first-child` cible un élément qui est le premier enfant de son parent. `:last-child` cible le dernier. Si on souhaite mettre en gras le premier élément de chaque liste, on pourra déclarer ainsi :

```css
li:first-child {
  font-weight: bold;
}
```

Tu obtiens « 250 g de farine » et « Mélange la farine et les œufs. » en gras : ce sont les premiers `<li>` de la liste des ingrédients et de celle des étapes.

#### Un rang précis : `:nth-child()`

Pour cibler un autre rang que le premier ou le dernier, on utilise `:nth-child()`, avec la position entre parenthèses. Pour le premier enfant, `li:nth-child(1)` revient au même que `li:first-child` ; `:nth-child()` permet en plus de viser le deuxième, le troisième, ou un motif comme « un sur deux ». Si on souhaite donner un fond aux éléments de rang pair, on pourra déclarer ainsi :

```css
li:nth-child(even) {
  background-color: #f5f5f0;
}
```

- `even` : les éléments de rang pair (2, 4, 6…) ;
- `odd` : les éléments de rang impair (1, 3, 5…) ;
- un nombre, par exemple `2` : l'élément à cette position ;
- d'autres écritures (`An+B`) permettent des motifs plus complexes, par exemple `3n` pour un élément sur trois ; elles sont décrites sur la page MDN de `:nth-child`.

Tu obtiens un fond clair sur « 3 œufs », sur « Ajoute le lait petit à petit. » et sur « Fais cuire les crêpes dans une poêle chaude. », qui sont les éléments de rang pair de leur liste.

Le décompte porte sur tous les enfants du parent, quel que soit leur type : `li:nth-child(2)` cible un `<li>` seulement si c'est bien le deuxième enfant de son parent.

**Essaie :** remplace `even` par `odd`, puis par `2`, puis par `3n`, et observe quels éléments changent.

D'autres pseudo-classes de position existent, comme `:only-child` (l'élément qui est le seul enfant de son parent) et `:nth-last-child()` (qui fonctionne comme `:nth-child()`, mais en comptant depuis la fin) ; elles sont décrites sur MDN.

Références : [`:first-child`](https://developer.mozilla.org/fr/docs/Web/CSS/:first-child), [`:last-child`](https://developer.mozilla.org/fr/docs/Web/CSS/:last-child) et [`:nth-child`](https://developer.mozilla.org/fr/docs/Web/CSS/:nth-child) (MDN).

### L'ordre pour les liens

Un lien peut se trouver dans plusieurs états à la fois : par exemple, il peut avoir déjà été visité et être survolé en même temps. Quatre pseudo-classes permettent de lui donner une apparence pour chaque état :

- `:link` : le lien n'a pas encore été visité ;
- `:visited` : le lien a déjà été visité ;
- `:hover` : le pointeur de la souris survole le lien ;
- `:active` : le lien est en train d'être activé, par exemple pendant un clic.

Ces quatre pseudo-classes ont la même spécificité (section 4). Quand un lien correspond à plusieurs d'entre elles, c'est donc l'ordre des règles (section 5) qui décide laquelle l'emporte. On les écrit toujours dans le même ordre, qu'on retient par l'abréviation **LVHA** (Link, Visited, Hover, Active). Si on souhaite donner une couleur à chaque état, on pourra déclarer ainsi :

```css
a:link {
  color: #2563eb; /* bleu */
}

a:visited {
  color: #6d28d9; /* violet */
}

a:hover {
  color: #1d4ed8; /* bleu plus foncé */
}

a:active {
  color: #1e40af; /* bleu encore plus foncé */
}
```

Tu obtiens des liens bleus, violets une fois visités, d'un bleu plus foncé au survol, et encore plus foncé pendant le clic.

Si `:visited` était écrit après `:hover`, un lien déjà visité ne changerait plus de couleur au survol : à spécificité égale, la dernière règle l'emporte.

**Essaie :** clique sur le lien « Contact », puis reviens à la page précédente : il apparaît en violet. Inverse ensuite l'ordre de `a:visited` et de `a:hover`, et survole de nouveau ce lien déjà visité. Remets l'ordre LVHA, puis supprime ces quatre règles pour retrouver les couleurs précédentes.

---

## 8. Les pseudo-éléments

On voudrait parfois ajouter un petit élément décoratif à la page, comme un mot devant chaque note ou un symbole, sans modifier le HTML, qui n'a pas à contenir ce décor. Un sélecteur ne le permet pas : il vise des éléments qui existent déjà dans la page.

Pour cela, on utilise un **pseudo-élément**, qui s'écrit à la fin d'un sélecteur, précédé de deux fois le signe deux-points (`::`). Là où une pseudo-classe (section 7) cible un élément selon son état ou sa position, un pseudo-élément cible une partie d'un élément, ou crée un élément qui n'existe pas dans le HTML. Les deux plus courants sont `::before` et `::after` : ils créent un élément qui devient le premier enfant (`::before`) ou le dernier enfant (`::after`) de l'élément visé. On les écrit ainsi :

```css
sélecteur::before {
  content: "texte";
}
```

- `sélecteur` : l'élément dans lequel le pseudo-élément est créé ;
- `::before` ou `::after` : la place du pseudo-élément, avant ou après le contenu de l'élément ;
- `content` : le contenu à afficher, écrit entre guillemets. Cette propriété est indispensable : sans elle, ou avec la valeur `none`, le pseudo-élément n'est pas affiché.

Par défaut, le pseudo-élément est de type en ligne, comme un lien : il s'écrit à la suite du texte. On peut le mettre en forme comme n'importe quel élément. Si on souhaite faire précéder chaque note du mot « Astuce : » en gras, on pourra déclarer ainsi :

```css
.note::before {
  content: "Astuce : ";
  font-weight: bold;
}
```

- `.note::before` : crée un pseudo-élément au début de chaque élément de classe `note` ;
- `content: "Astuce : "` : le texte affiché, avec une espace avant la fin pour le séparer de la note ;
- `font-weight: bold` : met ce texte en gras, sans toucher au reste de la note.

Tu obtiens « **Astuce :** Laisse reposer la pâte une heure. » et « **Astuce :** Une pincée de sel suffit. ». Ce texte n'existe pas dans `index.html` : le HTML n'a pas changé.

**Essaie :** remplace `::before` par `::after`, et `"Astuce : "` par `" (à noter)"` : le texte apparaît à la fin de chaque note. Supprime ensuite la ligne `content` : le pseudo-élément disparaît, même si `font-weight` est toujours écrit. Remets la ligne `content`, puis supprime la règle.

Dans la spécificité, un pseudo-élément compte comme une balise : `.note::before` vaut (0, 1, 1).

> **À savoir :** ce contenu n'est pas du HTML, et MDN déconseille de s'en servir pour ajouter du contenu, car les lecteurs d'écran ne le restituent pas toujours de façon fiable. On le réserve à du décor : une information utile pour comprendre la page doit être écrite dans le HTML. Les caractères spéciaux s'écrivent aussi différemment : pas d'entités HTML (`&copy;`), mais une séquence Unicode.

Historiquement, en CSS, on écrivait les pseudo-éléments avec un seul deux-points : `:before`. Avec l'évolution des normes CSS, on écrit maintenant `::before`. Tu peux rencontrer l'ancienne notation, et les navigateurs l'acceptent, mais on utilise aujourd'hui la nouvelle écriture.

Il existe d'autres pseudo-éléments, comme `::first-letter` (la première lettre d'un élément) et `::first-line` (sa première ligne) ; ils sont décrits sur MDN.

Avec `content: ""`, un pseudo-élément n'affiche aucun texte mais existe : on peut alors lui donner une taille et un fond pour dessiner une forme (chapitre 13).

Référence : [`::before`](https://developer.mozilla.org/fr/docs/Web/CSS/::before) (MDN).

---

## À toi de jouer

Les exercices se font dans le projet de recettes, tel que tu l'as préparé à la section 1. Chaque exercice indique la section du chapitre à relire en cas de blocage. Les solutions sont dans le fichier [corrigés du chapitre 10](./corriges/10-cascade-et-heritage.md) : essaie d'abord sans.

### Exercice 1 : prévoir la couleur

*Section associée : [4. La spécificité](#4-la-spécificité).*

Voici une page et une feuille de style. Sans les exécuter, donne la couleur de chacun des trois paragraphes.

```html
<article id="notes" class="box">
  <p class="note">Texte A</p>
  <p>Texte B</p>
  <p class="note urgent">Texte C</p>
</article>
```

```css
p {
  color: black;
}

.note {
  color: green;
}

.box p {
  color: blue;
}

#notes .urgent {
  color: red;
}

.urgent {
  color: orange;
}
```

Critère : trois couleurs, chacune justifiée par la spécificité de la règle gagnante.

### Exercice 2 : surcharger sans `!important`

*Section associée : [4. La spécificité](#4-la-spécificité).*

Dans le projet de recettes, on veut que le lien « Contact » du menu soit rouge (`crimson`), mais il s'affiche en vert. Ajoute ces deux règles à la fin de `css/style.css` :

```css
.site-header nav a {
  color: darkgreen;
}

.highlight {
  color: crimson;
}
```

Le code ci-dessus n'est pas figé : tu peux le modifier ou en supprimer des parties pour corriger le problème.

Explique pourquoi, puis propose deux corrections sans `!important`.

Critère : la spécificité des deux règles est calculée et deux solutions fonctionnent.

### Exercice 3 : hériter plutôt que répéter

*Section associée : [3. L'héritage](#3-lhéritage).*

Dans le projet de recettes, le titre « Notes » de l'article est en gras, comme tous les titres : c'est le navigateur qui l'applique. On voudrait que ce titre, et lui seul, prenne l'épaisseur du texte qui l'entoure, sans écrire de valeur d'épaisseur dans la règle.

Écris la règle qui produit cet effet, ajoute-la à la fin de `css/style.css`, puis vérifie dans le navigateur que le titre n'est plus en gras.

Critère : la règle vise uniquement le titre « Notes », et la propriété `font-weight` n'y reçoit aucune valeur écrite en dur.

### Exercice 4 : le survol des liens visités

*Sections associées : [5. L'ordre des règles](#5-lordre-des-règles) et [7. Les pseudo-classes](#7-les-pseudo-classes).*

Le survol ne fonctionne pas sur les liens déjà visités. Explique pourquoi et corrige. Dans le projet de recettes, vérifie le problème avec le lien « Contact », que tu as déjà visité.

```css
a:hover {
  color: red;
}

a:visited {
  color: purple;
}
```

Le code ci-dessus n'est pas figé : tu peux le modifier ou en supprimer des parties pour corriger le problème.

Critère : l'explication cite la spécificité et l'ordre, et la correction est une simple réorganisation.

### Exercice 5 : déboguer avec les outils

*Section associée : [2. Observer un conflit avec l'inspecteur](#2-observer-un-conflit-avec-linspecteur).*

Dans le projet de recettes, avec la règle `#notes p` ajoutée à la section 1, inspecte la note de l'article « Notes ». Relève : la règle gagnante (sélecteur et couleur), la règle barrée, et la ligne de la feuille de style où se trouve la règle gagnante.

Critère : tu as nommé le sélecteur gagnant, celui qui est barré, et la source de la règle.

### Exercice 6 : des notes qui ne rapetissent pas

*Section associée : [6. `!important` : à éviter](#6-important--à-éviter).*

Dans le projet de recettes, on veut que les notes soient plus petites que les autres paragraphes, mais elles s'affichent aussi grandes. Ajoute ces deux règles à la fin de `css/style.css` :

```css
p {
  font-size: 1.25rem !important;
}

.note {
  font-size: 0.9rem;
}
```

Le code ci-dessus n'est pas figé : tu peux le modifier ou en supprimer des parties pour corriger le problème.

Explique pourquoi, puis corrige sans ajouter d'autre `!important`.

Critère : l'explication cite `!important` et la spécificité, et la correction simplifie le code existant au lieu d'en ajouter.

### Exercice 7 : des états et des positions

*Section associée : [7. Les pseudo-classes](#7-les-pseudo-classes).*

Dans le projet de recettes, mets en forme les éléments suivants sans modifier le HTML : les liens du menu changent d'apparence au survol, ils affichent un contour visible quand on y accède au clavier, le premier ingrédient est mis en valeur, et une étape de préparation sur deux a un fond clair.

Critère : les règles utilisent des pseudo-classes d'état et de position, la propriété `outline` est employée pour le contour, et les quatre effets sont visibles dans le navigateur.

### Exercice 8 : une flèche après le lien

*Section associée : [8. Les pseudo-éléments](#8-les-pseudo-éléments).*

Dans le projet de recettes, fais apparaître une petite flèche vers le haut à la suite du lien « Haut de page » du pied de page, sans modifier `index.html`.

Critère : la règle utilise un pseudo-élément avec la propriété `content`, la flèche apparaît après le lien, et `index.html` n'a pas changé.

---

## Erreurs fréquentes

| Symptôme | Cause probable | Vérification |
|---|---|---|
| Ma règle est barrée dans l'inspecteur | un sélecteur plus spécifique l'emporte | compare les spécificités, ou cherche une règle écrite plus bas |
| Un style appliqué sur un parent ne passe pas aux enfants | la propriété n'est pas héritée (marge, bordure, fond) | vérifie dans la documentation si la propriété est héritée |
| Les liens n'ont pas la couleur du texte | le navigateur colore les liens lui-même | `.site-footer a { color: inherit; }` |
| Un soulignement posé sur un parent ne s'enlève pas sur son enfant | le soulignement est tracé sur tout le contenu du parent | ne le pose pas sur le parent : applique-le seulement aux éléments à souligner |
| J'ajoute `!important` pour qu'une règle s'applique | une autre règle plus spécifique ou écrite plus bas l'emporte : `!important` masque le problème sans le résoudre | retire `!important`, trouve la règle gagnante dans l'inspecteur, puis ajuste le sélecteur ou l'ordre |
| Le survol ne marche pas sur un lien visité | `:visited` est écrit après `:hover` | respecte l'ordre LVHA |
| Le contour de focus n'apparaît pas quand je clique | `:focus-visible` s'applique surtout à la navigation au clavier | teste avec la touche Tab |
| `:nth-child()` ne cible pas l'élément attendu | le décompte porte sur tous les enfants du parent, de tous types | inspecte les éléments voisins dans l'inspecteur |
| Mon pseudo-élément `::before` n'apparaît pas | la propriété `content` est absente, invalide, ou vaut `none` | ajoute `content` (au minimum `content: "";`) |
| Ma règle n'a aucun effet alors que le sélecteur est juste | la propriété ou la valeur est mal écrite | l'inspecteur signale une déclaration invalide par une icône d'avertissement |

---

## Récapitulatif et auto-évaluation

À retenir :

- certaines propriétés (couleur et police du texte) sont héritées, d'autres (marges, bordures, fond, position) ne le sont pas ; la page MDN d'une propriété indique si elle est héritée ;
- `inherit` force un élément à reprendre la valeur de son parent ;
- quelques propriétés ont des particularités avec l'héritage : `text-decoration`, `list-style` et `visibility` ;
- la cascade départage les règles dans cet ordre de priorité : l'importance (`!important`), la spécificité, puis l'ordre d'écriture ;
- la spécificité se compare chiffre par chiffre : identifiants, classes (et pseudo-classes), balises (et pseudo-éléments) ;
- à spécificité égale, la dernière règle écrite l'emporte ;
- une règle qui l'emporte sur une autre la surcharge, pour la propriété en conflit seulement ;
- `!important` est à éviter : il ne se surcharge que par un autre `!important`, ce qui rend la feuille de style difficile à maintenir ;
- une pseudo-classe (`:hover`, `:focus-visible`, `:first-child`, `:nth-child()`) cible un élément selon son état ou sa position ; celles des liens s'écrivent dans l'ordre `:link`, `:visited`, `:hover`, `:active` ;
- on ne supprime pas le contour de focus sans le remplacer ;
- un pseudo-élément (`::before`, `::after`) crée du contenu décoratif, exige la propriété `content` et s'écrit avec deux fois deux-points ;
- l'inspecteur montre quelle règle gagne et lesquelles sont barrées.

Questions pour t'auto-évaluer (réponses dans le fichier de corrigés) :

1. Cite deux propriétés héritées et deux propriétés qui ne le sont pas.
2. Quelle est la spécificité de `#notes p` ? Et celle de `.note` ? Laquelle gagne ?
3. Que se passe-t-il quand deux règles ont la même spécificité ?
4. Pourquoi évite-t-on `!important` ?
5. Dans l'inspecteur, comment reconnais-tu qu'une déclaration a été surchargée par une autre ?
6. Quelle valeur permet de forcer un élément à reprendre la valeur de son parent ?
7. Pourquoi ne faut-il pas supprimer le contour de focus ?
8. Que cible `li:nth-child(2)` ?
9. Que se passe-t-il si on écrit une règle `::before` sans propriété `content` ?
10. Quelle est la spécificité de `li:nth-child(2)::before` ?

---

Chapitre suivant : 11, Flexbox.
