# 12. Le responsive

Durée estimée : 50 minutes
Prérequis : chapitres 09, 10 et 11

## Objectifs

À la fin de ce chapitre, tu sais :

- déclarer le viewport pour que la page s'affiche correctement sur mobile ;
- rendre les images et les blocs fluides ;
- écrire une media query et choisir un point de rupture ;
- distinguer une approche mobile first d'une approche desktop first ;
- tester l'affichage avec le mode appareil du navigateur.

---

## 1. Le point de départ

Ton site sera consulté sur un téléphone, une tablette, un ordinateur. Une page dont la mise en page est figée sur 1200px de large oblige à zoomer et à faire défiler horizontalement sur mobile. Le responsive design consiste à faire en sorte qu'une même page s'adapte à la taille de l'écran.

Tu en as déjà posé les bases : `max-width` (chapitre 09), `flex-wrap` et `flex: 1 1 250px` (chapitre 10), les grilles adaptatives (chapitre 11). Ce chapitre ajoute les derniers outils.

Référence : [Conception web adaptative](https://developer.mozilla.org/fr/docs/Learn_web_development/Core/CSS_layout/Responsive_Design).

---

## 2. Le viewport

Sur mobile, sans consigne, le navigateur affiche la page comme sur un grand écran (environ 980px) puis la réduit. Pour qu'il utilise la vraie largeur de l'écran, ajoute cette ligne dans le `<head>` de chaque page :

```html
<meta name="viewport" content="width=device-width, initial-scale=1">
```

Sans elle, aucune media query ne se comportera comme prévu sur un téléphone. C'est l'oubli le plus fréquent.

Référence : [balise meta viewport](https://developer.mozilla.org/fr/docs/Web/HTML/Viewport_meta_tag).

---

## 3. Des images et des blocs fluides

Une image plus large que son conteneur déborde. Cette règle règle le problème pour toutes les images :

```css
img {
  max-width: 100%;
  height: auto;
}
```

- `max-width: 100%` : l'image ne dépasse jamais son conteneur, mais ne s'agrandit pas au-delà de sa taille d'origine ;
- `height: auto` : la hauteur suit, pour garder les proportions.

Pour les blocs, préfère `max-width` à `width` (chapitre 09), les pourcentages et `fr` aux largeurs fixes en pixels, et `flex-wrap` ou une grille adaptative pour les ensembles de cartes.

---

## 4. Les media queries

Une media query applique des règles seulement si une condition est vraie, par exemple une largeur d'écran :

```css
@media (max-width: 600px) {
  .site-header {
    flex-direction: column;
  }
}
```

Lecture : « si la fenêtre fait 600px de large ou moins, alors l'en-tête empile ses éléments ». Les règles à l'intérieur s'ajoutent à celles du reste de la feuille de style, et suivent les mêmes règles de cascade (chapitre 08) : place les media queries après les règles de base qu'elles modifient.

Deux conditions courantes :

| Condition | Vraie quand |
|---|---|
| `(max-width: 600px)` | la largeur est de 600px ou moins |
| `(min-width: 768px)` | la largeur est de 768px ou plus |

Référence : [Using media queries](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_media_queries/Using_media_queries) (en anglais).

---

## 5. Choisir ses points de rupture

Un point de rupture (breakpoint) est la largeur à laquelle la mise en page doit changer. La méthode fiable consiste à le trouver soi-même :

1. ouvre la page et réduis lentement la fenêtre ;
2. repère la largeur à laquelle la mise en page devient mal à l'aise (texte écrasé, menu qui déborde) ;
3. écris une media query à cette largeur.

Les valeurs « classiques » (600px, 768px, 1024px) sont des repères pratiques, pas des règles. Dans les kits, une seule rupture à 600px suffit pour le projet.

---

## 6. Mobile first ou desktop first

Il y a deux façons d'organiser son CSS :

| Approche | Principe | Media query typique |
|---|---|---|
| mobile first | on écrit d'abord le style pour petit écran, puis on enrichit pour les grands | `min-width` |
| desktop first | on écrit d'abord pour grand écran, puis on simplifie pour les petits | `max-width` |

Exemple mobile first :

```css
.gallery {
  display: grid;
  gap: 16px;                          /* une colonne par défaut */
}

@media (min-width: 768px) {
  .gallery {
    grid-template-columns: repeat(2, 1fr);
  }
}
```

L'approche mobile first est généralement recommandée : le style de base est simple, et les écrans plus grands ajoutent des règles. Les kits utilisent `max-width` pour garder une seule règle à lire, mais retiens que `min-width` est le choix courant en professionnel. L'important est de rester cohérent dans une même feuille de style.

---

## 7. Tester l'affichage

Les outils de développement (chapitre 01) offrent un mode appareil :

1. ouvre les outils (F12) ;
2. active le mode appareil, souvent une icône de téléphone et de tablette ;
3. choisis un appareil prédéfini ou règle la largeur à la main ;
4. recharge la page si nécessaire.

Ce mode simule la largeur de l'écran, mais pas toujours le comportement exact d'un téléphone réel : si tu en as un, teste aussi dessus.

---

## À toi de jouer

Les solutions sont dans le fichier [corrigés du chapitre 12](./corriges/12-responsive.md) : essaie d'abord sans.

### Exercice 1 : le viewport

Vérifie que chaque page de ton site contient la balise viewport. Ouvre ensuite une page en mode appareil avec et sans cette balise, et compare.

Critère : tu constates la différence d'affichage.

### Exercice 2 : des images fluides

Ajoute une image de 1200px de large dans une carte de 300px. Constate le débordement, puis corrige-le avec une règle sur `img`.

Critère : l'image reste dans la carte et garde ses proportions.

### Exercice 3 : un menu qui s'empile

Sur un écran de 600px ou moins, le menu horizontal doit passer en colonne.

Critère : au-delà de 600px, le menu reste horizontal ; en dessous, il s'empile.

### Exercice 4 : transformer en mobile first

Réécris cette feuille de style en approche mobile first, avec le même résultat final.

```css
.layout {
  display: grid;
  grid-template-columns: 220px 1fr;
}

@media (max-width: 700px) {
  .layout {
    grid-template-columns: 1fr;
  }
}
```

Critère : la règle de base est pour petit écran, la media query utilise `min-width`.

### Exercice 5 : trouver son point de rupture

Réduis la fenêtre jusqu'à ce que ta page devienne gênante. Note la largeur et écris une media query adaptée.

Critère : la rupture vient de ce que tu observes, pas d'une valeur copiée.

---

## Erreurs fréquentes

| Symptôme | Cause probable | Vérification |
|---|---|---|
| La page est minuscule sur mobile | balise viewport absente | ajoute-la dans le `<head>` |
| Un défilement horizontal apparaît | une largeur fixe ou une image trop grande | `max-width: 100%` sur les images, `max-width` sur les blocs |
| La media query ne s'applique pas | elle est écrite avant la règle de base qu'elle modifie | place-la après |
| La media query est ignorée | accolade manquante ou faute de syntaxe | vérifie les parenthèses et les accolades |
| Texte trop petit sur mobile | taille en pixels fixes trop faible | garde au moins 16px pour le texte courant |

---

## Récapitulatif et auto-évaluation

À retenir :

- la balise viewport est indispensable pour le responsive sur mobile ;
- `img { max-width: 100%; height: auto; }` rend les images fluides ;
- une media query applique des règles selon la largeur de l'écran ;
- on choisit ses points de rupture en observant la page ;
- mobile first utilise `min-width`, desktop first utilise `max-width` ;
- on teste avec le mode appareil des outils de développement.

Questions pour t'auto-évaluer (réponses dans le fichier de corrigés) :

1. Que se passe-t-il sans la balise viewport sur un téléphone ?
2. Que fait `max-width: 100%` sur une image ?
3. Que signifie `@media (min-width: 768px)` ?
4. Quelle différence entre mobile first et desktop first ?
5. Comment choisir un point de rupture ?

---

## Dans les kits

Ces notions sont appliquées au projet Ma Vitrine dans le [kit 5 jours](./kit-apprenants/html-css-5j/jour-05.md) (jour 5) et dans le [kit 3 jours](./kit-apprenants/html-css-3j/jour-03.md) (jour 3).

Chapitre suivant : 13, qualité et mise en ligne.
