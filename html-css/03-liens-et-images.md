# 03. Liens et images

Durée estimée : 50 minutes
Prérequis : chapitres 01 et 02

## Objectifs

À la fin de ce chapitre, tu sais :

- créer un lien vers un autre site, une autre page ou une section de la même page ;
- écrire un chemin relatif correct entre deux fichiers ;
- insérer une image avec un texte alternatif adapté ;
- choisir un format d'image et nommer proprement tes fichiers.

---

## 1. Le point de départ

Un site web est rarement une page isolée : on passe d'une page à l'autre, vers un autre site, ou vers une section de la même page. Un site de plusieurs pages permet de traiter un sujet par page, ce qui est généralement un avantage pour le référencement. Pour construire la navigation de ton site de recettes, tu vas relier plusieurs pages entre elles.

Prépare ton projet : dans `recipes/`, crée un dossier `images/` et une seconde page `contact.html` (copie le squelette de `index.html` et change le titre et le contenu).

---

## 2. Les liens

Un lien se crée avec l'élément `<a>` (comme « ancre »). L'attribut `href` donne la destination, et le contenu de l'élément est le texte cliquable.

```html
<a href="https://developer.mozilla.org/fr/">Documentation MDN</a>
```

### Trois types de destinations

```html
<!-- Un autre site : adresse complète -->
<a href="https://developer.mozilla.org/fr/">Documentation MDN</a>

<!-- Une autre page de ton site : chemin relatif -->
<a href="contact.html">Contact</a>

<!-- Une section de la même page : # suivi d'un id -->
<a href="#ingredients">Aller aux ingrédients</a>
```

Pour que le lien `#ingredients` fonctionne, un élément de la page doit porter cet identifiant :

```html
<h3 id="ingredients">Ingrédients</h3>
```

### Ouvrir dans un nouvel onglet

```html
<a href="https://github.com" target="_blank" rel="noopener">Mon GitHub (s'ouvre dans un nouvel onglet)</a>
```

`target="_blank"` ouvre le lien dans un nouvel onglet. On y ajoute `rel="noopener"` pour des raisons de sécurité : les navigateurs récents l'appliquent déjà par défaut, mais l'attribut protège aussi les plus anciens.

À utiliser avec modération : un nouvel onglet peut désorienter, notamment les personnes qui utilisent un lecteur d'écran. Réserve-le au cas où quitter la page ferait perdre quelque chose à l'utilisateur (un formulaire à moitié rempli, par exemple), et préviens dans le texte du lien : « Mon GitHub (s'ouvre dans un nouvel onglet) ».

### Écrire un texte de lien explicite

Un lecteur d'écran peut lister tous les liens d'une page, hors contexte. Le texte doit donc se comprendre seul.

- À éviter : « cliquez ici », « en savoir plus ».
- À préférer : « Lire la recette des crêpes », « Contacter l'auteur ».

### Autres liens utiles

```html
<a href="mailto:contact@example.com">Écrire un e-mail</a>
<a href="tel:+33100000000">Appeler</a>
```

Références : [Création d'hyperliens](https://developer.mozilla.org/fr/docs/Learn_web_development/Core/Structuring_content/Creating_links) et [élément `<a>`](https://developer.mozilla.org/fr/docs/Web/HTML/Element/a).

---

## 3. Les chemins relatifs

Un chemin relatif décrit où se trouve un fichier par rapport au fichier qui le mentionne. Prenons cette arborescence :

```text
recipes/
  index.html
  contact.html
  images/
    pancakes.jpg
  pages/
    about.html
```

| Depuis | Vers | Chemin à écrire |
|---|---|---|
| `index.html` | `contact.html` (même dossier) | `contact.html` |
| `index.html` | `pancakes.jpg` (sous-dossier) | `images/pancakes.jpg` |
| `index.html` | `about.html` (sous-dossier) | `pages/about.html` |
| `pages/about.html` | `index.html` (dossier parent) | `../index.html` |
| `pages/about.html` | `pancakes.jpg` | `../images/pancakes.jpg` |

- Un nom seul désigne un fichier du même dossier.
- `dossier/fichier` descend dans un sous-dossier.
- `../` remonte d'un niveau.

> Remarque : le chemin se calcule depuis le fichier HTML qui contient le lien, pas depuis le dossier du projet. C'est la première cause de liens et d'images cassés.

---

## 4. Les images

```html
<img src="images/pancakes.jpg" alt="Une pile de crêpes dorées servie avec du sucre" width="800" height="600">
```

`<img>` est un élément vide. Ses attributs :

- `src` : le chemin du fichier image ;
- `alt` : le texte alternatif, obligatoire ;
- `width` et `height` : les dimensions en pixels. Elles permettent au navigateur de réserver la place avant le chargement, pour que la page ne saute pas.

### Écrire un bon texte alternatif

Le texte `alt` s'affiche si l'image ne charge pas, et il est lu par les lecteurs d'écran. Pose-toi la question : quelle information l'image apporte-t-elle ?

- Image informative : décris ce qu'elle montre ou ce qu'elle apporte (« Une pile de crêpes dorées »).
- Image décorative, qui n'apporte rien : écris `alt=""` (vide). Le lecteur d'écran l'ignore.
- Image qui est un lien ou un bouton : décris l'action (« Retour à l'accueil »), pas l'image.

N'écris pas « image de » ni « photo de » : le lecteur d'écran annonce déjà qu'il s'agit d'une image.

### Légender une image

```html
<figure>
  <img src="images/pancakes.jpg" alt="Une pile de crêpes dorées" width="800" height="600">
  <figcaption>Crêpes prêtes à servir.</figcaption>
</figure>
```

### Choisir un format

| Format | À utiliser pour |
|---|---|
| JPEG | photos |
| PNG | images avec transparence, captures d'écran |
| SVG | logos et icônes vectoriels (net à toutes les tailles) |
| WebP | bon compromis qualité et poids, pris en charge par les navigateurs actuels |

Une image trop lourde ralentit la page. Réduis les dimensions avant de l'ajouter : une photo de 4000 pixels de large est inutile pour un affichage de 800 pixels.

### Nommer ses fichiers

Utilise des minuscules, des tirets à la place des espaces, et aucun accent : `tarte-aux-pommes.jpg`, pas `Tarte aux pommes (1).jpg`.

Références : [élément `<img>`](https://developer.mozilla.org/fr/docs/Web/HTML/Element/img), [guide des types et formats d'images](https://developer.mozilla.org/fr/docs/Web/Media/Guides/Formats/Image_types) et l'[arbre de décision pour les textes alternatifs](https://www.w3.org/WAI/tutorials/images/decision-tree/) du W3C (en anglais).

---

## À toi de jouer

Les solutions sont dans le fichier [corrigés du chapitre 03](./corriges/03-liens-et-images.md) : essaie d'abord sans.

### Exercice 1 : relier deux pages

Dans `index.html`, ajoute un lien « Contact » vers `contact.html`. Dans `contact.html`, ajoute un lien « Retour à l'accueil » vers `index.html`.

Critère : tu navigues d'une page à l'autre dans les deux sens.

### Exercice 2 : une ancre interne

Sur ta page de recette, ajoute en haut deux liens (« Ingrédients » et « Préparation ») qui font défiler la page jusqu'aux titres correspondants.

Critère : un clic sur chaque lien amène la page à la bonne section.

### Exercice 3 : écrire les chemins

Avec l'arborescence du paragraphe 3, écris : (a) l'attribut `src` d'une image `logo.svg` rangée dans `images/`, utilisée depuis `index.html` ; (b) le même `src`, mais utilisé depuis `pages/about.html` ; (c) le lien depuis `pages/about.html` vers `contact.html`.

Critère : trois chemins exacts.

### Exercice 4 : choisir les textes alternatifs

Propose un attribut `alt` pour chacune de ces images : (a) une photo de tes crêpes, (b) un motif décoratif en bordure de page, (c) une icône de maison qui renvoie à l'accueil.

Critère : un texte descriptif pour (a), `alt=""` pour (b), un texte décrivant l'action pour (c).

### Exercice 5 : réparer une image cassée

Cette image ne s'affiche pas alors que le fichier existe bien dans `images/`. Trouve les deux causes possibles.

```html
<img src="Images/Tarte aux pommes.JPG">
```

Critère : tu as identifié les problèmes de casse, d'espaces, et l'absence de `alt`.

---

## Erreurs fréquentes

| Symptôme | Cause probable | Vérification |
|---|---|---|
| L'image est remplacée par une icône cassée | mauvais chemin, majuscule ou espace dans le nom | compare le `src` avec le nom exact du fichier, sans oublier les dossiers |
| Le lien « s'ouvre » mais donne une page d'erreur | chemin relatif calculé depuis le mauvais dossier | recalcule depuis le fichier qui contient le lien |
| Le lien `#ingredients` ne bouge pas | l'`id` n'existe pas ou est mal orthographié | cherche `id="ingredients"` dans la page |
| La page saute pendant le chargement des images | `width` et `height` manquants | ajoute les dimensions |

---

## Récapitulatif et auto-évaluation

À retenir :

- `<a href="...">` crée un lien : adresse complète, chemin relatif ou ancre `#id` ;
- le texte d'un lien doit se comprendre seul ;
- un chemin relatif se calcule depuis le fichier HTML ; `../` remonte d'un niveau ;
- `<img>` demande toujours un `alt` adapté (vide si l'image est décorative) ;
- on choisit le format selon le contenu (JPEG, PNG, SVG, WebP) et on réduit le poids avant d'ajouter une image.

Questions pour t'auto-évaluer (réponses dans le fichier de corrigés) :

1. Que signifie `href="#faq"` et quelle condition faut-il remplir ?
2. Pourquoi « cliquez ici » est-il un mauvais texte de lien ?
3. Que signifie `../` dans un chemin ?
4. Quand écrit-on `alt=""` ?
5. Quel format choisis-tu pour un logo vectoriel ?

---

## Dans les kits

Ces notions sont appliquées au projet Ma Vitrine dans le [kit 5 jours](./kit-apprenants/html-css-5j/jour-02.md) (jour 2) et dans le [kit 3 jours](./kit-apprenants/html-css-3j/jour-01.md) (jour 1).

Chapitre suivant : 04, structurer une page.
