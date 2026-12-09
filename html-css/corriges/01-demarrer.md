# Corrigés du chapitre 01 : démarrer

Ce fichier contient les solutions des exercices du [chapitre 01](../01-demarrer.md). Essaie d'abord de les résoudre sans le consulter.

---

## Exercice 1 : ta première page

Exemple de solution :

```html
<!DOCTYPE html>
<html lang="fr">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mes recettes</title>
  </head>
  <body>
    <h1>Bienvenue dans ma cuisine</h1>
    <p>Ici, je note mes recettes préférées.</p>
  </body>
</html>
```

Seuls le contenu de `<title>`, du `<h1>` et du `<p>` changent. La structure reste la même.

---

## Exercice 2 : trouver la faute

Il y a trois problèmes :

1. `<h1>Mes recettes préférées<h1>` : la deuxième balise ouvre un nouveau titre au lieu de fermer le premier. Il faut `</h1>`.
2. `<strong>site de cuisine</p></strong>` : les balises sont croisées. Un élément doit être fermé avant son parent : `<strong>site de cuisine</strong></p>`.
3. Il manque `<meta charset="utf-8">` dans le `<head>` : sans lui, le « é » de « préférées » peut s'afficher mal.

Version corrigée :

```html
<!DOCTYPE html>
<html lang="fr">
  <head>
    <meta charset="utf-8">
    <title>Recettes</title>
  </head>
  <body>
    <h1>Mes recettes préférées</h1>
    <p>Bienvenue sur mon <strong>site de cuisine</strong></p>
  </body>
</html>
```

---

## Exercice 3 : lire la structure

- Le titre de l'onglet : `<head>` (c'est l'élément `<title>`).
- Un paragraphe visible : `<body>`, car tout ce qui s'affiche dans la page y est placé.
- L'encodage des caractères : `<head>` (c'est `<meta charset="utf-8">`).
- Un titre `<h2>` : `<body>`, car c'est du contenu affiché.

---

## Exercice 4 : inspecter une page

La réponse dépend du site. Par exemple, pour le titre principal d'une page : balise `<h1>`, avec éventuellement un attribut `class` dont la valeur est un nom comme `title`. L'important est de repérer que la balise a un nom et que les attributs se lisent sous la forme `nom="valeur"`.

---

## Réponses aux questions d'auto-évaluation

1. Le HTML décrit la structure et le contenu de la page (titres, paragraphes, liens). Le CSS décrit son apparence (couleurs, tailles, mise en page).
2. Il indique l'encodage des caractères du fichier, ce qui permet d'afficher correctement les accents et autres caractères spéciaux.
3. Un attribut est une information ajoutée à une balise ouvrante, sous la forme `nom="valeur"`. Exemple : `href="contact.html"` sur un `<a>`.
4. Parce que l'inspecteur modifie la copie de la page que le navigateur affiche, pas ton fichier. En rechargeant, le navigateur relit le fichier d'origine.
5. C'est la convention : un serveur web renvoie par défaut ce fichier quand on demande un dossier, donc c'est la page d'accueil du site.
