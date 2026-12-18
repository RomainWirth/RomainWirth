# Corrigés du chapitre 14 : transitions et animations

Ce fichier contient les solutions des exercices du [chapitre 14](../14-transitions-et-animations.md). Essaie d'abord de les résoudre sans le consulter. Les solutions sont des propositions : d'autres écritures peuvent donner le même résultat.

---

## Exercice 1 : un bouton qui change d'aspect

```css
button {
  background-color: var(--color-primary);
  color: #ffffff;
  transition: background-color 0.3s;
}

button:hover,
button:focus-visible {
  background-color: var(--color-secondary);
}
```

- `background-color: var(--color-primary);` : le fond du bouton est bleu, avec la couleur principale du projet ;
- `color: #ffffff;` : le texte est blanc, lisible sur le fond bleu ;
- `transition: background-color 0.3s;` : le changement de fond dure 0,3 seconde. Cette déclaration est dans la règle de base : elle s'applique quand le bouton change de couleur, et aussi quand il revient à sa couleur de départ ;
- `button:hover, button:focus-visible` : cette règle cible le bouton survolé, ou sélectionné au clavier (chapitre 10) ;
- `background-color: var(--color-secondary);` : le fond du bouton prend la couleur secondaire.

---

## Exercice 2 : des étapes qui apparaissent à tour de rôle

```css
ol li {
  animation: 0.6s ease-out backwards fondu;
}

ol li:nth-child(2) {
  animation-delay: 0.4s;
}

ol li:nth-child(3) {
  animation-delay: 0.8s;
}

ol li:nth-child(4) {
  animation-delay: 1.2s;
}

@keyframes fondu {
  from { opacity: 0; }
}
```

- `ol li { animation: 0.6s ease-out backwards fondu; }` : chaque étape de la liste numérotée joue l'animation `fondu`, qui dure 0,6 seconde avec une courbe `ease-out`. Le mode de remplissage `backwards` applique l'état `from` pendant le délai : sans lui, une étape serait visible pendant qu'elle attend son tour, puis disparaîtrait au moment où son animation démarre ;
- `ol li:nth-child(2)` : cette règle cible la deuxième étape (chapitre 10) ;
- `animation-delay: 0.4s;` : la deuxième étape démarre 0,4 seconde après le chargement. Les règles suivantes décalent la troisième à 0,8 seconde et la quatrième à 1,2 seconde, soit le même intervalle de 0,4 seconde. La première étape n'a pas de règle : son délai reste à `0s` ;
- `@keyframes fondu { from { opacity: 0; } }` : l'animation part d'une étape transparente et finit sur l'opacité normale de l'élément, puisque l'étape `to` est absente (section 4).

---

## Exercice 3 : un indicateur de chargement

```css
.loader {
  width: 40px;
  height: 40px;
  border: 4px solid #e2e8f0;
  border-top: 4px solid var(--color-primary);
  border-radius: 50%;
  animation: 1s linear infinite rotation;
}

@keyframes rotation {
  to { transform: rotate(360deg); }
}
```

- `width: 40px;` et `height: 40px;` : l'élément fait 40 pixels de côté, bordure comprise grâce à `box-sizing: border-box` ;
- `border: 4px solid #e2e8f0;` : un contour de 4 pixels, gris clair, sur les quatre côtés ;
- `border-top: 4px solid var(--color-primary);` : le côté haut redevient bleu. Cette déclaration vient après `border`, qui s'applique aux quatre côtés : dans l'ordre inverse, `border` la surchargerait et le contour serait entièrement gris (chapitre 10) ;
- `border-radius: 50%;` : un rayon de 50 % arrondit les coins jusqu'à faire un cercle ;
- `animation: 1s linear infinite rotation;` : l'animation `rotation` dure 1 seconde, avance à vitesse constante (`linear`) et se répète sans fin (`infinite`). Avec `ease`, la vitesse varierait dans chaque tour et l'indicateur semblerait accrocher à chaque boucle ;
- `@keyframes rotation { to { transform: rotate(360deg); } }` : l'animation part de la position de l'élément, sans rotation, et finit après un tour complet. Comme 360° ramène à la position de départ, la boucle est continue.

---

## Exercice 4 : un indicateur plus discret

```css
@media (prefers-reduced-motion: reduce) {
  .loader {
    animation: 1.5s ease-in-out infinite alternate pulsation;
  }
}

@keyframes pulsation {
  to { opacity: 0.3; }
}
```

- `@media (prefers-reduced-motion: reduce)` : les règles de l'accolade s'appliquent seulement si la personne a activé le réglage de réduction des mouvements. Ce bloc se place après la règle `.loader` : à spécificité égale, la dernière règle l'emporte (chapitre 10) ;
- `animation: 1.5s ease-in-out infinite alternate pulsation;` : cette déclaration remplace l'animation `rotation`, puisque `animation` réinitialise toutes ses propriétés. L'indicateur ne tourne donc plus. La nouvelle animation dure 1,5 seconde, se répète sans fin et alterne le sens à chaque tour (`alternate`), de sorte que l'opacité redescend en douceur au lieu de sauter à la fin de chaque boucle ;
- `ease-in-out` : la courbe est lente au début et à la fin de chaque aller et chaque retour, ce qui donne un battement doux ;
- `@keyframes pulsation { to { opacity: 0.3; } }` : l'animation part de l'opacité normale de l'élément (`1`) et descend à `0.3`. Comme il n'y a pas d'étape `from`, elle utilise la valeur de l'élément.

---

## Exercice 5 : une transition qui ne se voit pas

```css
.note {
  background-color: #ffffff;
  transition: background-color 0.3s;
}

.note:hover {
  background-color: #fef3c7;
}
```

- `transition: background-color 0.3s;` : le code d'origine ne donnait pas de durée. Or la durée vaut `0s` par défaut : le changement de fond prend alors zéro temps et paraît instantané. Il suffit d'ajouter une durée, ici 0,3 seconde ;
- `transition` dans la règle `.note`, et non dans `.note:hover` : la transition s'applique à l'aller comme au retour. Placée seulement dans `.note:hover`, elle ne s'appliquerait qu'à l'aller : au retour, c'est la règle `.note`, sans transition, qui s'appliquerait, et le fond redeviendrait blanc d'un coup ;
- `.note:hover { background-color: #fef3c7; }` : cette règle n'a pas besoin de changer, elle donne la couleur d'arrivée.

---

## Réponses aux questions d'auto-évaluation

1. Une transition placée seulement dans `:hover` ne s'applique qu'à l'aller : au retour, c'est la règle de base, sans transition, qui s'applique, et le retour est instantané. Placée dans la règle de base, elle s'applique dans les deux sens.
2. Rien ne se voit : la durée vaut `0s` par défaut, donc le changement est instantané.
3. Une transition adoucit le passage d'une valeur à une autre quand une propriété change (par exemple au survol). Une animation décrit des étapes avec `@keyframes` et peut démarrer sans aucun changement, par exemple à l'ouverture de la page.
4. `margin-top` oblige le navigateur à recalculer la mise en page (et à redessiner) à chaque image, alors que `transform` modifie seulement la composition : c'est moins coûteux et l'animation reste plus fluide (section 5).
5. Il applique les règles de l'accolade seulement si la personne a activé, sur son appareil, le réglage qui demande de réduire les mouvements.

---

## État du projet à la fin du chapitre

Cet état décrit le projet « Mes recettes préférées » tel qu'il doit se présenter à la fin du [chapitre 14](../14-transitions-et-animations.md) (section 7). Compare-le avec ton propre dossier. Si ton projet est incomplet ou trop différent, repars de cet état : tu pourras suivre le chapitre suivant sans être bloqué.

Il reprend l'[état à la fin du chapitre 13](./13-responsive.md#état-du-projet-à-la-fin-du-chapitre) : les liens du menu changent de couleur progressivement, les articles se soulèvent au survol, le titre s'allume, une barre de progression suit le défilement et la section « Temps de préparation » apparaît en fondu. Les essais et les règles d'exercices n'y figurent pas.

### L'arborescence

```text
recipes/
  index.html
  contact.html
  css/
    style.css
  images/
    crepes.jpg
```

### `css/style.css`

```css
/* Tous les éléments */
* {
  box-sizing: border-box;
}

/* Variables */
:root {
  --color-primary: #2563eb;
  --color-secondary: #92400e;
  --color-text: #333333;
}

body {
  font-family: Arial, sans-serif;
  line-height: 1.6;
  color: var(--color-text);
}

/* En-tête et navigation */
.site-header {
  position: sticky;
  top: 0;
  z-index: 10;
  background-color: white;
}

h1,
nav a {
  color: var(--color-primary);
}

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

@media (prefers-reduced-motion: reduce) {
  h1 {
    animation: none;
  }
}

nav a {
  text-decoration: none;
  font-weight: bold;
  text-transform: uppercase;
  transition: color 0.3s;
}

nav a:hover {
  color: var(--color-secondary);
}

.banner {
  height: 200px;
  background-color: #fef3c7;
  background-image: url("../images/crepes.jpg");
  background-repeat: no-repeat;
  background-size: cover;
  background-position: center;
  opacity: 0.6;
}

/* Contenu */
h2 {
  font-size: 1.5rem;
}

h3 {
  text-decoration: underline;
}

ul {
  list-style: square;
}

ol {
  list-style: lower-roman;
}

figure img {
  width: 300px;
  height: 300px;
  object-fit: cover;
  max-width: 100%;
}

.note {
  font-style: italic;
  color: var(--color-secondary);
  cursor: help;
}

#crepes {
  position: relative;
}

.badge {
  position: absolute;
  top: 0;
  right: 0;
  padding: 0.25rem 0.5rem;
  background-color: #fde68a;
}

/* Mise en page : mobile first */
nav {
  display: flex;
  flex-direction: column;
  align-items: center;
}

.accueil,
.gallery {
  display: grid;
  gap: 1rem;
}

@media screen and (min-width: 768px) {
  .site-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
  }

  nav {
    flex-direction: row;
    gap: 1rem;
  }

  .accueil {
    grid-template-columns: 220px 1fr;
    grid-template-areas:
      "sommaire galerie"
      "sommaire temps";
  }

  aside {
    grid-area: sommaire;
  }

  .gallery {
    grid-area: galerie;
  }

  #temps {
    grid-area: temps;
  }
}

@media screen and (min-width: 1024px) {
  .gallery {
    grid-template-columns: repeat(2, 1fr);
  }
}

/* Transitions */
.gallery article {
  transition: transform 0.3s;
}

.gallery article:hover {
  transform: translateY(-8px);
}

/* Animations liées au défilement */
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

  #temps {
    animation: apparition linear both;
    animation-timeline: view();
    animation-range: entry;
  }
}

@keyframes progression {
  from { transform: scaleX(0); }
  to { transform: scaleX(1); }
}

@keyframes apparition {
  from { opacity: 0; }
  to { opacity: 1; }
}

@media (prefers-reduced-motion: reduce) {
  #temps {
    animation: none;
  }
}
```

### `index.html` et `contact.html`

Inchangés : les fichiers de l'[état à la fin du chapitre 13](./13-responsive.md#état-du-projet-à-la-fin-du-chapitre).
