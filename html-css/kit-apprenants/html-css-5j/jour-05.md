# Jour 05 : responsive, accessibilité et mise en ligne

Durée estimée : une journée

## Objectifs

- Rendre le site adaptable à toutes les tailles d'écran
- Appliquer les bonnes pratiques d'accessibilité
- Vérifier et nettoyer le code
- Mettre le site en ligne gratuitement

## Dans le cours

Pour revoir ou approfondir les notions de la journée, consulte les chapitres du cours :

- chapitre 12 : [Le responsive](../../12-responsive.md)
- chapitre 13 : [Qualité et mise en ligne](../../13-qualite-et-mise-en-ligne.md)

Dernier jour : Ma Vitrine devient un site consultable partout et publié.

---

## 5.1 Qu'est-ce que le responsive ?

Un site responsive s'adapte à la taille de l'écran : il reste lisible sur un grand moniteur comme sur un téléphone. On y arrive avec des unités souples et des media queries.

> Remarque : la balise `<meta name="viewport">` du jour 1 est indispensable au responsive. Elle indique au mobile d'afficher la page à sa vraie largeur. Vérifie qu'elle est bien présente dans ton `<head>`.

---

## 5.2 Les media queries

Une media query applique des styles seulement en dessous (ou au-dessus) d'une certaine largeur d'écran :

```css
/* Styles pour les écrans de 600px de large ou moins (mobile) */
@media (max-width: 600px) {
  header {
    flex-direction: column;   /* le menu passe sous le titre */
    gap: 0.5rem;
  }

  h1 {
    font-size: 1.5rem;        /* titre plus petit sur mobile */
  }
}
```

> Remarque : l'approche « mobile-first » est recommandée : on écrit d'abord les styles pour mobile, puis on ajoute des media queries `min-width` pour les grands écrans. Pour débuter, l'approche `max-width` ci-dessus est plus intuitive.

Pour tester le responsive, ouvre les outils de développement (`F12`) et clique sur l'icône mobile/tablette pour simuler différents écrans. Tu peux aussi réduire la largeur de la fenêtre.

---

## 5.3 Les unités souples et les images adaptables

Préfère les unités relatives aux pixels fixes pour un rendu adaptable :

| Unité | Signification | Usage |
|---|---|---|
| `rem` | Relatif à la taille de police racine | Tailles de police, espacements |
| `%` | Pourcentage du conteneur parent | Largeurs |
| `vw` / `vh` | Pourcentage de la largeur / hauteur de l'écran | Sections pleine hauteur |
| `px` | Pixel fixe | Bordures fines, petits détails |

```css
.hero {
  padding: 4rem 1rem;
  min-height: 60vh;    /* au moins 60% de la hauteur de l'écran */
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
}
```

### Images adaptables

Une image plus large que l'écran déborde et provoque un défilement horizontal sur mobile. Cette règle la limite à la largeur de son conteneur :

```css
img {
  max-width: 100%;
  height: auto;
}
```

`max-width: 100%` empêche l'image de dépasser son conteneur, et `height: auto` conserve ses proportions.

### La galerie

Observe ta galerie en réduisant la fenêtre : grâce à `flex-wrap: wrap` et `flex: 1 1 250px`, les cartes passent déjà en une seule colonne sur petit écran. Aucune media query n'est nécessaire pour cela.

---

## 5.4 L'accessibilité de base

Un site accessible est utilisable par tous, y compris avec un lecteur d'écran ou uniquement au clavier. Les réflexes essentiels :

- Un `alt` descriptif sur les images (jour 2).
- Des labels reliés aux champs de formulaire (jour 2).
- Une hiérarchie de titres logique : un seul `<h1>`, puis `<h2>`, `<h3>`... sans sauter de niveau.
- Un contraste suffisant entre le texte et le fond. Le niveau AA demande un rapport d'au moins 4,5:1 pour du texte courant (3:1 pour du grand texte). Teste tes couleurs avec un vérificateur de contraste en ligne (par exemple celui de WebAIM : https://webaim.org/resources/contrastchecker/).
- Une navigation au clavier : vérifie que la touche `Tab` parcourt bien les liens et les champs, dans un ordre logique, avec un focus visible.

La pseudo-classe `:focus-visible` cible l'élément qui a le focus pendant une navigation au clavier. Tu peux personnaliser son contour :

```css
:focus-visible {
  outline: 2px solid currentColor;
  outline-offset: 2px;
}
```

`currentColor` reprend la couleur du texte de l'élément : le contour reste visible aussi bien sur l'en-tête coloré que sur un champ de formulaire.

> Attention : les navigateurs affichent déjà un contour de focus par défaut. Ne le supprime jamais (`outline: none`) sans le remplacer par un style au moins aussi visible.

---

## 5.5 Vérifier et nettoyer

Avant de publier :

- [ ] La page s'affiche correctement sur mobile et sur grand écran.
- [ ] Aucune image n'est cassée (chemins `src` corrects).
- [ ] Aucun lien n'est mort.
- [ ] Le code est indenté et lisible.
- [ ] Les couleurs ont un bon contraste.

> Remarque : valide ton HTML avec le validateur du W3C (https://validator.w3.org). Colle ton code ou ton adresse : il signale les erreurs de structure.

---

## 5.6 Mettre le site en ligne avec GitHub Pages

GitHub Pages héberge gratuitement un site statique (HTML et CSS).

1. Crée un compte sur https://github.com si ce n'est pas déjà fait.
2. Crée un nouveau dépôt (repository) public, par exemple `my-showcase`.
3. Envoie-y tes fichiers (`index.html`, `css/`, `images/`), via l'interface web (« Add file », puis « Upload files ») ou avec Git si tu connais.
4. Dans le dépôt, ouvre Settings, puis Pages.
5. Dans la section de déploiement, choisis « Deploy from a branch », la branche `main` et le dossier `/ (root)`, puis enregistre (Save).
6. Après une ou deux minutes, ton site est en ligne à l'adresse `https://ton-pseudo.github.io/my-showcase/`.

---

## Tâches du jour

### Tâche 5.1 : vérifier le viewport

Confirme que la balise `<meta name="viewport">` est dans ton `<head>`.

### Tâche 5.2 : adapter au mobile

Ajoute au moins une media query `@media (max-width: 600px)` qui réorganise l'en-tête en colonne et réduit la taille du `<h1>`. Teste avec les outils de développement.

### Tâche 5.3 : images et accroche

Ajoute la règle `img { max-width: 100%; height: auto; }`. Applique à `.hero` une hauteur minimale en `vh`. Vérifie le rendu sur un écran de téléphone simulé.

### Tâche 5.4 : accessibilité

Ajoute un style de focus visible (5.4). Vérifie tous les `alt` et la hiérarchie des titres. Teste la navigation au clavier avec `Tab`, puis contrôle le contraste de tes couleurs principales.

### Tâche 5.5 : validation et nettoyage

Passe la checklist du 5.5 et valide ton HTML avec le validateur du W3C.

### Tâche 5.6 : mise en ligne

Publie ton site avec GitHub Pages et vérifie qu'il s'affiche à l'adresse publique.

---

## Bilan

En 5 jours, tu as construit un site web complet et en ligne. Tu as travaillé :

- HTML : structure, sémantique, liens, images, formulaires ;
- CSS : sélecteurs, couleurs, héritage, variables, box model, décoration ;
- la mise en page : Flexbox, centrage, espacements ;
- le responsive : media queries, unités souples, images adaptables ;
- l'accessibilité de base et la mise en ligne.

La suite logique est JavaScript (voir le kit `javascript/kit-apprenants/`) pour rendre tes pages interactives, ou l'étude d'un framework CSS.

## Livrable final

- [ ] Le site s'adapte au mobile (media queries)
- [ ] Les images ne débordent pas sur petit écran
- [ ] La galerie passe en une colonne sur petit écran
- [ ] Les bonnes pratiques d'accessibilité sont respectées
- [ ] Le HTML est validé, le code est propre
- [ ] Le site est en ligne à une adresse publique
