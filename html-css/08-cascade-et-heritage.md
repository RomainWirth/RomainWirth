# 08. Cascade et héritage

Durée estimée : 55 minutes
Prérequis : chapitres 04 et 07

## Objectifs

À la fin de ce chapitre, tu sais :

- expliquer pourquoi certaines propriétés passent d'un élément à ses enfants (l'héritage) ;
- calculer la spécificité d'un sélecteur et prévoir quelle règle l'emporte ;
- expliquer le rôle de l'ordre des règles ;
- utiliser les pseudo-classes courantes (`:hover`, `:focus-visible`, `:first-child`, `:nth-child`) dans le bon ordre ;
- déboguer un style qui ne s'applique pas avec les outils de développement.

---

## 1. Le point de départ

Tu as déjà vécu cette situation : tu écris une règle CSS, tu enregistres, et rien ne change. Le CSS n'est pas cassé : plusieurs règles se disputent le même élément, et le navigateur en choisit une. Ce choix s'appelle la cascade, d'où le « Cascading » de Cascading Style Sheets. Ce chapitre t'explique comment il se fait.

Pour les exemples, utilise cette page et cette feuille de style de départ (`index.html` et `css/style.css` dans un dossier de travail, avec le `<link>` du chapitre 07).

```html
<body>
  <header class="site-header">
    <h1>Recettes simples</h1>
    <nav>
      <a href="#pancakes">Crêpes</a>
      <a href="#notes" class="highlight">Notes</a>
    </nav>
  </header>

  <main>
    <article id="pancakes">
      <h2>Crêpes</h2>
      <p>Une pâte souple, prête en dix minutes.</p>
      <p class="note">Laisse reposer la pâte une heure.</p>
    </article>

    <article id="notes">
      <h2>Notes</h2>
      <p class="note">Une pincée de sel suffit.</p>
    </article>
  </main>

  <footer class="site-footer">
    <p>© 2026 Recettes simples. <a href="#pancakes">Haut de page</a></p>
  </footer>
</body>
```

```css
body {
  color: #333333;
  font-family: system-ui, sans-serif;
}

p {
  color: #444444;
}

.note {
  color: #92400e;
}

#notes p {
  color: #166534;
}
```

Ouvre la page : les deux paragraphes `.note` ne sont pas de la même couleur. La note de la section « Notes » est verte, alors que la règle `.note` la voulait marron. Les paragraphes suivants expliquent pourquoi.

Référence : [Gérer les conflits](https://developer.mozilla.org/fr/docs/Learn_web_development/Core/Styling_basics/Handling_conflicts) (MDN, en français) et [introduction à la cascade](https://developer.mozilla.org/en-US/docs/Web/CSS/Cascade) (en anglais).

---

## 2. L'héritage

Certaines propriétés sont transmises d'un élément à ses enfants, à moins qu'une règle ne les remplace. On dit qu'elles sont héritées.

```css
body {
  color: #333333;
  font-family: system-ui, sans-serif;
}
```

Aucun paragraphe n'a besoin de `font-family` : ils héritent de celle du `body`. Cela évite de répéter la même déclaration partout.

| Propriétés héritées | Propriétés non héritées |
|---|---|
| `color` | `background-color` |
| `font-family`, `font-size`, `font-weight` | `margin`, `padding` |
| `line-height`, `text-align` | `border` |
| `list-style` | `width`, `height` |

La logique : le texte se comporte comme un ensemble (une couleur de texte sur la page entière a du sens), alors qu'une marge ou une bordure appartient à une boîte précise.

### Forcer ou refuser l'héritage

La valeur `inherit` demande explicitement de reprendre la valeur du parent :

```css
.site-footer a {
  color: inherit;
}
```

Les liens du pied de page prennent la couleur du texte du pied de page. Cela te sert parce que le navigateur applique sa propre couleur aux liens (bleue) : sans cette règle, un lien n'hérite pas de la couleur de son parent.

Référence : [Inheritance](https://developer.mozilla.org/en-US/docs/Web/CSS/Inheritance) (en anglais).

---

## 3. La spécificité

Quand deux règles visent le même élément avec la même propriété, le navigateur compare la spécificité de leurs sélecteurs. On la note avec trois chiffres : (identifiants, classes, balises).

- les identifiants (`#notes`) comptent dans le premier chiffre ;
- les classes (`.note`), les attributs (`[title]`) et les pseudo-classes (`:hover`) comptent dans le deuxième ;
- les balises (`p`) comptent dans le troisième.

On compare chiffre par chiffre, de gauche à droite : le premier chiffre le plus grand gagne, et les suivants ne servent qu'en cas d'égalité.

| Sélecteur | Spécificité |
|---|---|
| `p` | (0, 0, 1) |
| `.note` | (0, 1, 0) |
| `#notes` | (1, 0, 0) |
| `#notes p` | (1, 0, 1) |
| `nav a` | (0, 0, 2) |
| `nav a.highlight` | (0, 1, 2) |
| `a:hover` | (0, 1, 1) |

Retour à ta page : pour la note de la section « Notes », deux règles s'appliquent.

- `.note` a pour spécificité (0, 1, 0) ;
- `#notes p` a pour spécificité (1, 0, 1).

Le premier chiffre de `#notes p` est plus grand : elle l'emporte, donc la note est verte. La spécificité ne dépend pas de l'ordre d'écriture, ni de la longueur de la règle.

> Remarque : un style écrit dans l'attribut `style` d'une balise (`<p style="color: red">`) l'emporte sur toutes les règles d'une feuille de style. On l'évite : il mélange contenu et présentation, et il est difficile à surcharger.

Référence : [Specificity](https://developer.mozilla.org/en-US/docs/Web/CSS/Specificity) (en anglais).

---

## 4. L'ordre des règles

Si deux règles ont exactement la même spécificité, la dernière écrite l'emporte.

```css
p {
  color: blue;
}

p {
  color: green;
}
```

Tous les paragraphes sont verts. Ce comportement se retrouve entre feuilles de style : la feuille liée en dernier dans le `<head>` l'emporte à spécificité égale.

Conséquence pratique : écris les règles générales d'abord (réglages de base, balises), puis les règles plus spécifiques (classes, composants). Tu auras rarement besoin de forcer quoi que ce soit.

---

## 5. `!important` : à éviter

Ajouter `!important` à une déclaration lui donne la priorité sur toutes les autres :

```css
.note {
  color: red !important;
}
```

C'est tentant, mais c'est un piège : pour surcharger un `!important`, il faut un autre `!important`, et la feuille de style devient impossible à maintenir. Si une règle ne s'applique pas, cherche d'abord à comprendre pourquoi (voir plus bas), puis ajuste la spécificité ou l'ordre.

---

## 6. Les pseudo-classes

Une pseudo-classe cible un élément dans un certain état ou à une certaine position. Elle s'écrit après le sélecteur, avec deux-points.

```css
/* Au survol de la souris */
a:hover {
  text-decoration: underline;
}

/* Quand l'élément a le focus pendant une navigation au clavier */
a:focus-visible {
  outline: 2px solid currentColor;
  outline-offset: 2px;
}

/* Le premier enfant d'un parent */
li:first-child {
  font-weight: bold;
}

/* Un élément sur deux */
li:nth-child(even) {
  background-color: #f5f5f0;
}
```

Une pseudo-classe compte comme une classe dans la spécificité : `a:hover` vaut (0, 1, 1).

### L'ordre pour les liens

Pour les liens, on écrit les états dans cet ordre :

```css
a:link {
  color: #2563eb;
}

a:visited {
  color: #6d28d9;
}

a:hover {
  color: #1d4ed8;
}

a:active {
  color: #1e40af;
}
```

Ces quatre sélecteurs ont la même spécificité : c'est donc l'ordre qui décide. Si `:visited` était écrit après `:hover`, un lien déjà visité ne changerait plus de couleur au survol. On retient l'ordre par l'abréviation LVHA : `:link`, `:visited`, `:hover`, `:active`.

Références : [pseudo-classe `:hover`](https://developer.mozilla.org/fr/docs/Web/CSS/:hover) et [pseudo-classe `:focus-visible`](https://developer.mozilla.org/fr/docs/Web/CSS/:focus-visible).

---

## 7. Déboguer avec les outils de développement

Quand un style ne s'applique pas, ne devine pas : regarde.

1. Clic droit sur l'élément, puis « Inspecter ».
2. Dans le panneau des styles, repère la propriété qui ne fonctionne pas. Si elle est barrée, une autre règle l'a emporté.
3. Regarde les règles listées au-dessus : elles sont classées par priorité. La première qui définit la propriété sans être barrée est la gagnante, avec le nom du fichier et le numéro de ligne.
4. L'onglet des valeurs calculées montre la valeur finale utilisée et la règle d'où elle vient.
5. Tu peux cocher et décocher les déclarations, ou les modifier, pour tester une correction avant de l'écrire dans ton fichier.

Référence : [Déboguer du code CSS](https://developer.mozilla.org/fr/docs/Learn_web_development/Core/Styling_basics/Debugging_CSS).

---

## À toi de jouer

Les solutions sont dans le fichier [corrigés du chapitre 08](./corriges/08-cascade-et-heritage.md) : essaie d'abord sans.

### Exercice 1 : prévoir la couleur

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

Dans la page de départ, on veut que le lien « Notes » du menu soit doré, mais il reste blanc.

```css
.site-header nav a {
  color: white;
}

.highlight {
  color: gold;
}
```

Explique pourquoi, puis propose deux corrections sans `!important`.

Critère : la spécificité des deux règles est calculée et deux solutions fonctionnent.

### Exercice 3 : hériter plutôt que répéter

Les liens du pied de page sont bleus alors que le texte du pied de page est gris. Écris une règle pour que les liens du pied de page prennent la couleur de leur parent.

Critère : la règle n'utilise aucune valeur de couleur écrite en dur.

### Exercice 4 : corriger l'ordre des états

Le survol ne fonctionne pas sur les liens déjà visités. Explique pourquoi et corrige.

```css
a:hover {
  color: red;
}

a:visited {
  color: purple;
}
```

Critère : l'explication cite la spécificité et l'ordre, et la correction est une simple réorganisation.

### Exercice 5 : déboguer avec les outils

Dans la page de départ, inspecte la note de la section « Notes ». Relève : la règle gagnante (sélecteur et couleur), la règle barrée, et la ligne de la feuille de style où se trouve la règle gagnante.

Critère : tu as nommé le sélecteur gagnant, celui qui est barré, et la source de la règle.

---

## Erreurs fréquentes

| Symptôme | Cause probable | Vérification |
|---|---|---|
| Ma règle est barrée dans l'inspecteur | un sélecteur plus spécifique l'emporte | compare les spécificités, ou cherche une règle écrite plus bas |
| Un style appliqué sur un parent ne passe pas aux enfants | la propriété n'est pas héritée (marge, bordure, fond) | vérifie dans la documentation si la propriété est héritée |
| Les liens n'ont pas la couleur du texte | le navigateur colore les liens lui-même | `a { color: inherit; }` |
| Tout passe en `!important` | une règle trop spécifique dans le fichier | réécris le sélecteur plus simple |
| Le survol ne marche pas sur un lien visité | `:visited` est écrit après `:hover` | respecte l'ordre LVHA |

---

## Récapitulatif et auto-évaluation

À retenir :

- certaines propriétés (couleur et police du texte) sont héritées, d'autres (marges, bordures, fond) ne le sont pas ;
- la spécificité se compare chiffre par chiffre : identifiants, classes (et pseudo-classes), balises ;
- à spécificité égale, la dernière règle écrite l'emporte ;
- `!important` est à éviter ;
- les pseudo-classes des liens s'écrivent dans l'ordre `:link`, `:visited`, `:hover`, `:active` ;
- l'inspecteur montre quelle règle gagne et lesquelles sont barrées.

Questions pour t'auto-évaluer (réponses dans le fichier de corrigés) :

1. Cite deux propriétés héritées et deux propriétés qui ne le sont pas.
2. Quelle est la spécificité de `#notes p` ? Et celle de `.note` ? Laquelle gagne ?
3. Que se passe-t-il quand deux règles ont la même spécificité ?
4. Pourquoi évite-t-on `!important` ?
5. Où vois-tu qu'une déclaration est écrasée par une autre ?

---

## Dans les kits

Ces notions sont abordées dans le [kit 5 jours](./kit-apprenants/html-css-5j/jour-03.md) (jour 3, section sur l'héritage) et dans le [kit 3 jours](./kit-apprenants/html-css-3j/jour-02.md) (jour 2).

Chapitre suivant : 09, le box model.
