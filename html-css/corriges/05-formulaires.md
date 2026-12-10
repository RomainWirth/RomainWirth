# Corrigés du chapitre 05 : formulaires

Ce fichier contient les solutions des exercices du [chapitre 05](../05-formulaires.md). Essaie d'abord de les résoudre sans le consulter.

---

## Exercice 1 : le formulaire de contact

```html
<form>
  <label for="name">Nom</label>
  <input type="text" id="name" name="name" required>

  <label for="email">Adresse e-mail</label>
  <input type="email" id="email" name="email" required>

  <label for="message">Message</label>
  <textarea id="message" name="message" rows="5" required></textarea>

  <button type="submit">Envoyer</button>
</form>
```

Sans `action`, le formulaire recharge la page à l'envoi : c'est suffisant pour tester la validation. `required` empêche l'envoi d'un champ vide, `type="email"` vérifie en plus le format.

---

## Exercice 2 : choisir le type de champ

- (a) l'âge : `<input type="number">`, avec éventuellement `min` et `max`.
- (b) le site web : `<input type="url">`.
- (c) un choix unique parmi trois : trois `<input type="radio">` qui partagent le même `name` (ou un `<select>`).
- (d) l'acceptation des conditions : `<input type="checkbox">`.
- (e) un commentaire de plusieurs lignes : `<textarea>`.

---

## Exercice 3 : ajouter des règles de validation

```html
<label for="postal-code">Code postal (5 chiffres)</label>
<input type="text" id="postal-code" name="postal-code" pattern="[0-9]{5}" required>
```

`pattern="[0-9]{5}"` impose exactement cinq chiffres. On utilise `type="text"` plutôt que `number` : un code postal n'est pas un nombre (il peut commencer par zéro, et on n'additionne pas des codes postaux).

---

## Exercice 4 : réparer un formulaire inaccessible

Les problèmes :

1. Aucun `<label>` : le `placeholder` disparaît à la saisie et n'est pas un libellé fiable.
2. Le champ e-mail est de type `text` : il faut `type="email"` pour la vérification du format.
3. Aucun champ n'a d'attribut `name` : les valeurs ne seraient pas envoyées. (Les boutons radio en ont un, mais pas les deux champs de texte.)

Les boutons radio n'ont pas non plus de `<label>`, et ils gagneraient à être regroupés dans un `<fieldset>` avec `<legend>`.

Version corrigée :

```html
<form>
  <label for="name">Nom</label>
  <input type="text" id="name" name="name">

  <label for="email">Adresse e-mail</label>
  <input type="email" id="email" name="email">

  <fieldset>
    <legend>Type de message</legend>
    <input type="radio" id="type-question" name="type" value="question">
    <label for="type-question">Question</label>
    <input type="radio" id="type-idea" name="type" value="idea">
    <label for="type-idea">Idée</label>
  </fieldset>

  <button type="submit">Envoyer</button>
</form>
```

---

## Réponses aux questions d'auto-évaluation

1. Le placeholder disparaît dès qu'on commence à taper, son texte est affiché avec un contraste plus faible que le texte saisi, et les lecteurs d'écran ne l'annoncent pas par défaut, alors qu'ils annoncent le label. Un `label` reste visible et relié au champ.
2. Ils doivent partager le même attribut `name`.
3. `name` est le nom sous lequel la valeur du champ est envoyée avec le formulaire. Un champ sans `name` n'est pas envoyé.
4. Par exemple : `required` (le champ doit être rempli) et `minlength` (longueur minimale du texte). On peut aussi citer `min` et `max` (bornes d'un nombre) ou `pattern` (format imposé).
5. Parce qu'elle peut être contournée : la vérification définitive des données doit être faite par le serveur.
6. Avec `get`, les données sont ajoutées à l'URL après un `?` : cela convient à une demande qui récupère quelque chose, comme une recherche. Avec `post`, elles sont placées dans le corps de la requête : cela convient à l'envoi d'informations à traiter ou à enregistrer, en particulier des données sensibles. Aucun des deux ne chiffre les données : c'est HTTPS qui les protège pendant le transport.
7. Quand les options sont nombreuses ou que la place manque : une liste déroulante n'affiche qu'une option tant qu'elle est fermée. Pour deux ou trois options, des boutons radio sont souvent plus pratiques, car tous les choix sont visibles d'un coup d'œil.
