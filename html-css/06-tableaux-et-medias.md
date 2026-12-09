# 06. Tableaux et médias

Durée estimée : 55 minutes
Prérequis : chapitres 01 à 05

## Objectifs

À la fin de ce chapitre, tu sais :

- construire un tableau de données accessible (`table`, `caption`, `thead`, `tbody`, `tr`, `th`, `td`) ;
- fusionner des cellules avec `colspan` et `rowspan` ;
- expliquer pourquoi on n'utilise pas un tableau pour la mise en page ;
- intégrer une vidéo ou un son avec `video` et `audio`, et proposer des sous-titres ;
- intégrer un contenu externe (vidéo en ligne, carte) avec `iframe`.

---

## 1. Le point de départ

Un CV contient souvent un historique de formations ou d'expériences : des lignes, des colonnes, des dates. Une page de présentation peut aussi accueillir une vidéo. Pour ces deux besoins, le HTML a des éléments dédiés. Dans ce chapitre, tu ajoutes à ta page de recettes un tableau des temps de préparation, puis une vidéo.

---

## 2. Un tableau de données

Un tableau sert à présenter des données qui se lisent en lignes et en colonnes.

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

| Élément | Rôle |
|---|---|
| `<table>` | le tableau entier |
| `<caption>` | le titre du tableau |
| `<thead>`, `<tbody>`, `<tfoot>` | l'en-tête, le corps et le pied du tableau |
| `<tr>` | une ligne (table row) |
| `<th>` | une cellule d'en-tête (table header) |
| `<td>` | une cellule de données (table data) |

On remplit un tableau ligne par ligne : tu écris chaque `<tr>` avec ses cellules, et ce sont les lignes qui créent les colonnes.

### `th` et `scope` pour l'accessibilité

`<th>` ne sert pas qu'à mettre en gras : il indique qu'une cellule est un en-tête. L'attribut `scope` précise ce qu'elle décrit : `scope="col"` pour une colonne, `scope="row"` pour une ligne. Un lecteur d'écran peut alors annoncer « Crêpes, Cuisson, 20 min » au lieu de lire une cellule isolée.

Références : [Les bases des tableaux HTML](https://developer.mozilla.org/fr/docs/Learn_web_development/Core/Structuring_content/HTML_table_basics) et [élément `<table>`](https://developer.mozilla.org/fr/docs/Web/HTML/Element/table).

---

## 3. Fusionner des cellules

Deux attributs permettent à une cellule de s'étendre :

- `colspan="2"` : la cellule occupe deux colonnes ;
- `rowspan="2"` : la cellule occupe deux lignes.

```html
<tr>
  <th scope="row">Total</th>
  <td colspan="2">30 min</td>
</tr>
```

Une cellule étendue prend la place de celles qu'elle recouvre : pense à retirer les `<td>` en trop dans la ligne (ici, une seule cellule `td` suit le `th`, puisque `colspan="2"` couvre les deux colonnes restantes).

---

## 4. Tableau et mise en page : à ne pas mélanger

Autrefois, on construisait des pages entières avec des tableaux. Ce n'est plus du tout la bonne pratique : un tableau dit « ces données forment une grille avec des en-têtes ». L'utiliser pour disposer des blocs trompe les lecteurs d'écran et rend la page difficile à adapter aux petits écrans. Pour la mise en page, on utilise Flexbox et Grid (chapitres 10 et 11).

Règle simple : s'il y a des en-têtes de lignes ou de colonnes, c'est un tableau. Sinon, c'est une liste ou une mise en page.

---

## 5. Insérer une vidéo

```html
<video controls width="640" poster="images/pancakes-poster.jpg">
  <source src="videos/pancakes.webm" type="video/webm">
  <source src="videos/pancakes.mp4" type="video/mp4">
  <track kind="subtitles" src="videos/pancakes-fr.vtt" srclang="fr" label="Français">
  <p>Ton navigateur ne lit pas cette vidéo. <a href="videos/pancakes.mp4">Télécharge-la</a>.</p>
</video>
```

- `controls` affiche les boutons de lecture, de pause et de volume. Sans lui, l'utilisateur ne peut pas contrôler la vidéo.
- `<source>` propose plusieurs formats ; le navigateur prend le premier qu'il sait lire.
- `poster` est l'image affichée avant la lecture.
- `<track>` ajoute des sous-titres dans un fichier au format WebVTT (`.vtt`).
- Le texte à l'intérieur s'affiche seulement si le navigateur ne gère pas la balise.

> Attention : évite `autoplay`. Les navigateurs bloquent souvent la lecture automatique quand la vidéo a du son, et un son qui démarre seul gêne beaucoup de visiteurs.

Un fichier audio fonctionne de la même façon :

```html
<audio controls src="audio/intro.mp3">
  Ton navigateur ne lit pas ce fichier audio.
</audio>
```

Les sous-titres et les transcriptions sont un enjeu d'accessibilité : une personne sourde ne peut pas suivre une vidéo sans eux.

Références : [Contenu audio et vidéo HTML](https://developer.mozilla.org/fr/docs/Learn_web_development/Core/Structuring_content/HTML_video_and_audio), [élément `<video>`](https://developer.mozilla.org/fr/docs/Web/HTML/Element/video), [`<audio>`](https://developer.mozilla.org/fr/docs/Web/HTML/Element/audio) et [`<track>`](https://developer.mozilla.org/fr/docs/Web/HTML/Element/track).

---

## 6. Intégrer un contenu externe avec `iframe`

Une `iframe` affiche une autre page web dans un cadre de ta page. C'est ce que proposent les plateformes de vidéo ou de cartographie pour intégrer leur contenu : sur la page du contenu, cherche l'option « Partager » puis « Intégrer », qui fournit le code à copier.

```html
<iframe
  src="https://www.example.com/embed/identifiant"
  title="Vidéo de présentation : réaliser des crêpes"
  width="560"
  height="315"
  loading="lazy"
  allowfullscreen></iframe>
```

- `src` : l'adresse du contenu intégré ;
- `title` : décrit le contenu aux lecteurs d'écran, il est indispensable ;
- `loading="lazy"` : le cadre ne se charge que lorsqu'il approche de l'écran ;
- `allowfullscreen` : autorise le plein écran.

> Remarque : le contenu d'une `iframe` appartient à un autre site, qui peut déposer des traceurs et ralentir ta page. N'intègre que ce dont tu as besoin, et ne copie jamais un code d'intégration provenant d'une source que tu ne connais pas.

Référence : [élément `<iframe>`](https://developer.mozilla.org/fr/docs/Web/HTML/Element/iframe).

---

## À toi de jouer

Les solutions sont dans le fichier [corrigés du chapitre 06](./corriges/06-tableaux-et-medias.md) : essaie d'abord sans.

### Exercice 1 : un tableau complet

Dans ta page, crée un tableau des temps de préparation de trois recettes avec un titre, une ligne d'en-têtes de colonnes (recette, préparation, cuisson) et trois lignes de données.

Critère : le tableau utilise `caption`, `thead`, `tbody`, des `th` avec `scope` et des `td`.

### Exercice 2 : un historique de formation

Construis un tableau de formations : colonnes « Année », « Diplôme », « Établissement ». Ajoute une dernière ligne dont la première cellule couvre les trois colonnes avec le texte « Formation continue en cours ».

Critère : la ligne finale utilise `colspan="3"` et ne contient qu'une seule cellule.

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
- on n'utilise jamais un tableau pour la mise en page ;
- `video` et `audio` demandent `controls`, éventuellement plusieurs `source`, des sous-titres avec `track`, et on évite `autoplay` ;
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
