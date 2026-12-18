# 14. Transitions et animations

Durée estimée : 95 minutes
Prérequis : chapitres 09, 10 et 13

## Objectifs

À la fin de ce chapitre, tu sais :

- expliquer ce qu'apporte une transition par rapport à un changement instantané ;
- adoucir un changement d'état avec `transition` ;
- déplacer, agrandir ou faire pivoter un élément avec `transform` ;
- créer une animation avec `@keyframes` et `animation` ;
- choisir les propriétés à animer ;
- animer un élément en fonction du défilement avec `animation-timeline` ;
- respecter la préférence de mouvement de l'utilisateur avec `prefers-reduced-motion`.

---

## 1. Le point de départ : des changements instantanés

Quand l'apparence d'un élément change, le navigateur applique le nouvel état immédiatement. Un lien qui change de couleur au survol, un bouton qui passe d'un fond à un autre : l'œil voit un saut, pas un changement progressif.

Pour un changement très simple, ce comportement convient. Mais pour montrer qu'un élément réagit, ou pour attirer le regard vers un contenu qui apparaît, un passage progressif est souvent plus lisible : on suit ce qui se passe au lieu de le découvrir une fois fini. Les **transitions** et les **animations** servent à cela.

Dans le projet de recettes, on souhaite que les liens du menu changent de couleur quand on les survole. Pour cela, on pourra déclarer ainsi :

```css
nav a:hover {
  color: var(--color-secondary);
}
```

- `nav a:hover` : cible les liens du menu quand le pointeur de la souris les survole (pseudo-classe `:hover`, chapitre 10) ;
- `color: var(--color-secondary);` : la couleur du lien devient la couleur secondaire, la variable définie dans `:root` (chapitre 07).

Tu obtiens des liens du menu qui passent du bleu au brun quand tu les survoles. Le changement est instantané, dans les deux sens : la couleur change dès que le pointeur arrive sur le lien, et revient dès qu'il le quitte.

**Essaie :** à l'aide de ta souris, survole puis quitte plusieurs fois un lien du menu, en regardant la couleur. Le passage d'une couleur à l'autre ne se voit pas : il n'y a aucune étape intermédiaire. C'est le comportement par défaut. Garde cette règle : tu l'adoucis dans la section suivante.

Ce chapitre apprend à contrôler ces changements :

- Une **transition** adoucit le passage d'un état à un autre, par exemple la couleur d'un lien au repos puis au survol. Elle démarre quand l'élément change d'état : survol, focus, etc.
- Une **animation** peut démarrer sans qu'aucun changement n'ait lieu, par exemple dès le chargement de la page, et décrire plusieurs étapes : c'est le cas d'un titre qui s'allume lentement.

Tu les utilises pour guider le regard, pas pour décorer : un mouvement inutile gêne, et certaines personnes y sont sensibles (section 6).

### Prépare ton projet

Compare ton projet `recipes/` avec l'[état du projet à la fin du chapitre 13](./corriges/13-responsive.md#état-du-projet-à-la-fin-du-chapitre) : il doit contenir au moins tout ce que contient cet état. Les règles ajoutées par les exercices du chapitre 13 peuvent rester : elles ne gênent pas ce chapitre. S'il manque quelque chose, repars de cet état. Tu modifies `css/style.css` et, pour le néon, la règle du `h1`.

Référence : [`transition`](https://developer.mozilla.org/fr/docs/Web/CSS/transition) (MDN).

---

## 2. `transition` : adoucir un changement

Quand la valeur d'une propriété change, par exemple la couleur d'un lien au survol, le navigateur applique la nouvelle valeur immédiatement. Pour que ce passage se fasse progressivement, on utilise la propriété `transition`.

Dans la section 1, les liens du menu changent de couleur d'un coup : on souhaite que ce changement dure un court instant. Pour cela, on utilise `transition` ainsi :

```css
sélecteur {
  transition: propriété durée courbe délai;
}
```

- `propriété` : la propriété ciblée dont le changement est adouci, par exemple `color`. Avec `all`, qui est la valeur par défaut, toutes les propriétés qui peuvent être animées sont concernées ;
- `durée` : le temps que dure le passage d'une valeur à l'autre, en secondes (`0.3s`) ou en millisecondes (`300ms`). Par défaut, `0s` : sans durée, on ne voit aucune transition ;
- `courbe` : la courbe d'accélération, qui décrit comment la vitesse évolue entre le début et la fin de la transition (voir ci-dessous). Facultative ;
- `délai` : le temps d'attente avant que la transition démarre. Facultatif. Par défaut `0s`, ce qui équivaut à lancer la transition directement, sans délai. La première valeur de temps est la durée, la deuxième est le délai.

Pendant sa durée, une transition n'avance pas forcément à vitesse constante. La **courbe d'accélération** (*timing function*) décrit cette vitesse : un changement peut démarrer doucement puis accélérer, ou démarrer vite puis ralentir vers la fin. Par exemple, pour un objet qui se déplace d'un point à un autre en 3 secondes, il peut avancer régulièrement, ou partir lentement et finir vite. À durée égale, seule la façon d'arriver change.

Valeurs possibles de la courbe :

- `linear` : la vitesse est constante. Le mouvement paraît mécanique : on l'évite en général pour l'interface ;
- `ease` : la transition démarre vite, puis ralentit jusqu'à la fin (valeur par défaut) ;
- `ease-in` : la transition commence doucement, puis la vitesse augmente jusqu'à la fin. Ce départ lent peut donner une impression de lenteur ; on le réserve aux animations courtes, par exemple à un élément qui quitte l'écran ;
- `ease-out` : la transition commence rapidement, puis ralentit jusqu'à la fin. Le départ rapide donne une impression de réactivité, et la fin douce paraît naturelle : c'est la courbe le plus souvent conseillée pour les éléments d'interface ;
- `ease-in-out` : la transition commence lentement, accélère, puis ralentit avant la fin. L'effet est marqué, mais le départ lent devient vite pesant : on l'utilise avec parcimonie, sur des animations courtes (environ 300 à 500 ms).

Ces conseils d'usage viennent de recommandations de conception d'interface, pas du CSS lui-même : le CSS accepte toutes ces valeurs.

> **[ILLUSTRATION ch14-1]** Graphique des courbes d'accélération : le temps (de 0 % à 100 % de la durée) en abscisse, l'avancement du changement (de 0 % à 100 %) en ordonnée, avec une courbe par valeur (`linear`, `ease`, `ease-in`, `ease-out`, `ease-in-out`), une couleur distincte par courbe et une légende. Texte alternatif : « Graphique de cinq courbes d'accélération : `linear` est une droite, `ease-in` démarre lentement, `ease-out` démarre vite, `ease` démarre vite puis ralentit, `ease-in-out` démarre et finit lentement. »

Si on souhaite que la couleur des liens du menu change en trois dixièmes de seconde, on pourra déclarer ainsi, dans la règle `nav a` existante :

```css
nav a {
  transition: color 0.3s;
}
```

- `color` : seule la couleur est animée ;
- `0.3s` : le passage dure 0,3 seconde.

On écrit `transition` dans la règle de l'état de départ (`nav a`), pas dans `nav a:hover`. La règle de départ s'applique au repos comme au survol : la transition a donc lieu quand le pointeur arrive, et aussi quand il repart.

Tu obtiens des liens qui passent progressivement du bleu au brun au survol, puis reviennent progressivement au bleu.

Une transition démarre dès que la valeur de la propriété change. Au survol, comme ici, mais aussi au focus, ou quand la classe d'un élément change.

**Essaie :**

- remplace `0.3s` par `2s`, recharge la page, puis survole un lien : le changement dure 2 secondes. Remets `0.3s` ;
- ajoute un délai, `transition: color 0.3s ease 1s;` : la couleur ne commence à changer qu'une seconde après l'arrivée du pointeur. Remets `transition: color 0.3s;` ;
- passe la durée à `3s`, puis écris `linear` (`transition: color 3s linear;`), survole un lien et observe la couleur après une seconde ; remplace ensuite `linear` par `ease-in` et recommence : le changement démarre plus lentement. Remets `transition: color 0.3s;` ;
- déplace la déclaration `transition: color 0.3s;` de `nav a` vers `nav a:hover` : la couleur change progressivement quand le pointeur arrive, mais revient d'un coup quand il repart. Remets-la dans `nav a`.

Pour adoucir plusieurs propriétés, on sépare les transitions par une virgule : `transition: color 0.3s, background-color 0.3s;`. Sauf indication contraire, toutes les propriétés CSS peuvent être animées. Le type d'animation de chaque propriété figure dans le tableau « Définition formelle » de sa page MDN ; la page [Animation des propriétés](https://developer.mozilla.org/fr/docs/Web/CSS/Guides/Animations/Animatable_properties) explique comment chaque type est calculé.

Références : [`transition`](https://developer.mozilla.org/fr/docs/Web/CSS/transition) et [`transition-timing-function`](https://developer.mozilla.org/fr/docs/Web/CSS/transition-timing-function) (MDN) ; [The Basics of easing](https://web.dev/articles/the-basics-of-easing) (web.dev, en anglais).

---

## 3. `transform` : déplacer, agrandir, faire pivoter, incliner

Pour qu'un élément se soulève, grossisse ou pivote, par exemple une recette de la galerie qui réagit au survol, on utilise la propriété `transform`. Elle modifie l'apparence de l'élément sans changer la place qu'il occupe dans la page : les éléments voisins ne bougent pas.

```css
sélecteur {
  transform: fonction(valeur);
}
```

- `fonction(valeur)` : la transformation à appliquer. On peut en écrire plusieurs, séparées par des espaces : elles s'appliquent de gauche à droite.

Fonctions de transformation courantes :

- `translate(x, y)` : déplace l'élément de `x` horizontalement et de `y` verticalement, en pixels ou en pourcentage de sa propre taille. Une valeur verticale négative déplace vers le haut ;
- `translateX(x)` et `translateY(y)` : déplacent l'élément sur un seul axe. `translateY(-8px)` équivaut à `translate(0, -8px)` ;
- `scale(n)` : change la taille. `1` est la taille normale, `1.05` est 5 % plus grand, `0.9` est plus petit ;
- `rotate(angle)` : fait pivoter l'élément, avec un angle en degrés (`10deg`) ou en tours (`0.5turn`) ;
- `skewX(ax)` et `skewY(ay)` : inclinent l'élément sur un seul axe. `skewX(10deg)` fait glisser le haut vers la gauche et le bas vers la droite, `skewY(10deg)` fait descendre le côté droit par rapport au côté gauche. Un angle négatif incline dans l'autre sens ;
- `skew(ax, ay)` : combine les deux inclinaisons. `skew(10deg)` équivaut à `skewX(10deg)`. `ay` est facultatif et vaut `0` par défaut. Des angles faibles (de 5 à 10 degrés) donnent une inclinaison légère ; à 45 degrés, elle est très marquée. L'inclinaison s'applique aussi au texte, ce qui peut le rendre moins lisible.

Valeur par défaut : `none`, aucune transformation.

Si on souhaite que les articles de la galerie se soulèvent de 8 pixels au survol, on pourra déclarer ainsi :

```css
.gallery article {
  transition: transform 0.3s;
}

.gallery article:hover {
  transform: translateY(-8px);
}
```

- `.gallery article` : la transition (section 2) est écrite dans l'état de départ, pour fonctionner à l'aller et au retour ;
- `.gallery article:hover` : au survol, l'article monte de 8 pixels.

Tu obtiens un article qui se soulève en douceur au survol et redescend quand le pointeur le quitte, sans que le tableau « Temps de préparation » ni l'article voisin bougent.

**Essaie :**

- remplace `-8px` par `-20px` : le soulèvement est plus marqué. Remets `-8px` ;
- ajoute une seconde fonction, `transform: translateY(-8px) scale(1.05);` : l'article grossit en même temps, à partir de son centre. Remets `translateY(-8px)` ;
- remplace la transformation par `rotate(2deg)` : l'article pivote légèrement. Remets `translateY(-8px)` ;
- remplace la transformation par `skewX(10deg)`, puis `skewY(10deg)`, puis `skew(10deg, 5deg)` : observe les côtés de l'article qui penchent. Essaie ensuite `skew(-10deg)`. Remets `translateY(-8px)` ;
- ajoute `.note strong { transform: rotate(20deg); }` : rien ne bouge, car `strong` est un élément en ligne (*inline*), qui ne peut pas être transformé. Ajoute `display: inline-block;` dans la règle : le texte pivote. Supprime ensuite la règle.

Référence : [`transform`](https://developer.mozilla.org/fr/docs/Web/CSS/transform) (MDN).

---

## 4. `@keyframes` et `animation` : décrire des étapes

Une transition se déclenche quand la valeur d'une propriété d'un élément change, par exemple la couleur d'un lien qui change au survol (section 2). Elle va d'une valeur de départ à une valeur d'arrivée, et elle ne peut pas démarrer sans ce changement.

Une animation ne dépend d'aucun changement : elle démarre d'elle-même, par exemple dès que la page s'affiche, et elle peut passer par autant d'étapes qu'on le décrit. Dans le projet de recettes, on souhaite que le titre s'allume lentement, comme une enseigne au néon, à chaque affichage de la page : ni survol ni clic ne le déclenche, et il passe d'un état éteint à un état allumé.

Une animation se prépare en deux temps : on décrit les étapes avec la règle `@keyframes`, puis on l'applique à un élément avec la propriété `animation`.

```css
sélecteur {
  animation: durée courbe délai répétitions sens remplissage nom;
}

@keyframes nom {
  from {
    propriété: valeur;
  }

  to {
    propriété: valeur;
  }
}
```

- `durée` : la durée d'un cycle, en secondes (`3s`) ou en millisecondes (`300ms`). L'unité est obligatoire. Par défaut `0s` : on ne voit pas d'animation (propriété `animation-duration`) ;
- `courbe` : la courbe d'accélération, avec les mêmes valeurs que pour `transition` (section 2). Par défaut `ease` (propriété `animation-timing-function`) ;
- `délai` : le temps d'attente avant le démarrage. Par défaut `0s` : l'animation démarre dès qu'elle est appliquée. La première valeur de temps est la durée, la seconde est le délai (propriété `animation-delay`) ;
- `répétitions` : le nombre de fois où le cycle est joué. `1` par défaut ; `infinite` répète sans fin (propriété `animation-iteration-count`) ;
- `sens` : le sens de lecture. `normal` par défaut ; `reverse` joue les étapes à l'envers ; `alternate` joue un cycle dans le sens normal, le suivant à l'envers, et ainsi de suite ; `alternate-reverse` fait l'inverse, en commençant à l'envers (propriété `animation-direction`) ;
- `remplissage` : ce que l'élément devient avant et après l'animation. `none` par défaut : aucun style de l'animation n'est appliqué avant ni après. `forwards` : l'élément garde les valeurs de la dernière étape après la fin. `backwards` : l'élément prend les valeurs de la première étape pendant le délai. `both` : les deux à la fois (propriété `animation-fill-mode`) ;
- `nom` : le nom de la règle `@keyframes` à utiliser (propriété `animation-name`) ;
- `@keyframes nom` : la description des étapes. Le nom est choisi librement ;
- `from` : l'étape de départ, équivalente à `0%` ;
- `to` : l'étape d'arrivée, équivalente à `100%` ;
- `propriété: valeur` : les valeurs que l'élément prend à cette étape.

Si l'étape `from` ou `to` est absente, le navigateur utilise les styles que l'élément a par ailleurs. On peut aussi ajouter des étapes intermédiaires avec des pourcentages, par exemple `50% { … }`.

Les valeurs de `animation` peuvent s'écrire dans n'importe quel ordre, avec deux contraintes : la première valeur de temps est toujours la durée et la seconde le délai, et MDN conseille d'écrire le nom en dernier, pour qu'il ne soit pas confondu avec un autre mot-clé. L'ordre du bloc ci-dessus est celui des exemples de MDN. On peut en adopter un autre, mais il faut garder le même dans tout le projet : c'est ce qui permet de relire et de maintenir le code. Toutes les valeurs sont facultatives, sauf le nom, et la durée si on veut voir l'animation.

Une dernière propriété, `animation-play-state`, met l'animation en pause (`paused`) ou la remet en marche (`running`, valeur par défaut). Une animation reprise repart là où elle s'était arrêtée, pas depuis le début. On l'écrit plutôt dans une règle séparée, par exemple au survol.

Si on souhaite que le titre passe, en trois secondes, d'un gris sans halo au bleu avec un halo lumineux, on pourra déclarer ainsi, en remplaçant le `text-shadow` actuel de la règle `h1` :

```css
h1 {
  text-align: center;
  letter-spacing: 0.1em;
  text-shadow: 0 0 4px var(--color-primary), 0 0 12px var(--color-primary);
  animation: 3s ease-out allumage;
}

@keyframes allumage {
  from {
    color: #94a3b8;
    text-shadow: none;
  }
}
```

- `text-shadow` : deux halos bleus superposés, sans décalage, de 4 px et de 12 px de flou. C'est l'état « allumé » du titre ;
- `animation: 3s ease-out allumage;` : l'animation `allumage` dure 3 secondes, avec la courbe `ease-out` ;
- `@keyframes allumage` : l'étape de départ est un titre gris, sans halo ;
- il n'y a pas d'étape `to` : l'étape finale reprend les styles de la règle `h1`, c'est-à-dire le bleu et le halo.

Tu obtiens, à chaque chargement de la page, un titre qui démarre gris et sans halo, puis passe progressivement au bleu avec son halo en trois secondes. Une fois l'animation terminée, le titre reprend les styles de la règle `h1`. Comme ils correspondent à l'état allumé, il reste allumé.

**Essaie :**

- remplace `3s` par `8s`, recharge la page : le titre s'allume très lentement. Remets `3s` ;
- remplace `ease-out` par `linear`, puis par `ease-in`, en rechargeant à chaque fois : observe le début de l'allumage. Remets `ease-out` ;
- ajoute `infinite` (`animation: 3s ease-out infinite allumage;`) : le titre s'éteint d'un coup à la fin de chaque cycle, puis se rallume. Ajoute ensuite `alternate` : il s'éteint maintenant progressivement, puis se rallume. Supprime les deux ;
- ajoute un délai de 2 secondes (`animation: 3s ease-out 2s allumage;`) : le titre est allumé pendant 2 secondes, puis s'éteint d'un coup et s'allume. Pendant le délai, c'est la règle `h1` qui s'applique. Ajoute `backwards` (`animation: 3s ease-out 2s backwards allumage;`) : le titre reste éteint pendant le délai. Remets `animation: 3s ease-out allumage;` ;
- ajoute `h1:hover { animation-play-state: paused; }`, recharge, puis place le pointeur sur le titre pendant l'allumage : il se fige. Quand tu le quittes, il repart là où il s'était arrêté. Supprime la règle.

Références : [`@keyframes`](https://developer.mozilla.org/fr/docs/Web/CSS/@keyframes) et [`animation`](https://developer.mozilla.org/fr/docs/Web/CSS/animation) (MDN).

---

## 5. Choisir les propriétés à animer

Pendant une animation, le navigateur affiche de nombreuses images par seconde. Pour chacune, il peut devoir refaire tout ou partie de trois étapes, qui s'enchaînent dans cet ordre :

- la **mise en page** (*layout*) : calculer la taille et la position de chaque élément ;
- la **peinture** (*paint*) : dessiner le texte, les couleurs, les images, les bordures et les ombres ;
- la **composition** (*composite*) : assembler les éléments dessinés, dans le bon ordre, pour l'affichage final.

Ces étapes coûtent du temps de calcul. Sur un écran à 60 Hz, le navigateur dispose d'environ 16 millisecondes pour produire chaque image, et comme il a lui-même du travail à faire, il en reste moins pour le reste (web.dev parle d'environ 10 millisecondes). Si le travail dépasse ce budget, des images sont perdues : l'animation saccade (on parle de *jank*, en anglais). Or la mise en page peut obliger à recalculer la position d'une grande partie de la page, et la peinture oblige à redessiner des pixels : plus une animation déclenche d'étapes à chaque image, plus elle risque de dépasser ce budget.

Toutes les propriétés n'obligent pas à refaire les mêmes étapes :

- `width`, `height`, `margin`, `top`, `left` : elles changent la taille ou la place d'un élément, donc la mise en page, puis la peinture, puis la composition. Les éléments voisins sont recalculés eux aussi ;
- `color`, `box-shadow`, `background-image` : elles ne changent pas la mise en page, mais obligent à redessiner l'élément (peinture, puis composition) ;
- `transform` et `opacity` : elles permettent de rester à l'étape de composition.

> **[ILLUSTRATION ch14-2]** Schéma en trois cases reliées par des flèches : « Mise en page », « Peinture », « Composition ». Sous le schéma, trois lignes : `width`, `height`, `margin` concernent les trois cases ; `color`, `box-shadow` concernent « Peinture » et « Composition » ; `transform`, `opacity` concernent « Composition » seulement. Texte alternatif : « Schéma des trois étapes d'affichage d'une page : mise en page, peinture, composition. Les propriétés de taille et de position passent par les trois étapes, les propriétés de couleur et d'ombre par les deux dernières, `transform` et `opacity` par la dernière seulement. »

C'est pourquoi on privilégie `transform` pour déplacer, agrandir ou faire pivoter un élément, plutôt que `margin`, `top` ou `width`, et `opacity` pour l'estomper ou le faire apparaître. Ce n'est pas une interdiction : web.dev conseille d'éviter ce qui déclenche la mise en page ou la peinture, sauf si c'est vraiment nécessaire. Le titre de la section 4 anime `color` et `text-shadow`, qui demandent de la peinture : pour un seul titre, c'est un compromis raisonnable.

Dans la section 3, les articles de la galerie se soulèvent avec `transform`. Si on souhaite comparer, on peut remplacer cette propriété par `margin-top`, qui produit le même mouvement visible, mais pas le même travail pour le navigateur.

**Essaie :**

- dans la règle `.gallery article`, remplace `transition: transform 0.3s;` par `transition: margin-top 0.3s;`, et dans `.gallery article:hover`, remplace `transform: translateY(-8px);` par `margin-top: -8px;` : l'article monte, mais le tableau « Temps de préparation » monte aussi, parce que la mise en page est recalculée. Remets `transform` ;
- remplace la déclaration par `opacity: 0.6;` (et `transition: opacity 0.3s;`) : l'article s'estompe, sans que rien ne bouge. Remets `transform`.

Les animations ne sont qu'une partie de la performance d'un site : le chapitre 16 y revient.

Références : [How to create high-performance CSS animations](https://web.dev/articles/animations-guide) et [Rendering performance](https://web.dev/articles/rendering-performance) (web.dev, en anglais) ; [`animation`](https://developer.mozilla.org/fr/docs/Web/CSS/animation) (MDN), qui recommande d'éviter les propriétés du modèle de boîte et de préférer `transform`.

---

## 6. Respecter les préférences de mouvement : `prefers-reduced-motion`

Certaines personnes sont gênées par les mouvements à l'écran : un déplacement ou un agrandissement d'un grand élément peut leur donner un malaise. Les systèmes proposent un réglage pour demander moins d'animations. Le navigateur transmet ce réglage au CSS, ce qui permet d'adapter la page pour ces personnes. On utilise pour cela la caractéristique `prefers-reduced-motion`, dans une règle `@media` comme celles du chapitre 13.

```css
@media (prefers-reduced-motion: reduce) {
  sélecteur {
    propriété: valeur;
  }
}
```

- `prefers-reduced-motion` : indique si la personne a activé, sur son appareil, le réglage qui demande de réduire les mouvements non essentiels ;
- `reduce` : le réglage est activé. Les règles de l'accolade s'appliquent alors. `@media (prefers-reduced-motion)` sans valeur équivaut à `reduce` ;
- `no-preference` : aucune préférence n'a été exprimée.

Si on souhaite que le titre soit directement allumé, sans animation, pour ces personnes, on pourra déclarer ainsi, après la règle `h1` :

```css
@media (prefers-reduced-motion: reduce) {
  h1 {
    animation: none;
  }
}
```

- `animation: none` : supprime l'animation `allumage`. Le titre prend alors les styles de la règle `h1`, c'est-à-dire le bleu et le halo, dès l'affichage de la page.

Comme au chapitre 13, place cette règle après la règle `h1` : à spécificité égale, la dernière règle l'emporte (chapitre 10).

Tu obtiens un titre qui s'allume en trois secondes pour la plupart des visiteurs, et qui s'affiche directement allumé pour ceux qui ont demandé moins de mouvement.

Supprimer n'est pas la seule option : on peut aussi remplacer un mouvement par un effet plus doux, par exemple un fondu. MDN en donne un exemple.

On peut aussi raisonner à l'envers : écrire l'animation seulement pour les personnes qui n'ont exprimé aucune préférence. On retire alors la déclaration `animation` de la règle `h1`, et on l'écrit dans une règle `@media` avec la valeur `no-preference` :

```css
@media (prefers-reduced-motion: no-preference) {
  h1 {
    animation: 3s ease-out allumage;
  }
}
```

Le titre n'a plus d'animation par défaut : elle ne s'applique que si le réglage de réduction n'est pas activé. Le résultat est le même ; seule la logique change.

Pour tester sans changer les réglages du système :

- **Chrome et Edge :** dans les outils de développement, ouvre le menu de commandes (`Ctrl+Maj+P`), tape `reduced`, choisis « Emulate CSS prefers-reduced-motion », puis recharge la page ;
- **Firefox :** dans `about:config`, ajoute une préférence numérique nommée `ui.prefersReducedMotion` et donne-lui la valeur `1` pour demander la réduction, `0` pour revenir aux animations complètes. Le changement est immédiat ;
- **Système :** le réglage se trouve dans les paramètres d'accessibilité de chaque système (la page MDN de `prefers-reduced-motion` les liste).

**Essaie :**

- active le réglage avec l'une des méthodes ci-dessus, puis recharge la page : le titre s'affiche directement allumé. Désactive-le ;
- dans la règle `@media`, ajoute `.gallery article:hover { transform: none; }`, active le réglage, puis survole un article : il ne se soulève plus. Supprime la règle.

**Ce que cela ne garantit pas.** `prefers-reduced-motion` ne couvre que les personnes qui ont activé le réglage : il ne remplace pas les autres bonnes pratiques d'accessibilité. Deux critères d'accessibilité (WCAG) concernent le mouvement :

- le critère 2.2.2 (niveau A) concerne un contenu en mouvement qui démarre seul, dure plus de cinq secondes et est présenté avec d'autres contenus : il faut alors un moyen de le mettre en pause, de l'arrêter ou de le masquer. Le titre de la section 4 dure 3 secondes : il n'est pas concerné. Une animation `infinite` le serait ;
- le critère 2.3.3 (niveau AAA) concerne les animations déclenchées par une interaction, comme le soulèvement au survol : elles doivent pouvoir être désactivées. W3C cite une technique qui utilise `prefers-reduced-motion`.

Références : [`prefers-reduced-motion`](https://developer.mozilla.org/fr/docs/Web/CSS/@media/prefers-reduced-motion) (MDN) ; [Pause, Stop, Hide](https://www.w3.org/WAI/WCAG22/Understanding/pause-stop-hide.html) et [Animation from Interactions](https://www.w3.org/WAI/WCAG22/Understanding/animation-from-interactions.html) (W3C, en anglais).

---

## 7. Animer en fonction du défilement : `animation-timeline`

Jusqu'ici, une animation avance avec le temps : on règle sa durée en secondes. On peut aussi la faire avancer avec le défilement de la page. Par exemple, une barre en haut de la page se remplit à mesure qu'on lit, ou une section apparaît en fondu quand elle entre dans la fenêtre. Si on remonte dans la page, l'animation recule.

Pour cela, on utilise la propriété `animation-timeline` (« chronologie de l'animation », en anglais). On la déclare ainsi :

```css
sélecteur {
  animation: nom courbe;
  animation-timeline: valeur;
}
```

- `animation: nom courbe;` : l'animation de la section 4, sans durée en secondes ;
- `animation-timeline: valeur;` : ce qui fait avancer l'animation.

Valeurs possibles de la propriété :

- `auto` : l'animation avance avec le temps. C'est la valeur par défaut ;
- `none` : l'animation n'est associée à aucune chronologie et ne s'exécute pas ;
- `scroll()` : l'animation avance avec la position de défilement de la page ;
- `view()` : l'animation avance avec la position de l'élément dans la fenêtre.

Deux règles à retenir. La durée doit valoir `auto` : une durée en secondes n'a pas de sens ici. C'est la valeur par défaut dans `animation`, donc on peut l'omettre. Et `animation-timeline` s'écrit après `animation` : sinon, `animation` la réinitialise.

### Prévoir les navigateurs qui ne la gèrent pas : `@supports`

`animation-timeline` est récente : MDN la classe « Baseline 2026, nouvellement disponible » depuis octobre 2026. Elle peut donc ne pas fonctionner sur des appareils ou des navigateurs plus anciens. Quand un navigateur ne reconnaît pas une déclaration, il l'ignore, et le reste de la règle s'applique quand même. Ici, ce serait gênant : sans `animation-timeline`, l'animation ne suivrait plus le défilement, et la barre de progression de l'exemple suivant resterait affichée, pleine, en haut de chaque page.

Pour appliquer des règles seulement si le navigateur gère une fonctionnalité, on utilise la règle `@supports` (« supporte », en anglais). On l'écrit ainsi :

```css
@supports (propriété: valeur) {
  sélecteur {
    propriété: valeur;
  }
}
```

- `(propriété: valeur)` : la condition. Le navigateur vérifie s'il comprend cette déclaration ;
- les règles dans l'accolade : elles ne s'appliquent que si la condition est vraie. Sinon, le navigateur les ignore.

On peut combiner plusieurs conditions : `and` (les deux conditions doivent être vraies), `or` (au moins une doit l'être) et `not` (la condition doit être fausse). `@supports` fonctionne sur tous les navigateurs depuis septembre 2015.

Dans les exemples suivants, on écrira donc `@supports (animation-timeline: scroll())` : les règles à l'intérieur ne s'appliquent que si le navigateur gère `animation-timeline`. Sinon, la page reste telle qu'au début du chapitre, sans barre et sans apparition.

### Une barre de progression avec `scroll()`

Si on souhaite une barre en haut de la page qui se remplit pendant le défilement, on pourra déclarer ainsi :

```css
@supports (animation-timeline: scroll()) {
  body::before {
    content: "";
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 4px;
    background-color: var(--color-primary);
    transform-origin: left;
    animation: progression linear;
    animation-timeline: scroll();
  }
}

@keyframes progression {
  from { transform: scaleX(0); }
  to { transform: scaleX(1); }
}
```

- `@supports (animation-timeline: scroll())` : les règles à l'intérieur ne s'appliquent que si le navigateur gère cette propriété ;
- `body::before` avec `content: ""` : un pseudo-élément (chapitre 10) crée la barre sans modifier le HTML ;
- `position: fixed`, `top: 0`, `left: 0`, `width: 100%` et `height: 4px` : la barre est fixée en haut de la fenêtre, sur toute sa largeur (chapitre 09) ;
- `transform-origin: left` : la barre grandit depuis son bord gauche. Par défaut, l'origine d'une transformation est le centre de l'élément ;
- `scaleX(n)` : comme `scale(n)`, mais seulement horizontalement. `scaleX(0)` donne une barre de largeur nulle, `scaleX(1)` sa largeur normale ;
- `animation: progression linear;` : pas de durée, et une courbe `linear`, pour que la barre suive exactement le défilement ;
- `animation-timeline: scroll();` : l'animation avance avec le défilement de la page.

Tu obtiens une barre bleue qui se remplit de gauche à droite pendant le défilement.

### Faire apparaître un élément avec `view()`

Si on souhaite que la section « Temps de préparation » apparaisse en fondu en entrant dans la fenêtre, on pourra ajouter, dans le même `@supports` que la barre :

```css
#temps {
  animation: apparition linear both;
  animation-timeline: view();
  animation-range: entry;
}
```

et, en dehors du `@supports` :

```css
@keyframes apparition {
  from { opacity: 0; }
  to { opacity: 1; }
}
```

- `animation: apparition linear both;` : le mode de remplissage `both` garde la section à l'état `from` avant l'animation et à l'état `to` après. Sans lui, la section est visible avant d'entrer dans la fenêtre ;
- `animation-timeline: view();` : l'animation avance avec la position de la section dans la fenêtre ;
- `animation-range: entry;` : l'animation couvre le moment où la section entre dans la fenêtre, du premier pixel visible jusqu'à ce qu'elle soit entièrement entrée. Par défaut, elle couvre aussi la sortie.

Tu obtiens une section qui apparaît progressivement quand tu fais défiler la page vers elle.

**Essaie :**

- fais défiler lentement la page : la barre se remplit, et la section apparaît. Remonte : tout recule ;
- retire `both` de la règle `#temps` : la section est visible avant d'entrer dans la fenêtre, puis passe à transparente. Remets `both` ;
- remplace `#temps` par `.gallery article` : la première recette, déjà visible à l'ouverture de la page, démarre partiellement transparente, car elle n'est pas encore entièrement entrée. Remets `#temps` ;
- remplace `animation-range: entry;` par `animation-range: cover;` : l'animation couvre alors l'entrée et la sortie, et la section redevient transparente quand elle sort par le haut. Remets `entry`.

Ces animations ne démarrent pas seules, mais la section 6 reste valable : on peut les désactiver pour les personnes qui ont demandé moins de mouvement. Dans le projet, on ajoute, après la règle `#temps` (chapitre 10) :

```css
@media (prefers-reduced-motion: reduce) {
  #temps {
    animation: none;
  }
}
```

Références : [`animation-timeline`](https://developer.mozilla.org/fr/docs/Web/CSS/animation-timeline) et [`@supports`](https://developer.mozilla.org/fr/docs/Web/CSS/@supports) (MDN) ; [Animate elements on scroll with scroll-driven animations](https://developer.chrome.com/docs/css-ui/scroll-driven-animations) (Chrome for Developers, en anglais).

---

## Pour aller plus loin : s'inspirer avec Animista

Pour trouver des idées d'animations et voir comment elles s'écrivent, le site [Animista](https://animista.net/) propose des animations prêtes à l'emploi. On en choisit une et on règle les paramètres de la section 4 : durée, courbe, délai, nombre de répétitions, sens et mode de remplissage. Le site affiche les `@keyframes` correspondants, qu'on peut copier dans son fichier CSS. Le code est libre d'usage, personnel ou commercial.

Quelques précautions quand tu copies une animation :

- relis les `@keyframes` et l'`animation` copiés : ils reprennent le vocabulaire de ce chapitre, c'est l'occasion de les lire et de les modifier ;
- ajoute toi-même une règle `prefers-reduced-motion` (section 6) : le site n'en propose pas ;
- vérifie la compatibilité des propriétés animées (section 5) et teste dans ton navigateur.

---

## À toi de jouer

Les solutions sont dans le fichier [corrigés du chapitre 14](./corriges/14-transitions-et-animations.md) : essaie d'abord sans.

Tu pars du projet de recettes tel qu'il est à la fin de la section 7 : `index.html`, `contact.html` et `css/style.css`, avec les liens du menu qui changent de couleur progressivement, les articles qui se soulèvent au survol, le titre qui s'allume, la barre de progression et la section qui apparaît.

### Exercice 1 : un bouton qui change d'aspect

*Section(s) associée(s) : [2. `transition` : adoucir un changement](#2-transition--adoucir-un-changement).*

Dans `contact.html`, le bouton « Envoyer » a l'aspect par défaut du navigateur. On souhaite lui donner un fond bleu et un texte clair, puis qu'il change de couleur de fond quand on le survole ou qu'on le sélectionne au clavier, avec un changement qui prenne un court instant plutôt que d'être immédiat.

Utilise les variables de couleur du projet (chapitre 07). Pour sélectionner le bouton au clavier, appuie sur la touche Tab jusqu'à l'atteindre.

Critère : le bouton a un fond bleu (`background-color`) et un texte clair ; son fond prend la couleur secondaire au survol et à la sélection au clavier ; le passage d'une couleur à l'autre n'est pas instantané, dans les deux sens ; le texte reste lisible dans les deux états.

### Exercice 2 : des étapes qui apparaissent à tour de rôle

*Section(s) associée(s) : [4. `@keyframes` et `animation` : décrire des étapes](#4-keyframes-et-animation--décrire-des-étapes).*

Dans `index.html`, la préparation des crêpes est une liste numérotée de quatre étapes. À l'ouverture de la page, on souhaite que ces étapes apparaissent progressivement, l'une après l'autre, dans l'ordre de la liste, avec le même intervalle entre deux étapes. Une étape qui attend son tour ne doit pas être visible.

Critère : chaque étape de la liste numérotée passe de transparente à visible (`opacity`) en une fraction de seconde ; la première démarre tout de suite, et chacune des suivantes démarre un peu après la précédente (`animation-delay`) ; avant son tour, une étape n'est pas visible ; une fois l'animation terminée, les quatre étapes sont visibles.

### Exercice 3 : un indicateur de chargement

*Section(s) associée(s) : [3. `transform` : déplacer, agrandir, faire pivoter, incliner](#3-transform--déplacer-agrandir-faire-pivoter-incliner) et [4. `@keyframes` et `animation` : décrire des étapes](#4-keyframes-et-animation--décrire-des-étapes).*

Dans `contact.html`, on souhaite afficher un indicateur d'envoi en cours : un cercle d'environ 40 pixels de côté, dont le contour est gris clair sauf sur une portion en bleu (la couleur principale du projet). Ce cercle tourne sur lui-même sans s'arrêter, à vitesse constante, à raison d'un tour par seconde.

Ajoute `<div class="loader"></div>` juste sous le titre `Contact`. Un tel indicateur sert à patienter pendant un véritable envoi, ce que ce cours ne couvre pas (cela demande du JavaScript) : ici, on se contente de le voir tourner.

Critère : l'élément est un cercle (`border-radius`) de 40 pixels de côté, dont le contour est gris clair sur trois côtés et bleu sur le quatrième (`border`) ; il tourne sur lui-même (`transform`), fait un tour complet par seconde, sans jamais s'arrêter, et sa vitesse reste la même pendant tout le tour (`animation`).

### Exercice 4 : un indicateur plus discret

*Section(s) associée(s) : [6. Respecter les préférences de mouvement : `prefers-reduced-motion`](#6-respecter-les-préférences-de-mouvement--prefers-reduced-motion) et [4. `@keyframes` et `animation` : décrire des étapes](#4-keyframes-et-animation--décrire-des-étapes).*

Tu pars du projet avec l'indicateur de l'exercice 3, qui tourne sans s'arrêter dans `contact.html`. Pour les personnes qui ont demandé de réduire les mouvements, on souhaite qu'il ne tourne plus, mais qu'il reste animé plus discrètement, pour qu'on comprenne toujours qu'un envoi est en cours : il devient progressivement presque transparent, puis redevient visible, en boucle et sans à-coup. Les autres personnes continuent de le voir tourner.

Teste avec l'une des méthodes de la section 6 pour activer le réglage.

Critère : avec le réglage de réduction des mouvements activé, l'indicateur ne tourne plus et son opacité (`opacity`) varie sans fin, sans saut, entre visible et presque transparent ; sans le réglage, il tourne comme dans l'exercice 3.

### Exercice 5 : une transition qui ne se voit pas

*Section(s) associée(s) : [2. `transition` : adoucir un changement](#2-transition--adoucir-un-changement).*

Dans le projet de recettes, on souhaite que le fond des notes (les paragraphes de classe `note`) passe progressivement au jaune pâle quand on les survole, puis revienne progressivement à sa couleur de départ quand le pointeur les quitte. Avec le code suivant, le fond change brusquement, sans aucun passage progressif :

```css
.note {
  background-color: #ffffff;
  transition: background-color;
}

.note:hover {
  background-color: #fef3c7;
}
```

Trouve ce qui empêche de voir le passage progressif et corrige-le. Le code ci-dessus n'est pas figé : tu peux le modifier ou en supprimer des parties pour obtenir le comportement demandé.

Critère : au survol d'une note, son fond (`background-color`) passe progressivement au jaune pâle ; quand le pointeur la quitte, il revient progressivement au blanc ; la couleur de départ et la couleur d'arrivée restent celles du code donné.

---

## Erreurs fréquentes

| Symptôme | Cause probable | Vérification |
|---|---|---|
| Le changement est instantané malgré `transition` | la durée est absente : sa valeur par défaut est `0s` | écris une durée avec son unité : `transition: background-color 0.3s` |
| La transition se voit à l'aller, mais le retour est instantané | `transition` est écrite seulement dans la règle `:hover` | place `transition` dans la règle de base |
| Un élément ne bouge pas avec `transform` | c'est un élément en ligne (`strong`, `span`, `a`), qui ne se transforme pas | passe-le en `display: inline-block` |
| Aucune animation ne se joue | le nom dans `animation` est différent de celui de `@keyframes`, ou il est absent | compare les deux noms lettre par lettre |
| La hauteur saute au lieu de s'animer | l'une des deux valeurs, de départ ou d'arrivée, est `auto` (la valeur par défaut) : MDN conseille de ne pas animer de ou vers `auto` | donne une valeur de départ et une valeur d'arrivée chiffrées (`px`, `rem`, `%`) |
| La règle `prefers-reduced-motion` n'a aucun effet | elle est écrite avant la règle qu'elle doit surcharger, avec le même sélecteur | place-la après cette règle |
| L'animation ne suit pas le défilement | `animation-timeline` est écrite avant `animation`, qui la réinitialise | écris `animation-timeline` après `animation` |

---

## Récapitulatif et auto-évaluation

À retenir :

- une transition adoucit le passage d'une valeur à une autre quand une propriété change ; une animation décrit des étapes avec `@keyframes` et peut démarrer sans changement ;
- `transition` se règle avec la propriété animée, une durée, une courbe d'accélération et un délai ; la durée vaut `0s` par défaut ;
- on place `transition` dans la règle de base, pour que le retour soit aussi progressif ;
- `transform` déplace, agrandit, fait pivoter ou incline un élément sans modifier ceux qui l'entourent, sauf pour les éléments en ligne ;
- `@keyframes` décrit les étapes (`from`, `to`, ou des pourcentages), et `animation` l'applique à un élément avec une durée, une courbe, un délai, un nombre de répétitions, un sens et un mode de remplissage ;
- on anime de préférence `transform` et `opacity` : elles évitent les recalculs de mise en page et de peinture ;
- `prefers-reduced-motion` permet de réduire ou de remplacer les animations pour qui l'a demandé ;
- `animation-timeline` fait avancer une animation avec le défilement (`scroll()`, `view()`), et `@supports` réserve les règles aux navigateurs qui la gèrent ;
- un site comme Animista permet de s'inspirer, à condition d'ajouter soi-même la gestion de `prefers-reduced-motion`.

Questions pour t'auto-évaluer (réponses dans le fichier de corrigés) :

1. Pourquoi place-t-on `transition` dans la règle de base plutôt que dans `:hover` ?
2. Que se passe-t-il si on écrit `transition: color` sans durée ?
3. Quelle différence y a-t-il entre une transition et une animation ?
4. Pourquoi préfère-t-on animer `transform` plutôt que `margin-top` ?
5. Que fait `@media (prefers-reduced-motion: reduce)` ?

---

Chapitre suivant : 15, accessibilité.
