# 15. Accessibilité

Durée estimée : 160 minutes
Prérequis : chapitres 02 à 14

## Objectifs

À la fin de ce chapitre, tu sais :

- expliquer ce qu'est l'accessibilité et situer les WCAG, le RGAA et le cadre légal en France ;
- ne pas transmettre une information par la couleur seule ;
- mesurer et corriger le contraste d'un texte et des composants d'interface ;
- rendre une page utilisable au clavier : focus visible, non masqué, dans un ordre logique ;
- dimensionner les cibles cliquables et ajouter un lien d'évitement et un titre de page précis ;
- vérifier une page au zoom, en 320 px de large et avec l'espacement du texte du W3C ;
- masquer un contenu sans le laisser accessible au clavier par erreur ;
- limiter les mouvements et respecter `prefers-reduced-motion` ;
- auditer une page avec les outils des navigateurs et à la main, puis corriger les défauts relevés.

---

## 1. Pourquoi l'accessibilité, et les WCAG

Un même site est consulté par des personnes très différentes. L'une ne voit pas l'écran et se fait lire la page à voix haute. Une autre n'utilise pas de souris et se déplace avec le clavier. Une autre distingue mal le rouge du vert. Une autre s'est cassé le bras et ne tape que d'une main. Une autre regarde son téléphone en plein soleil, où l'écran est presque illisible. Rendre un site utilisable par toutes ces personnes s'appelle l'**accessibilité**.

Selon le W3C, l'accessibilité web signifie que les sites, outils et technologies sont conçus et développés pour que les personnes en situation de handicap puissent les utiliser. La situation peut être permanente (handicaps auditifs, cognitifs, neurologiques, physiques, de la parole ou visuels), temporaire (un bras cassé, des lunettes perdues) ou liée à l'environnement (une lumière vive, un lieu où l'on ne peut pas écouter de son).

### Les technologies d'assistance

Certaines personnes utilisent des logiciels ou des réglages qui adaptent la page : un lecteur d'écran lit le contenu à voix haute (MDN cite NVDA, JAWS, VoiceOver et TalkBack), un agrandisseur grossit une partie de l'écran, la navigation au clavier remplace la souris (avec `Tab`). Ces outils ne voient pas la page comme nous : ils lisent sa structure. C'est pourquoi une grande partie de l'accessibilité se joue dans le HTML, dès les premiers chapitres.

Ce chapitre se limite à ce qu'on règle avec HTML et CSS. Il ne détaille ni l'usage des lecteurs d'écran, ni ARIA, un ensemble de rôles et d'attributs qui complètent le HTML quand ses fonctionnalités ne suffisent pas. Sa première règle, selon MDN : si un élément HTML natif a déjà la sémantique et le comportement voulus, on l'utilise plutôt que d'ajouter un rôle ARIA à un autre élément.

### Les WCAG

Les règles de référence s'appellent les **WCAG** (*Web Content Accessibility Guidelines*, « règles pour l'accessibilité des contenus web »). Elles sont publiées par le W3C. La version actuelle est la 2.2, publiée le 5 octobre 2023 (mise à jour le 12 décembre 2024). Un contenu conforme à la version 2.2 l'est aussi à la 2.1 et à la 2.0. Les références officielles sont en anglais ; le W3C publie des traductions françaises, mais en cas de doute, la version anglaise fait foi.

Les WCAG s'organisent en **quatre principes** :

- **perceptible** : l'information doit pouvoir être perçue, par exemple avec des alternatives textuelles, des sous-titres pour les médias, un contenu facile à voir et à entendre ;
- **utilisable** : on doit pouvoir utiliser l'interface, par exemple au clavier, avec assez de temps, avec une aide à la navigation ;
- **compréhensible** : le texte est lisible, le comportement prévisible, et une aide permet d'éviter et de corriger les erreurs ;
- **robuste** : le contenu reste compatible avec les outils actuels et futurs.

Chaque principe se décline en **critères de succès**, que l'on peut tester. Un critère se désigne par un numéro, un titre et un niveau, par exemple **1.4.3 Contrast (Minimum), AA**. Le premier chiffre est celui du principe (1 : perceptible, 2 : utilisable, 3 : compréhensible, 4 : robuste). Les niveaux sont trois : **A** (le minimum), **AA** et **AAA**. Pour être conforme à un niveau, il faut satisfaire tous les critères de ce niveau : le niveau AA exige donc les critères A et AA.

Tu n'as pas à connaître les critères par cœur : MDN conseille de connaître les grands principes et de s'appuyer sur des outils de test. Dans ce chapitre, on cite le numéro d'un critère entre parenthèses, quand il aide à retrouver la règle officielle.

### La structure est déjà de l'accessibilité

Une bonne partie du travail est déjà faite dans les chapitres HTML, grâce au critère **1.3.1 Info and Relationships (niveau A)** : l'information, la structure et les relations transmises par la présentation doivent pouvoir être déterminées par un logiciel, ou disponibles en texte. En pratique, le W3C recommande :

- pour les titres, les balises `h1` à `h6` (chapitre 02) ;
- pour les listes, `ol`, `ul` ou `dl` (chapitre 02) ;
- pour les tableaux, les éléments de tableau, `caption` et `scope` (chapitre 06) ;
- pour les formulaires, un `label` associé à chaque champ, et `fieldset` avec `legend` pour regrouper des champs (chapitre 05).

Côté CSS, la règle est la suivante : une information transmise uniquement par un style, comme du gras ou une couleur, sans balisage ni texte, constitue un échec. Mettre un texte en gras ne le transforme pas en titre : un lecteur d'écran ne le présentera pas comme tel. Pour une image, c'est le critère 1.1.1 (niveau A) qui s'applique : un `alt` adapté, vide si l'image est décorative (chapitre 03).

**Essaie :** ouvre `index.html` dans Chrome, ouvre les outils de développement, puis dans le panneau **Elements**, sélectionne un élément et clique sur l'onglet **Accessibility** (il peut se cacher derrière le bouton « More Tabs »). Active l'option **« Show accessibility tree »** : l'arbre DOM est remplacé par l'arbre d'accessibilité de toute la page. Repère :

- chaque titre, présenté avec le rôle `heading` ;
- les listes (`list`) et leurs éléments (`listitem`) ;
- l'image (`image`), dont le nom est le texte de son `alt` ;
- le tableau (`table`), dont le nom est le texte de son `caption`.

Désactive l'option pour revenir à l'arbre DOM. Dans Firefox, le panneau équivalent est l'onglet **Accessibilité** des outils de développement : il affiche aussi, pour chaque élément, un rôle et un nom.

Références : [Qu'est-ce que l'accessibilité ?](https://developer.mozilla.org/fr/docs/Learn_web_development/Core/Accessibility/What_is_accessibility) et [ARIA](https://developer.mozilla.org/fr/docs/Web/Accessibility/ARIA) (MDN) ; [Introduction to web accessibility](https://www.w3.org/WAI/fundamentals/accessibility-intro/) et [Info and Relationships](https://www.w3.org/WAI/WCAG22/Understanding/info-and-relationships.html) (W3C, en anglais).

## 2. Le cadre en France, en quelques lignes

Les WCAG sont des **recommandations** internationales. En France, le **RGAA** (Référentiel général d'amélioration de l'accessibilité) est le référentiel officiel qui sert à vérifier l'accessibilité des sites soumis à une obligation légale. La version en vigueur, la 4.1.2, repose sur les WCAG 2.1 de niveaux A et AA. Une directive européenne, l'**EAA** (*European Accessibility Act*), impose aussi des exigences d'accessibilité à certains services numériques, comme le commerce électronique, depuis le 28 juin 2025. La version bêta du RGAA 5, publiée le 17 décembre 2026, intégrera les WCAG 2.2.

Les obligations dépendent du type d'organisme et de sa taille, et elles évoluent. **Ce cours ne les traite pas en profondeur et ne remplace pas un avis juridique.** Pour savoir ce qui s'applique à un site, consulte les sources officielles : [RGAA](https://accessibilite.numerique.gouv.fr/) (DINUM) et [directive accessibilité](https://www.economie.gouv.fr/dgccrf/les-fiches-pratiques/professionnels-vos-produits-et-services-doivent-etre-conformes-la-directive-accessibilite) (DGCCRF).

Dans la suite du chapitre, deux critères sont des nouveautés de WCAG 2.2 : le focus non masqué (2.4.11) et la taille des cibles (2.5.8). Le RGAA 4.1.2 ne les contient pas, mais les WCAG 2.2 les recommandent dès maintenant.

## 3. Ne pas transmettre une information par la couleur seule

Dans le projet de recettes, un lien au milieu d'un paragraphe se repère par sa couleur, et on pourrait être tenté de retirer son soulignement pour alléger la page. Mais imagine la même page en noir et blanc : le lien se confond avec le texte voisin. C'est ce que vivent les personnes qui distinguent mal certaines couleurs, mais aussi celles qui consultent un écran en plein soleil ou un écran monochrome.

Le critère **1.4.1** (niveau A) pose la règle : la couleur ne doit pas être le seul moyen visuel de transmettre une information. Il vaut aussi pour indiquer une action, appeler une réponse ou distinguer un élément. D'après le W3C, il concerne notamment les personnes malvoyantes, les personnes âgées, celles qui ont une déficience de la vision des couleurs et les utilisateurs d'écrans monochromes.

Il ne demande pas de renoncer à la couleur : il demande qu'un autre indice visuel l'accompagne. Une différence de luminosité suffisante entre deux éléments (un contraste d'au moins 3:1) compte comme indice. Mais si le lecteur doit distinguer une teinte précise, comme du vert pour « valide » et du rouge pour « invalide », un indice supplémentaire reste nécessaire.

### Les liens dans un texte

Par défaut, un navigateur affiche un lien en bleu **et** souligné : le soulignement est l'indice qui ne dépend pas de la couleur. Quand on le supprime avec `text-decoration: none` (chapitre 09), il reste deux possibilités :

- garder une couleur de lien qui contraste d'au moins **3:1** avec le texte qui l'entoure (technique W3C G183) ;
- ajouter un autre indice visuel, comme le soulignement ou le gras.

Attention : ce contraste se mesure entre le lien et le texte voisin, pas entre le texte et son fond. La section 4 explique comment mesurer un contraste. Le W3C classe en échec (F73) un lien dont seule la couleur change par rapport au texte, et aussi un lien dont l'indice n'apparaît qu'au survol ou au focus.

Dans le projet, la couleur principale `--color-primary` (`#2563eb`) et le texte `--color-text` (`#333333`) ont un contraste d'environ 2,44:1, inférieur à 3:1. Un lien en `--color-primary` sans soulignement ne suffit donc pas.

**Essaie :**

1. Dans `index.html`, dans l'article `#crepes`, remplace `<p>Une pâte souple, prête en dix minutes.</p>` par `<p>Une pâte souple, prête en dix minutes, avec les <a href="#notes">astuces</a> de la maison.</p>`. Le lien apparaît bleu et souligné.
2. Dans `style.css`, ajoute :

   ```css
   .gallery p a {
     color: var(--color-primary);
     text-decoration: none;
   }
   ```

   - `.gallery p a` : cible les liens situés dans un paragraphe de la galerie, sans toucher au menu ;
   - `color: var(--color-primary)` : colore le lien avec la couleur principale ;
   - `text-decoration: none` : supprime le soulignement.

   Le lien n'est plus distingué que par une nuance de bleu proche du texte.
3. Dans Chrome, ouvre les outils de développement, puis le panneau **Rendering** et, dans la liste **Emulate vision deficiencies**, choisis **Achromatopsia** : le lien se confond avec le texte. Dans Firefox, l'onglet **Accessibilité** propose une liste **Simuler**.
4. Remets l'option sur **No emulation**, puis supprime la ligne `text-decoration: none;` : le lien est de nouveau souligné et se repère, même sans couleur.
5. Pour revenir à l'état initial, supprime la règle `.gallery p a` et remets le paragraphe d'origine.

### Les autres cas

Le même principe s'applique à d'autres éléments :

- un champ obligatoire affiché en rouge doit aussi porter une icône ou un texte, comme « obligatoire » (exemple du W3C) ;
- un graphique qui utilise des couleurs doit aussi proposer des numéros ou des légendes (exemple du W3C) ;
- un état « valide » ou « erreur » ne doit pas reposer sur du vert ou du rouge seuls : ajoute un mot, un symbole ou une forme.

Références : [Use of Color](https://www.w3.org/WAI/WCAG22/Understanding/use-of-color.html), [G183](https://www.w3.org/WAI/WCAG22/Techniques/general/G183) et [F73](https://www.w3.org/WAI/WCAG22/Techniques/failures/F73) (W3C, en anglais) ; [Emulate vision deficiencies](https://developer.chrome.com/docs/devtools/rendering/apply-effects) (Chrome pour les développeurs).

## 4. Le contraste

Un texte gris clair sur fond blanc paraît élégant sur un écran réglé au maximum de luminosité. Il devient illisible en plein soleil, sur un écran de mauvaise qualité, ou pour une personne dont la vue a baissé. Le **contraste** mesure l'écart de luminosité entre deux couleurs : de 1:1 (deux couleurs identiques) à 21:1 (noir sur blanc).

### Le texte : critère 1.4.3 (niveau AA)

Le texte doit avoir un ratio de contraste d'au moins 4,5:1. Pour le texte « large », un ratio de 3:1 suffit : il s'agit d'un texte de 18 points, ou de 14 points en gras, soit environ 24 px, ou environ 18,5 px en gras.

- Les valeurs ne sont pas arrondies : 4,499:1 ne respecte pas le seuil de 4,5:1.
- Le critère s'applique aussi au texte qui apparaît au survol ou au focus, et au texte d'espace réservé (*placeholder*).
- Sont exemptés les composants d'interface inactifs (un bouton désactivé), le texte purement décoratif et les logotypes.
- Le ratio se calcule ainsi : (L1 + 0,05) / (L2 + 0,05), où L1 est la luminance relative de la couleur la plus claire et L2 celle de la plus sombre. Tu n'as pas à le calculer à la main : des outils le font (voir plus bas).

### Les composants d'interface : critère 1.4.11 (niveau AA)

Les composants d'interface et les objets graphiques doivent avoir un ratio d'au moins 3:1 avec les couleurs adjacentes, sans arrondi (2,999:1 ne passe pas). Cela concerne la bordure d'un champ de formulaire, l'indicateur de focus ou l'état d'une case à cocher. Exemples du W3C : une bordure de champ `#767676` sur fond blanc passe ; une bordure `#AAA` échoue. Le contraste du texte seul relève de 1.4.3, et les composants inactifs sont exemptés.

### Dans le projet

Les couleurs du projet passent toutes, sur fond blanc :

| Élément | Couleurs | Ratio |
|---|---|---|
| Texte courant | `#333333` | 12,63:1 |
| Titre `h1` et menu | `#2563eb` | 5,17:1 |
| Étiquette `.badge` | `#333333` sur `#fde68a` | 10,15:1 |
| Note `.note` | `#92400e` | 7,09:1 |
| Bordure des champs (défaut du navigateur) | `#767676` | 4,54:1 |

L'écart de la section 3 se mesure de la même façon : `#2563eb` contre `#333333` donne 2,44:1.

### Mesurer un contraste

- **Chrome** : avec l'icône **Inspect**, survole un élément ; l'info-bulle affiche le ratio, avec un signe d'avertissement s'il pose problème. Dans le sélecteur de couleur, la section **Contrast ratio** indique si le ratio respecte les niveaux AA ou AAA, et le bouton **Use suggested color** applique une couleur conforme.
- **Firefox** : dans l'onglet **Accessibilité**, l'option **Check for issues** propose **Contrast**, et le survol d'un élément affiche son ratio.
- **En ligne** : l'outil [Adobe Color Contrast Analyzer](https://color.adobe.com/create/color-contrast-analyzer) compare deux couleurs.

### Les pièges

- **La transparence** : une couleur avec `opacity` se mélange au fond. Un texte `#333333` à `opacity: 0.5` sur blanc devient `#999999` : 2,85:1.
- **Un texte posé sur une photo** : le W3C ne décrit pas de méthode quand le fond varie. Le plus sûr est de placer le texte sur un fond uni.

**Essaie :**

1. Dans Chrome, clique sur **Inspect** et survole le texte de `.note` : le ratio s'affiche.
2. Dans `style.css`, remplace la couleur de `.note` par `#999999`. Le ratio tombe à 2,85:1, sous 4,5:1 : les outils signalent le problème. Remplace-la par `#595959` (7:1) : l'avertissement disparaît. Remets ensuite `var(--color-secondary)`.
3. Dans `contact.html`, ajoute `input, textarea { border: 1px solid #cccccc; }`. Les bordures tombent à 1,61:1, sous les 3:1 de 1.4.11. Remplace `#cccccc` par `#767676` : le ratio repasse à 4,54:1. Supprime ensuite la règle.
4. Saisis `#2563eb` et `#333333` dans l'outil de ton choix : retrouves-tu 2,44:1 ?

Références : [Contrast (Minimum)](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html) et [Non-text Contrast](https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html) (W3C, en anglais) ; [Contraste](https://developer.chrome.com/docs/devtools/accessibility/contrast) (Chrome pour les développeurs).

## 5. Le clavier : tout atteindre, voir où l'on est

Beaucoup de personnes n'utilisent pas de souris : certaines ne peuvent pas s'en servir, d'autres naviguent avec un lecteur d'écran, d'autres ont simplement un trackpad en panne. Elles passent d'un élément à l'autre avec la touche Tab. Deux questions se posent : peut-on tout atteindre au clavier, et sait-on où l'on est ?

### Tout doit se faire au clavier : 2.1.1 (niveau A)

Toute fonction doit pouvoir s'utiliser au clavier, sans exiger de rythme précis de frappe, sauf si elle demande un tracé de mouvement, comme le dessin à main levée. Le W3C classe en échec l'usage de gestionnaires d'événements propres au pointeur pour une fonction (F54) et l'émulation de liens (F42). Concrètement, utilise `<a>`, `<button>` et les champs de formulaire du HTML : ils se parcourent à la touche Tab sans rien ajouter. Un `<div>` avec un clic en JavaScript n'est pas atteignable au clavier.

### Voir où l'on est : 2.4.7 (niveau AA)

Toute interface utilisable au clavier doit offrir un mode où l'indicateur de focus est visible. Le W3C classe en échec (F78) le fait de styler les contours ou bordures de façon à supprimer le repère de focus ou à le rendre invisible. Les indicateurs de focus étant du contenu non textuel, ils doivent aussi respecter le contraste de 3:1 du critère 1.4.11 (section 4). La pseudo-classe `:focus-visible` (chapitre 10) permet de personnaliser le contour au lieu de le supprimer.

**Essaie :**

1. Parcours la page avec Tab : le navigateur dessine un contour autour de chaque lien.
2. Ajoute `a { outline: none; }` dans `style.css` et recommence : plus aucun repère n'apparaît, on ne sait plus où l'on est.
3. Remplace la règle par :

   ```css
   a:focus-visible {
     outline: 3px solid var(--color-secondary);
     outline-offset: 2px;
   }
   ```

   `--color-secondary` (`#92400e`) a un contraste de 7,09:1 avec le blanc, au-dessus des 3:1 demandés.
4. Supprime la règle pour revenir à l'état initial.

Références : [Keyboard](https://www.w3.org/WAI/WCAG22/Understanding/keyboard.html) et [Focus Visible](https://www.w3.org/WAI/WCAG22/Understanding/focus-visible.html) (W3C, en anglais) ; [`:focus-visible`](https://developer.mozilla.org/fr/docs/Web/CSS/:focus-visible) (MDN).

## 6. Le focus : ne pas le masquer, garder un ordre logique

Deux autres questions concernent le focus : l'élément qui l'a est-il vraiment visible, et l'ordre dans lequel il passe d'un élément à l'autre est-il logique ?

### Ne pas cacher l'élément qui a le focus : 2.4.11 (niveau AA, WCAG 2.2)

Le composant qui a le focus clavier ne doit pas être entièrement masqué par du contenu créé par l'auteur. Un composant partiellement masqué est accepté au niveau AA ; entièrement masqué, c'est un échec. Le W3C cite l'en-tête collant qui cache complètement l'élément ciblé comme cas d'échec (F110), et la propriété `scroll-padding` comme technique suffisante (C43).

Le projet a justement un en-tête collant : `.site-header` a `position: sticky`. Si un élément est déjà dans la fenêtre mais derrière l'en-tête, le navigateur n'a aucune raison de faire défiler, et le focus arrive sur un élément invisible. La propriété `scroll-padding-top` règle un décalage du haut de la zone de défilement : elle permet d'exclure du défilement une zone masquée par un contenu fixe. La valeur initiale est `auto`, généralement `0px`. Elle est disponible sur tous les navigateurs depuis avril 2021. Les propriétés `scroll-padding-right`, `scroll-padding-bottom` et `scroll-padding-left` règlent de la même façon les trois autres côtés.

Pour régler `scroll-padding-top`, on prend au moins la hauteur de l'en-tête. Sur la maquette du projet, l'inspecteur mesure environ 100 px sur grand écran, et environ 195 px sur mobile, où le menu s'empile : `13rem` (208 px) couvre les deux.

**Essaie :**

1. Sur grand écran, clique sur le texte « Une pincée de sel suffit. ».
2. Fais défiler avec la molette jusqu'à ce que le lien « Retour aux crêpes » passe derrière l'en-tête, puis appuie sur Tab : le focus arrive sur le lien, mais l'en-tête le cache.
3. Ajoute dans `style.css` :

   ```css
   html {
     scroll-padding-top: 13rem;
   }
   ```

   - `html` : le conteneur de défilement de la page ;
   - `scroll-padding-top: 13rem` : décale de 13 rem le haut de la zone où le navigateur ramène un élément qui reçoit le focus.
4. Recharge la page et refais les étapes 1 et 2 : le navigateur fait défiler la page, le lien devient visible sous l'en-tête.
5. Supprime la règle pour revenir à l'état initial.

### L'ordre du focus : 1.3.2 et 2.4.3 (niveau A)

Sans script ni `tabindex`, l'ordre de navigation est l'ordre d'apparition dans le flux du contenu. Le CSS, lui, peut déplacer un bloc à l'écran sans changer sa place dans le code. Le critère 2.4.3 demande un ordre qui préserve le sens et l'utilisabilité. Le W3C classe en échec (F1) le fait de changer le sens du contenu en positionnant l'information avec le CSS. L'ordre de focus n'a pas à suivre la mise en page, tant qu'il reste logique ; la technique C27 (faire correspondre l'ordre du code à l'ordre visuel) est suffisante, mais ce n'est pas forcément vrai pour tout positionnement plus complexe.

**Essaie :**

1. Parcours la page avec Tab à largeur de bureau : après le menu, le focus va aux liens du sommaire à gauche, puis au lien « Retour aux crêpes ».
2. Dans le `@media screen and (min-width: 768px)`, remplace les colonnes et les zones de `.accueil` par :

   ```css
   .accueil {
     grid-template-columns: 1fr 220px;
     grid-template-areas:
       "galerie sommaire"
       "temps sommaire";
   }
   ```

   Le sommaire passe à droite.
3. Parcours de nouveau la page avec Tab : après le menu, le focus va aux liens du sommaire à droite, puis revient à gauche pour « Retour aux crêpes ». L'ordre du code n'a pas changé, mais le focus saute d'un côté à l'autre.
4. Rétablis les valeurs d'origine.

Quand l'ordre porte du sens, déplace le bloc dans le HTML plutôt que de le déplacer seulement dans le CSS.

Références : [Focus Not Obscured (Minimum)](https://www.w3.org/WAI/WCAG22/Understanding/focus-not-obscured-minimum.html), [Focus Order](https://www.w3.org/WAI/WCAG22/Understanding/focus-order.html) et [Meaningful Sequence](https://www.w3.org/WAI/WCAG22/Understanding/meaningful-sequence.html) (W3C, en anglais) ; [`scroll-padding-top`](https://developer.mozilla.org/fr/docs/Web/CSS/scroll-padding-top) (MDN).

## 7. Les cibles cliquables et le contenu au survol

Sur un téléphone, on touche l'écran avec un doigt, bien plus gros qu'un pointeur de souris. Avec un tremblement de la main, ou avec une souris peu précise, cliquer un lien minuscule collé à son voisin devient un jeu d'adresse. Deux critères de niveau AA traitent de ces situations.

### La taille des cibles : 2.5.8 (niveau AA, WCAG 2.2)

Une cible de pointeur (un lien, un bouton, un champ) doit mesurer au moins 24 par 24 pixels CSS, sauf exceptions. Les exceptions principales :

- **l'espacement** : une cible plus petite passe si un cercle de 24 px de diamètre, centré sur elle, ne touche aucune autre cible ni le cercle d'une autre cible trop petite ;
- **le texte en ligne** : les liens dans une phrase, ou dont la taille dépend de la hauteur de ligne du texte ;
- **un contrôle géré par le navigateur** (barre de défilement, calendrier d'un champ de date) ;
- **un équivalent** : une autre commande de la même page remplit la même fonction et respecte le critère.

Exemples du W3C : des boutons de 20×20 px avec 4 px d'écart réussissent ; sans écart, ils échouent, car les cercles se chevauchent. Cette exigence est une nouveauté de WCAG 2.2 : le RGAA 4.1.2 ne la contient pas (section 2). Le W3C cite aussi un critère de niveau AAA (2.5.5) qui demande 44×44 px, et encourage à y viser pour les commandes importantes. La technique suffisante listée est `min-height` et `min-width` (C42). Le `padding` agrandit lui aussi la boîte du lien, donc sa zone cliquable (chapitre 08).

### Dans le projet

| Élément | Taille | Résultat |
|---|---|---|
| Liens du menu | 71×26 et 77×26 px | au moins 24 px de haut |
| Liens du sommaire et « Retour aux crêpes » | 17 px de haut | taille donnée par la hauteur de ligne du texte |
| Champs et bouton « Envoyer » | 21 px de haut | sous 24 px, mais assez espacés des voisins |

**Essaie :**

1. Réduis la fenêtre sous 768 px de large : le menu s'empile.
2. Ajoute `nav a { font-size: 0.75rem; }` : les liens du menu mesurent environ 19 px de haut, l'un sur l'autre. Les cercles de 24 px se chevauchent : c'est le cas d'échec du W3C.
3. Ajoute `padding: 0.5rem 0;` dans la même règle : les liens mesurent environ 35 px de haut, au-dessus des 24 px.
4. Supprime la règle pour revenir à l'état initial.

### Le contenu qui apparaît au survol ou au focus : 1.4.13 (niveau AA)

Une info-bulle ou un sous-menu qui apparaît quand on survole ou qu'on atteint un élément doit respecter trois conditions :

- **rejetable** : un moyen de le fermer sans déplacer le pointeur ni le focus (sauf s'il communique une erreur de saisie, ou s'il ne masque ni ne remplace d'autre contenu) ;
- **survolable** : quand c'est le survol qui le déclenche, le pointeur peut passer sur ce contenu sans qu'il disparaisse ;
- **persistant** : il reste visible jusqu'à ce que le déclencheur soit retiré, que la personne le ferme, ou que son information ne soit plus valide.

Le critère ne s'applique pas quand l'apparence est entièrement contrôlée par le navigateur, comme l'info-bulle native de l'attribut `title`. Il couvre en revanche les menus à sous-niveaux et les info-bulles personnalisées. Le projet n'en a pas : tu n'as donc rien à manipuler ici. Retiens surtout le principe vu au chapitre 10 : le survol est un complément, jamais le seul moyen d'accéder à une information.

Références : [Target Size (Minimum)](https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html) et [Content on Hover or Focus](https://www.w3.org/WAI/WCAG22/Understanding/content-on-hover-or-focus.html) (W3C, en anglais).

## 8. Les liens d'évitement et le titre de page

Sur chaque page du projet, le menu vient avant le contenu. Pour une personne qui navigue au clavier, il faut donc appuyer plusieurs fois sur Tab avant d'atteindre le premier contenu, et recommencer à chaque page. Sur un site avec quarante liens de menu, cela devient pénible. Le titre de l'onglet pose un autre problème : si toutes les pages s'appellent « Document », on ne sait pas laquelle est ouverte, surtout avec un lecteur d'écran qui lit le titre en premier.

### Éviter les blocs répétés : 2.4.1 (niveau A)

Le critère demande qu'un mécanisme permette de contourner les blocs de contenu répétés sur plusieurs pages. Le W3C juge suffisantes plusieurs techniques : un lien en haut de chaque page vers le contenu principal (G1), des repères ARIA pour identifier les régions (ARIA11), ou des titres au début de chaque section (H69). Les éléments `header`, `nav`, `main`, `aside` et `footer` du chapitre 04 créent déjà des repères, que les lecteurs d'écran savent utiliser. Mais une personne qui n'utilise que le clavier n'y gagne rien : le lien d'évitement lui est utile.

Le lien d'évitement doit être le premier élément interactif de la page et mener au début du contenu principal. Il est préférable qu'il soit toujours visible, mais le W3C précise que le critère 2.4.1 n'exige pas cette visibilité : un lien visible seulement quand il a le focus peut être conforme. Pour le masquer sans le retirer de l'ordre de tabulation, on le déplace hors de l'écran avec `transform`, au lieu d'utiliser `display: none` ou `visibility: hidden`, qui le rendraient inatteignable au clavier.

**Essaie :**

1. Dans `index.html`, ajoute juste après `<body>` : `<a class="skip-link" href="#contenu">Aller au contenu</a>`.
2. Ajoute l'attribut `id="contenu"` à la balise `<main>`.
3. Ajoute dans `style.css` :

   ```css
   .skip-link {
     position: absolute;
     top: 0;
     left: 0;
     z-index: 20;
     padding: 0.5rem 1rem;
     background-color: white;
     transform: translateY(-100%);
   }

   .skip-link:focus-visible {
     transform: translateY(0);
   }
   ```

   - `position: absolute; top: 0; left: 0` : place le lien dans le coin haut gauche de la page ;
   - `z-index: 20` : le place au-dessus de l'en-tête collant, dont le `z-index` est 10 ;
   - `padding` et `background-color` : lui donnent une zone lisible quand il apparaît ;
   - `transform: translateY(-100%)` : le décale vers le haut de sa propre hauteur, donc hors de l'écran ;
   - `.skip-link:focus-visible` : le ramène à sa place quand il reçoit le focus au clavier.
4. Appuie sur Tab : le lien « Aller au contenu » apparaît en haut à gauche, avant le menu. Appuie sur Entrée, puis sur Tab : le focus passe directement au premier lien du contenu, sans repasser par le menu.
5. Constate un défaut : le premier lien du contenu (« Crêpes ») est caché derrière l'en-tête collant. C'est le problème de la section 6. Ajoute `html { scroll-padding-top: 13rem; }` : la page défile et le lien devient visible.
6. Supprime le lien, l'attribut `id`, la règle `.skip-link` et la règle `html` pour revenir à l'état initial.

### Donner un titre à chaque page : 2.4.2 (niveau A)

Les pages web doivent avoir des titres qui décrivent leur sujet ou leur but, et qui permettent d'identifier l'emplacement courant sans lire le contenu. La technique suffisante est l'élément `<title>` (H25), combinée à des titres descriptifs (G88) ; un titre qui ne permet pas d'identifier le contenu de la page est un échec (F25). Le W3C conseille aussi, en technique consultative, d'indiquer la relation de la page avec un ensemble plus large de pages (G127). Les titres du projet sont courts : « Recettes » pour `index.html` et « Contact » pour `contact.html`. « Contact » ne dit pas de quel site.

**Essaie :**

1. Dans `contact.html`, remplace `<title>Contact</title>` par `<title>Contact : Mes recettes préférées</title>`. Passe la souris sur l'onglet ou ouvre l'historique du navigateur : la page s'identifie toute seule.
2. Remets le titre d'origine.

Références : [Bypass Blocks](https://www.w3.org/WAI/WCAG22/Understanding/bypass-blocks.html), [G1](https://www.w3.org/WAI/WCAG22/Techniques/general/G1) et [Page Titled](https://www.w3.org/WAI/WCAG22/Understanding/page-titled.html) (W3C, en anglais).

## 9. Le zoom, le reflow et l'espacement du texte

Une personne qui voit mal agrandit le texte, parfois jusqu'à quatre fois sa taille, avec le zoom du navigateur. Une personne dyslexique peut au contraire écarter les lignes ou les lettres avec une extension pour mieux lire. Dans les deux cas, la page doit rester lisible et utilisable. Trois critères de niveau AA s'y intéressent.

### Agrandir le texte : 1.4.4

Le texte doit pouvoir être redimensionné jusqu'à 200 % sans technologie d'assistance, sans perte de contenu ni de fonctionnalité. Le W3C cite parmi les techniques suffisantes les unités relatives, comme `em` et les pourcentages, et la mise en page fluide. Il classe en échec un texte, une image ou un contrôle coupé, tronqué ou masqué à 200 % (F69), et l'usage incorrect des unités viewport pour redimensionner le texte (F94). Tu as déjà les outils de ce critère : `rem` et la base de 62,5 % (chapitre 07), les pages fluides (chapitres 11 à 13). Le chapitre 13 explique aussi pourquoi on ne met pas `user-scalable=no` dans le `<meta name="viewport">` : la page du W3C sur ce critère renvoie d'ailleurs à une règle de test intitulée « Meta viewport allows for zoom ».

### Le reflow : 1.4.10

À 320 pixels CSS de large, le contenu doit s'afficher sans perte d'information ni de fonctionnalité, et sans défilement dans deux dimensions. 320 pixels CSS correspondent à une fenêtre de 1280 px zoomée à 400 %. Sont exemptés les contenus qui nécessitent une mise en page à deux dimensions, comme les cartes, les vidéos, les jeux, les tableaux de données ; leurs cellules doivent tout de même respecter la règle. Le W3C cite parmi les techniques suffisantes flexbox, les media queries et la grille CSS (chapitres 11 à 13). Il cite aussi, en technique consultative, la désactivation des en-têtes fixes par media query (C34).

Dans le projet, la page ne défile pas horizontalement à 320 px de large. Mais l'en-tête collant pose un problème : dans une fenêtre de 320 × 256 px, il mesure environ 175 px de haut, et il ne reste que 81 px pour lire le contenu.

**Essaie :**

1. Ouvre le mode appareil des outils de développement (comme au chapitre 13) et règle la fenêtre sur 320 × 256. Fais défiler la page : l'en-tête occupe presque tout l'écran.
2. Dans `style.css`, déplace `position: sticky;` et `top: 0;` de la règle `.site-header` vers la règle `.site-header` du bloc `@media screen and (min-width: 768px)`. L'en-tête reste collant sur grand écran, et il défile avec la page sur mobile : tout l'écran sert au contenu.
3. Remets les deux déclarations à leur place d'origine.

### L'espacement du texte : 1.4.12

Le contenu doit rester complet quand la personne applique ces réglages : un interligne d'au moins 1,5 fois la taille de police, un espacement après les paragraphes d'au moins 2 fois, un espacement des lettres d'au moins 0,12 fois et un espacement des mots d'au moins 0,16 fois. Ces valeurs sont un minimum que le contenu doit supporter, pas une valeur imposée à l'auteur. Le W3C donne trois exemples d'échec : texte coupé verticalement, texte coupé horizontalement, texte qui chevauche d'autres éléments. Une cause fréquente est une hauteur fixée sur une boîte qui contient du texte : quand le texte prend plus de place, il dépasse et se retrouve coupé. Préfère `min-height` à `height` pour une boîte qui contient du texte.

**Essaie :**

1. Avec le mode appareil à 320 px de large, ajoute dans `style.css` :

   ```css
   .note {
     height: 1.6rem;
     overflow: hidden;
   }
   ```

   La note de la recette tient sur une ligne : tout est visible.
2. Ajoute à la suite les réglages du W3C, qui simulent une personne ayant agrandi l'espacement :

   ```css
   * {
     line-height: 1.5 !important;
     letter-spacing: 0.12em !important;
     word-spacing: 0.16em !important;
   }

   p {
     margin-bottom: 2em !important;
   }
   ```

   La note passe sur deux lignes, et la seconde est coupée par la hauteur fixe.
3. Remplace `height: 1.6rem;` par `min-height: 1.6rem;` : la note s'agrandit et tout le texte reste visible.
4. Supprime les deux règles ajoutées pour revenir à l'état initial.

Références : [Resize Text](https://www.w3.org/WAI/WCAG22/Understanding/resize-text.html), [Reflow](https://www.w3.org/WAI/WCAG22/Understanding/reflow.html) et [Text Spacing](https://www.w3.org/WAI/WCAG22/Understanding/text-spacing.html) (W3C, en anglais).

## 10. Masquer du contenu, et les listes sans puces

Parfois, on cache du contenu : un menu replié sur mobile, un texte réservé aux lecteurs d'écran, un élément qui n'a plus de raison d'être affiché. Mais « cacher » ne veut pas dire la même chose pour tout le monde : à l'écran, au clavier, pour un lecteur d'écran. Selon la propriété choisie, un élément peut disparaître pour tous, ou seulement pour les yeux.

### Cacher pour tous, ou seulement à l'écran

MDN indique que `display: none` retire l'élément de l'arbre d'accessibilité : lui et ses descendants ne sont plus annoncés par les lecteurs d'écran. Il en va de même pour `visibility: hidden`. L'attribut HTML `hidden` masque lui aussi l'élément, et le navigateur peut l'implémenter avec `display: none`. D'autres techniques ne masquent que visuellement : l'élément reste dans l'arbre, et il peut rester atteignable au clavier. J'ai mesuré dans Chrome ce qui arrive aux liens de la liste du sommaire :

| Règle sur `aside ul` | Visible | Annoncé (arbre) | Atteint par Tab |
|---|---|---|---|
| `display: none` | non | non | non |
| `visibility: hidden` | non | non | non |
| `opacity: 0` | non | oui | oui |
| `height: 0; overflow: hidden` | non | oui | oui |
| `position: absolute; left: -9999px` | non | oui | oui |

Les trois dernières lignes posent un problème pour les liens : la personne qui navigue au clavier arrive sur des éléments invisibles, et ne voit plus où elle se trouve (section 5). Elles conviennent en revanche pour du texte qui ne se focalise pas.

### Du texte réservé aux lecteurs d'écran

Une étiquette comme « Facile » est claire à l'écran grâce à son contexte, mais pas pour une personne qui entend les éléments un par un. WebAIM propose une classe qui cache le contenu aux yeux, sans le retirer de la lecture :

```css
.sr-only {
  position: absolute;
  left: -10000px;
  width: 1px;
  height: 1px;
  overflow: hidden;
}
```

- `position: absolute; left: -10000px` : sort l'élément de l'écran ;
- `width: 1px; height: 1px; overflow: hidden` : réduit sa taille et coupe ce qui dépasse.

Une alternative moderne utilise `clip: rect(1px, 1px, 1px, 1px)` et `clip-path: inset(50%)`, avec des dimensions de 1px. Il ne faut pas utiliser cette classe avec `display: none`, `visibility: hidden` ou l'attribut `hidden`, qui masquent aussi aux lecteurs d'écran. Un lien ou un contrôle de formulaire ne doit pas être caché hors écran, sauf s'il devient visible au focus. Ce contenu doit rester rare.

**Essaie :**

1. Dans `index.html`, remplace `<span class="badge">Facile</span>` par `<span class="badge"><span class="sr-only">Difficulté : </span>Facile</span>`.
2. Ajoute la classe `.sr-only` dans `style.css` : l'étiquette ne change pas à l'écran.
3. Dans Chrome, ouvre l'arbre d'accessibilité (section 1) : le texte « Difficulté : » y figure, avant « Facile ».
4. Ajoute `aside ul { display: none; }` : le sommaire disparaît de l'écran. Appuie sur Tab : le focus saute le sommaire. Remplace par `opacity: 0;` : le sommaire reste invisible, mais Tab passe toujours sur ses liens.
5. Supprime la règle sur `aside ul`, la classe `.sr-only` et le `<span>` pour revenir à l'état initial.

### Les listes sans puces

MDN indique que Safari ne reconnaît pas une liste `ul` ou `ol` comme une liste dans l'arbre d'accessibilité si elle a `list-style-type: none`. La solution indiquée est d'ajouter `role="list"` à la balise d'ouverture.

```html
<ul role="list">
```

Quand tu supprimes les puces d'une vraie liste, par exemple un menu, ajoute `role="list"`. Dans Chrome, l'arbre d'accessibilité garde une liste avec ou sans cette précaution (je l'ai vérifié sur le sommaire du projet) : le défaut concerne Safari.

### Attention aux tableaux

Remplacer `display` sur un `<table>` par `block`, `grid` ou `flex` modifie sa représentation dans l'arbre d'accessibilité : le tableau n'est plus correctement annoncé. Garde cette limite en tête quand tu changes la disposition d'un tableau.

Références : [`display`](https://developer.mozilla.org/fr/docs/Web/CSS/display), [`visibility`](https://developer.mozilla.org/fr/docs/Web/CSS/visibility) et [`list-style-type`](https://developer.mozilla.org/fr/docs/Web/CSS/list-style-type) (MDN) ; [Invisible Content Just for Screen Reader Users](https://webaim.org/techniques/css/invisiblecontent/) (WebAIM, en anglais).

## 11. Le mouvement : durée, flashs et préférences

Un élément qui bouge sans arrêt à côté d'un texte à lire est difficile à ignorer. Pour certaines personnes, un grand mouvement donne des vertiges ; pour d'autres, des flashs peuvent déclencher des crises. Le chapitre 14 a déjà montré `prefers-reduced-motion` ; cette section rappelle les critères WCAG correspondants et ajoute ce qu'ils demandent à l'auteur de la page.

### Ce qui démarre seul et dure : 2.2.2 (niveau A)

Un contenu en mouvement, clignotant ou défilant qui démarre automatiquement, dure plus de 5 secondes et est présenté en parallèle d'autres contenus doit pouvoir être mis en pause, arrêté ou masqué. Pour une information qui se met à jour automatiquement, ce moyen est aussi demandé, sans seuil de 5 secondes. Le contenu peut échapper à cette règle s'il est « essentiel », c'est-à-dire que le retirer changerait fondamentalement l'information ou la fonctionnalité. Le W3C cite parmi les cas non concernés une animation de chargement seule à l'écran. Il note aussi qu'une animation de préchargement peut être considérée comme essentielle dans certaines conditions.

Ce que tu peux faire en CSS : donner à une animation décorative un nombre fini de répétitions, assez court pour rester sous 5 secondes, plutôt que `infinite`. Pour l'indicateur de chargement de l'exercice 3 du chapitre 14, la règle est moins nette : il est présenté à côté du formulaire de `contact.html`, et le W3C ne parle de cas non concerné que pour un indicateur seul à l'écran. L'afficher seulement pendant un vrai chargement relève du JavaScript, hors de ce cours.

**Essaie :**

1. Dans `style.css`, ajoute :

   ```css
   @keyframes pulsation {
     to {
       transform: scale(1.2);
     }
   }

   .badge {
     animation: 1s ease-in-out infinite alternate pulsation;
   }
   ```

   L'étiquette « Facile » grossit et rétrécit sans fin, à côté du texte de la recette : c'est le cas visé par 2.2.2.
2. Remplace `infinite` par `3` : l'animation se répète trois fois (3 secondes au total) puis s'arrête.
3. Remets `infinite`, puis ajoute `@media (prefers-reduced-motion: reduce) { .badge { animation: none; } }` après la règle `.badge` : avec le réglage activé (chapitre 14), l'étiquette ne bouge plus.
4. Supprime les règles ajoutées pour revenir à l'état initial.

### Les flashs : 2.3.1 (niveau A)

Une page ne doit pas contenir d'élément qui clignote plus de trois fois en une seconde, sauf sous les seuils définis. Le critère vise les personnes photosensibles, pour qui des flashs peuvent déclencher des crises ; le W3C cite aussi migraines, vertiges et nausées, et note que le rouge saturé est particulièrement risqué. Il dépend aussi de la taille de la zone concernée : le repère est une zone de 341 × 256 pixels CSS. Ne crée donc jamais d'animation qui alterne rapidement des couleurs très contrastées, et ne l'essaie pas « juste pour voir » : le plus sûr est de ne pas en écrire.

### Les animations déclenchées par une interaction : 2.3.3 (niveau AAA)

Ce critère exige qu'une animation de mouvement déclenchée par une interaction puisse être désactivée, sauf si elle est essentielle. Il vise par exemple le parallaxe, où l'arrière-plan se déplace à une vitesse différente de l'avant-plan. Un simple changement de couleur ou d'opacité n'est pas considéré comme un mouvement, et le défilement est autorisé. La technique du W3C est la requête `prefers-reduced-motion`. Comme le chapitre 14 l'a montré, ces règles s'écrivent avec `@media (prefers-reduced-motion: reduce)`.

### Ne pas découper le texte en lettres

Pour animer un texte lettre par lettre, certaines bibliothèques JavaScript placent chaque lettre dans son propre élément. Adrian Roselli a testé huit couples lecteur d'écran et navigateur : seuls deux annoncent correctement le texte (NVDA avec Firefox, TalkBack avec Chrome) ; avec JAWS, le texte n'est jamais annoncé. Il déconseille de découper les mots en lettres. Ce découpage demande du JavaScript, que ce cours ne traite pas, mais retiens le principe : un effet visuel ne justifie pas de casser le texte pour les lecteurs d'écran.

Références : [Pause, Stop, Hide](https://www.w3.org/WAI/WCAG22/Understanding/pause-stop-hide.html), [Three Flashes or Below Threshold](https://www.w3.org/WAI/WCAG22/Understanding/three-flashes-or-below-threshold.html) et [Animation from Interactions](https://www.w3.org/WAI/WCAG22/Understanding/animation-from-interactions.html) (W3C, en anglais) ; [You Know What? Just Don't Split Words into Letters](https://adrianroselli.com/2026/02/you-know-what-just-dont-split-words-into-letters.html) (Adrian Roselli, en anglais).

## 12. Auditer sa page

Une fois la page écrite, comment savoir si elle est accessible ? Le W3C répond qu'aucun outil seul ne peut déterminer si un site est accessible, et qu'une évaluation humaine compétente est nécessaire. Il ajoute que les outils peuvent fournir des résultats inexacts, et recommande de ne pas trop se fier à eux. Un audit combine donc trois choses : des vérifications à la main, des outils, et une grille pour ne rien oublier.

### Les vérifications à la main

Le W3C propose des vérifications rapides (« Easy Checks »), sans compétence technique :

- le titre de la page (court, unique, descriptif), le texte alternatif des images, la structure des titres et le contraste d'au moins 4,5:1 ;
- l'agrandissement du texte sans perte de contenu, ni chevauchement, ni défilement horizontal ; l'accès au clavier, avec un focus visible, sans piège et dans un ordre logique ;
- les formulaires (étiquettes, champs obligatoires, erreurs) et les contenus en mouvement ou clignotants ;
- la lecture de la page sans images ni styles, pour vérifier l'ordre du contenu.

Le W3C avertit qu'une page peut sembler réussir ces vérifications tout en présentant des obstacles importants. Elles donnent un premier état des lieux, pas un verdict.

### Les outils des navigateurs

**Chrome et Edge :**

- l'arbre d'accessibilité (section 1) : rôles et noms de chaque élément ;
- l'icône **Inspect**, qui affiche le ratio de contraste, et le sélecteur de couleur (section 4) ;
- la liste **Emulate vision deficiencies** (section 3) ;
- le panneau **Lighthouse**, avec la catégorie **Accessibility**.

Le score de Lighthouse ne compte que ses audits automatiques. Sa page distingue une liste de vérifications manuelles : accessibilité au clavier, ordre de tabulation logique, ordre visuel conforme à l'ordre du DOM, contenu hors écran masqué aux technologies d'assistance, repères de navigation HTML5. Ces points ne figurent pas dans le score.

**Firefox :** l'inspecteur d'accessibilité s'ouvre par **Outils > Outils du navigateur > Accessibilité**, ou par l'onglet Accessibilité de la boîte à outils. Il affiche l'arbre, avec un rôle et un nom par élément.

- **Check for issues** propose None, All Issues, Contrast, Keyboard et Text Labels, et n'affiche que les éléments ayant ce type de problème ;
- **Show Tabbing Order** superpose des marqueurs numérotés sur les éléments focalisables : la superposition n'est pas dynamique, il faut relancer l'inspecteur après une modification ;
- **Simulate** montre la page telle que la voient les personnes ayant une déficience de la vision des couleurs ou une perte de sensibilité au contraste.

### Une grille pour ne rien oublier

Cette grille résume les critères du chapitre. Elle sert de référence pendant un audit : tu n'as pas à l'apprendre, et tu peux passer directement à l'« Essaie » qui la suit.

| Critère | Niveau | À vérifier | Section |
|---|---|---|---|
| 1.1.1 | A | chaque image a un `alt` adapté (vide si décorative) | 1 |
| 1.3.1 | A | titres, listes, tableaux et formulaires balisés | 1 |
| 1.3.2 | A | l'ordre du code garde le sens de la lecture | 6 |
| 1.4.1 | A | aucune information portée par la couleur seule | 3 |
| 1.4.3 | AA | texte à 4,5:1 (3:1 si texte large) | 4 |
| 1.4.4 | AA | texte agrandi à 200 % sans perte | 9 |
| 1.4.10 | AA | page lisible à 320 px de large | 9 |
| 1.4.11 | AA | composants et focus à 3:1 | 4 |
| 1.4.12 | AA | texte lisible avec espacement augmenté | 9 |
| 1.4.13 | AA | contenu au survol rejetable, survolable, persistant | 7 |
| 2.1.1 | A | tout est utilisable au clavier | 5 |
| 2.2.2 | A | mouvement de plus de 5 s contrôlable | 11 |
| 2.3.1 | A | pas plus de trois flashs par seconde | 11 |
| 2.4.1 | A | lien d'évitement ou repères | 8 |
| 2.4.2 | A | titre de page descriptif | 8 |
| 2.4.3 | A | ordre de focus logique | 6 |
| 2.4.7 | AA | indicateur de focus visible | 5 |
| 2.4.11 | AA | focus non entièrement masqué | 6 |
| 2.5.8 | AA | cibles d'au moins 24 px, ou espacées | 7 |

Pour un audit RGAA, la grille officielle est celle de la DINUM : [critères et tests](https://accessibilite.numerique.gouv.fr/methode/criteres-et-tests/). Les critères 2.4.11 et 2.5.8 n'y sont pas dans la version 4.1.2 (section 2).

**Essaie :** audite `index.html` du projet.

1. Dans Chrome, ouvre le panneau **Lighthouse**, coche la catégorie **Accessibility** et lance l'analyse : le score est élevé, et une liste de vérifications manuelles s'affiche.
2. Fais les vérifications à la main, sur grand écran :
   - appuie sur Tab : le premier arrêt est le menu, il n'y a pas de lien d'évitement (section 8) ;
   - clique sur « Une pincée de sel suffit. », fais défiler jusqu'à ce que « Retour aux crêpes » passe derrière l'en-tête, puis appuie sur Tab : l'en-tête cache le lien (section 6) ;
   - règle la fenêtre sur 320 × 256 : l'en-tête occupe plus des deux tiers de l'écran (section 9) ;
   - ouvre `contact.html` : le titre de l'onglet est « Contact » (section 8).
3. Dans Firefox, ouvre l'onglet **Accessibilité**, puis active **Show Tabbing Order**, **Check for issues** et **Simulate**.
4. Compare : Lighthouse ne signale aucun de ces défauts. Les corrections sont expliquées dans les sections 5 à 9, et tu les appliques à la section 13.

Références : [Evaluating Web Accessibility](https://www.w3.org/WAI/test-evaluate/), [Easy Checks](https://www.w3.org/WAI/test-evaluate/preliminary/) et [Web Accessibility Evaluation Tools](https://www.w3.org/WAI/test-evaluate/tools/) (W3C, en anglais) ; [Lighthouse accessibility score](https://developer.chrome.com/docs/lighthouse/accessibility/scoring) (Chrome pour les développeurs) ; [Inspecteur d'accessibilité](https://source.firefox.dev/docs/devtools-user/accessibility_inspector/index.html) (Firefox Source Docs).

## 13. Corriger le projet

L'audit de la section 12 a relevé quatre défauts dans le projet : pas de lien d'évitement, un titre ambigu, un en-tête collant qui cache le focus, et un en-tête qui occupe presque tout l'écran sur un petit téléphone. Tu les corriges maintenant, dans l'ordre. À la fin, ton projet est celui sur lequel s'appuient les exercices et le chapitre suivant.

**1. Le titre de la page de contact** (section 8). Dans `contact.html`, remplace `<title>Contact</title>` par `<title>Contact : Mes recettes préférées</title>`. Le titre de `index.html`, « Recettes », ne change pas.

**2. Le lien d'évitement** (section 8). Dans `index.html` et `contact.html`, ajoute juste après `<body>` le lien suivant, et ajoute `id="contenu"` à la balise `<main>` :

```html
<a class="skip-link" href="#contenu">Aller au contenu</a>
```

Dans `index.html`, la balise devient `<main id="contenu" class="accueil">`. Dans `contact.html`, elle devient `<main id="contenu">`. Ajoute ensuite à la fin de `style.css` :

```css
.skip-link {
  position: absolute;
  top: 0;
  left: 0;
  z-index: 20;
  padding: 0.5rem 1rem;
  background-color: white;
  transform: translateY(-100%);
}

.skip-link:focus-visible {
  transform: translateY(0);
}
```

**3. L'en-tête collant seulement sur grand écran** (sections 6 et 9). Dans la règle `.site-header` de base, retire `position: sticky;`, `top: 0;` et `z-index: 10;`. Dans le bloc `@media screen and (min-width: 768px)`, ajoute une règle `html` et complète la règle `.site-header` :

```css
@media screen and (min-width: 768px) {
  html {
    scroll-padding-top: 7rem;
  }

  .site-header {
    position: sticky;
    top: 0;
    z-index: 10;
    display: flex;
    justify-content: space-between;
    align-items: center;
  }
}
```

- `position: sticky;` ne s'applique plus qu'à partir de 768 px : en dessous, l'en-tête défile avec la page ;
- `scroll-padding-top: 7rem;` : l'en-tête collant mesure environ 94 px, et 7 rem (112 px) suffisent à ne pas cacher l'élément qui reçoit le focus ; sous 768 px, l'en-tête n'est plus collant et cette marge n'est plus nécessaire.

**Essaie :**

1. Appuie sur Tab : le lien « Aller au contenu » apparaît en haut à gauche. Appuie sur Entrée puis sur Tab : le focus arrive sur « Crêpes », visible sous l'en-tête.
2. Règle la fenêtre sur 320 × 256 : l'en-tête défile avec la page et ne cache plus le contenu.

---

## À toi de jouer

Les solutions sont dans le fichier [corrigés du chapitre 15](./corriges/15-accessibilite.md) : essaie d'abord sans.

Tu pars du projet de recettes tel qu'il est à la fin de la section 13 : `index.html`, `contact.html` et `css/style.css`, avec le lien d'évitement, le titre de la page de contact corrigé et l'en-tête collant seulement sur grand écran.

### Exercice 1 : un lien qui se perd dans la phrase

*Section(s) associée(s) : [3. Ne pas transmettre une information par la couleur seule](#3-ne-pas-transmettre-une-information-par-la-couleur-seule).*

Dans `contact.html`, on ajoute sous le formulaire une phrase avec un lien vers l'accueil :

```html
<p class="contact-info">Tu peux aussi retrouver les <a href="index.html">recettes</a> sur la page d'accueil.</p>
```

Un collègue a écrit la règle suivante pour le mettre en forme :

```css
.contact-info a {
  color: var(--color-secondary);
  text-decoration: none;
}
```

Une personne qui ne distingue pas les couleurs ne repère plus le lien dans la phrase. On souhaite corriger la règle, sans changer la couleur du lien.

Le code ci-dessus n'est pas figé : tu peux le modifier ou en supprimer des parties pour obtenir le résultat attendu.

Critère : le lien reste de la couleur secondaire du projet (`color`) ; il se distingue du texte qui l'entoure autrement que par sa couleur (`text-decoration` ou `font-weight`) ; son aspect est le même au repos, au survol et à la sélection au clavier.

### Exercice 2 : un bouton difficile à lire

*Section(s) associée(s) : [4. Le contraste](#4-le-contraste).*

Dans `contact.html`, on souhaite donner au bouton « Envoyer » un fond bleu clair. Un collègue a écrit la règle suivante :

```css
button {
  color: #ffffff;
  background-color: #93c5fd;
  border: none;
  padding: 0.5rem 1rem;
}
```

Le texte du bouton est difficile à lire, surtout pour les personnes qui voient mal. On souhaite corriger la règle, sans changer le fond du bouton.

Le code ci-dessus n'est pas figé : tu peux le modifier ou en supprimer des parties pour obtenir le résultat attendu.

Critère : le fond du bouton reste bleu clair (`background-color`) ; la couleur du texte (`color`) atteint le contraste minimal du niveau AA pour un texte de cette taille.

### Exercice 3 : un formulaire sans repère au clavier

*Section(s) associée(s) : [5. Le clavier : tout atteindre, voir où l'on est](#5-le-clavier--tout-atteindre-voir-où-lon-est).*

Dans `contact.html`, un collègue a trouvé le contour des champs et du bouton peu esthétique et a ajouté la règle suivante à la fin de `css/style.css` :

```css
button,
input,
textarea {
  outline: none;
}
```

Une personne qui remplit le formulaire au clavier ne sait plus quel champ est sélectionné. On souhaite corriger la règle, tout en gardant un formulaire sans le contour par défaut du navigateur.

Le code ci-dessus n'est pas figé : tu peux le modifier ou en supprimer des parties pour obtenir le résultat attendu.

Critère : quand on parcourt le formulaire avec la touche Tab, chaque champ et le bouton présentent un contour (`outline`) bien visible, et non celui du navigateur ; ce contour est de la couleur secondaire du projet et reste visible sur le fond de la page ; il apparaît à la sélection au clavier (`:focus-visible`).

### Exercice 4 : un bandeau qui cache le bouton

*Section(s) associée(s) : [6. Le focus : ne pas le masquer, garder un ordre logique](#6-le-focus--ne-pas-le-masquer-garder-un-ordre-logique).*

Dans `contact.html`, on ajoute avant la balise de fin `</body>` un bandeau d'information :

```html
<div class="cookie-banner">Ce site utilise des cookies pour mesurer sa fréquentation.</div>
```

Il est fixé en bas de la fenêtre par la règle suivante, ajoutée à `css/style.css` :

```css
.cookie-banner {
  position: fixed;
  bottom: 0;
  left: 0;
  right: 0;
  padding: 1rem;
  background-color: #1e293b;
  color: #ffffff;
}
```

Affiche la page dans une zone de 740 px de large sur 360 px de haut (mode appareil, chapitre 13), puis appuie sur la touche Tab jusqu'au bouton « Envoyer ». Une personne qui utilise le clavier ne voit plus le bouton qu'elle vient de sélectionner. On souhaite corriger le problème sans déplacer ni modifier le bandeau.

Critère : le bandeau reste fixé en bas, avec les mêmes règles ; dans une zone de 740 px sur 360 px, quand on arrive au bouton avec la touche Tab, il est entièrement visible, au-dessus du bandeau (`scroll-padding-bottom`).

### Exercice 5 : des numéros trop petits

*Section(s) associée(s) : [7. Les cibles cliquables et le contenu au survol](#7-les-cibles-cliquables-et-le-contenu-au-survol).*

Dans `index.html`, on ajoute avant la balise `<footer>` une pagination :

```html
<div class="pagination">
  <a href="index.html">1</a>
  <a href="index.html">2</a>
  <a href="index.html">3</a>
  <a href="index.html">4</a>
  <a href="index.html">5</a>
</div>
```

Elle est mise en forme par les règles suivantes, ajoutées à `css/style.css` :

```css
.pagination {
  display: flex;
}

.pagination a {
  font-size: 0.75rem;
}
```

Les numéros sont petits et collés les uns aux autres : sur un écran tactile, il est facile de toucher le mauvais. On souhaite corriger la règle, sans agrandir le texte ni espacer les liens.

Le code ci-dessus n'est pas figé : tu peux le modifier ou en supprimer des parties pour obtenir le résultat attendu.

Critère : chaque numéro de la pagination mesure au moins 24 px de large et 24 px de haut (`min-width`, `min-height` ou `padding`) ; les numéros restent alignés sur une seule ligne, collés les uns aux autres, avec la même taille de texte (`font-size`).

### Exercice 6 : un lien d'évitement qui n'apparaît jamais

*Section(s) associée(s) : [8. Les liens d'évitement et le titre de page](#8-les-liens-dévitement-et-le-titre-de-page).*

Dans `css/style.css`, un collègue a remplacé les règles du lien d'évitement de la section 13 (`.skip-link` et `.skip-link:focus-visible`) par les suivantes :

```css
.skip-link {
  position: absolute;
  top: 0;
  left: 0;
  z-index: 20;
  padding: 0.5rem 1rem;
  background-color: white;
  display: none;
}

.skip-link:focus-visible {
  display: block;
}
```

Il pense que le lien apparaît dès qu'on appuie sur la touche Tab. Appuie sur Tab depuis le début de la page `contact.html` : il n'apparaît pas. On souhaite corriger les règles, en gardant le lien masqué tant qu'on n'utilise pas le clavier.

Le code ci-dessus n'est pas figé : tu peux le modifier ou en supprimer des parties pour obtenir le résultat attendu.

Critère : à l'ouverture de la page, le lien n'est pas visible ; il fait partie des éléments que la touche Tab atteint, et c'est le premier ; quand il reçoit le focus au clavier (`:focus-visible`), il s'affiche en haut à gauche, avant le lien « Accueil » ; après Entrée puis Tab, le focus est sur le champ « Nom ».

### Exercice 7 : un lien qu'on ne voit pas mais qu'on atteint

*Section(s) associée(s) : [10. Masquer du contenu, et les listes sans puces](#10-masquer-du-contenu-et-les-listes-sans-puces).*

Dans `contact.html`, on ajoute à la fin de `<main>` un panneau d'aide, qui n'est pas encore prêt : personne ne doit le voir ni l'utiliser pour le moment.

```html
<div class="aide">
  <p>Besoin d'aide ?</p>
  <a href="index.html">Consulter les recettes</a>
</div>
```

Un collègue l'a masqué avec la règle suivante, ajoutée à `css/style.css` :

```css
.aide {
  opacity: 0;
  height: 0;
  overflow: hidden;
}
```

Le panneau est bien invisible à l'écran. Pourtant, une personne qui parcourt la page au clavier s'arrête sur un lien qu'elle ne voit pas. On souhaite corriger la règle, sans supprimer le panneau du fichier HTML.

Le code ci-dessus n'est pas figé : tu peux le modifier ou en supprimer des parties pour obtenir le résultat attendu.

Critère : le panneau n'est pas visible et ne prend aucune place dans la page ; avec la touche Tab, on ne s'arrête plus sur le lien qu'il contient (`display` ou `visibility`) ; le panneau reste dans le fichier HTML.

### Exercice 8 : un mini-audit

*Section(s) associée(s) : [9. Le zoom, le reflow et l'espacement du texte](#9-le-zoom-le-reflow-et-lespacement-du-texte) et [11. Le mouvement : durée, flashs et préférences](#11-le-mouvement--durée-flashs-et-préférences).*

Un collègue ajoute dans `contact.html` une annonce d'atelier. Dans `<head>`, la balise `<meta name="viewport">` devient :

```html
<meta name="viewport" content="width=device-width, initial-scale=1, user-scalable=no">
```

À la fin de `<main>`, il ajoute :

```html
<aside class="atelier">
  <span class="nouveau">Nouveau</span>
  <p>Atelier crêpes le samedi à 10 h. Inscription avant jeudi, tablier et ustensiles à apporter.</p>
</aside>
```

Il ajoute enfin ces règles à `css/style.css` :

```css
.atelier {
  width: 20rem;
  height: 7rem;
  overflow: hidden;
}

.nouveau {
  animation: clignote 1s infinite;
}

@keyframes clignote {
  50% {
    opacity: 0.3;
  }
}
```

À l'écran, tout a l'air correct. Fais l'audit de ce code avec la grille de la section 12, puis corrige les défauts que tu trouves, sans retirer l'annonce ni l'étiquette.

Le code ci-dessus n'est pas figé : tu peux le modifier ou en supprimer des parties pour obtenir le résultat attendu.

Critère : le texte de l'annonce reste entièrement visible quand on applique l'espacement du texte de la section 9 (`height`) ; l'étiquette « Nouveau » ne clignote pas indéfiniment, ou ne clignote pas du tout quand le réglage de réduction des animations est activé (`animation`) ; la balise `<meta name="viewport">` n'empêche pas d'agrandir la page.

---

## Erreurs fréquentes

| Symptôme | Cause probable | Vérification |
|---|---|---|
| Un lien du texte ne se repère plus quand on ne voit pas les couleurs | le soulignement est retiré (`text-decoration: none`) et la couleur du lien contraste moins de 3:1 avec le texte autour | rétablis le soulignement, puis contrôle avec l'émulation de déficiences visuelles de Chrome |
| On ne voit plus quel élément est sélectionné au clavier | le contour a été supprimé (`outline: none`) sans règle de remplacement | ajoute une règle `:focus-visible` avec `outline` |
| Au clavier, le focus arrive sur un élément qu'on ne voit pas | l'élément est derrière un contenu fixe (en-tête collant, bandeau), et le navigateur n'a pas de raison de faire défiler | règle `scroll-padding-top` ou `scroll-padding-bottom` sur `html`, au moins égale à la hauteur du contenu fixe |
| Tab s'arrête sur un lien invisible | le contenu est caché avec `opacity: 0`, une hauteur nulle ou une position hors écran : ces techniques le laissent dans l'ordre de Tab | utilise `display: none` ou `visibility: hidden` |
| L'ordre de Tab ne suit pas l'ordre à l'écran | la disposition a été changée en CSS (par exemple avec `grid-template-areas`), alors que le focus suit l'ordre du HTML | réécris le HTML dans l'ordre voulu |
| Le lien d'évitement n'apparaît jamais avec Tab | il est masqué avec `display: none` ou `visibility: hidden`, qui le retirent de l'ordre de Tab | masque-le avec `transform: translateY(-100%)` et affiche-le avec `:focus-visible` |
| Du texte est coupé quand on agrandit l'espacement | la boîte a une hauteur fixe avec `overflow: hidden` | remplace `height` par `min-height` |
| Les petits liens sont difficiles à toucher | leur zone mesure moins de 24 px, et ils sont collés | `min-width`, `min-height` ou `padding` pour atteindre 24 px |
| Lighthouse affiche 100 alors que la page a des défauts | l'outil ne vérifie qu'une partie des critères : une liste de contrôles manuels n'est pas notée | fais aussi les vérifications à la main de la section 12 : Tab, zoom à 200 %, espacement du texte |

---

## Récapitulatif et auto-évaluation

À retenir :

- l'accessibilité vise à rendre une page utilisable par le plus grand nombre ; les WCAG en sont la référence, et le RGAA l'applique en France ;
- une information ne passe pas par la couleur seule : on garde par exemple le soulignement des liens dans un texte ;
- le texte doit contraster au moins 4,5:1 avec son fond (3:1 pour un grand texte), et les composants d'interface au moins 3:1 ;
- tout doit se faire au clavier, avec un indicateur de focus visible, qu'on ne supprime pas sans le remplacer ;
- le focus ne doit pas être entièrement caché par un contenu fixe (`scroll-padding`), et son ordre suit celui du HTML ;
- une cible cliquable mesure au moins 24 px de côté, ou est assez espacée ;
- un lien d'évitement et un titre de page précis aident à se repérer ;
- la page reste utilisable à 200 %, en 320 px de large et avec l'espacement du texte du W3C : on évite les hauteurs fixes ;
- `display: none` et `visibility: hidden` retirent un contenu à l'écran et au clavier ; `.sr-only` le garde pour les lecteurs d'écran ;
- une animation qui démarre seule et dure plus de 5 secondes doit pouvoir être arrêtée, et `prefers-reduced-motion` respecte le réglage de la personne ;
- un outil automatique ne suffit pas : on audite avec les outils et à la main.

Questions pour t'auto-évaluer (réponses dans le fichier de corrigés) :

1. Pourquoi un lien sans soulignement, de couleur différente du texte, pose-t-il un problème ?
2. Quels rapports de contraste le texte ordinaire et les composants d'interface doivent-ils atteindre ?
3. Pourquoi `opacity: 0` ne suffit-il pas pour masquer un lien à tout le monde ?
4. Que fait `scroll-padding-top` sur une page avec un en-tête collant ?
5. Pourquoi un score Lighthouse de 100 ne prouve-t-il pas qu'une page est accessible ?

---

Chapitre suivant : 16, qualité et mise en ligne.
