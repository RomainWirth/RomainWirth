# 16. Qualité

Durée estimée : 75 minutes
Prérequis : chapitres 01 à 15

## Objectifs

À la fin de ce chapitre, tu sais :

- valider ton HTML avec le validateur du W3C et lire ses messages ;
- valider ton CSS et distinguer une faute d'une propriété récente que le validateur ne connaît pas ;
- ranger ton projet et écrire les noms de tes fichiers et de tes classes de façon régulière ;
- mesurer le poids et la rapidité d'une page avec le panneau Réseau et Lighthouse ;
- charger une image au bon moment et lui réserver sa place avec `loading`, `width` et `height` ;
- dérouler une checklist de vérifications avant une mise en ligne.

---

## 1. Le point de départ

Un navigateur affiche une page même quand son code contient des fautes : il les répare en silence, avec ses propres règles, et le résultat n'est pas toujours celui qu'on attendait. Une page peut donc s'afficher correctement chez toi et contenir des erreurs que tu ne vois pas. Un code correct est aussi plus simple à relire et à reprendre.

Ce chapitre rassemble les vérifications à faire avant de considérer un projet comme terminé : valider le HTML (section 2), valider le CSS (section 3), ranger le projet (section 4), vérifier le poids de la page (section 5), puis dérouler une checklist (section 6). L'accessibilité fait aussi partie de ces vérifications : elle est traitée au chapitre 15.

Pour les deux validations, on peut passer par la page [Validators and tools](https://www.w3.org/developers/tools/) du W3C : elle donne accès au validateur HTML et au validateur CSS. Elle propose aussi des liens vers d'autres outils de vérification, à essayer selon les besoins.

**Prépare ton projet.** Compare ton projet `recipes/` avec l'[état du projet à la fin du chapitre 15](./corriges/15-accessibilite.md#état-du-projet-à-la-fin-du-chapitre) : il doit contenir au moins tout ce que contient cet état. Les règles ajoutées par les exercices du chapitre 15 peuvent rester : elles ne gênent pas ce chapitre. S'il manque quelque chose, repars de cet état.

---

## 2. Valider son HTML

Quand tu écris du code, tu peux faire des fautes que tu ne vois pas à l'écran : une balise jamais fermée, un attribut oublié, deux éléments qui portent le même identifiant. Le navigateur les corrige comme il peut, et la page paraît normale. Un **validateur** est un programme qui compare ton code aux règles du langage et signale chaque écart avec sa ligne. Il ne juge pas le design : il vérifie seulement que le code respecte les règles.

Pour valider du HTML, on utilise le validateur du W3C, à l'adresse `validator.w3.org`. Il propose trois façons d'envoyer le code : une adresse, un fichier, ou du code collé directement.

Pour valider le fichier `index.html`, on peut procéder ainsi :

- ouvrir `validator.w3.org` ;
- choisir l'onglet « Validate by direct input » (saisie directe) ;
- coller le contenu complet du fichier ;
- cliquer sur « Check ».

Tu obtiens soit une bande verte, qui signifie qu'aucune erreur n'a été trouvée, soit une liste de messages. Chaque message indique le type (erreur ou avertissement), la description et la ligne concernée. Les messages sont en anglais.

Le validateur est un service public : s'il ne répond pas, réessaie plus tard, il peut être momentanément indisponible.

**Lire les messages.** Une seule faute peut provoquer plusieurs messages à la suite. Par exemple, un `<strong>` jamais fermé fait que les éléments suivants sont considérés comme étant à l'intérieur de ce `<strong>`, et le validateur signale chacun d'eux. La première erreur de la liste n'est donc pas forcément la cause. Cherche d'abord le message qui nomme la balise ou l'attribut en cause, corrige-le, puis valide de nouveau : les messages dus à cette faute disparaissent.

Voici des messages courants :

| Message (extrait) | Cause |
|---|---|
| `Unclosed element “strong”` | une balise ouvrante n'a pas de balise fermante |
| `End tag “p” seen, but there were open elements` | une balise est fermée alors qu'un élément ouvert à l'intérieur ne l'est pas |
| `An “img” element must have an “alt” attribute…` | l'attribut `alt` manque sur une image (le message précise « sauf dans certains cas » : une image placée dans un `figure` qui a un `figcaption` n'est pas signalée, comme dans le projet de recettes) |
| `Duplicate ID “x”` | deux éléments portent le même `id` |
| `Consider adding a “lang” attribute to the “html” start tag…` | l'élément `html` n'a pas d'attribut `lang` (avertissement) |

**Essaie :** valide `index.html` : tu dois obtenir la bande verte. Supprime ensuite `lang="fr"` de l'élément `html` et valide de nouveau : l'avertissement sur `lang` apparaît. Remets l'attribut. Donne ensuite le même `id`, par exemple `id="x"`, à deux éléments, et valide : le message `Duplicate ID` indique la ligne du deuxième élément. Retire les deux `id`. Pour finir, supprime la balise fermante `</strong>` dans la note de la recette : relève le message qui nomme `strong`, puis remets la balise.

Référence : [Déboguer du HTML](https://developer.mozilla.org/fr/docs/Learn_web_development/Core/Structuring_content/Debugging_HTML).

---

## 3. Valider son CSS

Pour le CSS, le navigateur ignore sans prévenir une déclaration qu'il ne comprend pas : une faute de frappe dans un nom de propriété ne provoque aucun message, le style ne s'applique simplement pas. Le validateur CSS du W3C signale ces cas.

Pour valider une feuille de style, on utilise le validateur CSS du W3C, à l'adresse `jigsaw.w3.org/css-validator`. Il propose les mêmes modes d'envoi que le validateur HTML : une adresse, un fichier, ou du code collé directement. Pour valider `style.css`, on peut coller son contenu complet en saisie directe, puis lancer la vérification.

Tu obtiens la liste des erreurs trouvées. Chaque message indique la ligne, le sélecteur concerné, et la propriété ou la valeur en cause.

**Interpréter un message.** Le validateur ne connaît que les propriétés de son profil de référence : une propriété récente peut être signalée alors que les navigateurs récents la gèrent. Face à un message qui indique qu'une propriété n'existe pas, vérifie son nom dans MDN :

- si c'est une faute de frappe, corrige-la ;
- si la propriété existe et que tu l'as protégée par `@supports` (chapitre 14), le message peut rester.

**Essaie :** valide `style.css`. Avec le projet de ce cours, tu obtiens des erreurs sur `animation-timeline` et `animation-range`, toutes dans le `@supports` du chapitre 14. Écris ensuite `colour: red;` à la place de `color: red;` dans une règle, et valide de nouveau : une erreur supplémentaire apparaît sur cette ligne. Corrige-la.

Références : [Service de validation CSS du W3C](https://jigsaw.w3.org/css-validator/) et [`animation-timeline`](https://developer.mozilla.org/fr/docs/Web/CSS/animation-timeline) (MDN).

---

## 4. Soigner son projet

Un projet qui fonctionne peut rester difficile à relire : on ne retrouve plus où se trouve une règle, on hésite sur le nom d'un fichier, ou on garde du code dont on ne sait plus à quoi il sert. Quelques habitudes simples évitent cela. Celles de cette section reprennent en partie le guide de style de MDN, qui les applique à ses propres exemples : ce ne sont pas des obligations, mais un exemple de conventions cohérentes.

### Nommer et ranger les fichiers

Les règles de nommage sont au chapitre 03 : des minuscules, des tirets à la place des espaces, aucun accent. MDN recommande aussi de ranger tous les fichiers d'un site dans un seul dossier, avec à l'intérieur un fichier `index.html`, un dossier pour les images et un dossier pour le CSS. Le projet de recettes suit cette organisation :

```text
recipes/
  index.html
  contact.html
  css/
    style.css
  images/
    crepes.jpg
```

Le nom du dossier du CSS est libre (MDN l'appelle `styles`), du moment que les chemins écrits dans les pages le suivent.

### Les conventions d'écriture des noms

Quand un nom contient plusieurs mots, comme une classe ou un fichier, il faut décider comment les écrire sans espaces. Trois conventions sont courantes :

| Convention | Principe | Exemples |
|---|---|---|
| **kebab case** | des mots en minuscules, séparés par des tirets | `background-color`, `site-header` |
| **camel case** (« casse de chameau ») | une majuscule au début de chaque mot, sauf éventuellement le premier | `encodeURIComponent` |
| **snake case** | des mots en minuscules, séparés par des tirets bas (`_`) | `left_shift` |

HTML et CSS écrivent leurs propres noms en kebab case : les propriétés (`background-color`, `font-family`) et certains attributs (`aria-label`). C'est la convention à suivre pour tes noms de classes et de fichiers. Le camel case est la convention des variables en JavaScript, et le snake case celle de Python et de Rust : tu les rencontreras si tu apprends ces langages.

### Écrire un code régulier

Un code régulier se relit plus vite. On peut s'appuyer sur ces habitudes :

- **la même indentation partout :** le projet de recettes utilise deux espaces par niveau ;
- **des guillemets doubles autour des valeurs d'attributs :** `alt="Deux crêpes"`. Sans guillemets, une valeur qui contient des espaces est découpée en plusieurs attributs ;
- **des noms de classes en kebab case, qui décrivent un rôle :** `site-header`, pas `siteHeader` ni `bigRedBox` ;
- **des commentaires CSS pour le code qui ne s'explique pas de lui-même :** `/* … */`, sur leur propre ligne, au-dessus du code décrit ;
- **pas de code inutile :** une propriété écrite deux fois dans la même déclaration, une règle vide, un sélecteur qui ne correspond à aucun élément ;
- **pas de mélange entre une propriété raccourcie et ses propriétés détaillées pour la même propriété :** MDN le déconseille, car les surcharges deviennent une source de bogues.

**Essaie :** dans `style.css`, ajoute au-dessus d'une règle un commentaire `/* Mon essai */` : la page ne change pas, car le navigateur ignore les commentaires. Supprime ensuite le commentaire.

Références : [Gérer les fichiers](https://developer.mozilla.org/fr/docs/Learn_web_development/Getting_started/Environment_setup/Dealing_with_files), [kebab case](https://developer.mozilla.org/fr/docs/Glossary/Kebab_case), [camel case](https://developer.mozilla.org/fr/docs/Glossary/Camel_case) et [snake case](https://developer.mozilla.org/fr/docs/Glossary/Snake_case) (glossaire MDN), [guide de style CSS](https://developer.mozilla.org/en-US/docs/MDN/Writing_guidelines/Code_style_guide/CSS) et [guide de style HTML](https://developer.mozilla.org/en-US/docs/MDN/Writing_guidelines/Code_style_guide/HTML) (MDN, en anglais).

---

## 5. Performance

Une page lourde met du temps à s'afficher, surtout sur un téléphone avec une connexion lente ou un forfait de données limité. Ce qui compte n'est pas le nombre de lignes de code, mais le **poids de la page** : le volume de données, en kilo-octets (Ko) ou en mégaoctets (Mo), que le navigateur doit télécharger pour l'afficher. Il comprend le HTML, le CSS, les images, les polices et le JavaScript.

Cette section présente deux outils pour mesurer le poids et la rapidité d'une page, puis deux réglages sur la balise `<img>` : le moment où l'image est chargée, et la place qu'elle réserve.

### Mesurer le poids d'une page

Un fichier de texte est léger : dans le projet de recettes, `index.html` pèse environ 3 Ko, `contact.html` environ 1 Ko et `style.css` environ 3 Ko, alors que l'unique image `crepes.jpg` pèse environ 120 Ko. Quelques lignes de code de plus changent à peine le poids ; une image mal préparée peut le multiplier.

Pour avoir des repères, une page d'accueil médiane pèse environ 2,5 Mo en 2025, d'après le Web Almanac de HTTP Archive. Lighthouse, l'outil d'audit de Chrome présenté au chapitre 15, signale les pages de plus de 5 000 Ko et conseille de rester sous 1 600 Ko environ. Ce sont des objectifs, pas des règles. Lighthouse compte en kibioctets (Kio, 1 Kio = 1 024 octets), alors que le kilooctet (Ko) vaut 1 000 octets : l'écart est d'environ 2 %.

Pour mesurer le poids d'une page, on utilise le panneau **Réseau** (*Network*) des outils de développement. Il enregistre toutes les requêtes que fait la page tant que les outils sont ouverts. On peut lire, pour chaque fichier :

- **Taille** (*Size*) : ce que le serveur a envoyé, en-têtes compris ;
- **Temps** (*Time*) : la durée entre le début de la requête et le dernier octet reçu.

La barre du bas indique le nombre total de requêtes et la taille totale transférée. Les boutons de type (*All*, *CSS*, *Img*…) filtrent la liste, et la case *Disable cache* simule un premier visiteur, dont le navigateur n'a encore rien en mémoire.

**Essaie :** ouvre le projet de recettes, ouvre les outils de développement et l'onglet **Réseau**. Coche *Disable cache*, puis recharge la page. Lis dans la barre du bas le nombre de requêtes et la taille transférée. Clique sur le filtre *Img* : seule `crepes.jpg` reste dans la liste, avec un poids d'environ 120 Ko. Décoche ensuite *Disable cache*.

Références : [Network features reference](https://developer.chrome.com/docs/devtools/network/reference) (Chrome DevTools, en anglais), [Total byte weight](https://developer.chrome.com/docs/lighthouse/performance/total-byte-weight) (Lighthouse) et [Web Almanac 2025, Page weight](https://almanac.httparchive.org/en/2025/page-weight) (en anglais).

### Mesurer avec Lighthouse

Le panneau Réseau donne le poids. Lighthouse évalue de plus la rapidité perçue, avec la catégorie **Performance**. Son score est une moyenne pondérée de cinq mesures : *First Contentful Paint*, *Speed Index*, *Largest Contentful Paint*, *Total Blocking Time* et *Cumulative Layout Shift*. Tu n'as pas besoin de les apprendre : le rapport explique chacune.

Le score se lit par couleur : de 0 à 49, rouge (mauvais) ; de 50 à 89, orange (à améliorer) ; de 90 à 100, vert (bon). Il peut changer d'une analyse à l'autre : navigateur, extensions ou antivirus l'influencent. On le considère donc comme un ordre de grandeur, pas comme un chiffre exact.

Une de ces mesures est directement liée au HTML : le **CLS** (*Cumulative Layout Shift*, « décalage cumulé de mise en page »). Il mesure de combien le contenu se décale quand des éléments, comme des images, se chargent après l'affichage.

**Essaie :** dans Chrome, ouvre le panneau **Lighthouse**, coche la catégorie **Performance** et lance l'analyse de `index.html`. Le projet est léger, donc le score est élevé, dans le vert. Dans le rapport, repère la valeur du CLS et le poids total de la page.

Références : [Lighthouse performance scoring](https://developer.chrome.com/docs/lighthouse/performance/performance-scoring) (en anglais).

### Un outil en ligne : PageSpeed Insights

PageSpeed Insights, un service de Google, analyse la page située à l'adresse qu'on lui donne et indique sa performance sur mobile et sur ordinateur. Il rapporte deux types de données : des mesures de laboratoire, produites par Lighthouse, et, pour les sites assez fréquentés, des mesures de terrain, recueillies auprès d'utilisateurs réels de Chrome. Il demande une adresse publique : tu ne peux donc pas l'utiliser sur un projet qui reste sur ton ordinateur.

Référence : [À propos de PageSpeed Insights](https://developers.google.com/speed/docs/insights/v5/about) (en anglais).

### Charger une image au bon moment : `loading`

Sur une page longue qui contient beaucoup d'images, le navigateur télécharge par défaut toutes les images dès l'ouverture, même celles tout en bas, que le visiteur ne verra peut-être jamais. Pour retarder le téléchargement, on utilise l'attribut `loading` de `<img>`. On le déclare ainsi :

```html
<img src="chemin" alt="texte" loading="valeur">
```

- `loading="valeur"` : le moment où le navigateur charge l'image.

Valeurs possibles de l'attribut :

- `eager` : l'image est chargée immédiatement, qu'elle soit dans la zone visible ou non. C'est la valeur par défaut ;
- `lazy` : le chargement est retardé jusqu'à ce que l'image soit à une certaine distance, définie par le navigateur, de la zone visible.

Si on souhaite que la photo placée en bas d'une page ne soit chargée que lorsqu'on s'en approche, on pourra déclarer ainsi :

```html
<img src="images/tarte.jpg" alt="Une tarte aux pommes" width="800" height="600" loading="lazy">
```

- `loading="lazy"` : l'image n'est téléchargée que quand le visiteur s'en approche en défilant, et jamais s'il n'y arrive pas.

Il ne faut pas l'utiliser pour les images du haut de la page : celles-ci sont visibles dès l'ouverture, et les retarder les fait paraître plus lentes. Par ailleurs, le retard de chargement ne fonctionne que si JavaScript est activé dans le navigateur.

Références : [`<img>`, attribut `loading`](https://developer.mozilla.org/fr/docs/Web/HTML/Reference/Elements/img) (MDN) et [Key performance issues](https://web.dev/learn/images/performance-issues) (web.dev, en anglais).

### Réserver la place de l'image : `width` et `height`

Au chapitre 03, tu as vu que `width` et `height` permettent au navigateur de réserver la place d'une image avant son chargement. Sans eux, la page s'affiche, puis le contenu est poussé vers le bas quand l'image arrive : c'est un décalage de mise en page, que mesure le CLS (voir plus haut).

Les deux attributs donnent la taille réelle du fichier, en pixels, sans unité : `width="800" height="600"` pour `crepes.jpg`. Avec eux, le navigateur calcule les proportions de l'image avant le chargement. Ils restent compatibles avec une image adaptable : la règle `max-width: 100%; height: auto;` du chapitre 13 adapte la taille, et les attributs fournissent les proportions.

**Essaie :** dans `style.css`, ajoute `figure img { width: 100%; height: auto; }` à la fin. Ouvre les outils de développement, onglet Réseau, active la limitation de débit (« Slow 4G » ou plus lent) et la désactivation du cache, puis recharge la page : le texte sous la photo ne bouge pas quand l'image apparaît. Retire ensuite `width="800" height="600"` de l'image et recharge : le texte descend d'un coup quand l'image arrive. Remets les attributs et supprime la règle ajoutée.

Références : [`<img>`, attributs `width` et `height`](https://developer.mozilla.org/fr/docs/Web/HTML/Reference/Elements/img) (MDN) et [Key performance issues](https://web.dev/learn/images/performance-issues) (web.dev, en anglais).

---

## 6. Checklist avant une mise en ligne

Ce cours ne traite pas de la mise en ligne d'un site. Cette liste rassemble les vérifications que tu sais faire grâce aux chapitres précédents, puis quelques points à prévoir si tu publies un jour un site.

### Ce que tu peux vérifier dans ton projet

Parcours cette liste pour chaque page :

- [ ] `<!DOCTYPE html>`, `lang="fr"`, `charset` et `viewport` sont présents (chapitres 01 et 13) ;
- [ ] chaque page a un `<title>` qui décrit son sujet (chapitre 15) ;
- [ ] un seul `h1`, des titres dans l'ordre (chapitre 02) ;
- [ ] les zones utilisent `header`, `nav`, `main`, `footer` (chapitre 04) ;
- [ ] chaque image a un `alt` adapté (chapitre 03) et chaque champ de formulaire a un `<label>` (chapitre 05) ;
- [ ] les noms de fichiers sont en minuscules, avec des tirets, et les chemins sont corrects : certains serveurs distinguent les majuscules des minuscules (chapitre 03 et section 4) ;
- [ ] le validateur HTML et le validateur CSS ne signalent rien d'anormal : chaque message est une faute à corriger, ou une propriété récente que tu connais (sections 2 et 3) ;
- [ ] les contrastes respectent 4,5:1 pour le texte courant, la page se parcourt au clavier avec un focus visible, et elle reste utilisable au zoom et à 320 px de large (chapitre 15) ;
- [ ] les images sont adaptées et déclarent `width` et `height` (chapitre 03 et section 5) ;
- [ ] l'affichage est correct de 320 px de large jusqu'au grand écran (chapitres 13 et 15).

### Ce qu'il faut prévoir en dehors de HTML et CSS

Ces points sortent du cadre du cours. Ils dépendent de ta situation : vérifie-les sur les sites officiels indiqués.

- **L'hébergement :** pour qu'un site soit visible par d'autres personnes, ses fichiers doivent être placés chez un hébergeur. Ce sujet n'est pas traité dans ce cours.
- **Les mentions légales :** en France, un site doit comporter une page de mentions légales, avec notamment les informations sur l'hébergeur (nom, raison sociale, adresse, téléphone). Le contenu varie selon l'activité. Référence : [Mentions sur votre site internet : les obligations à respecter](https://www.economie.gouv.fr/mentions-sur-votre-site-internet-les-obligations-respecter) (Bercy).
- **Les cookies :** si le site dépose des cookies ou d'autres traceurs (mesure d'audience, vidéos ou boutons de réseaux sociaux intégrés), il faut informer les visiteurs et, dans la plupart des cas, recueillir leur consentement. Le projet de recettes n'en dépose aucun. Référence : [Cookies et traceurs : comment mettre mon site web en conformité ?](https://www.cnil.fr/fr/cookies-comment-mettre-mon-site-web-en-conformite) (CNIL).
- **L'accessibilité :** les obligations légales sont au chapitre 15, section 2.

---

## À toi de jouer

Les solutions sont dans le fichier [corrigés du chapitre 16](./corriges/16-qualite.md) : essaie d'abord sans.

Les exercices 1 à 3 partent de fichiers donnés dans l'énoncé, à enregistrer à part : ils ne touchent pas à ton projet. L'exercice 4 part du projet de recettes tel qu'il est à la fin du [chapitre 15](./corriges/15-accessibilite.md#état-du-projet-à-la-fin-du-chapitre).

### Exercice 1 : une page qui ne valide pas

*Section(s) associée(s) : [2. Valider son HTML](#2-valider-son-html).*

Enregistre ce code dans un fichier `essai.html`, hors de ton projet.

```html
<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="utf-8">
</head>
<body>
  <h1>Mes recettes</h1>
  <ul>
    <p>Crêpes</p>
    <li>Gaufres</li>
  </ul>
  <form>
    <label for="prenom">Prénom</label>
    <input type="text" id="nom" name="prenom">
    <p align="center">Merci de votre visite</p>
  </form>
</body>
</html>
```

Passe-le dans le validateur du W3C, puis corrige-le jusqu'à ce que le validateur n'affiche plus rien à signaler. Le code ci-dessus n'est pas figé : tu peux le modifier ou en supprimer des parties pour obtenir le résultat attendu.

Critère : le validateur n'affiche ni erreur ni avertissement. La liste contient toujours « Crêpes » et « Gaufres », le champ reste relié à son étiquette, et le texte « Merci de votre visite » reste centré, avec la propriété `text-align`.

### Exercice 2 : une feuille de style qui ne valide pas

*Section(s) associée(s) : [3. Valider son CSS](#3-valider-son-css).*

Enregistre ce code dans un fichier `essai.css`, hors de ton projet.

```css
.carte {
  colour: navy;
  padding: 10 px;
  margin: 1rem;
}

.carte h2 {
  font-size: 1.5rem
  color: #333333;
}

.carte p {
  text-align: centre;
}
```

Passe-le dans le validateur CSS du W3C, puis corrige-le. Le code ci-dessus n'est pas figé : tu peux le modifier ou en supprimer des parties pour obtenir le résultat attendu.

Critère : le validateur CSS ne signale aucune erreur. L'extrait corrigé garde les mêmes déclarations de mise en forme : couleur du texte, marge intérieure, marge extérieure, taille du titre et alignement du texte (propriétés `color`, `padding`, `margin`, `font-size` et `text-align`).

### Exercice 3 : un projet à ranger

*Section(s) associée(s) : [4. Soigner son projet](#4-soigner-son-projet).*

Crée un dossier `essai-rangement/` hors de ton projet, avec cette organisation. Le fichier `Mes Photos/Plat Crêpes.JPG` est une copie de `crepes.jpg`.

```text
essai-rangement/
  Page Accueil.html
  Style.CSS
  Mes Photos/
    Plat Crêpes.JPG
```

Contenu de `Page Accueil.html` :

```html
<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="utf-8">
  <title>Plat du jour</title>
  <link rel="stylesheet" href="Style.CSS">
</head>
<body>
<main>
    <section class="platDuJour">
      <h1 class="grosTitre">Plat du jour</h1>
  <img src="Mes Photos/Plat Crêpes.JPG" alt="Deux crêpes pliées en triangle, sur une assiette bleue" width="800" height="600">
        <p>Des crêpes servies avec des fraises.</p>
    </section>
</main>
</body>
</html>
```

Contenu de `Style.CSS` :

```css
.platDuJour {
  padding: 1rem;
  padding: 2rem;
  border: 1px solid #cccccc;
}

.grosTitre {
  color: #1e3a8a;
  margin: 0 0 1rem;
  margin-top: 0;
}

.Photo_Principale {
}

img {
  max-width: 100%;
  height: auto;
}
```

Ouvre la page, observe son aspect, puis range le projet sans changer ce que voit le visiteur.

Critère : la page s'affiche exactement comme avant, image comprise. Les noms de dossiers, de fichiers et de classes suivent la même convention. Le validateur du W3C ne signale aucune erreur. L'indentation est régulière. Le CSS ne contient ni propriété répétée ni règle vide.

### Exercice 4 : une galerie lourde

*Section(s) associée(s) : [5. Performance](#5-performance), [Charger une image au bon moment : `loading`](#charger-une-image-au-bon-moment--loading).*

Copie `crepes.jpg` huit fois dans le dossier `images/` du projet, sous les noms `plat-1.jpg` à `plat-8.jpg`. Dans `index.html`, juste avant la fin de `<main>`, ajoute :

```html
<section class="galerie">
  <h2>Galerie</h2>
  <img src="images/plat-1.jpg" alt="Crêpes, vue 1" width="800" height="600">
  <img src="images/plat-2.jpg" alt="Crêpes, vue 2" width="800" height="600">
  <img src="images/plat-3.jpg" alt="Crêpes, vue 3" width="800" height="600">
  <img src="images/plat-4.jpg" alt="Crêpes, vue 4" width="800" height="600">
  <img src="images/plat-5.jpg" alt="Crêpes, vue 5" width="800" height="600">
  <img src="images/plat-6.jpg" alt="Crêpes, vue 6" width="800" height="600">
  <img src="images/plat-7.jpg" alt="Crêpes, vue 7" width="800" height="600">
  <img src="images/plat-8.jpg" alt="Crêpes, vue 8" width="800" height="600">
</section>
```

À la fin de `css/style.css`, ajoute :

```css
.galerie img {
  display: block;
  width: 100%;
  max-width: 800px;
  height: auto;
  margin-bottom: 2rem;
}
```

Ouvre le panneau Réseau avec le cache désactivé, recharge la page sans défiler et compte les images demandées. Modifie ensuite la galerie pour que la page se charge plus légèrement à l'ouverture.

Critère : au rechargement sans défiler, au moins une image de la galerie n'est pas demandée dans le panneau Réseau. Elle l'est quand on défile jusqu'à elle, et toutes les images s'affichent.

---

## Erreurs fréquentes

| Symptôme | Cause probable | Vérification |
|---|---|---|
| Le validateur annonce beaucoup d'erreurs d'un coup | une seule faute, comme une balise non fermée, peut en entraîner d'autres plus bas | cherche le message qui nomme la balise ou l'attribut en cause, corrige-le, puis revalide |
| Le validateur CSS signale une propriété qui fonctionne dans ton navigateur | la propriété est récente et le validateur ne la connaît pas encore | vérifie la propriété sur MDN ou sur caniuse.com avant de la supprimer |
| Une image a disparu après avoir renommé un fichier | le chemin écrit dans `src` n'a pas été mis à jour | compare le nom du fichier et le chemin, majuscules et accents compris |
| Le texte descend d'un coup quand une image apparaît | l'image n'a ni `width` ni `height` | ajoute les deux attributs avec la taille réelle du fichier |
| Toutes les images d'une longue page sont téléchargées dès l'ouverture | `loading="lazy"` est absent | ajoute-le aux images placées loin sous la zone visible |
| Une image du haut de la page apparaît tardivement | `loading="lazy"` a été mis sur une image visible dès l'ouverture | retire-le pour les images du haut de la page |
| Un score Lighthouse change d'une mesure à l'autre | les mesures varient d'un passage à l'autre | refais plusieurs mesures et compare les ordres de grandeur |

---

## Récapitulatif et auto-évaluation

À retenir :

- le validateur HTML du W3C signale les erreurs et les avertissements ; une seule faute peut en provoquer plusieurs ;
- le validateur CSS peut signaler une propriété récente qui fonctionne : une erreur du validateur n'est pas forcément une faute ;
- les noms de fichiers et de classes suivent une convention régulière, le kebab case pour HTML et CSS ;
- le panneau Réseau et Lighthouse mesurent le poids et la rapidité d'une page ;
- `loading="lazy"` retarde le chargement des images éloignées, et `width` avec `height` réservent leur place ;
- avant une mise en ligne, on vérifie le projet, et on prévoit ce qui sort de HTML et CSS : hébergement, mentions légales, cookies, accessibilité.

Questions pour t'auto-évaluer (réponses dans le fichier de corrigés) :

1. Pourquoi corriger la première erreur du validateur ne suffit-il pas toujours, et comment choisir quelle erreur corriger ?
2. Pourquoi le validateur CSS peut-il signaler une erreur sur une propriété qui fonctionne ?
3. Quelle convention d'écriture HTML et CSS utilisent-ils pour leurs propres noms, et que donne-t-elle pour `Bloc_Recette` ?
4. Pourquoi ne met-on pas `loading="lazy"` sur l'image du haut de la page ?
5. À quoi servent `width` et `height` sur une image, alors que le CSS peut la redimensionner ?

---

Bravo : tu as terminé le cours. Retour au [sommaire](./00-sommaire.md).
