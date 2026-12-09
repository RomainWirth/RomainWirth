# Corrigés du chapitre 11 : CSS Grid

Ce fichier contient les solutions des exercices du [chapitre 11](../11-css-grid.md). Essaie d'abord de les résoudre sans le consulter.

---

## Exercice 1 : trois colonnes égales

```css
.gallery {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 16px;
}
```

Les six cartes se rangent sur deux lignes de trois, chaque colonne ayant la même largeur.

---

## Exercice 2 : une barre latérale

```css
.layout {
  display: grid;
  grid-template-columns: 220px 1fr;
  gap: 16px;
}
```

La première colonne reste à 220px, la seconde prend tout l'espace restant grâce à `1fr`.

---

## Exercice 3 : une grille adaptative

```css
.gallery {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
  gap: 16px;
}
```

Le navigateur crée autant de colonnes d'au moins 220px que la largeur le permet. Sur un petit écran, il n'en reste qu'une.

---

## Exercice 4 : une carte à la une

```css
.card:first-child {
  grid-column: span 2;
}
```

Si la grille n'a qu'une seule colonne (petit écran), `span 2` crée une colonne implicite supplémentaire et peut provoquer un débordement. Pour éviter cela, on limite cette règle aux écrans plus larges avec une media query (chapitre 12).

---

## Exercice 5 : une page à zones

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

.page > header { grid-area: header; }
.page > aside  { grid-area: sidebar; }
.page > main   { grid-area: content; }
.page > footer { grid-area: footer; }
```

Chaque nom répété dans `grid-template-areas` indique une zone qui s'étend sur plusieurs colonnes : ici, `header` et `footer` occupent les deux colonnes.

---

## Réponses aux questions d'auto-évaluation

1. Deux colonnes : la seconde est deux fois plus large que la première, l'espace disponible étant partagé en trois fractions.
2. À créer trois colonnes égales sans répéter `1fr` trois fois.
3. Chaque colonne mesure au minimum 250px et peut grandir jusqu'à une fraction de l'espace disponible.
4. Avec `grid-column: span 2` sur cet élément.
5. Quand les éléments se placent sur une seule dimension (un menu, un alignement, un centrage) ou quand leur taille dépend de leur contenu.
