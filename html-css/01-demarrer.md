# 01. Démarrer

Durée estimée : 45 minutes
Prérequis : savoir créer un dossier et un fichier texte sur ton ordinateur

## Objectifs

À la fin de ce chapitre, tu sais :

- distinguer le rôle du HTML, du CSS et du JavaScript, et dire ce que signifie HTML ;
- expliquer comment une page arrive dans le navigateur (modèle client/serveur) et lire une URL ;
- installer un éditeur de code et un navigateur, créer le dossier du projet et nommer tes fichiers ;
- écrire et ouvrir une première page HTML, en local ;
- distinguer une balise, un élément et un attribut, et décrire les parties d'un document HTML (doctype, `html`, `head`, `body`) ;
- ouvrir les outils de développement et inspecter un élément.

---

## 1. Le web : trois langages

Quand tu ouvres une page web, tu vois du texte, des images, des couleurs, des boutons. Cet affichage est produit par un **navigateur** (Chrome ou Firefox, par exemple) : le programme qui lit les fichiers d'une page et les affiche. Ces fichiers sont écrits dans trois langages, qui se partagent le travail. On peut les comparer au corps humain :

- le **HTML** est le squelette : il donne sa structure à la page et décrit son contenu (titres, paragraphes, listes, liens, images) ;
- le **CSS** est l'apparence, comme la peau et les vêtements d'un corps : il décrit les couleurs, les tailles et la mise en page. On peut changer de tenue sans changer de squelette, et c'est pareil ici : on peut souvent refaire l'apparence d'une page sans toucher à sa structure ;
- le **JavaScript** est le cerveau : il décrit le comportement (un menu qui s'ouvre, un message qui apparaît au clic).

> **[ILLUSTRATION ch01-1]** Trois corps côte à côte, dans le même style de dessin, sans logo : un squelette (HTML), un personnage habillé (CSS), un corps montrant le cerveau et le système nerveux (JavaScript). Sous chacun, le nom du langage et son rôle en un mot : « structure », « apparence », « comportement ». Texte alternatif : « Trois silhouettes : un squelette pour le HTML, qui donne la structure ; un personnage habillé pour le CSS, qui donne l'apparence ; un cerveau et ses nerfs pour le JavaScript, qui donne le comportement. »

Le HTML et le CSS suffisent pour réaliser un site complet et accessible : le JavaScript n'est pas indispensable pour commencer, et il n'est pas l'objet de ce cours. Tu verras le HTML aux chapitres 01 à 06, le CSS aux chapitres 07 à 14, puis l'accessibilité (chapitre 15) et la qualité du résultat (chapitre 16). Tout au long du cours, tu construis un petit site de recettes. Le détail de ce que tu vas construire est dans le [sommaire](./00-sommaire.md).

### Le HTML, un langage de balisage

HTML est l'abréviation de *HyperText Markup Language*, en français « langage de balisage d'hypertexte ».

- Un **hypertexte** est un texte qui contient des liens vers d'autres textes. C'est ce qui permet de passer d'une page à une autre.
- Un **langage de balisage** sert à marquer un contenu pour dire ce que chaque morceau représente : un titre, un paragraphe, une image. Ces marques s'appellent des balises, tu les découvres à la section 5.

Le HTML décrit donc la structure et le sens d'un contenu, pas son apparence.

### Un peu d'histoire

- 1990 et 1991 : Tim Berners-Lee imagine l'hypertexte pour le web, puis en fait un langage de balisage, inspiré du SGML, un langage plus ancien.
- 1995 : HTML 2.0, première version définie officiellement par l'IETF, un organisme qui standardise les protocoles d'Internet.
- 1997 et 1999 : le W3C (*World Wide Web Consortium*), une organisation internationale à but non lucratif, fondée en 1994 par Tim Berners-Lee, publie HTML 3.2, puis HTML 4.0. Elle développe des standards ouverts pour le Web, dont le CSS que tu verras à partir du chapitre 07.
- 2004 : le WHATWG (*Web Hypertext Application Technology Working Group*) est créé par des personnes d'Apple, de la Mozilla Foundation et d'Opera, inquiètes de l'orientation prise par le W3C avec le XHTML et de son faible intérêt pour le HTML.
- 2014 : le standard HTML5 est publié. Le « 5 » désigne surtout un ensemble de technologies modernes du web.
- Aujourd'hui : le HTML évolue en continu, sans numéro de version. La référence s'appelle le HTML Living Standard.

Cette histoire t'aidera à comprendre pourquoi certains tutoriels anciens parlent de HTML 4 ou de XHTML : ils décrivent un état du langage qui a changé.

Référence : [Syntaxe de base du HTML](https://developer.mozilla.org/fr/docs/Learn_web_development/Core/Structuring_content/Basic_HTML_syntax).

---

## 2. Comment une page arrive jusqu'à toi

Une page web n'est pas stockée sur ton ordinateur : elle se trouve ailleurs, et ton navigateur va la chercher. Ce fonctionnement s'appelle le modèle client/serveur.

- Le **client** est ton appareil (ordinateur, téléphone) et son navigateur : c'est lui qui demande la page.
- Le **serveur** est un ordinateur qui stocke les fichiers d'un site et les envoie à qui les demande.

Dans ce cours, les sites sont faits de fichiers que le serveur envoie tels quels. D'autres sites fabriquent leurs pages au moment de la demande : ce n'est pas l'objet de ce cours.

### L'adresse d'une page : l'URL

Pour demander une page, le navigateur a besoin de son adresse. Cette adresse s'appelle une **URL** (*Uniform Resource Locator*, « localisateur uniforme de ressource ») : elle désigne une ressource unique sur internet (une page, une image...). Elle se lit en plusieurs parties :

```
https://www.example.com/recipes/index.html
```

- `https` : le protocole, qui indique au navigateur comment demander la ressource ;
- `www.example.com` : le nom de domaine, un nom lisible qui désigne le serveur. Derrière ce nom, le serveur est en réalité joint par une adresse numérique, l'adresse IP (*Internet Protocol*) : tu n'as pas besoin de la connaître pour la suite ;
- `/recipes/index.html` : le chemin, qui indique où se trouve la ressource sur ce serveur.

Dans le site de recettes que tu vas construire, le chemin d'une page sera son emplacement dans le dossier du projet : ici, le fichier `index.html` dans le dossier `recipes`. Sur certains sites, le serveur construit la page autrement, et le chemin ne correspond plus à un fichier.

Une URL peut aussi contenir un numéro de port, placé après le nom de domaine et précédé de `:`, et se terminer par un `#` suivi d'un identifiant (chapitre 03) ou par des paramètres (chapitre 05).

**Essaie :** ouvre un site de ton choix. Clique dans la barre d'adresse pour l'afficher en entier (certains navigateurs en masquent le début), puis repère le protocole, le nom de domaine et le chemin.

### Le trajet d'une page

Quand tu saisis une URL, voici ce qui se passe :

1. le navigateur retrouve le serveur grâce au nom de domaine (un service d'annuaire, le DNS, *Domain Name System*, fait le lien avec l'adresse numérique du serveur) ;
2. il envoie une requête au serveur pour lui demander la page. Cet échange suit des règles communes, un protocole appelé HTTP (*HyperText Transfer Protocol*) ; HTTPS en est la version sécurisée ;
3. le serveur répond en envoyant les fichiers : le code (HTML, CSS...) et le reste (images...) ;
4. le navigateur assemble ces fichiers et affiche la page.

> **[ILLUSTRATION ch01-2]** Schéma de gauche à droite : à gauche, le client (un ordinateur avec un navigateur) ; à droite, le serveur, avec un dossier `recipes` contenant `index.html` et une image. Trois flèches numérotées : 1 du client vers le serveur (« requête : donne-moi `/recipes/index.html` »), 2 du serveur vers le client (« réponse : les fichiers de la page »), 3 sur le client (« le navigateur assemble les fichiers et affiche la page »). Ni API ni base de données. Texte alternatif : « Le navigateur envoie une requête au serveur, reçoit en réponse les fichiers de la page, puis les assemble et les affiche. »

Retiens la répartition des rôles : le serveur stocke et envoie, le navigateur interprète et affiche. Ton code HTML sera lu par le navigateur de chaque visiteur.

### En local ou en ligne

Travailler **en local**, c'est travailler avec des fichiers qui se trouvent sur ton ordinateur, sans serveur distant. Un site est **en ligne** quand ses fichiers sont stockés sur un serveur accessible par internet. Pour l'instant, tu travailles en local. La mise en ligne n'est pas traitée dans ce cours.

> À savoir : le « cloud » (le nuage) n'a rien de mystérieux. Il désigne des ressources informatiques (stockage, puissance de calcul, applications) hébergées sur des serveurs distants, que l'on utilise par internet, à la demande. Quand tu enregistres une photo « dans le cloud », ton fichier est stocké sur un serveur distant, et ton appareil le récupère quand tu en as besoin, comme ton navigateur récupère une page.

Référence : [Comment fonctionne le web](https://developer.mozilla.org/fr/docs/Learn_web_development/Getting_started/Web_standards/How_the_web_works) et [Qu'est-ce qu'une URL ?](https://developer.mozilla.org/fr/docs/Learn_web_development/Howto/Web_mechanics/What_is_a_URL).

---

## 3. Mettre en place l'environnement de travail

Pour écrire et tester des pages, il te faut deux outils : un éditeur de code, dans lequel tu écris, et un navigateur, qui affiche le résultat.

### L'éditeur de code

Un éditeur de code est un programme qui sert à écrire et à modifier du code. Il reconnaît le type d'un fichier grâce à son extension et colore le code pour le rendre plus lisible. Dans ce cours, on utilise Visual Studio Code (VS Code), de Microsoft : il est gratuit, il existe pour Windows, macOS et Linux, et des extensions lui ajoutent des fonctions.

Voici comment l'installer :

1. Va sur la [page de téléchargement officielle de VS Code](https://code.visualstudio.com/download).
2. Choisis la version qui correspond à ton système d'exploitation : Windows, macOS ou Linux.
3. Lance le fichier téléchargé et suis les étapes de l'installation.

> À savoir : VS Code n'est pas le seul éditeur de code. On trouve aussi, par exemple, Sublime Text, Notepad++ (réservé à Windows) ou les éditeurs de la suite JetBrains, comme WebStorm. Le choix est une question de préférence : un fichier HTML est un simple fichier texte, que n'importe lequel de ces éditeurs sait écrire.

### Le navigateur

Le navigateur, présenté à la section 1, affiche le résultat de ton code. Dans ce cours, le navigateur de référence est [Chrome](https://www.google.com/chrome/) : c'est le navigateur le plus utilisé dans le monde (66 % des usages en septembre 2026, d'après [StatCounter](https://gs.statcounter.com/browser-market-share)). Les explications et les captures d'écran des outils de développement s'appuient sur lui.

Installe aussi au minimum un autre navigateur, par exemple [Firefox](https://www.firefox.com/fr/). Un même site peut s'afficher un peu différemment d'un navigateur à l'autre, et on ne le remarque qu'en testant dans plusieurs. Les outils de développement présentés à la fin du chapitre existent dans tous les navigateurs : leur aspect et certains libellés diffèrent, mais on y trouve les mêmes fonctions.

### Dossiers, fichiers et extensions

Ton ordinateur range tout dans des **dossiers**, qui peuvent contenir des fichiers et d'autres dossiers (des sous-dossiers). Un site web se range de la même façon : tous ses fichiers vivent dans un seul dossier, appelé `recipes/` dans notre projet. L'organisation de ce dossier se retrouve dans les adresses (section 2) : le fichier `index.html` placé dans le dossier `recipes/` correspond au chemin `/recipes/index.html`.

Chaque **fichier** a un nom en deux parties, séparées par un point : `index.html`. Ce qui précède le point est le nom (`index`), ce qui suit est l'**extension** (`html`). L'extension indique le type de fichier, donc le programme qui saura l'ouvrir : `.html` pour une page web, `.jpg` pour une image, `.txt` pour un texte brut. Ton éditeur s'en sert aussi pour colorer ton code. Si tu l'oublies ou la changes, le fichier ne sera plus reconnu comme une page web.

Le nom `index.html` n'est pas choisi au hasard : c'est le nom habituel de la page d'accueil d'un site.

**Nommer ses fichiers et ses dossiers.** Les espaces, les accents et les majuscules causent des bogues dans les adresses web, et de nombreux serveurs distinguent majuscules et minuscules. On écrit donc des noms en minuscules, sans accents ni espaces. Quand un nom contient plusieurs mots, il faut décider comment les relier. Trois conventions sont courantes :

| Convention | Principe | Exemple |
|---|---|---|
| **kebab case** | des mots en minuscules, séparés par des tirets | `ma-page.html` |
| **camel case** (« casse de chameau ») | une majuscule au début de chaque mot, sauf éventuellement le premier | `maPage` |
| **snake case** | des mots en minuscules, séparés par des tirets bas (`_`) | `ma_page` |

HTML et CSS écrivent leurs propres noms en kebab case : les propriétés (`background-color`, `font-family`) et certains attributs (`aria-label`). C'est la convention de ce cours pour les fichiers et, plus tard, pour les `id` et les classes. Le camel case est la convention des variables en JavaScript, et le snake case celle de Python et de Rust : tu les rencontreras si tu apprends ces langages.

Référence : [Gérer les fichiers](https://developer.mozilla.org/fr/docs/Learn_web_development/Getting_started/Environment_setup/Dealing_with_files) et le glossaire MDN : [kebab case](https://developer.mozilla.org/fr/docs/Glossary/Kebab_case), [camel case](https://developer.mozilla.org/fr/docs/Glossary/Camel_case), [snake case](https://developer.mozilla.org/fr/docs/Glossary/Snake_case).

### Le dossier du projet

1. Crée un dossier `recipes/` sur ton bureau ou dans un dossier de ton ordinateur (par exemple Documents). Retiens bien où tu l'as placé.
2. Ouvre ce dossier dans VS Code : lance VS Code, puis dans le menu, choisis « File » > « Open Folder » (« Fichier » > « Ouvrir un dossier » si ton interface est en français) et sélectionne le dossier `recipes/`.
3. Crée un fichier `index.html` dedans : dans l'explorateur de VS Code (la colonne de gauche), fais un clic droit dans la zone du dossier, choisis « New File » (« Nouveau fichier » si ton interface est en français), puis tape le nom complet du fichier, `index.html`, avec son extension (la partie `.html` à la fin), et valide avec Entrée.

> **[CAPTURE ch01-1]** VS Code : l'explorateur (colonne de gauche) avec le dossier `recipes` et le menu « New File » ouvert, ce menu entouré.

Selon ton système, tu peux aussi faire un clic droit sur le dossier, puis « Ouvrir avec » et choisir VS Code. Cette option n'apparaît pas toujours.

Tu peux aussi créer le fichier par le menu « File » > « New File ». Si VS Code te demande un nom, tape `index.html`. Sinon, enregistre le fichier avec `Ctrl + S` (`Cmd + S` sous macOS) et donne-lui ce nom.

> Remarque : sous Windows, l'explorateur de fichiers masque parfois les extensions. Si tu crées ou renommes un fichier depuis l'explorateur, vérifie que son nom est bien `index.html` et pas `index.html.txt` (ou `index` tout court). Pour afficher les extensions : dans l'explorateur, menu « Affichage » > « Afficher » > « Extensions de noms de fichiers ».

---

## 4. Ta première page

Tu vas écrire ta première page dans `recipes/index.html`. Tu n'as pas besoin de comprendre le code tout de suite : la section 5 l'explique. Tape-le au lieu de le copier-coller : tu retiens mieux, et tu rencontres tes premières fautes de frappe en conditions réelles.

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
  </head>
  <body>
    <h1>Hello World!</h1>
  </body>
</html>
```

> Astuce : VS Code intègre Emmet, un outil de raccourcis pour écrire du HTML plus vite. Dans un fichier `.html` vide, tape `!` : VS Code affiche une suggestion, valide-la avec Entrée ou Tab, et la structure de base d'une page est insérée automatiquement. Tu obtiens une page très proche de celle ci-dessus, avec une indentation parfois différente. Pense ensuite à adapter la langue (`lang`) et le titre (`<title>`) à ta page. Pour cette première fois, tape quand même le code à la main : tu le retiens mieux. Tu utiliseras le raccourci ensuite.

### Ouvrir la page dans le navigateur

Enregistre le fichier dans ton éditeur, puis ouvre-le dans ton navigateur : dans l'explorateur de fichiers de ton ordinateur, double-clique sur `index.html`. Tu vois le titre « Hello World! », et l'onglet du navigateur affiche « Document ».

Regarde la barre d'adresse du navigateur : c'est une URL (section 2). Elle commence par `file:///`, le protocole qui dit au navigateur de lire un fichier de ton ordinateur, suivi du chemin de ce fichier, par exemple `file:///C:/Users/toi/Documents/recipes/index.html` (le début varie selon ton système). Il n'y a pas de serveur : le navigateur lit directement le fichier sur ton disque, sans passer par internet.

À chaque modification du code, il faut recommencer : enregistrer dans l'éditeur, puis recharger la page dans le navigateur avec son bouton de rechargement.

### Un raccourci : Live Server

Modifier le fichier, sauvegarder, recharger le navigateur, modifier, sauvegarder, recharger, ... Ce va-et-vient devient vite répétitif. Pour éviter tout ce processus, on peut se servir de l'extension Live Server de VS Code. Elle est gratuite et permet de recharger la page automatiquement à chaque enregistrement. C'est un raccourci : elle ne change pas la façon dont le HTML fonctionne.

1. Dans VS Code, ouvre la vue des extensions (l'icône dans la barre latérale, ou `Ctrl + Maj + X` sous Windows et Linux, `Cmd + Maj + X` sous macOS).
2. Cherche « Live Server » et clique sur « Install » pour l'extension publiée par Ritwick Dey.
3. Fais un clic droit sur `index.html` dans l'explorateur de VS Code, puis choisis « Open with Live Server ».

> **[CAPTURE ch01-2]** VS Code : la vue des extensions avec « Live Server » dans les résultats de recherche et le bouton « Install » indiqué par une flèche.

Ta page s'ouvre dans le navigateur. Modifie le code et enregistre : la page se met à jour d'elle-même.

Regarde la barre d'adresse du navigateur. Avec le double-clic, elle affichait `file:///` suivi du chemin du fichier. Avec Live Server, elle affiche une adresse comme `http://127.0.0.1:5500/` (le numéro peut être différent chez toi). Live Server démarre en effet un petit serveur web sur ton ordinateur, et c'est ce serveur qui envoie la page au navigateur, comme le ferait un vrai site en ligne. Cette adresse se lit comme l'URL de la section 2 :

- `http` : le protocole, cette fois un serveur répond ;
- `127.0.0.1` : l'adresse IP de ton propre ordinateur, puisque le serveur de Live Server tourne chez toi. `localhost` est le nom qui désigne la même adresse : selon ta configuration, tu verras l'un ou l'autre, et les deux fonctionnent ;
- `5500` : le numéro de port, placé après `:`. C'est la « porte » technique par laquelle le serveur reçoit les demandes. Ce numéro peut être autre chez toi : note celui que ton navigateur affiche ;
- `/` : le chemin, qui part de la racine du serveur, c'est-à-dire du dossier ouvert dans VS Code. Quand l'adresse ne nomme aucun fichier, Live Server envoie le fichier `index.html` de ce dossier.

> **[CAPTURE ch01-3]** Deux barres d'adresse de Chrome l'une sous l'autre : `file:///…/index.html` et `127.0.0.1:5500/`, le début de chaque adresse entouré.

**Essaie :**

1. Dans `recipes/`, crée un dossier `pages`. Dedans, crée un fichier `contact.html` avec le code de `index.html`, en remplaçant le texte du `<h1>` par « Contact ».
2. Dans la barre d'adresse, saisis `127.0.0.1:5500/pages/contact.html` : la page « Contact » s'affiche. Le chemin de l'adresse suit les dossiers de ton projet.
3. Supprime le dossier `pages` pour revenir à l'état initial.

Référence : [Qu'est-ce qu'une URL ?](https://developer.mozilla.org/fr/docs/Learn_web_development/Howto/Web_mechanics/What_is_a_URL).

---

## 5. Lire un document HTML

Tu as tapé du code, et le navigateur en a fait une page. Cette section t'apprend à le lire.

### Balises, éléments, attributs

Reprends la ligne du titre de ta page :

```html
<h1>Hello World!</h1>
```

- `<h1>` est une **balise** ouvrante et `</h1>` une balise fermante. Une balise est du code écrit entre chevrons : la première ouvre un titre, la seconde le ferme (le `/` indique la fermeture) ;
- `Hello World!` est le contenu ;
- l'ensemble formé par la balise ouvrante, le contenu et la balise fermante s'appelle un **élément**.

Les balises ne sont pas affichées : elles disent au navigateur ce que représente le texte qu'elles entourent. C'est en lisant les balises que le navigateur comprend la structure de la page.

Un **attribut** apporte une information supplémentaire à la balise ouvrante : on l'écrit avec un nom, puis `=`, puis une valeur entre guillemets. Dans ton code, `<html lang="en">` contient l'attribut `lang`, dont la valeur `en` indique la langue du contenu.

**Essaie :** dans `index.html`, ajoute la ligne `<p>Mon premier paragraphe</p>` sous le `<h1>`, enregistre et recharge la page : le paragraphe apparaît sous le titre. Supprime la ligne pour revenir à l'état initial.

Certains éléments n'ont pas de contenu et pas de balise fermante, comme `<meta>`, `<img>` ou `<br>`. On les appelle des éléments vides (*void elements* en anglais). Tu rencontreras aussi l'expression « balise orpheline », courante en français : elle désigne les mêmes éléments, en insistant sur l'absence de balise fermante. Dans ce cours, on utilise le terme officiel : élément vide.

Références : [Syntaxe de base du HTML](https://developer.mozilla.org/fr/docs/Learn_web_development/Core/Structuring_content/Basic_HTML_syntax) et [élément vide](https://developer.mozilla.org/fr/docs/Glossary/Void_element).

### Les parties d'un document

Voici le rôle de chaque ligne de ta première page :

| Ligne | Rôle |
|---|---|
| `<!DOCTYPE html>` | indique au navigateur que le document est en HTML moderne |
| `<html lang="en">` | élément racine ; `lang` donne la langue du contenu (utile aux lecteurs d'écran et aux moteurs de recherche) : `en` pour l'anglais, `fr` pour le français |
| `<head>` | informations sur la page, non affichées dans la page |
| `<meta charset="utf-8">` | encodage des caractères : indique au navigateur comment lire les caractères du fichier, accents compris ; selon le navigateur et la façon dont la page est servie, les accents peuvent s'afficher correctement même sans cette ligne, mais ne compte pas dessus |
| `<meta name="viewport" ...>` | demande au mobile d'afficher la page à sa vraie largeur (voir le chapitre 13) |
| `<title>` | titre de l'onglet et des résultats de recherche |
| `<body>` | tout ce qui est affiché dans la page |

**Essaie :** dans `index.html`, remplace le texte de `<title>` par « Ma première page », enregistre et recharge : l'onglet du navigateur affiche le nouveau titre, mais la page n'a pas changé. Remets « Document » pour revenir à l'état initial.

### Imbrication et indentation

**Imbriquer** du code, c'est placer un élément à l'intérieur d'un autre, comme des poupées russes. Dans l'exemple ci-dessous, l'élément `<strong>` est placé dans l'élément `<p>`. La règle : l'élément placé à l'intérieur doit être fermé avant l'élément qui le contient.

```html
<!-- Correct -->
<p>Texte avec un mot <strong>important</strong>.</p>

<!-- Incorrect : les balises se chevauchent -->
<p>Texte avec un mot <strong>important.</p></strong>
```

Quand les éléments se chevauchent, le navigateur doit deviner ton intention, ce qui donne parfois des résultats inattendus.

**Indenter** du code, c'est décaler le début des lignes vers la droite avec des espaces. On décale de deux espaces à chaque niveau d'imbrication : un élément placé dans un autre est donc un peu plus à droite que lui.

```html
<body>
  <p>Texte avec un mot <strong>important</strong>.</p>
</body>
```

L'indentation n'est pas obligatoire pour le navigateur, qui ignore les espaces en trop. Mais elle montre d'un coup d'œil quel élément est dans quel autre : c'est indispensable pour toi, quand tu relis ton code.

**Essaie :** dans `index.html`, supprime les espaces au début des lignes situées dans le `<body>`, enregistre et recharge : la page est identique. Annule ta modification avec `Ctrl + Z` pour revenir à l'état initial.

### Commentaires

Un commentaire est une note écrite dans le code, destinée aux personnes qui lisent le code, pas aux visiteurs du site. Le navigateur l'ignore : il n'apparaît pas dans la page. On s'en sert pour expliquer une partie du code, laisser un rappel pour plus tard, ou désactiver temporairement un morceau de code sans le supprimer.

En HTML, un commentaire commence par `<!--` et se termine par `-->`. Tout ce qui se trouve entre les deux est ignoré, sur une ou plusieurs lignes.

```html
<!-- Ce texte n'est pas affiché dans la page -->
```

Un commentaire reste visible dans le code source de la page : n'y écris jamais d'information confidentielle.

**Essaie :** dans `index.html`, ajoute `<!--` juste avant `<h1>` et `-->` juste après `</h1>`, enregistre et recharge la page : le titre a disparu. Supprime les deux marques, enregistre et recharge : le titre revient.

---

## 6. Les outils de développement (dev tools)

Tous les navigateurs intègrent des outils pour examiner une page : les outils de développement, appelés en anglais *developer tools*, ou plus simplement « dev tools ». Ouvre-les avec la touche `F12`, ou par clic droit sur un élément puis « Inspecter ». Sous macOS, dans Chrome, le raccourci est `Cmd + Option + I` (il a pu changer selon les versions : en cas de doute, utilise le clic droit puis « Inspecter »).

> **[CAPTURE ch01-4]** Chrome avec les outils de développement ouverts sur la page de recettes : la page, le panneau des éléments (HTML) et le panneau des styles, numérotés de 1 à 3.

> **[CAPTURE ch01-5]** Le menu contextuel de Chrome sur le titre de la page, avec l'entrée « Inspecter » entourée.

**Essaie :**

1. Clic droit sur le titre de ta page, puis « Inspecter ».
2. Dans le panneau des éléments, double-clique sur le texte du titre et change-le.
3. Observe la page : le titre a changé à l'écran.
4. Recharge la page : le changement disparaît.

Ce que tu viens de modifier s'appelle le **DOM** (Document Object Model). Quand le navigateur lit ton fichier HTML, il construit en mémoire une représentation de la page sous forme d'arbre : chaque élément y est imbriqué dans son parent (`<html>` contient `<head>` et `<body>`, qui contiennent à leur tour d'autres éléments). Il s'appuie ensuite sur cet arbre pour afficher la page. Le panneau des éléments de l'inspecteur montre cet arbre, et non ton fichier : c'est pourquoi la modification disparaît au rechargement, puisque le navigateur relit alors ton fichier et reconstruit le DOM.

Ces outils modifient seulement ce que le navigateur affiche, pas ton fichier. Tu les utiliseras sans cesse : pour comprendre la structure d'une page, tester un style, ou chercher une erreur (chapitres 07 à 16).

Références : [Qu'est-ce que sont les outils de développement ?](https://developer.mozilla.org/fr/docs/Learn_web_development/Howto/Tools_and_setup/What_are_browser_developer_tools) et [Introduction au DOM](https://developer.mozilla.org/fr/docs/Web/API/Document_Object_Model/Introduction).

---

## À toi de jouer

Les solutions sont dans le fichier [corrigés du chapitre 01](./corriges/01-demarrer.md) : essaie d'abord sans.

### Exercice 1 : une page à toi

*Section(s) associée(s) : [4. Ta première page](#4-ta-première-page) et [5. Lire un document HTML](#5-lire-un-document-html).*

Dans le dossier `recipes/`, à côté de `index.html`, crée un fichier `essai.html`. Écris-y une page en français sur ton plat préféré, avec un titre d'onglet, un titre et deux paragraphes.

Critère : l'onglet affiche ton titre ; la page affiche un titre et deux paragraphes ; l'attribut `lang` correspond à la langue du texte.

### Exercice 2 : trouver les fautes

*Section(s) associée(s) : [Imbrication et indentation](#imbrication-et-indentation) et [Les parties d'un document](#les-parties-dun-document).*

Ce code ne s'affiche pas comme prévu. Corrige-le.

```html
<!DOCTYPE html>
<html lang="fr">
  <head>
  </head>
  <body>
    <h1>Mes <strong>plats</h1> du dimanche</strong>
    <p>Une soupe maison.</p>
  </body>
</html>
```

Le code ci-dessus n'est pas figé : tu peux le modifier ou en supprimer des parties pour obtenir le résultat attendu.

Critère : l'onglet affiche « Mon dimanche » ; le texte « Mes plats du dimanche » s'affiche en grand, sur une seule ligne ; les balises sont fermées dans le bon ordre.

### Exercice 3 : lire la structure

*Section(s) associée(s) : [Les parties d'un document](#les-parties-dun-document).*

Sans exécuter le code, indique si chaque élément appartient au `<head>` ou au `<body>` : le titre de l'onglet, le texte du `<h1>`, l'encodage des caractères, un paragraphe `<p>`.

Critère : quatre réponses justifiées en une phrase.

### Exercice 4 : inspecter une page

*Section(s) associée(s) : [6. Les outils de développement (dev tools)](#6-les-outils-de-développement-dev-tools).*

Ouvre n'importe quel site, inspecte son titre principal avec les outils de développement et relève le nom de sa balise et ses attributs, avec leur valeur, s'il en a.

Critère : tu as nommé la balise du titre principal et noté ses attributs avec leur valeur, ou constaté qu'elle n'en a pas.

### Exercice 5 : décomposer une URL

*Section(s) associée(s) : [L'adresse d'une page : l'URL](#ladresse-dune-page--lurl).*

Voici une URL : `https://recettes.example.fr/desserts/gateau-yaourt.html`. Relève son protocole, son nom de domaine et son chemin, puis dis dans quel dossier et sous quel nom se trouve le fichier sur le serveur, en supposant que le site est fait de fichiers.

Critère : les trois parties sont relevées, avec le nom du dossier et du fichier.

### Exercice 6 : nommer ses fichiers

*Section(s) associée(s) : [Dossiers, fichiers et extensions](#dossiers-fichiers-et-extensions).*

Voici quatre noms de fichiers : `Ma Recette Crêpes.HTML`, `Photo Été.JPG`, `pageContact.html`, `index final.html`. Réécris-les, dans un fichier texte ou sur papier, pour qu'ils respectent les habitudes de nommage du cours.

Critère : les quatre noms ne contiennent ni majuscule, ni accent, ni espace, et les mots y sont séparés de la même façon ; les extensions sont conservées.

---

## Erreurs fréquentes

| Symptôme | Cause probable | Vérification |
|---|---|---|
| Les accents s'affichent mal (`Ã©`) | `<meta charset="utf-8">` absent (cela peut arriver selon le navigateur et la façon dont la page est servie), ou fichier enregistré dans un autre encodage | contrôle la ligne dans le `<head>` et l'encodage du fichier dans l'éditeur |
| La page affiche le code source brut | le fichier est enregistré en `.txt` (extension masquée) | active l'affichage des extensions de fichiers et renomme en `.html` |
| Un changement n'apparaît pas | fichier non enregistré, ou page non rechargée | enregistre (`Ctrl+S`) puis recharge la page |
| La suite de la page est en gras ou décalée | balise fermante oubliée | regarde l'indentation : un élément mal fermé la décale |

---

## Récapitulatif et auto-évaluation

À retenir :

- le HTML structure le contenu, le CSS lui donne son apparence, le JavaScript son comportement ;
- le serveur stocke et envoie les fichiers d'un site, le navigateur (le client) les demande, les interprète et les affiche ;
- une URL se lit en trois parties : le protocole, le nom de domaine et le chemin ;
- travailler en local, c'est utiliser des fichiers situés sur ton ordinateur ; un site est en ligne quand ses fichiers sont sur un serveur accessible par internet ;
- on nomme les fichiers et les dossiers en minuscules, sans accent ni espace, en kebab case ;
- un document HTML a un `<head>` (informations) et un `<body>` (contenu visible) ;
- un élément se compose de balises, d'attributs et d'un contenu ;
- on indente le code pour rendre la structure lisible ;
- les outils de développement permettent d'examiner et de tester une page.

Questions pour t'auto-évaluer (réponses dans le fichier de corrigés) :

1. Quelle est la différence entre le HTML et le CSS ?
2. À quoi sert `<meta charset="utf-8">` ?
3. Qu'est-ce qu'un attribut ? Donne un exemple.
4. Pourquoi une modification faite dans l'inspecteur disparaît-elle au rechargement ?
5. Pourquoi nomme-t-on le fichier d'accueil `index.html` ?
6. Quels rôles jouent le client et le serveur quand tu ouvres une page web ?
7. Dans l'URL `https://www.example.com/recipes/index.html`, quelle partie est le chemin, et que désigne-t-il ?
8. Comment écrit-on `Ma Page Contact.HTML` en kebab case, avec les bonnes habitudes de nommage ?

---

Chapitre suivant : 02, le texte en HTML (titres, paragraphes, listes).
