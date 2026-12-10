# 06. Tableaux et médias

Durée estimée : 55 minutes
Prérequis : chapitres 01 à 05

## Objectifs

À la fin de ce chapitre, tu sais :

- expliquer pourquoi on n'utilise pas un tableau pour la mise en page ;
- construire un tableau de données accessible (`table`, `caption`, `thead`, `tbody`, `tr`, `th`, `td`) ;
- fusionner des cellules avec `colspan` et `rowspan` ;
- intégrer une vidéo ou un son avec `video` et `audio`, et proposer des sous-titres pour la vidéo ;
- intégrer un contenu externe (vidéo en ligne, carte) avec `iframe`.

---

## 1. Le point de départ

Ce chapitre présente deux familles d'éléments qui enrichissent une page : les tableaux et les médias.

**Les tableaux.** Un tableau structure l'affichage de données en lignes et en colonnes : chaque donnée se lit grâce à l'en-tête de sa ligne et de sa colonne. Sur un site de recettes, on s'en sert par exemple pour comparer des temps de préparation et de cuisson, pour présenter les valeurs nutritionnelles d'un plat ou pour afficher un menu de la semaine.

**Les médias.** Une page n'est pas faite que de texte et d'images : on peut aussi y intégrer une vidéo ou un son (une recette filmée, par exemple), ou un contenu hébergé ailleurs, comme une vidéo en ligne ou une carte (le marché où acheter les ingrédients).

Dans ce chapitre, tu ajoutes à ta page de recettes un tableau des temps de préparation, puis une vidéo.

---

## 2. Quand utiliser un tableau

Un tableau sert à présenter des données qui se lisent en lignes et en colonnes, avec des en-têtes. Il ne sert pas à disposer les éléments dans la page, ce qu'on appelle la mise en page.

Autrefois, on construisait des pages entières avec des tableaux. Ce n'est plus du tout la bonne pratique : un tableau dit « ces données forment une grille avec des en-têtes ». L'utiliser pour disposer des blocs trompe les lecteurs d'écran et rend la page difficile à adapter aux petits écrans. Pour la mise en page, on utilise le CSS, avec Flexbox et Grid (notions vues aux chapitres 10 et 11).

Règle simple : s'il y a des en-têtes de lignes ou de colonnes, c'est un tableau. Sinon, c'est une liste ou une mise en page.

Un cas particulier : les e-mails HTML. Les logiciels de messagerie gèrent moins bien le CSS moderne que les navigateurs, et on y utilise encore souvent des tableaux pour la mise en page. Cela ne concerne pas les pages web.

---

## 3. Un tableau de données

Voici comment construire un tableau. Il se compose de plusieurs éléments :

| Élément | Rôle |
|---|---|
| `<table>` | le tableau entier |
| `<caption>` | le titre du tableau |
| `<thead>` | l'en-tête du tableau (table head) |
| `<tbody>` | le corps du tableau (table body) |
| `<tfoot>` | le pied du tableau (table foot) |
| `<tr>` | une ligne (table row) |
| `<th>` | une cellule d'en-tête (table header) |
| `<td>` | une cellule de données (table data) |

Voici un tableau des temps de préparation :

```html
<table>
  <caption>Temps de préparation des recettes</caption>
  <thead>
    <tr>
      <th scope="col">Recette</th>
      <th scope="col">Préparation</th>
      <th scope="col">Cuisson</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th scope="row">Crêpes</th>
      <td>10 min</td>
      <td>20 min</td>
    </tr>
    <tr>
      <th scope="row">Gaufres</th>
      <td>15 min</td>
      <td>10 min</td>
    </tr>
  </tbody>
</table>
```

On remplit un tableau ligne par ligne : tu écris chaque `<tr>` avec ses cellules, et ce sont les lignes qui créent les colonnes.

Tu obtiens un tableau avec son titre « Temps de préparation des recettes », une ligne d'en-têtes (Recette, Préparation, Cuisson) et deux lignes de données, Crêpes et Gaufres. Sa mise en forme reste sobre : les bordures et les couleurs relèvent du CSS, que tu découvriras à partir du chapitre 07.

Essaie : copie ce code dans `index.html`, à l'intérieur de `<main>`, enregistre le fichier et actualise la page dans le navigateur.

### `th` et `scope` pour l'accessibilité

`<th>` ne sert pas qu'à mettre en gras : il indique qu'une cellule est un en-tête. L'attribut `scope` précise ce qu'elle décrit : `scope="col"` pour une colonne, `scope="row"` pour une ligne. Un lecteur d'écran peut alors annoncer « Crêpes, Cuisson, 20 min » au lieu de lire une cellule isolée.

Références : [Les bases des tableaux HTML](https://developer.mozilla.org/fr/docs/Learn_web_development/Core/Structuring_content/HTML_table_basics) et [élément `<table>`](https://developer.mozilla.org/fr/docs/Web/HTML/Element/table).

---

## 4. Fusionner des cellules

Un tableau est une grille : chaque cellule occupe normalement une seule case. Imagine une tablette de chocolat, un quadrillage de carrés. Si tu colles deux carrés côte à côte pour n'en faire qu'un grand rectangle, cette pièce occupe la place de deux carrés. C'est le principe de la fusion de cellules, que tu as peut-être déjà rencontré dans un tableur avec l'option « Fusionner les cellules ».

Deux attributs, à placer sur un `<td>` ou un `<th>`, permettent d'étendre une cellule :

- `colspan` (« étendue en colonnes ») indique sur combien de colonnes la cellule s'étend : `colspan="2"` donne une cellule aussi large que deux colonnes ;
- `rowspan` (« étendue en lignes ») indique sur combien de lignes elle s'étend : `rowspan="2"` donne une cellule aussi haute que deux lignes.

Sans ces attributs, une cellule occupe une seule case (valeur 1).

Prenons une ligne « Total » qui regroupe la préparation et la cuisson :

```html
<table>
  <caption>Temps des crêpes</caption>
  <thead>
    <tr>
      <th scope="col">Recette</th>
      <th scope="col">Préparation</th>
      <th scope="col">Cuisson</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th scope="row">Crêpes</th>
      <td>10 min</td>
      <td>20 min</td>
    </tr>
    <tr>
      <th scope="row">Total</th>
      <td colspan="2">30 min</td>
    </tr>
  </tbody>
</table>
```

Voici la grille, avec la dernière ligne :

```
| Recette | Préparation | Cuisson |
| Crêpes  | 10 min      | 20 min  |
| Total   | 30 min (sur deux colonnes) |
```

Tu obtiens un tableau de trois colonnes dont la dernière ligne ne contient que deux cellules : « Total », et « 30 min » qui s'étend sous les colonnes Préparation et Cuisson.

Une cellule étendue prend la place de celles qu'elle recouvre : il faut donc retirer les cellules en trop. Pour vérifier, additionne la place occupée dans la ligne : ici, `<th>` (1 colonne) + `<td colspan="2">` (2 colonnes) = 3 colonnes, comme le reste du tableau.

Pour `rowspan`, c'est le même principe vers le bas : la cellule étendue occupe aussi la place dans les lignes suivantes, qui ont donc une cellule de moins.

```html
<tr>
  <th scope="row" rowspan="2">Desserts</th>
  <td>Crêpes</td>
</tr>
<tr>
  <td>Gaufres</td>
</tr>
```

Ici, « Desserts » occupe la première colonne sur deux lignes : la seconde ligne ne contient qu'une cellule, « Gaufres », qui se place dans la deuxième colonne.

Les cellules fusionnées rendent un tableau plus difficile à lire pour un lecteur d'écran : garde-les pour les cas où elles sont vraiment utiles.

Essaie : ajoute la ligne « Total » à ton tableau, puis retire `colspan="2"` : la dernière colonne reste vide.

---

## 5. Insérer une vidéo et un son

Une page peut contenir autre chose que du texte et des images : une vidéo, un son. On parle de médias. HTML les intègre avec deux éléments : `<video>` pour la vidéo et `<audio>` pour le son. Chacun affiche dans la page un lecteur fourni par le navigateur. On commence par la vidéo ; le son fonctionne de la même façon.

### La vidéo

L'élément `<video>` lit une vidéo dans la page. On le configure avec des attributs et des éléments imbriqués :

- `controls` affiche les boutons de lecture, de pause et de volume. Sans lui, aucun bouton n'est affiché ;
- `width` donne la largeur d'affichage, en pixels ;
- `poster` est l'image affichée avant la lecture ;
- `<source>` propose plusieurs formats de la même vidéo ; le navigateur prend le premier qu'il sait lire ;
- `<track>` ajoute des sous-titres (voir plus bas) ;
- le texte à l'intérieur ne s'affiche que si le navigateur ne gère pas la balise.

```html
<video controls width="640" poster="images/pancakes-poster.jpg">
  <source src="videos/pancakes.webm" type="video/webm">
  <source src="videos/pancakes.mp4" type="video/mp4">
  <track kind="subtitles" src="videos/pancakes-fr.vtt" srclang="fr" label="Français">
  <p>Ton navigateur ne lit pas cette vidéo. <a href="videos/pancakes.mp4">Télécharge-la</a>.</p>
</video>
```

Tu obtiens un lecteur vidéo avec ses boutons de lecture, de pause et de volume, et l'image d'aperçu affichée avant le début de la lecture.

> Attention : évite `autoplay`. Les navigateurs bloquent souvent la lecture automatique quand la vidéo a du son, et un son qui démarre seul gêne beaucoup de visiteurs.

### Les sous-titres avec `<track>`

L'élément `<track>` ajoute à une vidéo du texte synchronisé avec l'image : des sous-titres, par exemple. Ce texte est dans un fichier séparé, au format WebVTT (extension `.vtt`). `<track>` est un élément vide (chapitre 01) : il n'a pas de balise fermante. Ses attributs :

- `kind` indique le type de texte : `subtitles` (sous-titres, valeur par défaut) transcrit ou traduit les dialogues ; `captions` ajoute aussi les bruitages et la musique, pour les personnes qui n'entendent pas le son ;
- `src` donne le chemin du fichier `.vtt` ;
- `srclang` donne la langue du texte (`fr`, `en`...), obligatoire pour des sous-titres ;
- `label` est le nom affiché dans la liste des sous-titres du lecteur ;
- `default` active la piste dès le début.

Ils servent à l'accessibilité : une personne sourde ou malentendante ne peut pas suivre une vidéo sans eux, et ils aident aussi quand on regarde sans le son.

### Le son

L'élément `<audio>` fonctionne comme `<video>`, avec `controls`, `<source>` et le texte de repli :

```html
<audio controls src="audio/intro.mp3">
  Ton navigateur ne lit pas ce fichier audio.
</audio>
```

`<audio>` n'accepte pas `<track>`. Pour un son où l'on parle, propose plutôt une transcription : le texte de ce qui est dit, que le visiteur peut lire à son rythme.

Références : [Contenu audio et vidéo HTML](https://developer.mozilla.org/fr/docs/Learn_web_development/Core/Structuring_content/HTML_video_and_audio), [élément `<video>`](https://developer.mozilla.org/fr/docs/Web/HTML/Element/video), [`<audio>`](https://developer.mozilla.org/fr/docs/Web/HTML/Element/audio) et [`<track>`](https://developer.mozilla.org/fr/docs/Web/HTML/Element/track).

---

## 6. Intégrer un contenu externe avec `iframe`

Les vidéos et les sons de la section précédente sont des fichiers que tu héberges toi-même sur ton site. Mais on veut parfois afficher un contenu hébergé ailleurs : une vidéo d'une plateforme, une carte, une page d'un autre site. C'est le rôle de l'élément `<iframe>` (de l'anglais « inline frame », cadre intégré) : il affiche un autre document web dans un cadre de ta page.

En général, c'est la plateforme qui héberge le contenu qui te fournit le code à copier. Sur la page du contenu, cherche l'option « Partager » puis « Intégrer ».

```html
<iframe
  src="https://www.example.com/embed/identifiant"
  title="Vidéo de présentation : réaliser des crêpes"
  width="560"
  height="315"
  loading="lazy"
  allowfullscreen></iframe>
```

Voici les attributs de cet exemple :

| Attribut | Rôle |
|---|---|
| `src` | l'adresse du contenu intégré |
| `title` | décrit le contenu aux lecteurs d'écran ; il est indispensable : sans lui, le visiteur doit entrer dans le cadre pour savoir ce qu'il contient |
| `width`, `height` | la taille du cadre, en pixels (300 × 150 par défaut) ; le CSS peut les remplacer |
| `loading` | `eager` (par défaut) charge le cadre tout de suite, `lazy` attend qu'il approche de l'écran ; cela ne fonctionne que si JavaScript est activé |
| `allowfullscreen` | autorise le plein écran (attribut ancien, remplacé par `allow`, présenté ci-dessous) |

### Limiter ce que peut faire le contenu intégré : `sandbox` et `allow`

Le contenu d'une `iframe` vient d'un autre site. Deux attributs permettent de limiter ce qu'il peut faire dans ta page.

**`sandbox`** (« bac à sable ») enferme le contenu. Sans valeur, toutes les restrictions s'appliquent : le contenu ne peut pas exécuter de scripts, l'envoi de formulaires ne fait rien, les fenêtres contextuelles (popups) et les téléchargements sont bloqués. Pour lever une restriction, on ajoute un mot-clé dans la valeur, plusieurs mots-clés étant séparés par des espaces :

```html
<iframe
  src="https://www.example.com/widget"
  title="Widget d'exemple"
  sandbox="allow-scripts allow-forms"></iframe>
```

Ici, les scripts et les formulaires sont autorisés. Tout le reste (fenêtres contextuelles, téléchargements...) reste bloqué.

**`allow`** indique quelles fonctionnalités du navigateur le contenu intégré peut utiliser : la caméra, le micro, le plein écran, etc. On liste les fonctionnalités autorisées, séparées par des points-virgules :

```html
<iframe
  src="https://www.example.com/visio"
  title="Visioconférence"
  allow="fullscreen; camera; microphone"></iframe>
```

Dans cet exemple, le contenu du cadre peut utiliser le plein écran, la caméra et le micro. Cette fonctionnalité est récente : vérifie la compatibilité des navigateurs avant de t'en servir en production.

> Remarque : le contenu d'une `iframe` appartient à un autre site, qui peut déposer des traceurs et ralentir ta page. N'intègre que ce dont tu as besoin, et ne copie jamais un code d'intégration provenant d'une source que tu ne connais pas.

Référence : [élément `<iframe>`](https://developer.mozilla.org/fr/docs/Web/HTML/Element/iframe).

---

## À toi de jouer

Les solutions sont dans le fichier [corrigés du chapitre 06](./corriges/06-tableaux-et-medias.md) : essaie d'abord sans.

### Exercice 1 : un tableau complet

Dans ta page, crée un tableau des temps de préparation de trois recettes avec un titre, une ligne d'en-têtes de colonnes (recette, préparation, cuisson) et trois lignes de données.

Critère : le tableau utilise `caption`, `thead`, `tbody`, des `th` avec `scope` et des `td`.

### Exercice 2 : un menu de la semaine

Construis un tableau avec les colonnes « Jour », « Déjeuner » et « Dîner ». Ajoute une dernière ligne « Dimanche » dont la cellule de repas couvre les deux colonnes avec le texte « Repas de famille ».

Critère : la ligne finale contient un `th` suivi d'une seule cellule `td` avec `colspan="2"`.

### Exercice 3 : tableau ou non ?

Pour chaque contenu, indique s'il faut un tableau : (a) les horaires d'ouverture par jour, (b) le menu de navigation du site, (c) une page à deux colonnes, texte à gauche et image à droite, (d) un comparatif de trois offres avec leurs prix.

Critère : quatre réponses justifiées.

### Exercice 4 : intégrer une vidéo locale

Ajoute à ta page une vidéo avec contrôles, une image d'aperçu et un texte de repli. Elle n'a pas besoin d'être réelle : le chemin peut pointer vers un fichier de test.

Critère : la vidéo a `controls`, `poster` et au moins une balise `<source>`, avec un texte de repli.

### Exercice 5 : réparer une intégration

Ce code a trois défauts de qualité ou d'accessibilité. Trouve-les.

```html
<iframe src="https://www.example.com/embed/abc" width="560" height="315"></iframe>
<video src="demo.mp4" autoplay></video>
```

Critère : tu identifies l'absence de `title`, de `controls`, et le problème de `autoplay`.

---

## Erreurs fréquentes

| Symptôme | Cause probable | Vérification |
|---|---|---|
| Les colonnes sont décalées | une ligne a plus ou moins de cellules que les autres | compte les cellules de chaque `<tr>` (en tenant compte de `colspan`) |
| Les en-têtes ne sont pas reconnus | cellules d'en-têtes écrites avec `td` | utilise `th` avec `scope` |
| La vidéo ne se lit pas | format non pris en charge ou chemin faux | propose plusieurs `source`, vérifie le chemin (chapitre 03) |
| Aucun bouton sur la vidéo | `controls` absent | ajoute l'attribut |
| Le cadre intégré est vide | le site refuse l'intégration ou le lien est faux | utilise le code fourni par l'option « Intégrer » |

---

## Récapitulatif et auto-évaluation

À retenir :

- un tableau présente des données en lignes et colonnes, avec `caption`, des `th` (et `scope`) et des `td` ;
- `colspan` et `rowspan` étendent une cellule ;
- on n'utilise pas un tableau pour la mise en page d'une page web ;
- `video` et `audio` demandent `controls` et éventuellement plusieurs `source` ; seule `video` accepte des sous-titres avec `track` ; on évite `autoplay` ;
- `iframe` intègre un contenu externe, avec un `title` obligatoire.

Questions pour t'auto-évaluer (réponses dans le fichier de corrigés) :

1. Quelle différence entre `th` et `td` ?
2. À quoi sert l'attribut `scope` ?
3. Pourquoi ne fait-on plus la mise en page avec des tableaux ?
4. Pourquoi propose-t-on plusieurs `source` pour une vidéo ?
5. Pourquoi une `iframe` doit-elle avoir un `title` ?

---

## Dans les kits

Ce chapitre est complémentaire : le projet Ma Vitrine des [kit 5 jours](./kit-apprenants/html-css-5j/README.md) et [kit 3 jours](./kit-apprenants/html-css-3j/README.md) n'utilise ni tableau ni vidéo. Il t'est utile pour d'autres sites (CV, page de présentation).

Chapitre suivant : 07, CSS : premiers pas.
