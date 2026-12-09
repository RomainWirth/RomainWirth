# Corrigés du chapitre 09 : le box model

Ce fichier contient les solutions des exercices du [chapitre 09](../09-box-model.md). Essaie d'abord de les résoudre sans le consulter.

---

## Exercice 1 : lire la boîte dans l'inspecteur

Le schéma de l'inspecteur affiche, de l'extérieur vers l'intérieur : margin 24, border 2, padding 16, puis les dimensions du contenu. Les valeurs sont identiques sur les quatre côtés, car tu as utilisé la valeur unique.

---

## Exercice 2 : calculer la largeur réelle

- (a) Par défaut : 400 + 20 + 20 (padding gauche et droite) + 2 + 2 (bordures) = 444px.
- (b) Avec `box-sizing: border-box` : 400px. Le contenu mesure alors 400 - 20 - 20 - 2 - 2 = 356px.

---

## Exercice 3 : les raccourcis

```css
margin: 10px 20px 30px 40px;
```

Les valeurs suivent le sens des aiguilles d'une montre : haut, droite, bas, gauche.

```css
margin: 12px 24px;
```

Deux valeurs : la première pour le haut et le bas, la seconde pour la gauche et la droite.

---

## Exercice 4 : centrer le contenu

```css
main {
  max-width: 800px;
  margin: 0 auto;
}
```

Sur grand écran, le bloc fait 800px et les marges automatiques le centrent. Sur petit écran, `max-width` lui permet de rétrécir : il n'y a pas de défilement horizontal. Avec `width: 800px`, il aurait débordé.

---

## Exercice 5 : une carte soignée

```css
.card {
  background-color: white;
  padding: 16px;
  border: 1px solid #dddddd;
  border-radius: 8px;
  box-shadow: 0 2px 6px rgba(0, 0, 0, 0.1);
}
```

---

## Réponses aux questions d'auto-évaluation

1. `padding` est l'espace à l'intérieur de la boîte, entre le contenu et la bordure, et le fond le recouvre. `margin` est l'espace à l'extérieur, entre cette boîte et les autres, toujours transparent.
2. Par défaut, `width` désigne la largeur du contenu seul. Avec `border-box`, elle inclut le contenu, le padding et la bordure.
3. 8px en haut et en bas, 16px à gauche et à droite.
4. Le style de bordure (par exemple `solid`) est absent : sans lui, aucune bordure n'est dessinée.
5. `width: 800px` impose 800px, même si l'écran est plus petit, ce qui provoque un débordement. `max-width: 800px` plafonne la largeur à 800px, mais le bloc rétrécit si l'écran est plus étroit.
