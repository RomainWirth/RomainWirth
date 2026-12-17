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

Prépare ton projet : dans `recipes/`, crée un dossier `images/` et une seconde page `contact.html` (copie le squelette de `index.html` et change le titre et le contenu). Ton dossier de projet doit ressembler à ceci :

```text
recipes/
  index.html
  contact.html
  images/
    crepes.jpg
```

L'image `crepes.jpg` utilisée dans ce chapitre est fournie avec le cours : [télécharge-la ici](./ressources/crepes.jpg) et range-la dans le dossier `images/`.

---

## 2. Les liens

Un lien se crée avec l'élément `<a>` (comme « ancre »). L'attribut `href` donne la destination, et le contenu de l'élément est le texte cliquable.

```html
<a href="https://developer.mozilla.org/fr/">Documentation MDN</a>
```

### Trois types de destinations

Pour naviguer vers une page, l'attribut `href` accepte trois types de destinations :

- un autre site, avec son adresse complète ;
- une autre page de ton site, avec un chemin relatif (voir la section 3) ;
- une section de la même page, avec `#` suivi de l'identifiant d'un élément.

```html
<!-- Un autre site : adresse complète -->
<a href="https://developer.mozilla.org/fr/">Documentation MDN</a>

<!-- Une autre page de ton site : chemin relatif -->
<a href="contact.html">Contact</a>

<!-- Une section de la même page : # suivi d'un id -->
<a href="#ingredients">Aller aux ingrédients</a>
```

Pour renvoyer vers une section de la page, il faut pouvoir la désigner. L'attribut `id` sert à cela : il donne à un élément un identifiant, c'est-à-dire un nom qui lui est propre. Cette valeur doit être unique dans la page et ne contenir aucun espace. Le lien `#ingredients` mène à l'élément dont l'`id` vaut `ingredients`, et le navigateur fait défiler la page jusqu'à lui.

Voici l'élément ciblé par le lien ci-dessus :

```html
<h3 id="ingredients">Ingrédients</h3>
```

> Remarque : `href="#top"` ramène en haut de la page. Si un élément de la page porte déjà `id="top"`, le lien mène à cet élément.

### Ouvrir dans un nouvel onglet

Sur certains sites, un clic sur un lien ouvre la page dans un nouvel onglet du navigateur, au lieu de remplacer la page actuelle. Ce n'est pas un hasard : c'est un choix du développeur du site, qui a ajouté un attribut `target` au lien. Ce qui ressemble à un bouton est d'ailleurs parfois un lien mis en forme avec du CSS.

`target="_blank"` ouvre le lien dans un nouvel onglet. On y ajoute `rel="noopener"` pour des raisons de sécurité : les navigateurs récents l'appliquent déjà par défaut, mais l'attribut protège aussi les plus anciens.

```html
<a href="https://github.com" target="_blank" rel="noopener">Mon GitHub (s'ouvre dans un nouvel onglet)</a>
```

À utiliser avec modération : un nouvel onglet peut désorienter, notamment les personnes qui utilisent un lecteur d'écran. Réserve-le aux cas où quitter la page ferait perdre quelque chose à l'utilisateur (un formulaire à moitié rempli, par exemple), et prévenir dans le texte du lien : « Mon GitHub (s'ouvre dans un nouvel onglet) ».

### Écrire un texte de lien explicite

Le texte d'un lien, c'est-à-dire le contenu de l'élément `<a>`, doit dire où il mène. C'est utile à tous les visiteurs :

- ceux qui parcourent la page repèrent les liens du regard : un texte qui décrit la destination les aide à trouver ce qu'ils cherchent ;
- certains visiteurs utilisent un lecteur d'écran, un logiciel qui lit à voix haute le contenu de la page, notamment les personnes aveugles ou malvoyantes. Il peut lister tous les liens d'une page, sans leur contexte : le texte doit donc se comprendre seul ;
- les moteurs de recherche utilisent aussi le texte des liens pour comprendre la page visée.

Rendre un site utilisable par tous s'appelle l'accessibilité : tu y reviendras au chapitre 16.

Par exemple :

- À éviter : « cliquez ici », « en savoir plus ».
- À préférer : « Lire la recette des crêpes », « Contacter l'auteur ».

### Aller plus loin avec `href` : lien vers une action

Jusqu'ici, `href` menait vers une page web ou vers une section de la page. Il peut aussi déclencher une action sur l'appareil du visiteur : écrire un e-mail, passer un appel, envoyer un message texte. Le début de la valeur de `href`, qu'on appelle le schéma, indique au navigateur ce qu'il doit faire du lien. Avec `https://`, il ouvre une page web. D'autres schémas déclenchent une action :

| Schéma | Usage | Exemple de valeur |
|---|---|---|
| `mailto:` | adresse e-mail, ouvre le logiciel de messagerie de l'utilisateur | `mailto:contact@example.com` |
| `tel:` | numéro de téléphone | `tel:+33100000000` |
| `sms:` | message texte (SMS) | `sms:+33100000000` |

```html
<a href="mailto:contact@example.com">Écrire un e-mail</a>
<a href="tel:+33100000000">Appeler</a>
<a href="sms:+33100000000">Envoyer un SMS</a>
```

Tu obtiens trois liens. Le clic déclenche l'action associée, mais le résultat dépend de l'appareil.

> Remarque : le comportement de ces liens dépend de l'appareil et de sa configuration, et un navigateur peut ne pas gérer certains schémas. Par exemple, pour `tel:`, un mobile compose le numéro, tandis qu'un ordinateur ouvre une application d'appels ou propose d'ajouter le numéro aux contacts. Teste toujours ces liens sur plusieurs appareils.

> Remarque : n'utilise pas `href="#"` ou `href="javascript:..."` pour faire un bouton. Un lien sert à aller vers une adresse valide. Pour déclencher une action sur la page, on utilise l'élément `<button>` (chapitre 05).

Références : [Création d'hyperliens](https://developer.mozilla.org/fr/docs/Learn_web_development/Core/Structuring_content/Creating_links), [élément `<a>`](https://developer.mozilla.org/fr/docs/Web/HTML/Element/a) et [attribut global `id`](https://developer.mozilla.org/fr/docs/Web/HTML/Global_attributes/id).

---

## 3. Les chemins relatifs

Un chemin relatif décrit où se trouve un fichier par rapport au fichier qui le mentionne. Prenons cette arborescence :

```text
recipes/
  index.html
  contact.html
  images/
    crepes.jpg
  pages/
    about.html
```

| Depuis | Vers | Chemin à écrire |
|---|---|---|
| `index.html` | `contact.html` (même dossier) | `contact.html` |
| `index.html` | `crepes.jpg` (sous-dossier) | `images/crepes.jpg` |
| `index.html` | `about.html` (sous-dossier) | `pages/about.html` |
| `pages/about.html` | `index.html` (dossier parent) | `../index.html` |
| `pages/about.html` | `crepes.jpg` | `../images/crepes.jpg` |

- Un nom seul désigne un fichier du même dossier.
- `dossier/fichier` descend dans un sous-dossier.
- `../` remonte d'un niveau.

> Remarque : le chemin se calcule depuis le fichier HTML qui contient le lien, pas depuis le dossier du projet. C'est la première cause de liens et d'images cassés.

---

## 4. Les images

L'élément `<img>` permet d'insérer une image dans la page. C'est un élément vide : il n'a ni contenu ni balise fermante. Il s'utilise avec quatre attributs, dont deux sont indispensables :

- `src` (indispensable) : le chemin du fichier image ;
- `alt` (indispensable) : le texte alternatif ;
- `width` et `height` (recommandés) : les dimensions en pixels. Elles permettent au navigateur de réserver la place avant le chargement, pour que la page ne saute pas.

```html
<img src="images/crepes.jpg" alt="Deux crêpes pliées en triangle et saupoudrées de sucre glace, sur une assiette bleue, avec des fraises et une feuille de menthe" width="800" height="600">
```

### Écrire un bon texte alternatif

Le texte `alt` s'affiche si l'image ne charge pas, et il est lu par les lecteurs d'écran. Pose-toi la question : quelle information l'image apporte-t-elle ?

- Image informative : décris ce qu'elle montre ou ce qu'elle apporte (« Deux crêpes pliées et saupoudrées de sucre glace »).
- Image décorative, qui n'apporte rien : écris `alt=""` (vide). Le lecteur d'écran l'ignore.
- Image qui est un lien ou un bouton : décris l'action (« Retour à l'accueil »), pas l'image.

N'écris pas « image de » ni « photo de » : le lecteur d'écran annonce déjà qu'il s'agit d'une image.

### Légender une image

Pour associer une légende à une image, on les regroupe dans un élément `<figure>` et on écrit la légende dans un `<figcaption>`.

```html
<figure>
  <img src="images/crepes.jpg" alt="Deux crêpes pliées en triangle et saupoudrées de sucre glace, sur une assiette bleue, avec des fraises et une feuille de menthe" width="800" height="600">
  <figcaption>Crêpes prêtes à servir.</figcaption>
</figure>
```

### Choisir un format

Une image est enregistrée dans un fichier dont le format (JPEG, PNG, SVG, WebP…) se reconnaît à l'extension (`.jpg`, `.png`, `.svg`, `.webp`). Le format détermine la façon dont l'image est stockée : son poids, sa qualité, et la possibilité d'avoir des zones transparentes.

Il en existe deux grandes familles. Les formats matriciels (JPEG, PNG, WebP) décrivent l'image par des pixels. Le SVG, lui, est un format vectoriel : il décrit l'image par des commandes de dessin, et reste net à toutes les tailles.

Pour réduire le poids, les formats compressent l'image. Le JPEG la compresse avec perte, c'est-à-dire en supprimant une partie de l'information : cela convient aux photos, mais peut dégrader les graphiques et les captures d'écran. Le PNG la compresse sans perte.

| Format | À utiliser pour |
|---|---|
| JPEG | photos |
| PNG | images avec transparence, captures d'écran |
| SVG | logos et icônes vectoriels (net à toutes les tailles) |
| WebP | photos et images avec transparence ; fichiers en général plus légers que le JPEG et le PNG |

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

Avec l'arborescence de la section 3, écris : (a) l'attribut `src` d'une image `logo.svg` rangée dans `images/`, utilisée depuis `index.html` ; (b) le même `src`, mais utilisé depuis `pages/about.html` ; (c) le lien depuis `pages/about.html` vers `contact.html`.

Critère : trois chemins exacts.

### Exercice 4 : choisir les textes alternatifs

Propose un attribut `alt` pour chacune de ces images : (a) une photo de tes crêpes, (b) un motif décoratif en bordure de page, (c) une icône de maison qui renvoie à l'accueil.

Critère : un texte descriptif pour (a), `alt=""` pour (b), un texte décrivant l'action pour (c).

### Exercice 5 : réparer une image cassée

Cette image ne s'affiche pas, alors que le fichier existe bien : il est rangé dans le dossier `images/` et s'appelle `tarte-aux-pommes.jpg`. Trouve les deux causes qui l'empêchent de s'afficher, et un défaut d'accessibilité.

```html
<img src="Images/Tarte aux pommes.JPG">
```

Critère : tu as identifié le problème de casse (majuscules et minuscules), le problème d'espaces, et l'absence de `alt`.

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

Chapitre suivant : 04, structurer une page.
