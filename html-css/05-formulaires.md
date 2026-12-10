# 05. Formulaires

Durée estimée : 55 minutes
Prérequis : chapitres 01 à 04

## Objectifs

À la fin de ce chapitre, tu sais :

- construire un formulaire avec `form`, `label`, `input`, `textarea`, `select` et `button` ;
- relier chaque champ à son libellé pour l'accessibilité ;
- choisir le bon type de champ (`text`, `email`, `number`, `checkbox`, `radio`...) ;
- utiliser la validation native (`required`, `minlength`, `pattern`...) ;
- expliquer ce que fait un formulaire quand aucun serveur ne reçoit les données.

---

## 1. Le point de départ

**Qu'est-ce qu'un formulaire ?** Un formulaire est un ensemble de champs à remplir (zones de texte, cases à cocher, listes de choix...), complété par un bouton pour valider. C'est l'un des principaux moyens d'interaction entre un visiteur et un site.

**À quoi sert-il ?** Le plus souvent, à recueillir des informations saisies par le visiteur : un message de contact, une inscription, une connexion, une recherche, une commande... Un formulaire peut aussi servir à piloter l'affichage de la page, mais dans ce cours on se concentre sur la collecte de données.

**Comment fonctionne-t-il ?** Quand le visiteur valide, le navigateur envoie les données saisies à une adresse indiquée dans le formulaire. À cette adresse, un programme côté serveur (le serveur est l'ordinateur qui héberge le site et répond aux demandes des navigateurs) reçoit les données et décide quoi en faire : les enregistrer dans une base de données, les envoyer par e-mail, les transmettre à un service en ligne, etc. Le HTML seul ne sait que construire le formulaire, collecter et vérifier les données : sans ce traitement côté serveur, rien n'est reçu.

**Où le trouve-t-on ?** Cela dépend de son rôle : un formulaire de contact se place en général sur une page « Contact », une recherche dans l'en-tête du site, une inscription ou une connexion sur une page dédiée, et une commande sur les pages de paiement d'une boutique en ligne.

Dans ce cours, tu apprends à construire et à structurer un formulaire. Tu vas écrire le formulaire de contact de ton site, dans `contact.html`.

Référence : [Mon premier formulaire HTML](https://developer.mozilla.org/fr/docs/Learn_web_development/Extensions/Forms/Your_first_form).

---

## 2. Exemple de formulaire de contact

Voici un exemple de formulaire : le formulaire de contact de ton site, à placer dans `contact.html`. Ce formulaire contient trois champs, mais on peut en ajouter autant que nécessaire, selon les informations à recueillir. Lis-le d'abord en entier : les sections suivantes le décomposent pièce par pièce.

```html
<form action="/contact" method="post">
  <label for="name">Nom</label>
  <input type="text" id="name" name="name" required>

  <label for="email">Adresse e-mail</label>
  <input type="email" id="email" name="email" required>

  <label for="message">Message</label>
  <textarea id="message" name="message" rows="5" required></textarea>

  <button type="submit">Envoyer</button>
</form>
```

Tu obtiens trois champs précédés de leur libellé (Nom, Adresse e-mail, Message) et un bouton « Envoyer ». Si tu cliques sur « Envoyer » alors qu'un champ est vide, le navigateur refuse l'envoi et te le signale (c'est l'attribut `required`, détaillé en section 7).

Essaie : copie ce code dans `contact.html`, ouvre la page, puis clique sur « Envoyer » sans rien remplir.

---

## 3. Le conteneur : `<form>`

L'élément `<form>` regroupe tous les champs et le bouton d'envoi : tout ce qui se trouve à l'intérieur est envoyé ensemble. Deux attributs règlent l'envoi :

- `action` indique l'adresse qui reçoit les données ;
- `method` indique la méthode HTTP utilisée pour les envoyer (voir ci-dessous).

### Comment un formulaire communique avec le serveur

Tu as vu au chapitre 01 que le client (ton navigateur) envoie une requête à un serveur, qui répond, selon des règles communes appelées HTTP. Un formulaire est une façon de construire cette requête : `action` dit où l'envoyer, `method` dit comment.

Il existe plusieurs méthodes HTTP, chacune correspondant à une intention. Un formulaire HTML en utilise deux :

- `get` demande une ressource au serveur. C'est la valeur par défaut.
- `post` demande au serveur de traiter des données. Elles sont placées dans le corps de la requête (la partie de la requête qui transporte les données), et non dans l'adresse.

Avec `get`, les données saisies sont ajoutées à la fin de l'URL, après un `?`, sous forme de paramètres : des paires `nom=valeur`, séparées par `&`. Prenons un petit formulaire de recherche :

```html
<form action="/search" method="get">
  <label for="q">Recherche</label>
  <input type="text" id="q" name="q">
  <button type="submit">Chercher</button>
</form>
```

Si le visiteur tape « pancakes » et valide, le navigateur demande cette URL :

```
/search?q=pancakes
```

Tu y retrouves :

- `/search` : le chemin, repris de l'attribut `action` ;
- `?` : le début des paramètres ;
- `q` : le nom du paramètre, repris de l'attribut `name` du champ ;
- `pancakes` : la valeur saisie par le visiteur.

Avec plusieurs champs, les paramètres s'enchaînent avec `&`, par exemple `/search?q=pancakes&niveau=facile`. Le serveur lit ces paramètres et s'en sert pour préparer sa réponse. C'est aussi pourquoi un champ sans `name` n'est pas envoyé : il n'aurait pas de nom de paramètre.

Pour choisir : `get` convient à une demande qui récupère quelque chose, comme une recherche. `post` convient quand le formulaire envoie des informations à traiter ou à enregistrer, en particulier des données sensibles comme un mot de passe : avec `get`, elles s'afficheraient dans la barre d'adresse. `post` ne chiffre rien pour autant : c'est le protocole HTTPS qui protège les données pendant leur transport.

Les autres méthodes HTTP et les réponses du serveur sont abordées dans les cours sur le back-end et sur les API.

> Remarque : sans serveur à l'adresse `/contact`, l'envoi ne mène nulle part. Si tu retires `action` et `method`, cliquer sur « Envoyer » recharge simplement la page en ajoutant les valeurs saisies dans l'adresse. C'est normal à ce stade.

---

## 4. Un champ : `<label>` + `<input>` ou `<textarea>`

Chaque champ du formulaire est un couple :

- le `<label>` est le libellé : le texte visible qui dit ce qu'il faut saisir ;
- l'`<input>` (ou le `<textarea>` pour un texte sur plusieurs lignes) est la zone de saisie.

```html
<label for="email">Adresse e-mail</label>
<input type="email" id="email" name="email">
```

Quatre attributs font fonctionner ce couple :

| Attribut | Sur | Rôle |
|---|---|---|
| `type` | `input` | choisit la nature du champ : `text`, `email`... (voir section 6) |
| `id` | `input` | identifiant unique du champ (même notion qu'au chapitre 04) |
| `for` | `label` | contient l'`id` du champ auquel le libellé se rapporte |
| `name` | `input` | nom sous lequel la valeur est envoyée ; un champ sans `name` n'est pas envoyé |

Dans un formulaire simple, on donne la même valeur à `id` et à `name`.

Ce lien entre `for` et `id` rend le formulaire accessible : un lecteur d'écran annonce « Adresse e-mail » quand le champ prend le focus, et un clic sur le label place le curseur dans le champ (zone cliquable plus grande, utile sur mobile).

Essaie : clique sur le texte « Adresse e-mail » : le curseur se place dans le champ. Remplace `for="email"` par `for="mail"` et recommence : le lien est rompu.

Ne remplace pas le `<label>` par l'attribut `placeholder`. Le placeholder est un texte d'aide qui disparaît dès qu'on tape ; son texte est affiché avec un contraste plus faible que le texte saisi, ce qui peut gêner les personnes malvoyantes ; et les lecteurs d'écran ne l'annoncent pas par défaut, alors qu'ils annoncent le label. Il peut servir à donner un exemple de saisie en complément d'un label, jamais à le remplacer (voir [l'attribut `placeholder`](https://developer.mozilla.org/fr/docs/Web/HTML/Reference/Attributes/placeholder)).

Il existe une seconde façon de relier un libellé à son champ : placer le champ à l'intérieur du `<label>`. Comme le champ est contenu dans le label, le navigateur sait qu'ils vont ensemble, sans `for` ni `id`. On parle d'association implicite, par opposition à l'association explicite avec `for` et `id`.

```html
<label>Nom <input type="text" name="name"></label>
```

Cette écriture est plus courte et évite d'avoir à choisir un `id` unique. Mais l'association explicite reste recommandée : elle est mieux prise en charge par les outils externes et les technologies d'assistance (comme les lecteurs d'écran), et elle sépare le label et le champ en deux éléments voisins, plus faciles à disposer avec flexbox ou grid (chapitres 10 et 11). Dans ce cours, on utilise `for` et `id`.

Pour un texte sur plusieurs lignes, on utilise `<textarea>`. L'attribut `rows` indique le nombre de lignes visibles. Contrairement à `<input>`, qui est un élément vide (chapitre 01), `<textarea>` a une balise fermante :

```html
<label for="message">Message</label>
<textarea id="message" name="message" rows="5"></textarea>
```

---

## 5. Le bouton d'envoi

`<button type="submit">` envoie le formulaire : au clic, le navigateur vérifie les champs, puis envoie les données. Le texte placé entre les balises est celui qui s'affiche sur le bouton. Le bouton doit se trouver à l'intérieur du `<form>`.

```html
<button type="submit">Envoyer</button>
```

---

## 6. Les autres types de champs

Tu connais déjà `text` et `email`. L'attribut `type` de l'`<input>` permet de choisir parmi beaucoup d'autres comportements :

| Type | Usage | Particularité |
|---|---|---|
| `text` | texte court | type par défaut |
| `email` | adresse e-mail | vérifie le format, clavier adapté sur mobile |
| `password` | mot de passe | masque la saisie |
| `number` | nombre | accepte `min`, `max`, `step` |
| `tel` | numéro de téléphone | clavier numérique sur mobile |
| `url` | adresse web | vérifie le format |
| `date` | date | sélecteur de date |
| `checkbox` | case à cocher | chaque case est indépendante (voir ci-dessous) |
| `radio` | bouton radio | un seul choix dans un groupe (voir ci-dessous) |

### Les choix : cases à cocher, boutons radio et liste déroulante

Parfois, au lieu de laisser le visiteur saisir du texte, on lui propose de choisir parmi des options prévues. HTML offre trois éléments pour cela.

#### Les cases à cocher

Une case à cocher (`<input type="checkbox">`) est une petite case que le visiteur coche ou décoche. Elle sert à activer ou désactiver une option, indépendamment des autres. On l'utilise par exemple pour :

- accepter les conditions d'utilisation ;
- s'abonner à une lettre d'information ;
- choisir plusieurs centres d'intérêt dans une liste ;
- demander à rester connecté.

```html
<input type="checkbox" id="newsletter" name="newsletter" value="yes">
<label for="newsletter">Je souhaite recevoir la lettre d'information</label>
```

L'attribut `value` donne la valeur envoyée quand la case est cochée (sans `value`, c'est `on`). Si la case est décochée, rien n'est envoyé. Pour qu'une case soit cochée dès le chargement de la page, ajoute l'attribut `checked`. Pour qu'elle soit obligatoire, comme les conditions d'utilisation, ajoute `required` : le navigateur refuse alors l'envoi tant qu'elle n'est pas cochée.

Pour proposer plusieurs cases liées, donne-leur le même `name` et des `value` différentes :

```html
<fieldset>
  <legend>Types de recettes qui t'intéressent</legend>

  <input type="checkbox" id="type-starter" name="interest" value="starter">
  <label for="type-starter">Entrées</label>

  <input type="checkbox" id="type-main" name="interest" value="main">
  <label for="type-main">Plats</label>

  <input type="checkbox" id="type-dessert" name="interest" value="dessert">
  <label for="type-dessert">Desserts</label>
</fieldset>
```

Le `<fieldset>` rassemble plusieurs champs liés, et `<legend>` donne un titre à ce groupe. Si le visiteur coche Plats et Desserts, le formulaire envoie `interest=main` et `interest=dessert`.

#### Les boutons radio

Un bouton radio (`<input type="radio">`) ressemble à une case à cocher, avec une différence essentielle : on ne peut en sélectionner qu'un seul à la fois. On l'utilise quand le visiteur doit choisir une seule option parmi plusieurs : un mode de contact, une taille, un niveau de difficulté.

Pour que des boutons forment un groupe, ils partagent le même `name` : en choisir un désélectionne les autres. Chaque bouton a sa propre `value`, et c'est celle du bouton choisi qui est envoyée. Si aucun bouton du groupe n'est choisi, rien n'est envoyé pour ce groupe. Pour qu'un bouton soit sélectionné par défaut, ajoute `checked`.

```html
<fieldset>
  <legend>Type de message</legend>

  <input type="radio" id="type-question" name="type" value="question" checked>
  <label for="type-question">Question</label>

  <input type="radio" id="type-idea" name="type" value="idea">
  <label for="type-idea">Idée de recette</label>
</fieldset>
```

#### La liste déroulante

Une liste déroulante (`<select>`) fait le même travail qu'un groupe de boutons radio : choisir une option parmi plusieurs. Mais elle prend moins de place, puisqu'une seule option est visible tant que la liste est fermée. On l'utilise surtout quand les options sont nombreuses (un pays, un mois, une catégorie) ou quand la place manque dans le formulaire. Pour deux ou trois options, des boutons radio sont souvent plus pratiques : le visiteur voit tous les choix d'un coup d'œil.

Chaque entrée de la liste est un `<option>`. Son attribut `value` est la valeur envoyée ; sans `value`, c'est le texte de l'option.

```html
<label for="subject">Sujet</label>
<select id="subject" name="subject">
  <option value="">-- Choisis un sujet --</option>
  <option value="question">Question</option>
  <option value="idea">Idée de recette</option>
  <option value="other">Autre</option>
</select>
```

La première option, avec une valeur vide, sert d'invitation : avec `required`, le navigateur ne la considère pas comme un vrai choix. Pour qu'une option soit sélectionnée par défaut, ajoute `selected` ; sinon, c'est la première. L'attribut `multiple` permet de choisir plusieurs options, mais c'est moins intuitif pour le visiteur : pour quelques options, des cases à cocher sont plus claires.

Références : [élément `<input>`](https://developer.mozilla.org/fr/docs/Web/HTML/Element/input), [`<label>`](https://developer.mozilla.org/fr/docs/Web/HTML/Element/label), [`<select>`](https://developer.mozilla.org/fr/docs/Web/HTML/Element/select), [`<textarea>`](https://developer.mozilla.org/fr/docs/Web/HTML/Element/textarea), [`<button>`](https://developer.mozilla.org/fr/docs/Web/HTML/Element/button), [`<fieldset>`](https://developer.mozilla.org/fr/docs/Web/HTML/Element/fieldset).

---

## 7. La validation native

Le navigateur sait vérifier certains champs avant l'envoi, grâce à des attributs :

| Attribut | Effet |
|---|---|
| `required` | le champ doit être rempli |
| `minlength`, `maxlength` | longueur minimale et maximale du texte |
| `min`, `max` | valeur minimale et maximale d'un nombre ou d'une date |
| `pattern` | le texte doit correspondre à une expression régulière |
| `type="email"` | le format d'une adresse e-mail est vérifié |

```html
<label for="age">Âge</label>
<input type="number" id="age" name="age" min="12" max="120" required>
```

Si une règle n'est pas respectée, le navigateur bloque l'envoi et affiche un message près du champ.

### Imposer un format avec `pattern`

Une expression régulière est une description de la forme que doit avoir un texte, écrite avec une syntaxe particulière. Par exemple, pour un code postal français de cinq chiffres :

```html
<label for="postal-code">Code postal (5 chiffres)</label>
<input type="text" id="postal-code" name="postal-code" pattern="[0-9]{5}" required>
```

`[0-9]` désigne un chiffre de 0 à 9, et `{5}` demande de le répéter cinq fois. Le texte saisi doit correspondre en entier : `12345` est accepté, `1234` et `123456` sont refusés. `pattern` s'applique aux champs de type `text`, `tel`, `email`, `url`, `password` et `search`. Le navigateur ne dit pas toujours quel format est attendu : indique-le toi-même, de façon visible, près du champ (ici dans le label).

Référence : [l'attribut `pattern`](https://developer.mozilla.org/fr/docs/Web/HTML/Reference/Attributes/pattern).

> Attention : la validation côté navigateur améliore le confort de saisie, mais elle ne remplace pas la vérification par le serveur : un utilisateur malveillant peut la contourner.

Référence : [Validation des données de formulaires](https://developer.mozilla.org/fr/docs/Learn_web_development/Extensions/Forms/Form_validation).

---

## À toi de jouer

Les solutions sont dans le fichier [corrigés du chapitre 05](./corriges/05-formulaires.md) : essaie d'abord sans.

### Exercice 1 : le formulaire de contact

Dans `contact.html`, construis un formulaire avec un champ nom (texte), un champ e-mail, un champ message (multiligne) et un bouton d'envoi. Tous les champs sont obligatoires.

Critère : chaque champ a son `<label>` relié par `for` et `id`, le type `email` est utilisé, et le navigateur refuse l'envoi si un champ est vide.

### Exercice 2 : choisir le type de champ

Pour chaque information, donne l'élément et le `type` adapté : (a) l'âge, (b) le site web personnel, (c) un choix entre « petit », « moyen » et « grand » (un seul possible), (d) l'acceptation des conditions d'utilisation, (e) un commentaire de plusieurs lignes.

Critère : cinq réponses.

### Exercice 3 : ajouter des règles de validation

Ajoute au formulaire un champ « Code postal » qui accepte exactement cinq chiffres.

Critère : le navigateur refuse un code de quatre chiffres ou contenant des lettres.

### Exercice 4 : réparer un formulaire inaccessible

Ce formulaire pose plusieurs problèmes d'accessibilité, de type de champ et d'envoi. Trouve-les.

```html
<form>
  <input type="text" placeholder="Votre nom">
  <input type="text" placeholder="Votre e-mail">
  <input type="radio" name="type" value="question"> Question
  <input type="radio" name="type" value="idea"> Idée
  <button>Envoyer</button>
</form>
```

Critère : tu as identifié l'absence de label, le mauvais type pour l'e-mail, et les champs de texte sans `name`.

---

## Erreurs fréquentes

| Symptôme | Cause probable | Vérification |
|---|---|---|
| Un clic sur le label ne place pas le curseur dans le champ | `for` et `id` ne correspondent pas | compare les deux valeurs, elles doivent être identiques |
| On peut cocher plusieurs boutons radio | les boutons n'ont pas le même `name` | donne le même `name` à tout le groupe |
| Un champ n'est pas envoyé | pas d'attribut `name` | ajoute `name` |
| Le formulaire recharge la page | pas de serveur pour traiter l'envoi | normal sans serveur ; l'envoi réel demande un traitement côté serveur |
| La validation n'apparaît pas | le bouton n'est pas dans le `<form>` ou n'est pas de type `submit` | place le bouton dans le formulaire |

---

## Récapitulatif et auto-évaluation

À retenir :

- un `<form>` regroupe des champs ; l'envoi réel demande un serveur ou un service ;
- chaque champ a un `<label>` relié par `for` et `id` ;
- `name` donne le nom sous lequel la valeur est envoyée ;
- le `type` de l'`input` choisit le comportement (e-mail, nombre, case, radio...) ;
- `method` choisit `get` (données ajoutées à l'URL après un `?`) ou `post` (données dans le corps de la requête) ;
- cases à cocher, boutons radio (même `name` pour un groupe) et liste déroulante permettent de proposer des choix ;
- `required`, `minlength`, `min`, `max` et `pattern` activent la validation native, qui ne remplace pas celle du serveur.

Questions pour t'auto-évaluer (réponses dans le fichier de corrigés) :

1. Pourquoi un `placeholder` ne remplace-t-il pas un `label` ?
2. Que faut-il pour que des boutons radio forment un groupe ?
3. À quoi sert l'attribut `name` ?
4. Cite deux attributs de validation native et leur effet.
5. Pourquoi la validation par le navigateur ne suffit-elle pas ?
6. Quelle différence y a-t-il entre `get` et `post` ?
7. Quand préférer une liste déroulante à des boutons radio ?

---

## Dans les kits

Ces notions sont appliquées au projet Ma Vitrine dans le [kit 5 jours](./kit-apprenants/html-css-5j/jour-02.md) (jour 2) et dans le [kit 3 jours](./kit-apprenants/html-css-3j/jour-01.md) (jour 1).

Chapitre suivant : 06, tableaux et médias.
