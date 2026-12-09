# Corrigés du chapitre 08 : cascade et héritage

Ce fichier contient les solutions des exercices du [chapitre 08](../08-cascade-et-heritage.md). Essaie d'abord de les résoudre sans le consulter.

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

`.site-header nav a` vaut (0, 1, 2) : une classe et deux balises. `.highlight` vaut (0, 1, 0). Les deux ont une classe, mais la première a en plus deux balises : elle l'emporte, donc le lien reste blanc. L'ordre d'écriture ne change rien, car les spécificités ne sont pas égales.

Deux corrections possibles :

1. Augmenter la spécificité de la règle du lien doré, au moins au niveau de la première :

```css
.site-header nav a.highlight {
  color: gold;
}
```

Spécificité (0, 2, 2), supérieure à (0, 1, 2).

2. Simplifier la règle générale pour qu'elle soit moins spécifique que `.highlight` :

```css
nav a {
  color: white;
}

.highlight {
  color: gold;
}
```

`nav a` vaut (0, 0, 2), inférieure à `.highlight` (0, 1, 0). C'est la solution à préférer : elle garde des sélecteurs simples.

---

## Exercice 3 : hériter plutôt que répéter

```css
.site-footer a {
  color: inherit;
}
```

Les liens du pied de page reprennent la couleur de texte de leur parent, quelle qu'elle soit. Si tu changes la couleur du pied de page plus tard, les liens suivent.

---

## Exercice 4 : corriger l'ordre des états

`a:hover` et `a:visited` valent tous deux (0, 1, 1) : même spécificité. C'est donc la dernière règle écrite qui l'emporte. Ici `a:visited` est écrite après `a:hover` : sur un lien déjà visité, la couleur violette écrase la couleur rouge du survol.

Correction : respecter l'ordre LVHA.

```css
a:link {
  color: blue;
}

a:visited {
  color: purple;
}

a:hover {
  color: red;
}

a:active {
  color: darkred;
}
```

---

## Exercice 5 : déboguer avec les outils

Dans l'inspecteur, pour le paragraphe `.note` de la section « Notes » :

- règle gagnante : `#notes p`, couleur `#166534` (vert) ;
- règle barrée : `.note`, couleur `#92400e` (marron), car sa spécificité est inférieure ;
- la source : le fichier `css/style.css`, avec le numéro de ligne de la règle `#notes p` (affiché à droite de la règle).

La règle `p` (`#444444`) est également barrée. L'onglet des valeurs calculées affiche la couleur finale et renvoie vers la règle gagnante.

---

## Réponses aux questions d'auto-évaluation

1. Propriétés héritées : par exemple `color` et `font-family`. Propriétés non héritées : par exemple `margin` et `background-color`.
2. `#notes p` vaut (1, 0, 1), `.note` vaut (0, 1, 0). `#notes p` gagne, car son premier chiffre (identifiants) est plus grand.
3. La dernière règle écrite l'emporte.
4. Parce qu'il force la priorité : pour le surcharger, il faut un autre `!important`, et la feuille de style devient difficile à maintenir. Il vaut mieux ajuster la spécificité ou l'ordre.
5. Dans l'inspecteur, panneau des styles : la déclaration écrasée est barrée, et la règle qui l'emporte est visible au-dessus.
