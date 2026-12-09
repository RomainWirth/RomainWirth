# 09. Le box model

Durée estimée : 55 minutes
Prérequis : chapitres 04, 07 et 08

## Objectifs

À la fin de ce chapitre, tu sais :

- décrire la boîte que le navigateur dessine autour de chaque élément (contenu, padding, bordure, marge) ;
- écrire `padding`, `margin` et `border` avec leurs raccourcis ;
- expliquer l'effet de `box-sizing: border-box` et calculer la largeur réelle d'un élément ;
- centrer un bloc avec `margin: 0 auto` et limiter sa largeur avec `max-width` ;
- arrondir les angles et ajouter une ombre.

---

## 1. Le point de départ

Tu règles `width: 300px` sur une carte, tu ajoutes un peu d'espace intérieur, et la carte déborde de sa colonne. Ce n'est pas un bogue : le navigateur traite chaque élément comme une boîte, et la largeur que tu donnes ne compte pas forcément tout ce qui entoure le contenu. Comprendre cette boîte évite la plupart des problèmes d'espacement.

Pour les exemples, utilise une page avec une carte :

```html
<article class="card">
  <h2>Crêpes</h2>
  <p>Une pâte souple, prête en dix minutes.</p>
</article>
```

Référence : [Le modèle de boîte](https://developer.mozilla.org/fr/docs/Learn_web_development/Core/Styling_basics/Box_model).

---

## 2. Les quatre couches d'une boîte

De l'intérieur vers l'extérieur :

```text
+-------------------------------------------+
|                  margin                   |
|   +-----------------------------------+   |
|   |              border               |   |
|   |   +---------------------------+   |   |
|   |   |          padding          |   |   |
|   |   |   +-------------------+   |   |   |
|   |   |   |      content      |   |   |   |
|   |   |   +-------------------+   |   |   |
|   |   +---------------------------+   |   |
|   +-----------------------------------+   |
+-------------------------------------------+
```

| Couche | Rôle | Propriété |
|---|---|---|
| contenu | le texte, l'image | `width`, `height` |
| padding | espace entre le contenu et la bordure, à l'intérieur de la boîte (le fond le recouvre) | `padding` |
| border | trait autour du padding | `border` |
| margin | espace entre cette boîte et les autres, à l'extérieur (toujours transparent) | `margin` |

Ouvre l'inspecteur (chapitre 01), sélectionne la carte et regarde le schéma coloré dans l'onglet des styles : c'est ce même modèle, avec les valeurs réelles de ta page.

---

## 3. Padding, border et margin

```css
.card {
  padding: 16px;
  border: 1px solid #cccccc;
  margin: 24px;
}
```

### La propriété `border`

`border` regroupe trois valeurs : l'épaisseur, le style et la couleur. Le style est obligatoire : sans lui, aucune bordure n'apparaît.

```css
border: 2px solid #2563eb;
border-bottom: 1px dashed #999999;
```

### Les raccourcis à une, deux, trois ou quatre valeurs

`padding` et `margin` acceptent plusieurs valeurs :

| Écriture | Effet |
|---|---|
| `padding: 16px` | 16px sur les quatre côtés |
| `padding: 8px 16px` | 8px en haut et en bas, 16px à gauche et à droite |
| `padding: 8px 16px 24px` | 8px en haut, 16px à gauche et à droite, 24px en bas |
| `padding: 8px 16px 24px 4px` | haut, droite, bas, gauche (sens des aiguilles d'une montre) |

On peut aussi viser un seul côté : `margin-top`, `padding-left`, etc.

Références : [`padding`](https://developer.mozilla.org/fr/docs/Web/CSS/padding), [`margin`](https://developer.mozilla.org/fr/docs/Web/CSS/margin).

---

## 4. `box-sizing` : la largeur réelle

Par défaut, `width` désigne la largeur du contenu seulement. Padding et bordure s'ajoutent.

```css
.card {
  width: 300px;
  padding: 16px;
  border: 1px solid #cccccc;
}
```

Largeur réelle : 300 + 16 + 16 + 1 + 1 = 334px. La carte est plus large que prévu.

Avec `box-sizing: border-box`, `width` compte le contenu, le padding et la bordure : la carte mesure 300px au total, et le contenu s'adapte. C'est plus intuitif, et c'est pourquoi on l'applique à tous les éléments en début de feuille de style :

```css
* {
  box-sizing: border-box;
}
```

Le sélecteur `*` cible tous les éléments. Garde cette règle en première ligne de chaque projet.

> Remarque : la marge n'est jamais comprise dans `width`, quelle que soit la valeur de `box-sizing`.

Référence : [`box-sizing`](https://developer.mozilla.org/fr/docs/Web/CSS/box-sizing).

---

## 5. Centrer et limiter un bloc

Un bloc dont la largeur est fixée peut être centré horizontalement en mettant ses marges gauche et droite sur `auto` :

```css
main {
  max-width: 800px;
  margin: 0 auto;
}
```

- `max-width: 800px` : le bloc prend toute la largeur disponible, sans dépasser 800px. Sur un petit écran, il rétrécit au lieu de déborder, ce qui est utile pour le responsive (chapitre 12).
- `margin: 0 auto` : 0 en haut et en bas, et les marges gauche et droite se partagent l'espace restant à égalité, ce qui centre le bloc.

`margin: auto` ne centre que horizontalement, et seulement si le bloc a une largeur plus petite que son parent.

Référence : [`max-width`](https://developer.mozilla.org/fr/docs/Web/CSS/max-width).

---

## 6. La fusion des marges verticales

Quand la marge basse d'un bloc rencontre la marge haute du bloc suivant, elles ne s'additionnent pas : seule la plus grande est conservée.

```css
h2 { margin-bottom: 24px; }
p  { margin-top: 16px; }
```

L'espace entre le titre et le paragraphe vaut 24px, pas 40px. Ce comportement ne concerne que les marges verticales, entre blocs qui se suivent. Il explique pourquoi un espace ne correspond parfois pas à la somme que tu attendais. Si tu veux éviter ce calcul, prends l'habitude de n'espacer les éléments que dans un seul sens, par exemple avec `margin-bottom`.

---

## 7. Arrondis et ombres

```css
.card {
  border-radius: 8px;
  box-shadow: 0 2px 6px rgba(0, 0, 0, 0.15);
}
```

- `border-radius` arrondit les angles. Avec `50%` sur un élément carré, tu obtiens un cercle.
- `box-shadow` prend : décalage horizontal, décalage vertical, flou, couleur. Garde l'ombre discrète : une ombre forte alourdit la page.

Références : [`border-radius`](https://developer.mozilla.org/fr/docs/Web/CSS/border-radius), [`box-shadow`](https://developer.mozilla.org/fr/docs/Web/CSS/box-shadow).

---

## À toi de jouer

Les solutions sont dans le fichier [corrigés du chapitre 09](./corriges/09-box-model.md) : essaie d'abord sans.

### Exercice 1 : lire la boîte dans l'inspecteur

Applique à `.card` : `padding: 16px; border: 2px solid #2563eb; margin: 24px;`. Ouvre l'inspecteur et relève les quatre valeurs du schéma de la boîte.

Critère : tu retrouves 16, 2 et 24 aux bons endroits.

### Exercice 2 : calculer la largeur réelle

Une carte a `width: 400px; padding: 20px; border: 2px solid;`. Quelle est sa largeur réelle (a) par défaut, (b) avec `box-sizing: border-box` ?

Critère : deux calculs détaillés.

### Exercice 3 : les raccourcis

Écris la marge qui donne : 10px en haut, 20px à droite, 30px en bas, 40px à gauche, puis la marge qui donne 12px en haut et en bas et 24px à gauche et à droite.

Critère : deux déclarations en une seule ligne chacune.

### Exercice 4 : centrer le contenu

Fais en sorte que le `<main>` de ta page ne dépasse jamais 800px de large et soit centré. Réduis la fenêtre pour vérifier.

Critère : sur grand écran le contenu est centré, sur petit écran il n'y a pas de défilement horizontal.

### Exercice 5 : une carte soignée

Donne à `.card` un fond blanc, un padding de 16px, une bordure fine grise, des coins arrondis de 8px et une ombre légère.

Critère : la carte se détache du fond de la page sans effet appuyé.

---

## Erreurs fréquentes

| Symptôme | Cause probable | Vérification |
|---|---|---|
| Un élément déborde de son conteneur | padding et bordure s'ajoutent à `width` | `* { box-sizing: border-box; }` |
| La bordure n'apparaît pas | pas de style (`solid`) dans la déclaration | écris `border: 1px solid couleur` |
| `margin: auto` ne centre pas | l'élément n'a pas de largeur définie, ou il n'est pas un bloc | ajoute `max-width` ou `width` |
| L'espace entre deux blocs est plus petit que prévu | fusion des marges verticales | l'inspecteur montre la marge réelle |
| Un défilement horizontal apparaît | une largeur fixe plus grande que l'écran | remplace `width` par `max-width` |

---

## Récapitulatif et auto-évaluation

À retenir :

- chaque élément est une boîte : contenu, padding, bordure, marge ;
- `padding` est à l'intérieur de la boîte (fond visible), `margin` est à l'extérieur ;
- `box-sizing: border-box` inclut padding et bordure dans `width` ;
- `max-width` et `margin: 0 auto` limitent et centrent un bloc ;
- les marges verticales de blocs consécutifs fusionnent.

Questions pour t'auto-évaluer (réponses dans le fichier de corrigés) :

1. Quelle différence entre `padding` et `margin` ?
2. Que désigne `width` par défaut, et avec `border-box` ?
3. Que fait `margin: 8px 16px` ?
4. Pourquoi une bordure peut-elle ne pas s'afficher ?
5. Quelle est la différence entre `width: 800px` et `max-width: 800px` sur un petit écran ?

---

## Dans les kits

Ces notions sont appliquées au projet Ma Vitrine dans le [kit 5 jours](./kit-apprenants/html-css-5j/jour-04.md) (jour 4) et dans le [kit 3 jours](./kit-apprenants/html-css-3j/jour-02.md) (jour 2).

Chapitre suivant : 10, Flexbox.
