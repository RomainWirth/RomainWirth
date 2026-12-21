# Corrigés du chapitre 01 : démarrer

Ce fichier contient les solutions des exercices du [chapitre 01](../01-demarrer.md). Essaie d'abord de les résoudre sans le consulter.

---

## Exercice 1 : une page à toi

Exemple de solution :

```html
<!DOCTYPE html>
<html lang="fr">
  <head>
    <meta charset="utf-8">
    <title>Mon plat préféré</title>
  </head>
  <body>
    <h1>Les lasagnes</h1>
    <p>Ce sont mes plats préférés depuis toujours.</p>
    <p>On les prépare en couches, avec une sauce tomate et du fromage.</p>
  </body>
</html>
```

- `lang="fr"` : la langue du contenu est le français ;
- `<title>` dans le `<head>` : le texte qui s'affiche dans l'onglet ;
- `<h1>` dans le `<body>` : le titre de la page ;
- deux éléments `<p>` dans le `<body>` : les deux paragraphes.

Ton contenu sera différent : seule la structure compte.

---

## Exercice 2 : trouver les fautes

Il y a trois problèmes :

1. Il manque un `<title>` dans le `<head>` : sans lui, l'onglet n'affiche pas de titre de page.
2. `<strong>` est ouvert dans le `<h1>` mais fermé après lui : les balises se chevauchent. Un élément doit être fermé avant son parent.
3. Comme `</h1>` arrive avant `</strong>`, le texte « du dimanche » se retrouve en dehors du titre et passe à la ligne.

Version corrigée :

```html
<!DOCTYPE html>
<html lang="fr">
  <head>
    <title>Mon dimanche</title>
  </head>
  <body>
    <h1>Mes <strong>plats</strong> du dimanche</h1>
    <p>Une soupe maison.</p>
  </body>
</html>
```

- `<title>Mon dimanche</title>` est ajouté dans le `<head>` ;
- `</strong>` est placé après « plats », avant `</h1>` : l'élément `<strong>` est fermé avant son parent ;
- `</h1>` est placé après « du dimanche » : le titre entier est dans le `<h1>`.

---

## Exercice 3 : lire la structure

- Le titre de l'onglet : `<head>` (c'est l'élément `<title>`).
- Le texte du `<h1>` : `<body>`, car c'est du contenu affiché dans la page.
- L'encodage des caractères : `<head>` (c'est `<meta charset="utf-8">`).
- Un paragraphe `<p>` : `<body>`, car c'est du contenu affiché.

---

## Exercice 4 : inspecter une page

La réponse dépend du site. Par exemple, pour le titre principal d'une page : balise `<h1>`, avec éventuellement un attribut `class` dont la valeur est un nom comme `title`. Une balise peut aussi n'avoir aucun attribut. L'important est de repérer que la balise a un nom et que les attributs se lisent sous la forme `nom="valeur"`.

---

## Exercice 5 : décomposer une URL

Pour `https://recettes.example.fr/desserts/gateau-yaourt.html` :

- le protocole est `https` ;
- le nom de domaine est `recettes.example.fr` ;
- le chemin est `/desserts/gateau-yaourt.html`.

Pour un site fait de fichiers, le chemin indique l'emplacement du fichier sur le serveur : le fichier `gateau-yaourt.html`, dans le dossier `desserts` du site.

---

## Exercice 6 : nommer ses fichiers

- `Ma Recette Crêpes.HTML` devient `ma-recette-crepes.html` : minuscules (extension comprise), accent retiré, tirets à la place des espaces ;
- `Photo Été.JPG` devient `photo-ete.jpg` : minuscules, accents retirés, tiret ;
- `pageContact.html` devient `page-contact.html` : la majuscule du camel case disparaît, remplacée par un tiret (kebab case) ;
- `index final.html` devient `index-final.html` : tiret à la place de l'espace.

---

## Réponses aux questions d'auto-évaluation

1. Le HTML décrit la structure et le contenu de la page (titres, paragraphes, liens). Le CSS décrit son apparence (couleurs, tailles, mise en page).
2. Il indique l'encodage des caractères du fichier, ce qui permet d'afficher correctement les accents et autres caractères spéciaux.
3. Un attribut est une information ajoutée à une balise ouvrante, sous la forme `nom="valeur"`. Exemple : `href="contact.html"` sur un `<a>`.
4. Parce que l'inspecteur modifie la copie de la page que le navigateur affiche, pas ton fichier. En rechargeant, le navigateur relit le fichier d'origine.
5. C'est la convention : `index.html` est le nom habituel de la page d'accueil d'un site.
6. Le client (ton navigateur) demande la page à un serveur. Le serveur, qui stocke les fichiers du site, les envoie en réponse. Le navigateur les interprète et affiche la page.
7. Le chemin est `/recipes/index.html`, la partie qui suit le nom de domaine. Il indique où se trouve la ressource sur le serveur : pour un site fait de fichiers, le fichier `index.html` placé dans le dossier `recipes`.
8. `ma-page-contact.html` : des minuscules (extension comprise), des tirets à la place des espaces.
