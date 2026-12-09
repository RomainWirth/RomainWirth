# 13. Qualité et mise en ligne

Durée estimée : 60 minutes
Prérequis : chapitres 01 à 12

## Objectifs

À la fin de ce chapitre, tu sais :

- vérifier l'accessibilité de base d'une page (structure, contrastes, focus, langue, textes alternatifs) ;
- valider ton HTML et corriger les erreurs courantes ;
- organiser et nettoyer ton projet ;
- publier ton site gratuitement avec GitHub Pages ;
- dérouler une checklist de fin de projet.

---

## 1. Le point de départ

Une page qui s'affiche correctement chez toi n'est pas forcément une page de qualité : elle doit aussi être utilisable au clavier, lisible, valide, et accessible en ligne. Ce chapitre rassemble les vérifications à faire avant de publier, puis la mise en ligne.

---

## 2. L'accessibilité de base

L'accessibilité consiste à permettre à tout le monde d'utiliser ton site : personnes aveugles ou malvoyantes, daltoniennes, qui naviguent au clavier, qui ont un handicap moteur, ou simplement qui consultent sur un petit écran en plein soleil. La plupart des bonnes pratiques sont déjà dans les chapitres précédents. Voici la liste à vérifier.

### Structure

- une page = un seul `h1`, et les titres suivent l'ordre (`h1`, `h2`, `h3`), sans saut de niveau (chapitre 02) ;
- les zones de la page utilisent les balises sémantiques : `header`, `nav`, `main`, `footer` (chapitre 04) ;
- l'élément `<html>` porte l'attribut `lang="fr"`, pour que les lecteurs d'écran utilisent la bonne prononciation.

### Images et liens

- chaque image a un `alt` adapté, vide si elle est décorative (chapitre 03) ;
- chaque texte de lien se comprend hors contexte (chapitre 03).

### Formulaires

- chaque champ a un `<label>` relié par `for` et `id` (chapitre 05).

### Contrastes

Le texte doit se distinguer de son fond. Les règles WCAG demandent un rapport de contraste d'au moins 4,5:1 pour le texte courant, et 3:1 pour le grand texte (à partir d'environ 24px, ou 19px en gras). Une couleur qui paraît correcte à l'écran peut échouer : un bleu clair comme `#3498db` avec du texte blanc donne environ 3,1:1, ce qui est insuffisant. Utilise un vérificateur de contraste (les outils de développement en intègrent un, dans le sélecteur de couleur) et assombris la couleur du fond jusqu'à passer le seuil.

Références : [Les contrastes de couleurs](https://developer.mozilla.org/fr/docs/Web/Accessibility/Guides/Understanding_WCAG/Perceivable/Color_contrast) et [Qu'est-ce que l'accessibilité ?](https://developer.mozilla.org/fr/docs/Learn_web_development/Core/Accessibility/What_is_accessibility).

### Navigation au clavier et focus

Teste ta page sans souris : avec la touche Tab, tu dois pouvoir atteindre chaque lien et chaque champ, dans un ordre logique, et voir à tout moment l'élément qui a le focus. Ne supprime jamais l'indicateur de focus sans le remplacer (chapitre 08) :

```css
a:focus-visible,
button:focus-visible,
input:focus-visible {
  outline: 2px solid currentColor;
  outline-offset: 2px;
}
```

### Ne pas se fier à la couleur seule

Une information ne doit pas passer uniquement par la couleur (par exemple « les champs en rouge sont erronés ») : ajoute un texte ou une icône.

La référence officielle des critères est le guide [WCAG](https://www.w3.org/WAI/WCAG22/quickref/) du W3C (en anglais).

---

## 3. Valider son HTML

Le validateur du W3C analyse ton code et signale les erreurs : balises non fermées, attributs invalides, éléments mal imbriqués. C'est un moyen simple de repérer des fautes que le navigateur masque en les corrigeant tout seul.

1. Ouvre le [validateur du W3C](https://validator.w3.org/).
2. Choisis l'onglet pour coller ton code ou envoyer ton fichier.
3. Lance la vérification et lis les messages : chaque erreur indique la ligne concernée.
4. Corrige de haut en bas : une première erreur peut en provoquer plusieurs autres.

Erreurs courantes :

| Message (en substance) | Cause |
|---|---|
| balise de fin sans balise ouvrante | une balise fermée deux fois ou mal imbriquée |
| l'élément `img` doit avoir un attribut `alt` | `alt` manquant |
| l'attribut `lang` est absent de l'élément `html` | oubli de `lang="fr"` |
| `id` en double | deux éléments portent le même identifiant |
| élément `div` non autorisé ici | imbrication invalide, par exemple un bloc dans un `<p>` |

Pour le CSS, le navigateur ignore les erreurs en silence : un style qui ne s'applique pas est souvent une faute de frappe, que l'inspecteur signale par une déclaration barrée ou un avertissement (chapitre 08).

---

## 4. Soigner son projet

### Organisation

```text
my-showcase/
  index.html
  contact.html
  css/
    style.css
  images/
    portrait.jpg
  README.md
```

- des noms de fichiers en minuscules, sans espace ni accent (chapitre 03) ;
- une page d'accueil nommée `index.html` : c'est le fichier que le serveur affiche par défaut ;
- un fichier `README.md` qui décrit le projet en quelques lignes.

### Hygiène du code

- une indentation cohérente (deux espaces par niveau, par exemple) ;
- pas de code commenté inutile, pas de règles CSS en double ;
- des noms de classes qui décrivent un rôle et non une apparence (chapitre 04) ;
- des images de taille raisonnable (chapitre 03).

---

## 5. Mettre le site en ligne avec GitHub Pages

GitHub Pages publie gratuitement un site statique (HTML, CSS, images) à partir d'un dépôt GitHub.

1. Crée un compte sur GitHub si tu n'en as pas.
2. Crée un dépôt public et envoie-y les fichiers de ton site, avec `index.html` à la racine.
3. Dans le dépôt, ouvre les paramètres (Settings), puis la section Pages.
4. Dans « Source », choisis le déploiement depuis une branche (Deploy from a branch).
5. Sélectionne la branche principale (`main`) et le dossier `/ (root)`, puis enregistre.
6. Patiente une à deux minutes. L'adresse du site s'affiche en haut de la section Pages, sur le modèle `https://ton-pseudo.github.io/nom-du-depot/`.

Après chaque modification, envoie (push) tes changements : le site se met à jour tout seul après un court délai.

> Remarque : l'interface de GitHub évolue. Si les libellés diffèrent de ceux ci-dessus, la documentation officielle fait foi.

Si une image ou une feuille de style ne se charge pas en ligne alors qu'elle fonctionne chez toi, vérifie la casse des noms de fichiers et les chemins relatifs (chapitre 03) : le serveur distingue les majuscules des minuscules.

Référence : [documentation GitHub Pages](https://docs.github.com/fr/pages).

---

## 6. Checklist avant de publier

Parcours cette liste pour chaque page :

- [ ] `<!DOCTYPE html>`, `lang="fr"`, `charset` et `viewport` sont présents
- [ ] un titre `<title>` explicite
- [ ] un seul `h1`, des titres dans l'ordre
- [ ] les zones utilisent `header`, `nav`, `main`, `footer`
- [ ] chaque image a un `alt` adapté
- [ ] chaque champ de formulaire a un `<label>`
- [ ] les contrastes respectent 4,5:1 (texte courant)
- [ ] tout se fait au clavier, avec un focus visible
- [ ] l'affichage est correct à 360px de large et sur grand écran
- [ ] le validateur W3C ne signale aucune erreur
- [ ] tous les liens et toutes les images fonctionnent en ligne

---

## À toi de jouer

Les solutions sont dans le fichier [corrigés du chapitre 13](./corriges/13-qualite-et-mise-en-ligne.md) : essaie d'abord sans.

### Exercice 1 : l'audit au clavier

Parcours ton site uniquement avec la touche Tab. Note les éléments que tu n'atteins pas et ceux dont le focus n'est pas visible.

Critère : une liste de problèmes (ou la confirmation qu'il n'y en a pas), avec correction.

### Exercice 2 : vérifier un contraste

Un bouton a un fond `#7fb3e6` et un texte blanc. Vérifie son contraste avec l'outil de ton navigateur, puis propose un fond qui passe le seuil de 4,5:1.

Critère : le rapport mesuré est noté, et le nouveau fond passe le seuil.

### Exercice 3 : valider ta page

Passe ta page d'accueil dans le validateur du W3C et corrige toutes les erreurs.

Critère : zéro erreur à la fin.

### Exercice 4 : trouver les problèmes d'un extrait

Relève au moins cinq problèmes de qualité dans cet extrait.

```html
<html>
<head>
  <title>Page</title>
</head>
<body>
  <div class="top">
    <h3>Mon site</h3>
  </div>
  <img src="Photo 1.JPG">
  <a href="page2.html">Cliquez ici</a>
  <input type="text" placeholder="E-mail">
</body>
</html>
```

Critère : cinq problèmes au moins, chacun avec sa correction.

### Exercice 5 : publier

Publie ton site avec GitHub Pages et vérifie qu'il s'affiche en ligne.

Critère : l'adresse publique affiche ta page d'accueil, avec images et styles.

---

## Erreurs fréquentes

| Symptôme | Cause probable | Vérification |
|---|---|---|
| Le site affiche une erreur 404 | `index.html` absent de la racine, ou Pages mal configuré | vérifie le nom du fichier et la branche choisie |
| Les images manquent en ligne | casse du nom de fichier ou chemin absolu | compare au fichier réel, utilise des chemins relatifs |
| Les styles ne s'appliquent pas en ligne | chemin du CSS faux | ouvre le fichier CSS par son adresse |
| Le site ne se met pas à jour | délai de publication ou changements non envoyés | attends quelques minutes, vérifie le dépôt |
| Le focus a disparu | `outline: none` sans remplacement | remets un style de focus |

---

## Récapitulatif et auto-évaluation

À retenir :

- l'accessibilité repose sur la structure, les textes alternatifs, les labels, les contrastes, le clavier et la langue ;
- le texte courant demande un contraste d'au moins 4,5:1 ;
- le validateur du W3C repère les erreurs HTML ;
- un projet propre a des noms de fichiers simples et un `index.html` à la racine ;
- GitHub Pages publie gratuitement un site statique depuis un dépôt.

Questions pour t'auto-évaluer (réponses dans le fichier de corrigés) :

1. Pourquoi ajoute-t-on `lang="fr"` ?
2. Quel contraste minimum pour du texte courant ?
3. Pourquoi ne faut-il pas supprimer l'indicateur de focus ?
4. À quoi sert le validateur du W3C ?
5. Pourquoi une image peut-elle s'afficher chez toi mais pas en ligne ?

---

## Dans les kits

Ces notions sont appliquées au projet Ma Vitrine dans le [kit 5 jours](./kit-apprenants/html-css-5j/jour-05.md) (jour 5) et dans le [kit 3 jours](./kit-apprenants/html-css-3j/jour-03.md) (jour 3).

Bravo : tu as terminé le cours. Retour au [sommaire](./00-sommaire.md).
