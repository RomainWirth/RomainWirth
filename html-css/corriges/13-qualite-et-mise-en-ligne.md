# Corrigés du chapitre 13 : qualité et mise en ligne

Ce fichier contient les solutions des exercices du [chapitre 13](../13-qualite-et-mise-en-ligne.md). Essaie d'abord de les résoudre sans le consulter.

---

## Exercice 1 : l'audit au clavier

Les problèmes typiques :

- un élément cliquable qui n'est pas un lien ni un bouton (par exemple une `div` avec un clic) n'est pas atteint par Tab : remplace-le par un `<a>` ou un `<button>` ;
- aucun contour visible sur le focus : retire `outline: none` ou ajoute un style `:focus-visible` ;
- un ordre de tabulation illogique : il suit l'ordre du code HTML, donc réorganise le HTML plutôt que de forcer l'ordre en CSS.

Correction type :

```css
a:focus-visible,
button:focus-visible,
input:focus-visible {
  outline: 2px solid currentColor;
  outline-offset: 2px;
}
```

---

## Exercice 2 : vérifier un contraste

Un texte blanc sur `#7fb3e6` donne un rapport d'environ 2,2:1, très inférieur à 4,5:1 : le texte est difficile à lire. La valeur exacte affichée par ton outil peut varier légèrement selon l'outil, mais elle reste largement sous le seuil.

Pour passer le seuil, assombris le fond. Par exemple, `#2563eb` avec du texte blanc donne un contraste d'environ 5,2:1, qui passe. Tu peux le vérifier dans le sélecteur de couleur des outils de développement.

---

## Exercice 3 : valider ta page

Les erreurs que tu rencontreras probablement : `alt` manquant, `lang` absent, balise mal fermée, `id` en double. Corrige de haut en bas, puis relance le validateur jusqu'à obtenir zéro erreur : une correction en haut du document fait souvent disparaître plusieurs messages plus bas.

---

## Exercice 4 : trouver les problèmes d'un extrait

Problèmes possibles (cinq suffisent) :

1. pas de `<!DOCTYPE html>` ;
2. pas d'attribut `lang` sur `<html>` ;
3. pas de `<meta charset>` ni de `<meta name="viewport">` ;
4. le titre `<title>Page</title>` n'est pas explicite ;
5. des `<div>` au lieu de `header` et `main` ;
6. le titre commence par un `h3` au lieu d'un `h1` ;
7. le nom de fichier `Photo 1.JPG` contient une majuscule, un espace et une extension en capitales ;
8. l'image n'a pas d'attribut `alt` ;
9. le texte de lien « Cliquez ici » n'est pas explicite ;
10. le champ n'a pas de `<label>` (le `placeholder` ne le remplace pas) et son type devrait être `email`.

Version corrigée :

```html
<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Mon site : accueil</title>
</head>
<body>
  <header>
    <h1>Mon site</h1>
  </header>
  <main>
    <img src="images/photo-1.jpg" alt="Description de la photo" width="800" height="600">
    <a href="page2.html">Lire la deuxième page</a>

    <label for="email">Adresse e-mail</label>
    <input type="email" id="email" name="email">
  </main>
</body>
</html>
```

---

## Exercice 5 : publier

Si la page affiche une erreur 404, vérifie que `index.html` est bien à la racine du dépôt et que la branche et le dossier choisis dans Pages sont corrects. Si les styles ou les images manquent, compare les chemins avec les noms réels des fichiers, en respectant la casse.

---

## Réponses aux questions d'auto-évaluation

1. Pour indiquer la langue de la page : les lecteurs d'écran choisissent alors la bonne prononciation, et les navigateurs peuvent proposer une traduction pertinente.
2. 4,5:1 (3:1 pour le grand texte).
3. Parce que les personnes qui naviguent au clavier ne verraient plus où elles se trouvent dans la page.
4. À repérer les erreurs de code (balises mal fermées, attributs invalides, `id` en double) que le navigateur corrige silencieusement.
5. Le serveur distingue les majuscules des minuscules, ce qui n'est pas toujours le cas sur ton ordinateur : un nom de fichier ou un chemin dont la casse est fausse fonctionne chez toi et échoue en ligne.
