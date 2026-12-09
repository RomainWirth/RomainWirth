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

Un formulaire est le moyen de recueillir des informations : un message de contact, une inscription, une recherche. Avant d'écrire du code, retiens un point important : un formulaire HTML seul ne sait que collecter et vérifier des données. Pour les recevoir et les traiter, il faut un serveur ou un service en ligne. Dans ce cours, tu apprends à construire et à structurer le formulaire.

Tu vas écrire le formulaire de contact de ton site, dans `contact.html`.

Référence : [Mon premier formulaire HTML](https://developer.mozilla.org/fr/docs/Learn_web_development/Extensions/Forms/Your_first_form).

---

## 2. Un formulaire de contact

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

- `<form>` regroupe les champs. `action` indique l'adresse qui reçoit les données, `method` la façon de les envoyer (`post` pour envoyer dans le corps de la requête, `get` pour les mettre dans l'adresse).
- `<input>` est un champ de saisie. Son comportement dépend de l'attribut `type`.
- `<textarea>` est un champ multiligne.
- `<button type="submit">` envoie le formulaire.

> Remarque : sans serveur à l'adresse `/contact`, l'envoi ne mène nulle part. Si tu retires `action` et `method`, cliquer sur « Envoyer » recharge simplement la page en ajoutant les valeurs saisies dans l'adresse. C'est normal à ce stade.

---

## 3. Relier un champ à son libellé

Chaque champ doit avoir un `<label>`. L'attribut `for` du label doit correspondre à l'`id` du champ :

```html
<label for="email">Adresse e-mail</label>
<input type="email" id="email" name="email">
```

Ce lien rend le formulaire accessible : un lecteur d'écran annonce « Adresse e-mail » quand le champ prend le focus, et un clic sur le label place le curseur dans le champ (zone cliquable plus grande, utile sur mobile).

Ne remplace pas le `<label>` par l'attribut `placeholder`. Le placeholder est un texte d'aide qui disparaît dès qu'on tape, et il est souvent peu contrasté. Il peut compléter un label, jamais le remplacer.

Une alternative : envelopper le champ dans le label, sans `for` ni `id` :

```html
<label>Nom <input type="text" name="name"></label>
```

---

## 4. L'attribut `name`

`id` sert à relier le label et à cibler le champ. `name` donne le nom sous lequel la valeur est envoyée. Un champ sans `name` n'est pas envoyé avec le formulaire. Dans un formulaire simple, on donne la même valeur aux deux attributs.

---

## 5. Les types de champs

| Type | Usage | Particularité |
|---|---|---|
| `text` | texte court | type par défaut |
| `email` | adresse e-mail | vérifie le format, clavier adapté sur mobile |
| `password` | mot de passe | masque la saisie |
| `number` | nombre | accepte `min`, `max`, `step` |
| `tel` | numéro de téléphone | clavier numérique sur mobile |
| `url` | adresse web | vérifie le format |
| `date` | date | sélecteur de date |
| `checkbox` | case à cocher | chaque case est indépendante |
| `radio` | bouton radio | un seul choix dans un groupe |

### Cases à cocher et boutons radio

Pour les boutons radio, tous les boutons d'un même groupe partagent le même `name`, ce qui permet de n'en choisir qu'un seul. On regroupe le tout avec `fieldset` et `legend` :

```html
<fieldset>
  <legend>Type de message</legend>

  <input type="radio" id="type-question" name="type" value="question" checked>
  <label for="type-question">Question</label>

  <input type="radio" id="type-idea" name="type" value="idea">
  <label for="type-idea">Idée de recette</label>
</fieldset>

<input type="checkbox" id="newsletter" name="newsletter" value="yes">
<label for="newsletter">Je souhaite recevoir la lettre d'information</label>
```

L'attribut `value` donne la valeur envoyée si le choix est sélectionné.

### Liste déroulante

```html
<label for="subject">Sujet</label>
<select id="subject" name="subject">
  <option value="question">Question</option>
  <option value="idea">Idée de recette</option>
  <option value="other">Autre</option>
</select>
```

Références : [élément `<input>`](https://developer.mozilla.org/fr/docs/Web/HTML/Element/input), [`<label>`](https://developer.mozilla.org/fr/docs/Web/HTML/Element/label), [`<select>`](https://developer.mozilla.org/fr/docs/Web/HTML/Element/select), [`<textarea>`](https://developer.mozilla.org/fr/docs/Web/HTML/Element/textarea), [`<button>`](https://developer.mozilla.org/fr/docs/Web/HTML/Element/button), [`<fieldset>`](https://developer.mozilla.org/fr/docs/Web/HTML/Element/fieldset).

---

## 6. La validation native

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

Ce formulaire pose deux problèmes d'accessibilité et un problème d'envoi. Trouve-les.

```html
<form>
  <input type="text" placeholder="Votre nom">
  <input type="text" placeholder="Votre e-mail">
  <input type="radio" name="type" value="question"> Question
  <input type="radio" name="type" value="idea"> Idée
  <button>Envoyer</button>
</form>
```

Critère : tu as identifié l'absence de label, le mauvais type pour l'e-mail, et le champ sans `name`.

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
- `required`, `minlength`, `min`, `max` et `pattern` activent la validation native, qui ne remplace pas celle du serveur.

Questions pour t'auto-évaluer (réponses dans le fichier de corrigés) :

1. Pourquoi un `placeholder` ne remplace-t-il pas un `label` ?
2. Que faut-il pour que des boutons radio forment un groupe ?
3. À quoi sert l'attribut `name` ?
4. Cite deux attributs de validation native et leur effet.
5. Pourquoi la validation par le navigateur ne suffit-elle pas ?

---

## Dans les kits

Ces notions sont appliquées au projet Ma Vitrine dans le [kit 5 jours](./kit-apprenants/html-css-5j/jour-02.md) (jour 2) et dans le [kit 3 jours](./kit-apprenants/html-css-3j/jour-01.md) (jour 1).

Chapitre suivant : 06, tableaux et médias.
