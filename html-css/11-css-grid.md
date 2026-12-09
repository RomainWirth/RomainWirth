# 11. CSS Grid

Durée estimée : 60 minutes
Prérequis : chapitres 09 et 10

## Objectifs

À la fin de ce chapitre, tu sais :

- activer une grille avec `display: grid` et définir des colonnes avec `grid-template-columns` ;
- utiliser l'unité `fr`, `repeat()` et `minmax()` ;
- créer une grille qui s'adapte sans media query avec `auto-fill` ou `auto-fit` ;
- placer un élément sur plusieurs colonnes ou lignes ;
- nommer des zones avec `grid-template-areas` ;
- choisir entre Flexbox et Grid.

Ce chapitre n'est pas utilisé dans les kits (sauf en bonus au jour 4 du kit 5 jours) : il complète ta boîte à outils.

---

## 1. Le point de départ

Flexbox organise les éléments sur une seule dimension : une ligne ou une colonne. Pour une mise en page à deux dimensions, avec des lignes et des colonnes alignées (une galerie régulière, un tableau de bord, une page avec en-tête, barre latérale, contenu et pied de page), CSS Grid est l'outil adapté.

Référence : [Grilles](https://developer.mozilla.org/fr/docs/Learn_web_development/Core/CSS_layout/Grids) (MDN, en français) et [concepts de base de Grid](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_grid_layout/Basic_concepts_of_grid_layout) (en anglais).

---

## 2. Une première grille

Comme avec Flexbox, il y a un conteneur et des éléments (ses enfants directs).

```html
<div class="gallery">
  <article class="card">1</article>
  <article class="card">2</article>
  <article class="card">3</article>
  <article class="card">4</article>
  <article class="card">5</article>
  <article class="card">6</article>
</div>
```

```css
.gallery {
  display: grid;
  grid-template-columns: 200px 200px 200px;
  gap: 16px;
}
```

Les six cartes se rangent sur deux lignes de trois colonnes, chaque colonne mesurant 200px. Les lignes se créent seules, selon le nombre d'éléments. `gap` règle l'espace entre les lignes et les colonnes (un seul `gap` pour les deux, ou `gap: ligne colonne`).

Référence : [`grid-template-columns`](https://developer.mozilla.org/fr/docs/Web/CSS/grid-template-columns).

---

## 3. L'unité `fr` et `repeat()`

L'unité `fr` (« fraction ») répartit l'espace disponible :

```css
.gallery {
  display: grid;
  grid-template-columns: 1fr 1fr 1fr;
  gap: 16px;
}
```

Trois colonnes égales, qui se partagent toute la largeur. Avec `1fr 2fr`, la deuxième colonne est deux fois plus large que la première. Tu peux mélanger : `200px 1fr` donne une colonne fixe et une colonne qui prend le reste (utile pour une barre latérale).

`repeat()` évite de répéter une valeur :

```css
grid-template-columns: repeat(3, 1fr);
```

Référence : [`repeat()`](https://developer.mozilla.org/fr/docs/Web/CSS/repeat).

---

## 4. Une grille adaptative sans media query

La combinaison de `repeat()`, `auto-fill` et `minmax()` crée une grille qui adapte le nombre de colonnes à la largeur disponible :

```css
.gallery {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
  gap: 16px;
}
```

Lecture :

- `minmax(250px, 1fr)` : chaque colonne mesure au moins 250px et au plus une fraction de l'espace ;
- `auto-fill` : le navigateur crée autant de colonnes que la largeur le permet.

Sur un grand écran, quatre ou cinq colonnes. Sur un téléphone, une seule.

`auto-fit` fonctionne de la même façon, mais quand il reste de la place, il étire les colonnes occupées pour remplir la ligne, alors qu'`auto-fill` garde des colonnes vides. Teste les deux avec peu d'éléments pour voir la différence.

Référence : [`minmax()`](https://developer.mozilla.org/fr/docs/Web/CSS/minmax).

---

## 5. Placer un élément sur plusieurs cases

Un élément peut occuper plusieurs colonnes ou lignes avec `grid-column` et `grid-row` et le mot-clé `span` :

```css
.card.featured {
  grid-column: span 2;
}
```

La carte mise en avant occupe deux colonnes. On peut aussi donner des numéros de lignes de grille : `grid-column: 1 / 3` va du début de la ligne 1 au début de la ligne 3 (donc deux colonnes).

---

## 6. Les zones nommées

Pour une page entière, `grid-template-areas` permet de dessiner la mise en page avec des noms :

```css
.page {
  display: grid;
  grid-template-columns: 200px 1fr;
  grid-template-areas:
    "header header"
    "sidebar content"
    "footer footer";
  gap: 16px;
}

.page > header  { grid-area: header; }
.page > aside   { grid-area: sidebar; }
.page > main    { grid-area: content; }
.page > footer  { grid-area: footer; }
```

La structure est lisible d'un coup d'œil. Pour une version adaptée aux petits écrans, il suffit de redéfinir `grid-template-areas` (chapitre 12).

---

## 7. Flexbox ou Grid ?

| Besoin | Outil |
|---|---|
| aligner des éléments sur une ligne (menu, barre d'outils) | Flexbox |
| centrer un élément | Flexbox |
| la taille dépend du contenu | Flexbox |
| une structure en lignes et en colonnes alignées | Grid |
| une page entière avec des zones | Grid |
| une galerie régulière | Grid (ou Flexbox, les deux conviennent) |

Les deux se combinent : une grille pour la page, Flexbox dans chaque cellule. Si tu hésites, demande-toi : « est-ce que je pense en une dimension ou en deux ? »

---

## Pratiquer en jouant

- [Grid Garden](https://cssgridgarden.com/#fr) : en français, tu arroses des carottes en écrivant du CSS Grid. Les niveaux suivent à peu près l'ordre de ce chapitre. Le site affiche des encarts publicitaires.

---

## À toi de jouer

Les solutions sont dans le fichier [corrigés du chapitre 11](./corriges/11-css-grid.md) : essaie d'abord sans.

### Exercice 1 : trois colonnes égales

Transforme une liste de six cartes en une grille de trois colonnes égales, avec 16px d'espace.

Critère : trois colonnes de même largeur, deux lignes.

### Exercice 2 : une barre latérale

Crée une mise en page à deux colonnes : une barre latérale de 220px et un contenu qui occupe tout le reste.

Critère : en redimensionnant la fenêtre, seule la colonne de contenu change de largeur.

### Exercice 3 : une grille adaptative

Écris une galerie dont le nombre de colonnes s'adapte à la largeur de la fenêtre, avec des colonnes d'au moins 220px.

Critère : sans media query, la galerie passe de plusieurs colonnes à une seule en réduisant la fenêtre.

### Exercice 4 : une carte à la une

Dans la galerie de l'exercice 3, fais occuper deux colonnes à la première carte.

Critère : la première carte est deux fois plus large que les autres.

### Exercice 5 : une page à zones

Reproduis la mise en page de la section 6 (en-tête, barre latérale, contenu, pied de page) sur une page de ton choix.

Critère : l'en-tête et le pied de page occupent toute la largeur.

---

## Erreurs fréquentes

| Symptôme | Cause probable | Vérification |
|---|---|---|
| Rien ne change | `display: grid` est sur les éléments au lieu du parent | applique-le au conteneur |
| Une colonne déborde | largeurs fixes en pixels | utilise `fr` ou `minmax()` |
| Des cases vides dans la grille | un nom de zone est mal orthographié | compare `grid-area` et `grid-template-areas` |
| Colonnes vides à droite | `auto-fill` avec peu d'éléments | essaie `auto-fit` |
| Un élément ne bouge pas avec `grid-column` | le parent n'est pas une grille | vérifie `display: grid` |

---

## Récapitulatif et auto-évaluation

À retenir :

- Grid organise en deux dimensions : lignes et colonnes ;
- `display: grid` sur le parent, `grid-template-columns` définit les colonnes ;
- `fr` répartit l'espace, `repeat()` évite les répétitions, `minmax()` fixe un minimum et un maximum ;
- `repeat(auto-fill, minmax(250px, 1fr))` donne une grille adaptative ;
- `span` étend un élément sur plusieurs cases, `grid-template-areas` nomme les zones ;
- Flexbox pour une dimension, Grid pour deux, et on peut combiner.

Questions pour t'auto-évaluer (réponses dans le fichier de corrigés) :

1. Que signifie `grid-template-columns: 1fr 2fr` ?
2. À quoi sert `repeat(3, 1fr)` ?
3. Que fait `minmax(250px, 1fr)` ?
4. Comment faire occuper deux colonnes à un élément ?
5. Dans quel cas préfère-t-on Flexbox à Grid ?

---

## Dans les kits

Ce chapitre est abordé en bonus à la fin du jour 4 du [kit 5 jours](./kit-apprenants/html-css-5j/jour-04.md). Il n'est pas utilisé dans le kit 3 jours.

Chapitre suivant : 12, le responsive.
