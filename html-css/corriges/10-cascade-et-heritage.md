# Corrigés du chapitre 10 : cascade et héritage

Ce fichier contient les solutions des exercices du [chapitre 10](../10-cascade-et-heritage.md). Essaie d'abord de les résoudre sans le consulter.

---

## Exercice 1 : prévoir la couleur

Spécificités des règles :

- `p` : (0, 0, 1)
- `.note` : (0, 1, 0)
- `.box p` : (0, 1, 1)
- `#notes .urgent` : (1, 1, 0)
- `.urgent` : (0, 1, 0)

- Texte A (classe `note`) : bleu. Les règles qui s'appliquent sont `p`, `.note` et `.box p`. La plus spécifique est `.box p` (0, 1, 1), qui l'emporte sur `.note` (0, 1, 0).
- Texte B (aucune classe) : bleu. Les règles qui s'appliquent sont `p` et `.box p`. La plus spécifique est `.box p`.
- Texte C (classes `note` et `urgent`) : rouge. `#notes .urgent` (1, 1, 0) a un identifiant, donc le premier chiffre le plus grand, et gagne contre toutes les autres.

---

## Exercice 2 : surcharger sans `!important`

`.site-header nav a` vaut (0, 1, 2) : une classe et deux balises. `.highlight` vaut (0, 1, 0). Les deux ont une classe, mais la première a en plus deux balises : elle l'emporte, donc le lien « Contact » reste vert. L'ordre d'écriture ne change rien, car les spécificités ne sont pas égales.

Deux corrections possibles :

1. Augmenter la spécificité de la règle du lien rouge, pour qu'elle dépasse celle de la première règle :

```css
.site-header nav a.highlight {
  color: crimson;
}
```

Spécificité (0, 2, 2), supérieure à (0, 1, 2).

2. Simplifier la règle générale pour qu'elle soit moins spécifique que `.highlight` :

```css
nav a {
  color: darkgreen;
}

.highlight {
  color: crimson;
}
```

`nav a` vaut (0, 0, 2), inférieure à `.highlight` (0, 1, 0). C'est la solution à préférer : elle garde des sélecteurs simples.

---

## Exercice 3 : hériter plutôt que répéter

```css
#notes h2 {
  font-weight: inherit;
}
```

Sans cette règle, le navigateur applique le gras aux titres. Avec elle, le titre « Notes » reprend l'épaisseur de son parent, l'article, qui est normale : il n'est plus en gras. Les autres titres restent en gras, puisque la règle ne vise que celui-ci. Aucune valeur d'épaisseur n'est écrite : si l'épaisseur du texte de l'article change plus tard, le titre suit.

---

## Exercice 4 : le survol des liens visités

`a:hover` et `a:visited` valent tous deux (0, 1, 1) : même spécificité. C'est donc la dernière règle écrite qui l'emporte. Ici `a:visited` est écrite après `a:hover` : sur un lien déjà visité, elle surcharge `a:hover` pour la propriété `color`, et le survol n'a plus d'effet.

Correction : écrire `a:visited` avant `a:hover`.

```css
a:visited {
  color: purple;
}

a:hover {
  color: red;
}
```

Avec les quatre états, l'ordre à respecter est LVHA : `:link`, `:visited`, `:hover`, `:active` (section 7).

---

## Exercice 5 : déboguer avec les outils

Dans l'inspecteur, pour le paragraphe `.note` de l'article « Notes » :

- règle gagnante : `#notes p`, couleur `green` (vert) ;
- règle barrée : `.note`, dont la déclaration `color` (marron, `var(--color-secondary)`) est barrée, car la spécificité de `.note` est inférieure ;
- la source : le fichier `css/style.css`, avec le numéro de ligne de la règle `#notes p` (affiché à droite de la règle).

Le panneau des valeurs calculées affiche la couleur finale ; la flèche à côté de la propriété `color` renvoie vers la règle gagnante.

---

## Exercice 6 : des notes qui ne rapetissent pas

`p` vaut (0, 0, 1) et `.note` vaut (0, 1, 0) : sans `!important`, `.note` l'emporterait. Mais `p` contient `font-size: 1.25rem !important` : l'importance passe avant la spécificité, donc cette déclaration surcharge celle de `.note`, et les notes gardent la taille des autres paragraphes.

Correction : retirer `!important`, qui est la cause du blocage.

```css
p {
  font-size: 1.25rem;
}

.note {
  font-size: 0.9rem;
}
```

Les deux déclarations ont maintenant la même importance : la spécificité décide, et `.note` l'emporte. Les notes sont plus petites que les autres paragraphes.

---

## Exercice 7 : des états et des positions

```css
nav a:hover {
  text-decoration: underline;
}

nav a:focus-visible {
  outline: 2px solid currentColor;
  outline-offset: 2px;
}

ul li:first-child {
  font-weight: bold;
}

ol li:nth-child(even) {
  background-color: #f5f5f0;
}
```

- `nav a:hover` : les liens du menu sont soulignés au survol. La règle vaut (0, 1, 2), supérieure à `nav a` (0, 0, 2) qui retire le soulignement : elle l'emporte ;
- `nav a:focus-visible` : un contour de 2 pixels, de la couleur du lien, apparaît quand on accède aux liens avec la touche Tab. `outline-offset` l'écarte de 2 pixels. D'autres valeurs fonctionnent aussi ;
- `ul li:first-child` : le premier ingrédient (« 250 g de farine ») est en gras. Sans `ul`, le premier élément de la liste des étapes serait aussi en gras ;
- `ol li:nth-child(even)` : les étapes de rang pair (la deuxième et la quatrième) ont un fond clair. `odd` convient aussi, en mettant en valeur la première et la troisième : l'énoncé ne précise pas par quelle étape commencer.

---

## Exercice 8 : une flèche après le lien

```css
.site-footer a::after {
  content: " ↑";
}
```

- `.site-footer a::after` : crée un pseudo-élément à la fin de chaque lien du pied de page ;
- `content: " ↑"` : le caractère à afficher, précédé d'une espace pour le séparer du lien. Si ton clavier ne permet pas de saisir la flèche, la séquence Unicode `\2191` produit le même caractère.

La flèche apparaît à la suite du lien « Haut de page », et `index.html` n'a pas changé.

---

## Réponses aux questions d'auto-évaluation

1. Propriétés héritées : par exemple `color` et `font-family`. Propriétés non héritées : par exemple `margin` et `background-color`.
2. `#notes p` vaut (1, 0, 1), `.note` vaut (0, 1, 0). `#notes p` gagne, car son premier chiffre (identifiants) est plus grand.
3. La dernière règle écrite l'emporte.
4. Parce qu'il force la priorité : pour le surcharger, il faut un autre `!important`, et la feuille de style devient difficile à maintenir. Il vaut mieux ajuster la spécificité ou l'ordre.
5. Dans le panneau des règles de l'inspecteur, la déclaration surchargée est barrée. La règle qui l'emporte est listée au-dessus, car les règles sont classées de la plus spécifique à la moins spécifique (section 2).
6. `inherit`.
7. Sans contour, une personne qui navigue au clavier ne sait plus quel élément a le focus. Si on le personnalise avec `:focus-visible`, on le remplace par un autre indicateur visible.
8. Le `<li>` (ou plus généralement l'élément du sélecteur) qui est le deuxième enfant de son parent. Le décompte porte sur tous les enfants du parent, quel que soit leur type.
9. Le pseudo-élément n'est pas affiché, même si les autres déclarations (`font-weight` par exemple) sont écrites.
10. (0, 1, 2) : `:nth-child(2)` est une pseudo-classe et compte comme une classe ; `li` et `::before` comptent chacun comme une balise.
