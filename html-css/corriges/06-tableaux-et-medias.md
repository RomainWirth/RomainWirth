# Corrigés du chapitre 06 : tableaux et médias

Ce fichier contient les solutions des exercices du [chapitre 06](../06-tableaux-et-medias.md). Essaie d'abord de les résoudre sans le consulter.

---

## Exercice 1 : un tableau complet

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
    <tr>
      <th scope="row">Tarte aux pommes</th>
      <td>30 min</td>
      <td>40 min</td>
    </tr>
  </tbody>
</table>
```

Les noms de recettes sont des `th scope="row"` : ils sont les en-têtes de leur ligne.

---

## Exercice 2 : un menu de la semaine

```html
<table>
  <caption>Menu de la semaine</caption>
  <thead>
    <tr>
      <th scope="col">Jour</th>
      <th scope="col">Déjeuner</th>
      <th scope="col">Dîner</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th scope="row">Lundi</th>
      <td>Salade de pâtes</td>
      <td>Soupe de légumes</td>
    </tr>
    <tr>
      <th scope="row">Dimanche</th>
      <td colspan="2">Repas de famille</td>
    </tr>
  </tbody>
</table>
```

La dernière ligne contient un `th` suivi d'une seule cellule `td` qui couvre les deux colonnes restantes. Si tu avais gardé deux cellules `td` avec `colspan="2"` sur la première, le tableau serait mal formé.

---

## Exercice 3 : tableau ou non ?

- (a) Les horaires par jour : oui. Ce sont des données avec un en-tête (jour) et des valeurs (horaires).
- (b) Le menu de navigation : non. C'est une liste de liens, dans un `<nav>`.
- (c) Une page à deux colonnes : non. C'est de la mise en page, faite avec Flexbox ou Grid.
- (d) Un comparatif de trois offres : oui. Les offres forment des colonnes, les critères des lignes, avec des en-têtes.

---

## Exercice 4 : intégrer une vidéo locale

```html
<video controls width="640" poster="images/apercu.jpg">
  <source src="videos/demo.webm" type="video/webm">
  <source src="videos/demo.mp4" type="video/mp4">
  <p>Ton navigateur ne lit pas cette vidéo. <a href="videos/demo.mp4">Télécharge-la</a>.</p>
</video>
```

Si les fichiers n'existent pas, la page affiche une vidéo vide : c'est normal. Les chemins relatifs suivent les règles du chapitre 03.

---

## Exercice 5 : réparer une intégration

Problèmes :

1. L'`iframe` n'a pas d'attribut `title` : un lecteur d'écran ne peut pas décrire son contenu.
2. La balise `video` n'a pas `controls` : l'utilisateur ne peut ni mettre en pause, ni régler le volume.
3. `autoplay` lance la vidéo sans action de l'utilisateur : les navigateurs la bloquent souvent si elle a du son, et un son qui démarre seul est gênant.

Version corrigée :

```html
<iframe
  src="https://www.example.com/embed/abc"
  title="Description du contenu intégré"
  width="560"
  height="315"
  loading="lazy"></iframe>

<video src="demo.mp4" controls></video>
```

---

## Réponses aux questions d'auto-évaluation

1. `th` est une cellule d'en-tête (d'une colonne ou d'une ligne), `td` est une cellule de données.
2. `scope` indique si un en-tête décrit une colonne (`col`) ou une ligne (`row`). Les lecteurs d'écran s'en servent pour annoncer l'en-tête correspondant à chaque cellule.
3. Parce qu'un tableau décrit des données, pas une disposition. Pour la mise en page, il trompe les lecteurs d'écran et s'adapte mal aux petits écrans. Flexbox et Grid sont faits pour cela.
4. Tous les navigateurs ne lisent pas les mêmes formats. Avec plusieurs `source`, le navigateur prend le premier qu'il sait lire.
5. Pour que les lecteurs d'écran puissent décrire le contenu du cadre, qui est sinon opaque.
