# 08. Le box model

Durée estimée : 55 minutes
Prérequis : chapitres 04 et 07

## Objectifs

À la fin de ce chapitre, tu sais :

- décrire la boîte que le navigateur dessine autour de chaque élément (contenu, padding, bordure, marge) ;
- écrire `padding`, `margin` et `border` avec leurs raccourcis ;
- expliquer l'effet de `box-sizing: border-box` et calculer la largeur réelle d'un élément ;
- centrer un bloc avec `margin: 0 auto` et limiter sa largeur avec `max-width` ;
- arrondir les angles et ajouter une ombre.

---

## 1. Qu'est-ce que le modèle de boîte ?

Un navigateur lit le code d'une page HTML, l'interprète, puis en affiche une représentation graphique à l'écran. Cet affichage se fait en deux dimensions : la fenêtre du navigateur est un rectangle, plus ou moins grand, qui comprend deux zones. En haut, l'interface du navigateur (onglets, barre d'adresse) ; en dessous, la zone qui affiche le contenu de la page.

Dans cette zone, le navigateur place chaque élément de la page (un titre, un paragraphe, une image, un lien…) dans une boîte rectangulaire. En CSS, tout élément est ainsi entouré d'une boîte. Le **modèle de boîte** (*box model* en anglais) décrit les parties de cette boîte (le contenu, l'espace intérieur, la bordure et l'espace extérieur) et la façon dont elles fonctionnent ensemble. Le CSS permet de régler chacune de ces parties : c'est lui qui fixe la taille d'un élément et l'espace qui l'entoure. Comprendre le modèle de boîte est incontournable pour maîtriser la mise en page.

Référence : [Le modèle de boîte](https://developer.mozilla.org/fr/docs/Learn_web_development/Core/Styling_basics/Box_model).

### Une page est un ensemble de boîtes emboîtées

Les éléments HTML sont imbriqués : le `body` contient un `header`, qui contient un titre, et ainsi de suite. Les boîtes suivent la même imbrication : la boîte du `body` contient celle du `header`, qui contient celle du titre.

Il existe deux familles de boîtes. Une boîte **en bloc** commence sur une nouvelle ligne et respecte `width` et `height` (par défaut, c'est le cas de `header`, `main`, `article` ou `p`). Une boîte **en ligne** ne commence pas sur une nouvelle ligne, et `width`, `height` et les marges haut et bas n'ont aucun effet sur elle (par défaut, c'est le cas de `a`, `strong` ou `span`). Les propriétés de ce chapitre s'appliquent pleinement aux boîtes en bloc ; les boîtes en ligne n'en utilisent qu'une partie.

### Voir les boîtes sur ta page

Les boîtes sont invisibles par défaut. Pour les voir, on peut leur donner une bordure. Sur ta page, ajoute cette règle à la fin de `css/style.css` :

```css
body, header, main, article, footer, strong {
  border: 1px solid red;
}
```

Tu obtiens des rectangles rouges emboîtés : le `body` entoure tout, le `header`, le `main` et le `footer` sont dedans, et chaque `article` est dans le `main`. Le mot « une heure » de la note a aussi son rectangle : c'est une boîte en ligne, placée au milieu du texte. Autour du rectangle du `body`, un espace blanc le sépare du bord de la fenêtre : c'est une marge que le navigateur donne au `body` par défaut (en général 8 px).

**Essaie :** ouvre l'inspecteur (chapitre 01), clique sur un élément et repère sa boîte à l'écran.

Cette règle ne sert qu'à observer : **supprime-la** avant de passer à la suite.

---

## 2. Les quatre couches d'une boîte

Le schéma montre les quatre couches d'une boîte, emboîtées :

![Schéma d'une boîte CSS : de l'extérieur vers l'intérieur, la marge, la bordure, le padding, puis le contenu.](./assets/modele-de-boites.svg)

De l'intérieur vers l'extérieur :

| Couche | Ce que c'est | Propriétés CSS qui agissent sur la couche |
|---|---|---|
| Contenu | C'est ce que la boîte contient : le texte, l'image, etc. | `width` (la largeur) et `height` (la hauteur) |
| Padding | C'est l'espace situé à l'intérieur de la boîte, entre le contenu et la bordure. La couleur ou l'image de fond de l'élément s'affiche aussi dans cet espace. | `padding` |
| Border | C'est la délimitation de la boîte : un trait qui entoure le contenu et le padding. | `border` |
| Margin | C'est l'espace entre cette boîte et les autres, à l'extérieur de la boîte. Il ne fait pas partie de la surface de la boîte : la couleur de fond de l'élément ne s'y applique pas, et on y voit ce qui se trouve derrière, par exemple le fond de l'élément parent. | `margin` |

### Une page de test

Pour manipuler ces couches, tu vas travailler dans la suite de ce chapitre sur une page à part, qui ne fait pas partie de ton site. Dans ton dossier `recipes/`, à côté de `index.html`, crée un fichier `boites.html`.

Une page HTML commence toujours par la même structure, que tu as vue au chapitre 01 (avec Emmet, tape `!` dans le fichier vide pour l'obtenir). Écris-la, avec un élément `<style>` dans le `<head>` (chapitre 07, section 3) pour y mettre le CSS de la page, et une carte dans le `<body>` :

```html
<!DOCTYPE html>
<html lang="fr">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Boîtes</title>
    <style>
      /* Les règles des exemples iront ici */
    </style>
  </head>
  <body>
    <main>
      <article class="card">
        <h2>Crêpes</h2>
        <p>Une pâte souple, prête en dix minutes.</p>
      </article>
    </main>
  </body>
</html>
```

L'élément `<article>` porte un attribut `class="card"` : c'est un nom de classe que tu choisis, ici « card » (carte), qui permet de le cibler en CSS avec `.card` (chapitre 07, section 5). Les règles de ce chapitre s'écrivent dans l'élément `<style>` de `boites.html`, sauf indication contraire. Cette page est faite pour t'entraîner : tu peux la supprimer à la fin du chapitre.

Ouvre `boites.html` dans le navigateur, puis l'inspecteur (chapitre 01) : sélectionne la carte et regarde le schéma coloré dans l'onglet des styles. C'est ce même modèle, avec les valeurs réelles de ta page.

---

## 3. Padding, border et margin

Chaque couche de la boîte se règle avec la propriété qui porte son nom : `border`, `padding` et `margin`.

### La propriété `border`

La propriété `border` trace le trait de la bordure. Elle regroupe trois valeurs : l'épaisseur, le style et la couleur. On peut les déclarer dans l'ordre que l'on souhaite. Voici l'ordre utilisé dans la documentation MDN :

```css
border: épaisseur style couleur;
```

- **L'épaisseur** est une valeur positive avec une unité, par exemple `1px`, `0.1em` ou `0.1rem`, ou l'un des mots-clés `thin` (fin), `medium` (moyen) et `thick` (épais). Les pourcentages ne sont pas acceptés.
- **Le style** est l'un des dix mots-clés du tableau ci-dessous.
- **La couleur** s'écrit comme au chapitre 07 : par son nom, en hexadécimal ou avec `rgb()`. Si tu l'omets, la bordure prend la couleur du texte de l'élément.

| Style | Aspect |
|---|---|
| `none` | aucune bordure |
| `hidden` | aucune bordure (même effet que `none`) |
| `solid` | un trait continu |
| `dashed` | une série de tirets |
| `dotted` | une série de points ronds |
| `double` | deux traits |
| `groove` | effet 3D : bordure gravée dans la page |
| `ridge` | effet 3D : bordure en relief |
| `inset` | effet 3D : la boîte paraît enfoncée |
| `outset` | effet 3D : la boîte paraît ressortir |

Le détail de chaque style (par exemple le cas de `hidden`) est décrit dans la page MDN [`border-style`](https://developer.mozilla.org/fr/docs/Web/CSS/border-style).

Le style est indispensable : sans lui, aucune bordure n'apparaît, même si tu donnes une épaisseur et une couleur.

Sur ta page, tu veux qu'un élément soit entouré d'un trait fin et gris :

```css
.card {
  border: 1px solid #cccccc;
}
```

Ici, `1px` est l'épaisseur, `solid` le style (un trait continu) et `#cccccc` la couleur (un gris clair).

**Essaie :** remplace `solid` par `dashed`, puis par `double`, et augmente l'épaisseur à `4px`.

Pour ne régler qu'un côté, on utilise l'une de ces cinq propriétés :

| Propriété | Côté concerné |
|---|---|
| `border` | les quatre côtés |
| `border-top` | le haut |
| `border-right` | la droite |
| `border-bottom` | le bas |
| `border-left` | la gauche |

### Les valeurs de `padding` et de `margin`

`padding` et `margin` acceptent de une à quatre valeurs, lues dans le sens des aiguilles d'une montre en commençant par le haut, et se déclarent de la même façon : `propriété: haut droite bas gauche`.

| Écriture | Effet |
|---|---|
| `padding: 16px`<br>`margin: 16px` | 16px sur les quatre côtés |
| `padding: 8px 16px`<br>`margin: 8px 16px` | 8px en haut et en bas, 16px à droite et à gauche |
| `padding: 8px 16px 24px`<br>`margin: 8px 16px 24px` | 8px en haut, 16px à droite et à gauche, 24px en bas |
| `padding: 8px 16px 24px 4px`<br>`margin: 8px 16px 24px 4px` | 8px en haut, 16px à droite, 24px en bas, 4px à gauche |

Pour régler un seul côté, comme pour `border`, on ajoute `-top`, `-right`, `-bottom` ou `-left` au nom de la propriété :

| Côté | Padding | Margin |
|---|---|---|
| haut | `padding-top` | `margin-top` |
| droite | `padding-right` | `margin-right` |
| bas | `padding-bottom` | `margin-bottom` |
| gauche | `padding-left` | `margin-left` |

`padding` accepte une valeur avec une unité ou un pourcentage (relatif à la largeur du bloc englobant), mais pas de valeur négative. `margin` accepte une valeur avec une unité, un pourcentage (relatif lui aussi à la largeur du bloc englobant), une valeur négative (qui rapproche l'élément de ses voisins plus que la valeur par défaut ne le permettrait) ou le mot-clé `auto`, que tu retrouveras à la section 5.

Références : [`border`](https://developer.mozilla.org/fr/docs/Web/CSS/border), [`padding`](https://developer.mozilla.org/fr/docs/Web/CSS/padding), [`margin`](https://developer.mozilla.org/fr/docs/Web/CSS/margin).

---

## 4. `box-sizing` : la largeur réelle

Par défaut, la largeur du contenu est désignée par la propriété `width`. Pour obtenir la largeur réelle de l'élément, il faut ajouter le padding et la bordure.

On souhaite obtenir un élément de 300px de large au total, avec 16px de padding et une bordure de 1px :

```css
.card {
  width: 300px;
  padding: 16px;
  border: 1px solid #cccccc;
}
```

La largeur réelle de la boîte se calcule ainsi : `width` + `padding` + `border`. Le padding et la bordure s'appliquent de chaque côté (à gauche et à droite), ce qui donne : 300 + 2 × 16 + 2 × 1 = 334px. La boîte est donc plus large de 34px que les 300px souhaités.

Pour éviter de faire ces calculs, on peut utiliser la propriété `box-sizing`. Par défaut, elle vaut `content-box` : `width` ne compte que le contenu, comme on vient de le voir. Avec `box-sizing: border-box`, `width` et `height` comptent le contenu, le padding et la bordure (mais pas la marge). Il n'est alors plus nécessaire d'additionner la bordure et le padding pour obtenir la taille réelle de la boîte.

```css
.card {
  box-sizing: border-box;
  width: 300px;
  padding: 16px;
  border: 1px solid #cccccc;
}
```

La boîte mesure 300px au total, comme on le souhaitait, et le contenu s'adapte : 300 − 2 × 16 − 2 × 1 = 266px.

Appliquer `border-box` à tous les éléments est un choix courant parmi les développeurs. Le sélecteur universel `*` (chapitre 07, section 5) permet de le faire en une seule règle :

```css
* {
  box-sizing: border-box;
}
```

**À faire :** ajoute cette règle dans l'élément `<style>` de `boites.html` pour la tester, puis au début de `css/style.css`, avant les autres règles, pour ton projet. Elle fera partie de ton projet pour la suite du cours.

> Remarque : la marge n'est jamais comprise dans `width`, quelle que soit la valeur de `box-sizing`.

Référence : [`box-sizing`](https://developer.mozilla.org/fr/docs/Web/CSS/box-sizing).

---

## 5. Centrer un bloc horizontalement

Pour limiter la largeur d'un élément, on dispose de deux propriétés :

- `width` fixe sa largeur (section 4).
- `max-width` définit sa largeur maximale : elle empêche `width` de dépasser cette valeur, et elle l'emporte sur `width`. Sa valeur initiale est `none` (aucune limite). Elle accepte une valeur avec une unité (par exemple `800px`) ou un pourcentage de la largeur du bloc englobant.

Lorsqu'un bloc est moins large que son parent, il se place au début de son parent (à gauche) et l'espace restant reste à sa droite. On peut le centrer horizontalement en réglant ses marges gauche et droite sur `auto` : le navigateur choisit alors une marge adaptée, et répartit l'espace restant à égalité de chaque côté.

Sur ta page de test, tu veux que le contenu principal ne dépasse pas 800px de large, et qu'il soit centré :

```css
main {
  max-width: 800px;
  margin: 0 auto;
}
```

`margin: 0 auto` règle les marges haute et basse sur 0, et les marges gauche et droite sur `auto`. Tu obtiens un contenu qui mesure au plus 800px et qui est centré dans la fenêtre. Si la fenêtre est plus étroite que 800px, le bloc prend toute la largeur disponible.

Avec `width: 800px` à la place de `max-width: 800px`, le bloc garderait 800px même dans une fenêtre plus étroite : une barre de défilement horizontale apparaîtrait.

**Essaie :** remplace `800px` par `400px`, puis élargis et rétrécis la fenêtre. Remplace ensuite `max-width` par `width` et observe la barre de défilement horizontale quand la fenêtre est plus étroite que le bloc.

`margin: auto` ne centre que horizontalement, et seulement si le bloc est moins large que son parent.

Références : [`max-width`](https://developer.mozilla.org/fr/docs/Web/CSS/max-width), [`margin`](https://developer.mozilla.org/fr/docs/Web/CSS/margin).

---

## 6. La fusion des marges verticales

Quand la marge basse d'un bloc rencontre la marge haute du bloc qui le suit, elles ne s'additionnent pas : elles fusionnent en une seule marge, dont la taille est la plus grande des deux. Si elles sont égales, il n'en reste qu'une.

Sur ta page de test, le titre de la carte a une marge basse de 24px, et le paragraphe qui le suit une marge haute de 16px :

```css
h2 { margin-bottom: 24px; }
p  { margin-top: 16px; }
```

Tu obtiens un espace de 24px entre le titre et le paragraphe, et non 40px.

**Essaie :** remplace `24px` par `10px` : l'espace devient 16px, la plus grande des deux marges.

Cette fusion ne concerne que les marges verticales. Elle ne se produit pas dans toutes les situations : la documentation MDN détaille les autres cas.

**Une bonne pratique pour éviter ce calcul :** n'espacer les éléments que dans un seul sens. Par exemple, on n'utilise que `margin-bottom` pour les éléments qui se suivent, et jamais `margin-top`. Deux marges ne se rencontrent alors plus, et aucune fusion ne se produit. Ce n'est pas une règle du CSS, mais une convention recommandée notamment par Harry Roberts : [Single-direction margin declarations](https://csswizardry.com/2012/06/single-direction-margin-declarations/) (en anglais).

Référence : [Fusion des marges](https://developer.mozilla.org/fr/docs/Web/CSS/Guides/Box_model/Margin_collapsing).

---

## 7. Arrondis et ombres

Afin de donner du relief et de styliser une boîte, on peut arrondir ses angles et lui ajouter une ombre. Pour cela, on utilise les propriétés `border-radius` et `box-shadow`.

### La propriété `border-radius`

La propriété `border-radius` arrondit les coins du bord extérieur de la boîte. L'arrondi s'applique aussi au fond de la boîte, même sans bordure. Sa valeur initiale est `0` (angles droits).

Avec une seule valeur, les quatre coins sont arrondis de la même façon :

```css
border-radius: rayon;
```

Avec quatre valeurs, elles s'appliquent dans le sens des aiguilles d'une montre en commençant par le coin en haut à gauche :

```css
border-radius: haut-gauche haut-droite bas-droite bas-gauche;
```

Le rayon est une valeur avec une unité (par exemple `8px`) ou un pourcentage. Il ne peut pas être négatif. Un pourcentage se rapporte à la taille de la boîte : la largeur pour l'arrondi horizontal, la hauteur pour l'arrondi vertical. Par exemple :

| Valeur | Résultat sur une boîte carrée |
|---|---|
| `0%` | des angles droits, comme sans arrondi |
| `50%` | un cercle |
| `100%` | le même cercle : le navigateur limite les rayons pour que les coins ne se chevauchent pas |

Sur une boîte rectangulaire, `50%` donne une ellipse.

### La propriété `box-shadow`

La propriété `box-shadow` ajoute une ombre autour de la boîte. Sa valeur initiale est `none`. L'ombre ne modifie pas la taille de la boîte.

```css
box-shadow: décalage-horizontal décalage-vertical flou étalement couleur;
```

- **Le décalage horizontal et le décalage vertical** placent l'ombre par rapport à la boîte. Un décalage horizontal négatif la place à gauche, un décalage vertical négatif au-dessus.
- **Le flou** (facultatif, `0` par défaut) adoucit l'ombre : plus il est grand, plus l'ombre est étendue et légère. Il ne peut pas être négatif.
- **L'étalement** (facultatif, `0` par défaut) agrandit l'ombre s'il est positif, la réduit s'il est négatif.
- **La couleur** est celle de l'ombre.

Sur ta page de test, tu veux arrondir la carte et lui donner une ombre légère :

```css
.card {
  border-radius: 8px;
  box-shadow: 0 2px 6px #999999;
}
```

Ici, `8px` est le rayon de l'arrondi, et l'ombre est décalée de 0 horizontalement et de 2px vers le bas, avec un flou de 6px. Tu obtiens une carte aux coins arrondis, légèrement détachée du fond.

**Essaie :** remplace `8px` par `50%`, puis `100%`. Remplace ensuite `2px` par `10px`, puis par `-10px`.

Références : [`border-radius`](https://developer.mozilla.org/fr/docs/Web/CSS/border-radius), [`box-shadow`](https://developer.mozilla.org/fr/docs/Web/CSS/box-shadow).

---

## À toi de jouer

Les solutions sont dans le fichier [corrigés du chapitre 08](./corriges/08-box-model.md) : essaie d'abord sans.

Les exercices se font dans la page de test `boites.html`.

### Exercice 1 : lire la boîte dans l'inspecteur

Dans le `<style>` de `boites.html`, applique à `.card` : `padding: 16px; border: 2px solid #2563eb; margin: 24px;`. Ouvre l'inspecteur et relève les quatre valeurs du schéma de la boîte.

Critère : tu retrouves 16, 2 et 24 aux bons endroits.

### Exercice 2 : calculer la largeur réelle

Une carte a `width: 400px; padding: 20px; border: 2px solid;`. Quelle est sa largeur réelle (a) par défaut, (b) avec `box-sizing: border-box` ?

Critère : deux calculs détaillés.

### Exercice 3 : les raccourcis

Écris la marge qui donne : 10px en haut, 20px à droite, 30px en bas, 40px à gauche, puis la marge qui donne 12px en haut et en bas et 24px à gauche et à droite.

Critère : deux déclarations en une seule ligne chacune.

### Exercice 4 : centrer le contenu

Fais en sorte que le `<main>` de ta page de test ne dépasse jamais 800px de large et soit centré. Réduis la fenêtre pour vérifier.

Critère : le contenu est centré quand la fenêtre est large, et il s'adapte à la largeur de la fenêtre quand elle est plus étroite que 800px, sans défilement horizontal.

### Exercice 5 : une carte soignée

Donne à `.card` un fond blanc, un padding de 16px, une bordure fine grise, des coins arrondis de 8px et une ombre légère.

Critère : la carte se détache du fond de la page sans effet appuyé.

---

## Erreurs fréquentes

| Symptôme | Cause probable | Vérification |
|---|---|---|
| Un élément déborde de son conteneur | padding et bordure s'ajoutent à `width` | `* { box-sizing: border-box; }` |
| La bordure n'apparaît pas | pas de style (`solid`) dans la déclaration | écris `border: 1px solid couleur` |
| `margin: auto` ne centre pas | l'élément n'a pas de largeur définie, ou il n'est pas un bloc | ajoute `max-width` ou `width` |
| L'espace entre deux blocs est plus petit que prévu | fusion des marges verticales | l'inspecteur montre la marge réelle |
| Un défilement horizontal apparaît | une largeur fixe plus grande que l'écran | remplace `width` par `max-width` |

---

## Récapitulatif et auto-évaluation

À retenir :

- chaque élément est une boîte : contenu, padding, bordure, marge ;
- `padding` est à l'intérieur de la boîte (fond visible), `margin` est à l'extérieur ;
- `box-sizing: border-box` inclut padding et bordure dans `width` ;
- `max-width` et `margin: 0 auto` limitent et centrent un bloc ;
- les marges verticales de blocs consécutifs fusionnent.

Questions pour t'auto-évaluer (réponses dans le fichier de corrigés) :

1. Quelle différence entre `padding` et `margin` ?
2. Que désigne `width` par défaut, et avec `border-box` ?
3. Que fait `margin: 8px 16px` ?
4. Pourquoi une bordure peut-elle ne pas s'afficher ?
5. Quelle est la différence entre `width: 800px` et `max-width: 800px` quand la fenêtre est plus étroite que 800px ?

---

Chapitre suivant : 09, les propriétés CSS courantes.
