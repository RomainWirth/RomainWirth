# 01. Démarrer

Durée estimée : 45 minutes
Prérequis : savoir créer un dossier et un fichier texte sur ton ordinateur

## Objectifs

À la fin de ce chapitre, tu sais :

- expliquer à quoi servent le HTML et le navigateur ;
- expliquer comment une page arrive dans le navigateur (modèle client/serveur) ;
- expliquer ce que signifie HTML et ce qu'est une balise ;
- préparer un dossier de projet et un éditeur de code ;
- écrire et ouvrir une première page HTML ;
- décrire les parties d'un document HTML (doctype, `html`, `head`, `body`) ;
- ouvrir les outils de développement et inspecter un élément.

---

## 1. Le point de départ

Une page web est un fichier texte que le navigateur lit pour afficher un résultat. Trois langages se partagent le travail :

- le HTML décrit la structure et le contenu (titres, paragraphes, liens, images) ;
- le CSS décrit l'apparence (couleurs, tailles, mise en page) ;
- le JavaScript décrit le comportement (ce n'est pas l'objet de ce cours).

Ce cours commence par le HTML (chapitres 01 à 06), puis le CSS (chapitres 07 à 13) et la qualité du résultat (chapitre 16). Tout au long des chapitres 01 à 06, tu construis le HTML d'un petit site de recettes.

Référence : [Syntaxe de base du HTML](https://developer.mozilla.org/fr/docs/Learn_web_development/Core/Structuring_content/Basic_HTML_syntax). Pour consulter la norme elle-même, tu peux ouvrir le [HTML Standard](https://html.spec.whatwg.org/multipage/) (en anglais) : elle est très technique, la documentation de MDN est plus simple à lire.

---

## 2. Le HTML en bref

Le HTML est un langage qui permet de structurer une page d'un site web. L'acronyme HTML est tiré de l'anglais et veut dire *HyperText Markup Language*. Cela signifie en français « langage de balisage d'hypertexte ».

- Un hypertexte est un texte qui contient des liens vers d'autres textes. C'est ce qui permet de passer d'une page à une autre.
- Un langage de balisage ne sert pas à faire des calculs : il sert à marquer un contenu avec des balises, qui disent ce que chaque morceau représente (un titre, un paragraphe, une image).

### Un peu d'histoire

- 1990 et 1991 : Tim Berners-Lee imagine l'hypertexte pour le web, puis en fait un langage de balisage, inspiré du SGML, un langage plus ancien.
- 1995 : HTML 2.0, première version définie officiellement par l'IETF, un organisme qui standardise les protocoles d'Internet.
- 1997 et 1999 : le W3C (*World Wide Web Consortium*), une organisation internationale à but non lucratif, fondée en 1994 par Tim Berners-Lee, publie HTML 3.2, puis HTML 4.0. Elle développe des standards ouverts pour le Web, dont le CSS que tu verras à partir du chapitre 07.
- 2004 : le WHATWG (*Web Hypertext Application Technology Working Group*) est créé par des personnes d'Apple, de la Mozilla Foundation et d'Opera, inquiètes de l'orientation prise par le W3C avec le XHTML et de son faible intérêt pour le HTML.
- 2014 : le standard HTML5 est publié. Le « 5 » désigne surtout un ensemble de technologies modernes du web.
- Aujourd'hui : le HTML évolue en continu, sans numéro de version. La référence s'appelle le HTML Living Standard.

Cette histoire t'aidera à comprendre pourquoi certains tutoriels anciens parlent de HTML 4 ou de XHTML : ils décrivent un état du langage qui a changé.

### Un langage de balises

Un contenu HTML est du texte entouré de balises. Le navigateur lit ce code et l'interprète : il repère les balises pour comprendre la structure de la page (ceci est un titre, ceci est un paragraphe), puis affiche le résultat sous une forme lisible pour un être humain.

Une balise s'écrit entre chevrons : `<p>` ouvre un paragraphe, `</p>` le ferme. Les balises ne sont pas affichées : elles donnent une signification au texte qu'elles entourent.

Le HTML décrit donc la structure et le sens du contenu, pas son apparence. La mise en forme (couleurs, tailles, disposition) relève d'un autre langage, le CSS, que tu découvriras au chapitre 07.

Pour t'en souvenir, pense au corps humain : le HTML est le squelette, qui donne sa structure à la page. Le CSS est ce qui l'habille : couleurs, tailles, disposition. On peut changer de vêtements sans changer de squelette, et c'est pareil ici.

Référence : [Les bases de la syntaxe HTML](https://developer.mozilla.org/fr/docs/Learn_web_development/Core/Structuring_content/Basic_HTML_syntax).

### Client et serveur : comment une page arrive jusqu'à toi

Une page web ne vit pas sur ton ordinateur : elle est stockée ailleurs, et ton navigateur va la chercher. Ce fonctionnement s'appelle le modèle client/serveur :

- le **client** est ton appareil (ordinateur, téléphone) et son navigateur : c'est lui qui demande la page ;
- le **serveur** est un ordinateur qui stocke les fichiers d'un site et les envoie à qui les demande.

Quand tu saisis une adresse dans le navigateur, voici ce qui se passe :

1. le navigateur retrouve l'adresse réelle du serveur grâce au DNS, une sorte d'annuaire qui associe le nom d'un site à l'adresse (IP) de son serveur ;
2. il envoie une requête au serveur pour lui demander la page. Cet échange suit des règles communes, un protocole appelé HTTP ;
3. le serveur répond en envoyant les fichiers du site : le code (HTML, CSS...) et le reste (images...) ;
4. le navigateur assemble ces fichiers et affiche la page.

L'adresse que tu saisis s'appelle une **URL** : l'adresse d'une ressource unique sur internet (une page, une image...). Elle se lit en plusieurs parties :

```
https://www.example.com/recipes/index.html
```

- `https` : le protocole, qui indique au navigateur comment demander la ressource (HTTPS est la version sécurisée de HTTP) ;
- `www.example.com` : le nom de domaine, qui désigne le serveur ;
- `/recipes/index.html` : le chemin, qui indique où se trouve la ressource sur ce serveur.

Une URL peut aussi se terminer par un `#` suivi d'un identifiant (tu l'utiliseras au chapitre 03) ou par des paramètres (chapitre 05).

Retiens la répartition des rôles : le serveur stocke et envoie, le navigateur interprète et affiche. Ton code HTML sera donc lu par le navigateur de chaque visiteur.

Pour l'instant, tu travailles sans serveur distant : ton navigateur ouvre directement les fichiers sur ton disque (section 4). Tu publieras ton site sur un vrai serveur au chapitre 16, et tu enverras des données à un serveur avec un formulaire au chapitre 05.

> À savoir : le « cloud » (le nuage) n'a rien de mystérieux. Il désigne des ressources informatiques (stockage, puissance de calcul, applications) hébergées sur des serveurs distants, que l'on utilise par internet, à la demande. Quand tu enregistres une photo « dans le cloud », ton fichier est stocké sur un serveur distant, et ton appareil le récupère quand tu en as besoin, comme ton navigateur récupère une page.

Référence : [Comment fonctionne le web](https://developer.mozilla.org/fr/docs/Learn_web_development/Getting_started/Web_standards/How_the_web_works).

---

## 3. Mettre en place l'environnement de travail

Il te faut deux outils : un navigateur et un éditeur de code.

### Le navigateur

Le navigateur est le programme qui lit ton fichier HTML et l'interprète : il analyse les balises pour comprendre la structure de la page, puis affiche le résultat que voit l'internaute (texte, titres, images, liens). C'est lui qui transforme le code en page web. Tout navigateur récent convient pour commencer, mais installe-en au minimum deux : [Firefox](https://www.firefox.com/fr/) et [Chrome](https://www.google.com/chrome/). Un même site peut s'afficher un peu différemment d'un navigateur à l'autre, et on ne le remarque qu'en testant dans les deux. Dans ce cours, les captures d'écran viennent de Firefox. Les outils de développement présentés à la fin du chapitre existent dans les deux navigateurs : leur aspect et certains libellés diffèrent, mais on y trouve les mêmes fonctions.

### L'éditeur de code

Un éditeur de code est un programme qui permet, comme son nom l'indique, d'écrire du code et de le modifier. Il permet également d'identifier quel type de fichier est lu grâce à son extension.

Il existe beaucoup d'éditeurs de code, entre autres : Visual Studio Code (VS Code) de Microsoft, la suite JetBrains avec WebStorm, Sublime Text, ou encore Notepad++ (réservé à Windows).

Ici, je te conseille VS Code : il est gratuit, disponible sous Windows, macOS et Linux, et il possède un certain nombre d'extensions qui lui permettent de lire la syntaxe de nombreux langages.

Voici comment l'installer :

1. Va sur la [page de téléchargement officielle de VS Code](https://code.visualstudio.com/download).
2. Choisis la version qui correspond à ton système d'exploitation : Windows, macOS ou Linux.
3. Lance le fichier téléchargé et suis les étapes de l'installation.

### Dossiers, fichiers et extensions

Ton ordinateur range tout dans des **dossiers**, qui peuvent contenir des fichiers et d'autres dossiers (des sous-dossiers). Un site web se range de la même façon : tous ses fichiers vivent dans un seul dossier. Dans notre projet, ce sera le dossier appelé `recipes/`.

Chaque **fichier** a un nom en deux parties, séparées par un point : `index.html`. Ce qui précède le point est le nom (`index`), ce qui suit est l'**extension** (`html`). L'extension indique le type de fichier, donc le programme qui saura l'ouvrir : `.html` pour une page web, `.jpg` pour une image, `.txt` pour un texte brut. Ton éditeur s'en sert aussi pour colorer ton code. Si tu l'oublies ou la changes, le fichier ne sera plus reconnu comme une page web.

Le nom `index.html` n'est pas choisi au hasard : c'est le nom habituel de la page d'accueil d'un site.

Pour les noms de fichiers et de dossiers, prends dès maintenant de bonnes habitudes : des minuscules, pas d'espaces ni d'accents, et des tirets entre les mots (`ma-page.html` plutôt que `Ma Page.html`). Les espaces et les majuscules causent des bogues dans les adresses web, et de nombreux serveurs distinguent majuscules et minuscules.

### Le dossier du projet

1. Crée un dossier `recipes/` sur ton bureau ou dans un dossier de ton ordinateur (par exemple Documents). Retiens bien où tu l'as placé.
2. Ouvre ce dossier dans VS Code : lance VS Code, puis dans le menu, choisis « File » > « Open Folder » (« Fichier » > « Ouvrir un dossier » si ton interface est en français) et sélectionne le dossier `recipes/`.
3. Crée un fichier `index.html` dedans : dans l'explorateur de VS Code (la colonne de gauche), fais un clic droit dans la zone du dossier, choisis « New File » (« Nouveau fichier » si ton interface est en français), puis tape le nom complet du fichier, `index.html`, avec son extension (la partie `.html` à la fin), et valide avec Entrée.

Selon ton système, tu peux aussi faire un clic droit sur le dossier, puis « Ouvrir avec » et choisir VS Code. Cette option n'apparaît pas toujours.

Tu peux aussi créer le fichier par le menu « File » > « New File ». Si VS Code te demande un nom, tape `index.html`. Sinon, enregistre le fichier avec `Ctrl + S` (`Cmd + S` sous macOS) et donne-lui ce nom.

> Remarque : sous Windows, l'explorateur de fichiers masque parfois les extensions. Si tu crées ou renommes un fichier depuis l'explorateur, vérifie que son nom est bien `index.html` et pas `index.html.txt` (ou `index` tout court). Pour afficher les extensions : dans l'explorateur, menu « Affichage » > « Afficher » > « Extensions de noms de fichiers » (à contrôler selon la version de ton système d'exploitation).

---

## 4. Ta première page

Tape le code suivant dans `index.html`. Tape-le au lieu de le copier-coller : tu retiens mieux, et tu rencontres tes premières fautes de frappe en conditions réelles.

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

Regarde la barre d'adresse du navigateur : elle commence par `file:///`, suivi du chemin du fichier sur ton ordinateur, par exemple `file:///C:/Users/toi/Documents/recipes/index.html` (le début varie selon ton système). Le navigateur lit directement le fichier sur ton disque, sans passer par internet.

À chaque modification du code, il faut recommencer : enregistrer dans l'éditeur, puis recharger la page dans le navigateur avec son bouton de rechargement.

### Un raccourci : Live Server

Modifier le fichier, sauvegarder, recharger le navigateur, modifier, sauvegarder, recharger, ... Ce va-et-vient devient vite répétitif. Pour éviter tout ce processus, on peut se servir de l'extension Live Server de VS Code. Elle est gratuite et permet de recharger la page automatiquement à chaque enregistrement. C'est un raccourci : elle ne change pas la façon dont le HTML fonctionne.

1. Dans VS Code, ouvre la vue des extensions (l'icône dans la barre latérale, ou `Ctrl + Maj + X` sous Windows et Linux, `Cmd + Maj + X` sous macOS).
2. Cherche « Live Server » et clique sur « Install » pour l'extension publiée par Ritwick Dey.
3. Fais un clic droit sur `index.html` dans l'explorateur de VS Code, puis choisis « Open with Live Server ».

Ta page s'ouvre dans le navigateur. Modifie le code et enregistre : la page se met à jour d'elle-même.

Regarde la barre d'adresse du navigateur. Avec le double-clic, elle affichait `file:///` suivi du chemin du fichier. Avec Live Server, elle affiche `localhost:5500`. Live Server démarre en effet un petit serveur web sur ton ordinateur, et c'est ce serveur qui envoie la page au navigateur, comme le ferait un vrai site en ligne. `localhost` désigne ton propre ordinateur.

---

## 5. Lire un document HTML

Avant de lire le code de ta première page, voici le vocabulaire de base : balise, élément, attribut.

### Éléments, balises, attributs

Trois notions reviennent sans cesse :

- une **balise** est le code écrit entre chevrons : on distingue la balise ouvrante (`<a>`) et la balise fermante (`</a>`) ;
- un **élément** est l'ensemble formé par la balise ouvrante, le contenu et la balise fermante ;
- un **attribut** apporte une information supplémentaire à la balise ouvrante : on l'écrit avec un nom, puis `=`, puis une valeur entre guillemets.

```html
<a href="contact.html">Contact</a>
```

Ici, `<a>` et `</a>` sont les balises ouvrante et fermante, `Contact` est le contenu, et l'ensemble forme un élément. `href="contact.html"` est un attribut : son nom est `href` et sa valeur est `contact.html`.

Certains éléments n'ont pas de contenu et pas de balise fermante, comme `<meta>`, `<img>` ou `<br>`. On les appelle des éléments vides (*void elements* en anglais). Tu rencontreras aussi l'expression « balise orpheline », courante en français : elle désigne les mêmes éléments, en insistant sur l'absence de balise fermante. Dans ce cours, on utilise le terme officiel : élément vide.

Référence : [élément vide](https://developer.mozilla.org/fr/docs/Glossary/Void_element).

### Les parties d'un document

| Ligne | Rôle |
|---|---|
| `<!DOCTYPE html>` | indique au navigateur que le document est en HTML moderne |
| `<html lang="fr">` | élément racine ; `lang` donne la langue (utile aux lecteurs d'écran et aux moteurs de recherche) |
| `<head>` | informations sur la page, non affichées dans la page |
| `<meta charset="utf-8">` | encodage des caractères, indispensable pour afficher les accents |
| `<meta name="viewport" ...>` | demande au mobile d'afficher la page à sa vraie largeur (voir le chapitre 13) |
| `<title>` | titre de l'onglet et des résultats de recherche |
| `<body>` | tout ce qui est affiché dans la page |

### Imbrication et indentation

**Imbriquer** du code, c'est placer un élément à l'intérieur d'un autre, comme des poupées russes. Dans l'exemple ci-dessous, `<strong>` est dans `<p>`, lui-même dans `<body>`. La règle : l'élément placé à l'intérieur doit être fermé avant l'élément qui le contient.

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

### Commentaires

Un commentaire est une note écrite dans le code, destinée aux personnes qui lisent le code, pas aux visiteurs du site. Le navigateur l'ignore : il n'apparaît pas dans la page. On s'en sert pour expliquer une partie du code, laisser un rappel pour plus tard, ou désactiver temporairement un morceau de code sans le supprimer.

En HTML, un commentaire commence par `<!--` et se termine par `-->`. Tout ce qui se trouve entre les deux est ignoré, sur une ou plusieurs lignes.

```html
<!-- Ce texte n'est pas affiché dans la page -->
```

Un commentaire reste visible dans le code source de la page : n'y écris jamais d'information confidentielle.

---

## 6. Les outils de développement (dev tools)

Tous les navigateurs intègrent des outils pour examiner une page : les outils de développement, appelés en anglais *developer tools*, ou plus simplement « dev tools ». C'est le terme que tu entendras le plus dans le métier. Ouvre-les avec la touche `F12`, ou par clic droit sur un élément puis « Inspecter ».

Fais cet essai :

1. Clic droit sur le titre de ta page, puis « Inspecter ».
2. Dans le panneau des éléments, double-clique sur le texte du titre et change-le.
3. Observe la page : le titre a changé à l'écran.
4. Recharge la page : le changement disparaît.

Ce que tu viens de modifier s'appelle le **DOM** (Document Object Model). Quand le navigateur lit ton fichier HTML, il construit en mémoire une représentation de la page sous forme d'arbre : chaque élément y est imbriqué dans son parent (`<html>` contient `<head>` et `<body>`, qui contiennent à leur tour d'autres éléments). Il s'appuie ensuite sur cet arbre pour afficher la page. Le panneau des éléments de l'inspecteur montre cet arbre, et non ton fichier : c'est pourquoi la modification disparaît au rechargement, puisque le navigateur relit alors ton fichier et reconstruit le DOM.

Ces outils modifient seulement ce que le navigateur affiche, pas ton fichier. Tu les utiliseras sans cesse : pour comprendre la structure d'une page, tester un style, ou chercher une erreur (chapitres 07 à 16).

Référence : [Qu'est-ce que sont les outils de développement ?](https://developer.mozilla.org/fr/docs/Learn_web_development/Howto/Tools_and_setup/What_are_browser_developer_tools).

Référence : [Introduction au DOM](https://developer.mozilla.org/fr/docs/Web/API/Document_Object_Model/Introduction).

---

## À toi de jouer

Les solutions sont dans le fichier [corrigés du chapitre 01](./corriges/01-demarrer.md) : essaie d'abord sans.

### Exercice 1 : ta première page

Dans `recipes/index.html`, remplace le titre de l'onglet (« Document ») par un titre de ton choix et le texte du `<h1>` par ton propre titre, puis ajoute sous le titre un paragraphe (`<p>…</p>`) avec une phrase de ton choix.

Critère : l'onglet, le titre et le paragraphe affichent ton texte.

### Exercice 2 : trouver la faute

Ce code ne s'affiche pas comme prévu. Corrige-le.

```html
<!DOCTYPE html>
<html lang="fr">
  <head>
    <title>Recettes</title>
  </head>
  <body>
    <h1>Mes recettes préférées<h1>
    <p>Bienvenue sur mon <strong>site de cuisine</p></strong>
  </body>
</html>
```

Critère : toutes les balises sont fermées dans le bon ordre, et le « é » de « préférées » s'affiche correctement (une ligne manque dans le `<head>`).

### Exercice 3 : lire la structure

Sans exécuter le code, indique si chaque ligne appartient au `<head>` ou au `<body>` : le titre de l'onglet, un paragraphe visible, l'encodage des caractères, un titre `<h2>`.

Critère : quatre réponses justifiées en une phrase.

### Exercice 4 : inspecter une page

Ouvre n'importe quel site, inspecte son titre principal avec les outils de développement et relève : le nom de la balise, et la valeur d'un attribut s'il en a un.

Critère : tu as nommé la balise et un attribut avec sa valeur.

---

## Erreurs fréquentes

| Symptôme | Cause probable | Vérification |
|---|---|---|
| Les accents s'affichent mal (`Ã©`) | `<meta charset="utf-8">` absent, ou fichier enregistré dans un autre encodage | contrôle la ligne dans le `<head>` et l'encodage du fichier dans l'éditeur |
| La page affiche le code source brut | le fichier est enregistré en `.txt` (extension masquée) | active l'affichage des extensions de fichiers et renomme en `.html` |
| Un changement n'apparaît pas | fichier non enregistré, ou page non rechargée | enregistre (`Ctrl+S`) puis recharge la page |
| La suite de la page est en gras ou décalée | balise fermante oubliée | regarde l'indentation : un élément mal fermé la décale |

---

## Récapitulatif et auto-évaluation

À retenir :

- le HTML structure le contenu, le CSS l'habille, le JavaScript l'anime ;
- le serveur stocke et envoie les fichiers d'un site, le navigateur (le client) les demande, les interprète et les affiche ;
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

---

Chapitre suivant : 02, le texte en HTML (titres, paragraphes, listes).
