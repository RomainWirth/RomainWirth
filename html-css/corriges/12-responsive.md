# Corrigés du chapitre 12 : le responsive

Ce fichier contient les solutions des exercices du [chapitre 12](../12-responsive.md). Essaie d'abord de les résoudre sans le consulter.

---

## Exercice 1 : le viewport

La ligne à placer dans le `<head>` :

```html
<meta name="viewport" content="width=device-width, initial-scale=1">
```

Sans elle, en mode appareil, le navigateur simule un écran d'environ 980px puis réduit la page : le texte est minuscule et les media queries semblent ne pas fonctionner. Avec elle, la page utilise la largeur réelle de l'écran simulé.

---

## Exercice 2 : des images fluides

```css
img {
  max-width: 100%;
  height: auto;
}
```

Sans cette règle, l'image de 1200px dépasse de la carte de 300px. Avec elle, l'image est réduite à la largeur de la carte, et `height: auto` conserve les proportions.

---

## Exercice 3 : un menu qui s'empile

```css
.menu {
  display: flex;
  gap: 16px;
}

@media (max-width: 600px) {
  .menu {
    flex-direction: column;
  }
}
```

La règle de base (menu horizontal) s'applique partout. En dessous de 600px, la media query ajoute `flex-direction: column`.

---

## Exercice 4 : transformer en mobile first

```css
.layout {
  display: grid;
  grid-template-columns: 1fr;
}

@media (min-width: 701px) {
  .layout {
    grid-template-columns: 220px 1fr;
  }
}
```

La règle de base décrit le petit écran (une colonne). La media query ajoute la barre latérale à partir de 701px. On écrit 701px et non 700px pour que le résultat soit exactement le même qu'avant : à 700px, `max-width: 700px` était vraie, donc la page était sur une seule colonne.

---

## Exercice 5 : trouver son point de rupture

La valeur dépend de ta page. Exemple de démarche : en réduisant la fenêtre, le menu déborde à 540px de large. On écrit alors :

```css
@media (max-width: 560px) {
  .menu {
    flex-direction: column;
  }
}
```

On prend une marge de sécurité, car le texte du menu peut changer ou la police peut varier d'un appareil à l'autre.

---

## Réponses aux questions d'auto-évaluation

1. Le navigateur simule un écran d'environ 980px de large puis réduit la page : le texte est très petit et les media queries ne se déclenchent pas comme prévu.
2. L'image ne dépasse jamais la largeur de son conteneur, mais elle ne s'agrandit pas au-delà de sa taille d'origine.
3. Les règles s'appliquent quand la largeur de la fenêtre est de 768px ou plus.
4. Mobile first : on écrit d'abord le style du petit écran, puis on ajoute des règles avec `min-width`. Desktop first : on écrit d'abord le style du grand écran, puis on simplifie avec `max-width`.
5. En réduisant la fenêtre et en repérant la largeur à laquelle la mise en page devient gênante.
