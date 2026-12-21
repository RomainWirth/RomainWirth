# Cours HTML et CSS : sommaire

Ce cours t'apprend à construire une page web de zéro : le contenu avec HTML, la mise en forme et la mise en page avec CSS, puis la qualité du résultat (accessibilité, validation, performance). Il est conçu pour être suivi dans l'ordre : chaque chapitre s'appuie sur les précédents.

## Ce que tu vas construire

Au fil des chapitres, tu construis un petit site de recettes de cuisine, « Mes recettes préférées », composé de deux pages :

- une page d'accueil, avec un titre, une navigation, un sommaire, la recette des crêpes (ingrédients, préparation, photo), des notes et un tableau des temps de préparation ;
- une page de contact, avec un formulaire.

Chaque partie du cours ajoute une couche à ce même site : la partie 1 en écrit le contenu en HTML, la partie 2 lui donne son apparence et sa mise en page en CSS (jusqu'à une page qui s'adapte aux petits écrans et qui s'anime), la partie 3 vérifie son accessibilité et sa qualité.

## Ce dont tu as besoin

Un ordinateur, un éditeur de code (Visual Studio Code, présenté au chapitre 01) et deux navigateurs, dont Chrome (le navigateur de référence du cours). Savoir créer un dossier et un fichier texte suffit : aucune connaissance en programmation n'est nécessaire.

## Ce que le cours ne traite pas

Le JavaScript, et la mise en ligne d'un site sur un serveur.

## Comment suivre un chapitre

Chaque chapitre suit le même déroulé :

1. un problème de départ, pour savoir pourquoi la notion existe ;
2. des explications avec du code à reproduire, et des liens de référence vers la documentation ;
3. des exercices « À toi de jouer », avec un critère de réussite ;
4. les erreurs fréquentes, à consulter quand ça ne marche pas ;
5. un récapitulatif et cinq questions d'auto-évaluation.

Les solutions des exercices et les réponses aux questions sont dans le dossier [`corriges/`](./corriges/), un fichier par chapitre. Essaie toujours sans les regarder d'abord.

## Les chapitres

### Partie 1 : HTML

| Chapitre | Contenu | Durée |
|---|---|---|
| [01. Démarrer](./01-demarrer.md) | première page, structure d'un document, outils de développement | 45 min |
| [02. Le texte en HTML](./02-texte-html.md) | titres, paragraphes, mise en valeur, listes | 45 min |
| [03. Liens et images](./03-liens-et-images.md) | liens, chemins relatifs, images, textes alternatifs | 50 min |
| [04. Structurer une page](./04-structurer-une-page.md) | balises sémantiques, `div` et `span`, `id` et `class` | 50 min |
| [05. Formulaires](./05-formulaires.md) | champs, libellés, validation native | 55 min |
| [06. Tableaux et médias](./06-tableaux-et-medias.md) | tableaux de données, vidéo, audio, contenus intégrés | 55 min |

### Partie 2 : CSS

| Chapitre | Contenu | Durée |
|---|---|---|
| [07. CSS : premiers pas](./07-css-premiers-pas.md) | lier une feuille de style, sélecteurs, couleurs, texte, variables | 60 min |
| [08. Le box model](./08-box-model.md) | padding, bordure, marge, `box-sizing`, centrage | 55 min |
| [09. Les propriétés CSS courantes](./09-proprietes-css-courantes.md) | apparence (texte, fonds, listes, curseur), affichage et position | 60 min |
| [10. Cascade et héritage](./10-cascade-et-heritage.md) | héritage, spécificité, pseudo-classes, pseudo-éléments, débogage | 90 min |
| [11. Flexbox](./11-flexbox.md) | mise en page sur une dimension, en-tête et galerie | 90 min |
| [12. CSS Grid](./12-css-grid.md) | mise en page sur deux dimensions, galerie et sommaire | 75 min |
| [13. Le responsive](./13-responsive.md) | viewport, media queries, mobile first | 75 min |
| [14. Transitions et animations](./14-transitions-et-animations.md) | `transition`, `transform`, `@keyframes`, performance, `prefers-reduced-motion`, défilement | 95 min |

### Partie 3 : finaliser

| Chapitre | Contenu | Durée |
|---|---|---|
| [15. Accessibilité](./15-accessibilite.md) | WCAG, RGAA, couleur, contraste, clavier et focus, cibles, zoom, mouvement, audit, corrections | 160 min |
| [16. Qualité](./16-qualite.md) | validation, projet soigné, performance, checklist | 75 min |

Les durées sont indicatives, exercices compris.

## S'entraîner en jouant

Trois jeux gratuits complètent les chapitres CSS :

- [CSS Diner](https://flukeout.github.io/) (en anglais) : les sélecteurs, chapitre 07 ;
- [Flexbox Froggy](https://flexboxfroggy.com/#fr) (en français) : Flexbox, chapitre 11 ;
- [Grid Garden](https://cssgridgarden.com/#fr) (en français) : CSS Grid, chapitre 12.

Pour aller plus loin sur Flexbox, [Flexbox Zombies](https://mastery.games/flexboxzombies/) (en anglais, avec création de compte). Froggy et Grid Garden affichent de la publicité pour rester gratuits. Les conditions d'accès de ces sites peuvent changer : vérifie-les avant de t'y engager.

## Sources de référence

Chaque chapitre renvoie vers la documentation MDN Web Docs, en français quand la page existe, en anglais sinon (c'est alors précisé). MDN est une référence pédagogique de qualité, mais ce n'est pas un texte normatif. Les définitions officielles des langages sont publiées par :

- [le standard HTML](https://html.spec.whatwg.org/multipage/) (WHATWG) ;
- [les spécifications CSS](https://www.w3.org/Style/CSS/specs.en.html) (W3C) ;
- [les règles d'accessibilité WCAG](https://www.w3.org/WAI/WCAG22/quickref/) (W3C).

Ces textes sont techniques et en anglais : ils servent quand une question de détail reste sans réponse dans MDN.

## Conventions du cours

- Les noms de classes, d'identifiants et de fichiers sont en anglais, en minuscules, avec des tirets (`site-header`, `contact.html`).
- Les blocs de code sont à recopier et à tester, pas seulement à lire.
- Les remarques signalées par « Remarque » ou « Attention » méritent une lecture attentive.
