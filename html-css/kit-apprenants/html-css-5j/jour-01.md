# Jour 01 : première page HTML

Durée estimée : une demi-journée

## Objectifs

- Comprendre le rôle du HTML
- Créer et ouvrir une page HTML
- Écrire la structure de base d'un document
- Utiliser les balises de texte et de listes

Aujourd'hui, tu démarres le projet Ma Vitrine.

## Dans le cours

Pour revoir ou approfondir les notions de la journée, consulte les chapitres du cours :

- chapitre 01 : [Démarrer](../../01-demarrer.md)
- chapitre 02 : [Le texte en HTML](../../02-texte-html.md)

---

## 1.1 À quoi sert le HTML ?

Le HTML (HyperText Markup Language) décrit la structure et le contenu d'une page : titres, paragraphes, liens, images, sections. Il ne s'occupe pas de l'apparence (couleurs, mise en page). C'est le rôle du CSS, que tu verras au jour 3.

Le HTML fonctionne avec des balises entre chevrons : `<p>`, `<h1>`, etc.

---

## 1.2 Mettre en place le projet

Crée un dossier `my-showcase/` et, à l'intérieur, un fichier `index.html`.

> Remarque : `index.html` est le nom conventionnel de la page d'accueil d'un site. Le navigateur l'ouvre par défaut.

Ouvre le dossier dans VS Code. Si tu as installé Live Server, fais un clic droit sur `index.html`, puis « Open with Live Server ».

---

## 1.3 La structure de base

Tout document HTML suit ce squelette. Tape-le au lieu de le copier-coller : c'est plus formateur.

```html
<!DOCTYPE html>
<html lang="fr">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Ma Vitrine</title>
  </head>
  <body>
    <h1>Bonjour</h1>
    <p>Ma première page web.</p>
  </body>
</html>
```

À quoi servent ces lignes :

| Ligne | Rôle |
|---|---|
| `<!DOCTYPE html>` | Indique que c'est du HTML5 |
| `<html lang="fr">` | Racine du document, langue française |
| `<meta charset="utf-8">` | Encodage des caractères (gère les accents) |
| `<meta name="viewport">` | Affichage correct sur mobile |
| `<title>` | Titre affiché dans l'onglet du navigateur |
| `<head>` | Informations sur la page (non visibles) |
| `<body>` | Contenu visible de la page |

Ouvre la page : tu dois voir « Bonjour » et « Ma première page web. ».

---

## 1.4 Balises paires et balises orphelines

- Balises paires : une ouverture et une fermeture, par exemple `<p>Texte</p>`.
- Balises orphelines (on parle aussi d'éléments vides) : pas de fermeture, par exemple `<br>`, `<img>`, `<meta>`.

---

## 1.5 Organiser le texte

### Titres

Il existe six niveaux, de `<h1>` (le plus important) à `<h6>` :

```html
<h1>Titre principal</h1>
<h2>Sous-titre</h2>
<h3>Sous-sous-titre</h3>
```

> Attention : on utilise en général un seul `<h1>` par page, pour le titre principal. Les autres niveaux structurent le reste de façon hiérarchique, sans sauter de niveau.

### Paragraphes et retour à la ligne

```html
<p>Un paragraphe de texte.</p>
<p>Un autre paragraphe.<br>Avec un retour à la ligne.</p>
```

### Mise en valeur

```html
<p>Un mot <strong>important</strong> et un mot <em>en emphase</em>.</p>
```

- `<strong>` : importance forte (gras par défaut)
- `<em>` : emphase (italique par défaut)

### Listes

```html
<!-- Liste à puces -->
<ul>
  <li>HTML</li>
  <li>CSS</li>
</ul>

<!-- Liste numérotée -->
<ol>
  <li>Étape 1</li>
  <li>Étape 2</li>
</ol>
```

---

## Tâches du jour

Vérifie le résultat dans le navigateur à chaque étape.

### Tâche 1.1 : structure

Crée `my-showcase/index.html` avec la structure de base du 1.3. Mets ton nom (ou celui de ton site) dans le `<title>`.

### Tâche 1.2 : titre et présentation

Dans le `<body>`, remplace le contenu par :

- un `<h1>` avec ton nom ou le nom du site ;
- un `<p>` d'une phrase qui te présente (par exemple « En formation de développement web »).

### Tâche 1.3 : une petite section « À propos »

Ajoute sous le paragraphe :

- un `<h2>` « À propos » ;
- deux `<p>` qui te décrivent (parcours, ce que tu aimes...).

### Tâche 1.4 : une liste

Ajoute :

- un `<h2>` « Ce que j'apprends » ;
- une liste à puces (`<ul>`) d'au moins 3 éléments (HTML, CSS...).

Demain, tu réorganiseras cette page avec une vraie structure (en-tête, section d'accroche, sections de contenu).

### Pour aller plus loin

Ajoute une liste numérotée « Mes objectifs » avec 3 étapes, et utilise `<strong>` pour mettre un mot en valeur dans un de tes paragraphes.

---

## Livrable

- [ ] `my-showcase/index.html` existe et s'ouvre dans le navigateur
- [ ] La structure de base est correcte (`head`, `body`, métadonnées)
- [ ] La page a un `<h1>`, des `<h2>`, des paragraphes
- [ ] Au moins une liste (`<ul>` ou `<ol>`) est présente
- [ ] Le titre de l'onglet affiche le nom de mon site

Prochain jour : [Jour 02](./jour-02.md), avec les liens, les images, la structure sémantique et le formulaire de contact.
