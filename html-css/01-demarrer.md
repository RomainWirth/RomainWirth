# 01. Démarrer

Durée estimée : 40 minutes
Prérequis : savoir créer un dossier et un fichier texte sur ton ordinateur

## Objectifs

À la fin de ce chapitre, tu sais :

- expliquer à quoi servent le HTML et le navigateur ;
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

Ce cours commence par le HTML (chapitres 01 à 06), puis le CSS (chapitres 07 à 12) et la qualité du résultat (chapitre 13). Tout au long des chapitres 01 à 06, tu construis le HTML d'un petit site de recettes.

Référence : [Syntaxe de base du HTML](https://developer.mozilla.org/fr/docs/Learn_web_development/Core/Structuring_content/Basic_HTML_syntax). Pour consulter la norme elle-même, tu peux ouvrir le [HTML Standard](https://html.spec.whatwg.org/multipage/) (en anglais) : elle est très technique, la documentation de MDN est plus simple à lire.

---

## 2. Préparer le projet

Il te faut un navigateur récent et un éditeur de code (VS Code est un choix courant). Un éditeur de code colore la syntaxe et indente automatiquement, ce qu'un traitement de texte ne fait pas.

1. Crée un dossier `recipes/` à l'endroit de ton choix.
2. Ouvre ce dossier dans ton éditeur.
3. Crée un fichier `index.html` dedans.

> Remarque : `index.html` est le nom conventionnel de la page d'accueil d'un site : un serveur web l'affiche par défaut quand on demande un dossier. Garde aussi l'habitude de nommer tes dossiers et fichiers en minuscules, sans espace ni accent.

Pour voir ta page, tu peux double-cliquer sur le fichier, ce qui l'ouvre dans le navigateur. Un outil de rechargement automatique est plus pratique : l'extension Live Server de VS Code recharge la page à chaque enregistrement.

---

## 3. Ta première page

Tape le code suivant dans `index.html`. Tape-le au lieu de le copier-coller : tu retiens mieux, et tu rencontres tes premières fautes de frappe en conditions réelles.

```html
<!DOCTYPE html>
<html lang="fr">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Recettes simples</title>
  </head>
  <body>
    <h1>Recettes simples</h1>
    <p>Ma première page web.</p>
  </body>
</html>
```

Enregistre, ouvre la page : tu vois un titre et un paragraphe. L'onglet du navigateur affiche « Recettes simples ».

---

## 4. Lire un document HTML

| Ligne | Rôle |
|---|---|
| `<!DOCTYPE html>` | indique au navigateur que le document est en HTML moderne |
| `<html lang="fr">` | élément racine ; `lang` donne la langue (utile aux lecteurs d'écran et aux moteurs de recherche) |
| `<head>` | informations sur la page, non affichées dans la page |
| `<meta charset="utf-8">` | encodage des caractères, indispensable pour afficher les accents |
| `<meta name="viewport" ...>` | demande au mobile d'afficher la page à sa vraie largeur (voir le chapitre 12) |
| `<title>` | titre de l'onglet et des résultats de recherche |
| `<body>` | tout ce qui est affiché dans la page |

### Éléments, balises, attributs

```html
<a href="contact.html">Contact</a>
```

- `<a>` et `</a>` sont les balises ouvrante et fermante ; l'ensemble, avec le contenu, forme un élément ;
- `href="contact.html"` est un attribut : il apporte une information supplémentaire à la balise ouvrante (le nom, puis `=`, puis la valeur entre guillemets).

Certains éléments n'ont pas de contenu et pas de balise fermante, comme `<meta>`, `<img>` ou `<br>`. On parle d'éléments vides, ou de balises orphelines.

### Imbrication et indentation

Un élément placé dans un autre doit être fermé avant lui. On décale le code de deux espaces à chaque niveau pour que la structure soit lisible. Ce n'est pas obligatoire pour le navigateur, mais c'est indispensable pour toi.

```html
<body>
  <p>Texte avec un mot <strong>important</strong>.</p>
</body>
```

### Commentaires

```html
<!-- Ce texte n'est pas affiché dans la page -->
```

Références : [élément vide](https://developer.mozilla.org/fr/docs/Glossary/Void_element).

---

## 5. Les outils de développement

Tous les navigateurs intègrent des outils pour examiner une page. Ouvre-les avec la touche `F12`, ou par clic droit sur un élément puis « Inspecter ».

Fais cet essai :

1. Clic droit sur le titre de ta page, puis « Inspecter ».
2. Dans le panneau des éléments, double-clique sur le texte du titre et change-le.
3. Observe la page : le titre a changé à l'écran.
4. Recharge la page : le changement disparaît.

Ces outils modifient seulement ce que le navigateur affiche, pas ton fichier. Tu les utiliseras sans cesse : pour comprendre la structure d'une page, tester un style, ou chercher une erreur (chapitres 07 à 13).

Référence : [Qu'est-ce que sont les outils de développement ?](https://developer.mozilla.org/fr/docs/Learn_web_development/Howto/Tools_and_setup/What_are_browser_developer_tools).

---

## À toi de jouer

Les solutions sont dans le fichier [corrigés du chapitre 01](./corriges/01-demarrer.md) : essaie d'abord sans.

### Exercice 1 : ta première page

Dans `recipes/index.html`, remplace le titre de l'onglet par « Mes recettes », le `<h1>` par ton propre titre, et le paragraphe par une phrase d'accueil de ton choix.

Critère : l'onglet, le titre et le paragraphe affichent ton texte, avec les accents corrects.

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

---

## Dans les kits

Ces notions sont appliquées au projet Ma Vitrine dans le [kit 5 jours](./kit-apprenants/html-css-5j/jour-01.md) (jour 1) et dans le [kit 3 jours](./kit-apprenants/html-css-3j/jour-01.md) (jour 1).

Chapitre suivant : 02, le texte en HTML (titres, paragraphes, listes).
