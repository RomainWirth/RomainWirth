# 10. Flexbox

Durée estimée : 60 minutes
Prérequis : chapitres 04, 07 et 09

## Objectifs

À la fin de ce chapitre, tu sais :

- activer Flexbox avec `display: flex` et distinguer le conteneur de ses éléments ;
- choisir la direction et aligner les éléments avec `justify-content` et `align-items` ;
- espacer les éléments avec `gap` ;
- faire passer les éléments à la ligne avec `flex-wrap` et régler leur taille avec `flex` ;
- construire un en-tête avec navigation et une galerie de cartes.

---

## 1. Le point de départ

Par défaut, les éléments de type bloc s'empilent les uns sous les autres. Pour mettre un logo à gauche et un menu à droite, ou aligner trois cartes côte à côte, il faut une mise en page. Flexbox est l'outil conçu pour répartir des éléments sur une seule ligne ou une seule colonne, et pour les aligner proprement.

Référence : [Flexbox](https://developer.mozilla.org/fr/docs/Learn_web_development/Core/CSS_layout/Flexbox) (MDN, en français) et [concepts de base de Flexbox](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_flexible_box_layout/Basic_concepts_of_flexbox) (en anglais).

---

## 2. Conteneur et éléments

Pour utiliser Flexbox, tu agis sur deux niveaux :

- le conteneur flex : l'élément parent, sur lequel tu écris `display: flex` ;
- les éléments flex : ses enfants directs, qui se mettent en ligne.

```html
<nav class="menu">
  <a href="index.html">Accueil</a>
  <a href="recipes.html">Recettes</a>
  <a href="contact.html">Contact</a>
</nav>
```

```css
.menu {
  display: flex;
}
```

Les trois liens se placent côte à côte. Seuls les enfants directs du conteneur deviennent des éléments flex : un élément à l'intérieur d'un lien n'est pas concerné.

Référence : [`display`](https://developer.mozilla.org/fr/docs/Web/CSS/display).

---

## 3. Les deux axes

Flexbox raisonne avec deux axes :

- l'axe principal : la direction dans laquelle les éléments se suivent (horizontale par défaut) ;
- l'axe secondaire : perpendiculaire à l'axe principal.

`flex-direction` change l'axe principal :

```css
.menu {
  display: flex;
  flex-direction: column; /* les éléments s'empilent verticalement */
}
```

Valeurs : `row` (défaut), `column`, et leurs variantes inversées `row-reverse` et `column-reverse`.

---

## 4. Aligner et répartir

| Propriété | Agit sur | Rôle |
|---|---|---|
| `justify-content` | l'axe principal | répartit les éléments le long de la ligne |
| `align-items` | l'axe secondaire | aligne les éléments dans l'autre sens |

Valeurs courantes de `justify-content` : `flex-start` (défaut), `center`, `flex-end`, `space-between` (premier et dernier collés aux bords, espace égal entre les autres), `space-around`, `space-evenly`.

Valeurs courantes de `align-items` : `stretch` (défaut, les éléments s'étirent), `center`, `flex-start`, `flex-end`.

Un en-tête classique, avec le titre à gauche et le menu à droite, centrés verticalement :

```css
.site-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
}
```

> Remarque : si `flex-direction` vaut `column`, les rôles s'inversent : `justify-content` agit alors verticalement et `align-items` horizontalement. C'est la source de confusion la plus courante.

---

## 5. Espacer avec `gap`

`gap` ajoute de l'espace entre les éléments, sans en mettre avant le premier ni après le dernier :

```css
.menu {
  display: flex;
  gap: 16px;
}
```

C'est plus simple et plus fiable que de poser des marges sur chaque élément.

Référence : [`gap`](https://developer.mozilla.org/fr/docs/Web/CSS/gap).

---

## 6. Passer à la ligne : `flex-wrap`

Par défaut, les éléments restent sur une seule ligne, quitte à se serrer. `flex-wrap: wrap` autorise le passage à la ligne :

```css
.gallery {
  display: flex;
  flex-wrap: wrap;
  gap: 16px;
}
```

---

## 7. Régler la taille : `flex`

La propriété `flex` règle comment un élément grandit et rétrécit. Elle regroupe trois valeurs : `flex-grow` (peut-il grandir ?), `flex-shrink` (peut-il rétrécir ?) et `flex-basis` (taille de départ).

```css
.card {
  flex: 1 1 250px;
}
```

Lecture : la carte part d'une taille de 250px, peut grandir pour occuper l'espace restant, et peut rétrécir. Combinée avec `flex-wrap: wrap`, cette ligne donne une galerie qui s'adapte seule : autant de cartes par ligne que la place le permet, chacune d'au moins 250px environ, qui se partagent l'espace libre.

Quelques écritures utiles :

| Écriture | Effet |
|---|---|
| `flex: 1` | l'élément grandit et partage l'espace à égalité avec les autres |
| `flex: 0 0 200px` | taille fixe de 200px, ne grandit ni ne rétrécit |
| `flex: 1 1 250px` | base de 250px, souple dans les deux sens |

Références : [`flex`](https://developer.mozilla.org/fr/docs/Web/CSS/flex).

---

## 8. Cas pratique : en-tête et galerie

```html
<header class="site-header">
  <h1>Recettes simples</h1>
  <nav class="menu">
    <a href="index.html">Accueil</a>
    <a href="contact.html">Contact</a>
  </nav>
</header>

<main>
  <div class="gallery">
    <article class="card">...</article>
    <article class="card">...</article>
    <article class="card">...</article>
  </div>
</main>
```

```css
.site-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 16px;
}

.menu {
  display: flex;
  gap: 16px;
}

.gallery {
  display: flex;
  flex-wrap: wrap;
  gap: 16px;
}

.card {
  flex: 1 1 250px;
}
```

Tu peux imbriquer des conteneurs flex : ici, `.site-header` est un conteneur flex, et `.menu`, qui est l'un de ses éléments, est lui-même un conteneur flex pour ses liens.

---

## Pratiquer en jouant

Deux jeux gratuits permettent de s'entraîner à Flexbox en situation. Fais-les après avoir lu le chapitre.

- [Flexbox Froggy](https://flexboxfroggy.com/#fr) : en français, tu guides des grenouilles vers leur nénuphar en écrivant du CSS. Idéal pour `justify-content`, `align-items` et `flex-direction`. Le site affiche des encarts publicitaires.
- [Flexbox Zombies](https://mastery.games/flexboxzombies/) : un cours en forme de jeu, plus complet, en anglais. Il demande de créer un compte. Les conditions d'accès peuvent évoluer : vérifie sur le site si l'accès est toujours gratuit.

---

## À toi de jouer

Les solutions sont dans le fichier [corrigés du chapitre 10](./corriges/10-flexbox.md) : essaie d'abord sans.

### Exercice 1 : un menu horizontal

Transforme la navigation de ta page en un menu horizontal, avec 16px d'espace entre les liens.

Critère : les liens sont alignés sur une ligne, avec un écart régulier, sans marge sur chaque lien.

### Exercice 2 : l'en-tête

Place le titre à gauche et le menu à droite de l'en-tête, centrés verticalement.

Critère : le titre et le menu sont aux deux extrémités de la ligne et alignés sur le même axe horizontal.

### Exercice 3 : centrer au milieu

Un bloc de 300px de haut contient un texte. Centre ce texte horizontalement et verticalement dans le bloc, avec Flexbox.

Critère : le texte est exactement au centre du bloc.

### Exercice 4 : la galerie

Construis une galerie de six cartes qui passe automatiquement de trois cartes par ligne à une carte par ligne quand on réduit la fenêtre.

Critère : pas de media query, les cartes se réorganisent seules.

### Exercice 5 : trouver l'erreur

Les liens ne sont pas côte à côte. Pourquoi ?

```css
.menu a {
  display: flex;
  gap: 16px;
}
```

Critère : tu identifies que `display: flex` doit être sur le parent.

---

## Erreurs fréquentes

| Symptôme | Cause probable | Vérification |
|---|---|---|
| Rien ne change | `display: flex` est sur les éléments au lieu de leur parent | applique-le au conteneur |
| `justify-content` n'a pas l'effet attendu | l'axe principal est vertical (`column`) | les rôles des deux propriétés s'inversent |
| Les éléments sont écrasés sur une ligne | pas de `flex-wrap: wrap` | ajoute `flex-wrap: wrap` sur le conteneur |
| Les cartes sont de largeurs inégales | `flex` absent ou contenu de tailles différentes | utilise `flex: 1 1 250px` |
| Un petit-enfant ne se comporte pas en élément flex | seuls les enfants directs le deviennent | imbrique un nouveau conteneur flex |

---

## Récapitulatif et auto-évaluation

À retenir :

- `display: flex` s'écrit sur le parent, et ses enfants directs deviennent des éléments flex ;
- `justify-content` agit sur l'axe principal, `align-items` sur l'axe secondaire ;
- `gap` espace les éléments ;
- `flex-wrap: wrap` autorise le passage à la ligne ;
- `flex: 1 1 250px` donne des éléments à la fois souples et d'une taille de départ définie.

Questions pour t'auto-évaluer (réponses dans le fichier de corrigés) :

1. Sur quel élément écrit-on `display: flex` ?
2. Quelle propriété répartit les éléments sur l'axe principal ?
3. Que se passe-t-il pour `justify-content` si `flex-direction` vaut `column` ?
4. À quoi sert `flex-wrap: wrap` ?
5. Que signifie `flex: 1 1 250px` ?

---

## Dans les kits

Ces notions sont appliquées au projet Ma Vitrine dans le [kit 5 jours](./kit-apprenants/html-css-5j/jour-04.md) (jour 4) et dans le [kit 3 jours](./kit-apprenants/html-css-3j/jour-03.md) (jour 3).

Chapitre suivant : 11, CSS Grid.
