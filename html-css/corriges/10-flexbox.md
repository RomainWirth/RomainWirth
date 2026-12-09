# Corrigés du chapitre 10 : Flexbox

Ce fichier contient les solutions des exercices du [chapitre 10](../10-flexbox.md). Essaie d'abord de les résoudre sans le consulter.

---

## Exercice 1 : un menu horizontal

```css
nav {
  display: flex;
  gap: 16px;
}
```

Le conteneur est le `<nav>`, ses liens sont les éléments flex. `gap` crée l'écart uniquement entre les liens.

---

## Exercice 2 : l'en-tête

```css
.site-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
}
```

Le titre et le menu sont les deux enfants directs de l'en-tête. `space-between` les pousse aux extrémités, `align-items: center` les centre verticalement.

---

## Exercice 3 : centrer au milieu

```css
.box {
  height: 300px;
  display: flex;
  justify-content: center;
  align-items: center;
}
```

`justify-content: center` centre sur l'axe horizontal, `align-items: center` sur l'axe vertical.

---

## Exercice 4 : la galerie

```css
.gallery {
  display: flex;
  flex-wrap: wrap;
  gap: 16px;
}

.card {
  flex: 1 1 250px;
}
```

Chaque carte vise 250px. Sur une grande largeur, trois cartes ou plus tiennent sur une ligne et se partagent l'espace. En réduisant la fenêtre, elles passent à la ligne, jusqu'à une seule par ligne. Si la dernière ligne contient moins de cartes, elles s'étirent pour occuper toute la largeur : c'est le comportement attendu de `flex-grow`.

---

## Exercice 5 : trouver l'erreur

`display: flex` est appliqué aux liens (`.menu a`), alors qu'il faut l'appliquer à leur parent, `.menu`. Un lien devenu conteneur flex n'organise que son propre contenu. Correction :

```css
.menu {
  display: flex;
  gap: 16px;
}
```

---

## Réponses aux questions d'auto-évaluation

1. Sur le parent, c'est-à-dire le conteneur des éléments à organiser.
2. `justify-content`.
3. Elle agit alors verticalement, car l'axe principal devient vertical. `align-items` agit horizontalement.
4. À autoriser les éléments à passer à la ligne quand la place manque, au lieu de rester sur une seule ligne.
5. L'élément part d'une taille de 250px, peut grandir pour occuper l'espace libre (premier 1) et peut rétrécir (second 1).
