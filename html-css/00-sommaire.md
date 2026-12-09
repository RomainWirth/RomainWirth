# Cours HTML et CSS : sommaire

Ce cours t'apprend à construire une page web de zéro : le contenu avec HTML, la mise en forme et la mise en page avec CSS, puis la publication. Il est conçu pour être suivi dans l'ordre : chaque chapitre s'appuie sur les précédents.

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
| [08. Cascade et héritage](./08-cascade-et-heritage.md) | héritage, spécificité, pseudo-classes, débogage | 55 min |
| [09. Le box model](./09-box-model.md) | padding, bordure, marge, `box-sizing`, centrage | 55 min |
| [10. Flexbox](./10-flexbox.md) | mise en page sur une dimension | 60 min |
| [11. CSS Grid](./11-css-grid.md) | mise en page sur deux dimensions | 60 min |
| [12. Le responsive](./12-responsive.md) | viewport, media queries, mobile first | 50 min |

### Partie 3 : finaliser

| Chapitre | Contenu | Durée |
|---|---|---|
| [13. Qualité et mise en ligne](./13-qualite-et-mise-en-ligne.md) | accessibilité, validation, GitHub Pages, checklist | 60 min |

Les durées sont indicatives, exercices compris.

## Lien avec les kits

Le cours explique les notions. Les kits les mettent en pratique en construisant le même projet, Ma Vitrine : un site d'une page avec en-tête, présentation, galerie de projets, formulaire de contact et pied de page.

| Chapitre | Kit 5 jours | Kit 3 jours |
|---|---|---|
| 01, 02 | [jour 1](./kit-apprenants/html-css-5j/jour-01.md) | [jour 1](./kit-apprenants/html-css-3j/jour-01.md) |
| 03, 04, 05 | [jour 2](./kit-apprenants/html-css-5j/jour-02.md) | [jour 1](./kit-apprenants/html-css-3j/jour-01.md) |
| 06 | complémentaire, non utilisé | complémentaire, non utilisé |
| 07, 08 | [jour 3](./kit-apprenants/html-css-5j/jour-03.md) | [jour 2](./kit-apprenants/html-css-3j/jour-02.md) |
| 09 | [jour 4](./kit-apprenants/html-css-5j/jour-04.md) | [jour 2](./kit-apprenants/html-css-3j/jour-02.md) |
| 10 | [jour 4](./kit-apprenants/html-css-5j/jour-04.md) | [jour 3](./kit-apprenants/html-css-3j/jour-03.md) |
| 11 | bonus du jour 4 | bonus du jour 3 |
| 12, 13 | [jour 5](./kit-apprenants/html-css-5j/jour-05.md) | [jour 3](./kit-apprenants/html-css-3j/jour-03.md) |

Tu peux suivre le cours seul, ou lire un chapitre avant la journée de kit correspondante.

## S'entraîner en jouant

Trois jeux gratuits complètent les chapitres CSS :

- [CSS Diner](https://flukeout.github.io/) (en anglais) : les sélecteurs, chapitre 07 ;
- [Flexbox Froggy](https://flexboxfroggy.com/#fr) (en français) : Flexbox, chapitre 10 ;
- [Grid Garden](https://cssgridgarden.com/#fr) (en français) : CSS Grid, chapitre 11.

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
