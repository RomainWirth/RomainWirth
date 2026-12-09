# Jour 01 : HTML complet

Durée estimée : une demi-journée à une journée

## Objectifs

- Structure de base d'une page HTML
- Texte, listes, liens, images
- Balises sémantiques
- Formulaire de contact

En une journée, tu poses toute la structure de Ma Vitrine. Le style viendra au jour 2.

## Dans le cours

Pour revoir ou approfondir les notions de la journée, consulte les chapitres du cours :

- chapitre 01 : [Démarrer](../../01-demarrer.md)
- chapitre 02 : [Le texte en HTML](../../02-texte-html.md)
- chapitre 03 : [Liens et images](../../03-liens-et-images.md)
- chapitre 04 : [Structurer une page](../../04-structurer-une-page.md)
- chapitre 05 : [Formulaires](../../05-formulaires.md)

---

## 1.1 Le rôle du HTML

Le HTML décrit la structure et le contenu d'une page (titres, textes, liens, images), pas l'apparence (c'est le rôle du CSS, au jour 2). Il fonctionne avec des balises entre chevrons : `<p>`, `<h1>`...

- Balises paires : `<p>Texte</p>` (ouverture et fermeture).
- Balises orphelines (ou éléments vides) : `<img>`, `<br>`, `<meta>` (pas de fermeture).

---

## 1.2 Structure de base

Crée un dossier `my-showcase/` avec un fichier `index.html`. Tape le squelette ci-dessous au lieu de le copier-coller : c'est plus formateur.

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

| Élément | Rôle |
|---|---|
| `<!DOCTYPE html>` | Document HTML5 |
| `lang="fr"` | Langue de la page |
| `<meta charset="utf-8">` | Encodage (accents) |
| `<meta name="viewport">` | Affichage mobile correct (indispensable pour le responsive) |
| `<title>` | Titre de l'onglet |
| `<head>` / `<body>` | Métadonnées / contenu visible |

Ouvre la page dans le navigateur (idéalement avec Live Server).

---

## 1.3 Texte et listes

```html
<h1>Titre principal</h1>   <!-- un seul par page -->
<h2>Sous-titre</h2>

<p>Un paragraphe avec un mot <strong>important</strong> et un mot <em>en emphase</em>.</p>

<ul>                        <!-- liste à puces -->
  <li>HTML</li>
  <li>CSS</li>
</ul>

<ol>                        <!-- liste numérotée -->
  <li>Étape 1</li>
  <li>Étape 2</li>
</ol>
```

> Attention : on utilise un seul `<h1>` par page ; les autres niveaux (`<h2>`, `<h3>`) structurent la page de façon hiérarchique, sans sauter de niveau.

---

## 1.4 Liens et images

```html
<!-- Liens -->
<a href="https://github.com" target="_blank" rel="noopener">Mon GitHub</a>
<a href="#contact">Aller au contact</a>   <!-- vers un id de la page -->

<!-- Image (alt obligatoire) -->
<img src="images/photo.jpg" alt="Portrait de profil">
```

> Remarque : `rel="noopener"` est une précaution de sécurité pour les liens qui s'ouvrent dans un nouvel onglet (`target="_blank"`).

> Attention : l'attribut `alt` est obligatoire. Il décrit l'image : il s'affiche si l'image ne charge pas et il est lu par les lecteurs d'écran. Crée un dossier `images/` pour tes fichiers et choisis une image de taille raisonnable (quelques centaines de ko au plus) : au jour 3, tu la rendras adaptable à la largeur de l'écran.

---

## 1.5 Balises sémantiques

On structure la page avec des balises qui décrivent le rôle de chaque zone (meilleur pour l'accessibilité et le référencement) :

```html
<body>
  <header>
    <h1>Mon site</h1>
    <nav>
      <a href="#about">À propos</a>
      <a href="#projects">Projets</a>
      <a href="#contact">Contact</a>
    </nav>
  </header>

  <main>
    <section class="hero">
      <h2>Titre d'accroche</h2>
      <p>Une phrase pour se présenter.</p>
      <a href="#contact">Me contacter</a>
    </section>

    <section id="about">
      <h2>À propos</h2>
      <p>...</p>
    </section>

    <section id="projects">
      <h2>Projets</h2>
      <article>
        <h3>Titre du projet</h3>
        <p>...</p>
      </article>
    </section>

    <section id="contact">
      <h2>Contact</h2>
      <!-- formulaire -->
    </section>
  </main>

  <footer>
    <p>© 2026 Mon nom</p>
  </footer>
</body>
```

| Balise | Rôle |
|---|---|
| `<header>` | En-tête (titre et navigation) |
| `<nav>` | Menu de navigation |
| `<main>` | Contenu principal (un seul par page) |
| `<section>` | Section thématique |
| `<article>` | Contenu autonome (ici, une carte de projet) |
| `<footer>` | Pied de page |
| `<div>` | Conteneur générique, sans signification : à utiliser seulement quand aucune balise sémantique ne convient (par exemple pour regrouper des cartes) |

---

## 1.6 Le formulaire de contact

```html
<form>
  <label for="name">Nom</label>
  <input type="text" id="name" name="name" required>

  <label for="email">Email</label>
  <input type="email" id="email" name="email" required>

  <label for="message">Message</label>
  <textarea id="message" name="message" rows="5" required></textarea>

  <button type="submit">Envoyer</button>
</form>
```

- Chaque `<label>` est relié à son champ : la valeur de `for` doit correspondre à l'`id` du champ (accessibilité).
- `type="email"` valide le format ; `required` rend le champ obligatoire.

> Remarque : sans JavaScript ni serveur, le formulaire ne transmet rien. Cliquer sur « Envoyer » recharge la page avec les valeurs dans l'adresse : c'est normal à ce stade. On apprend ici à le structurer. Pour le rendre fonctionnel plus tard, on utiliserait un service de formulaires en ligne ou du code côté serveur.

---

## Tâches du jour

Vérifie le résultat dans le navigateur à chaque étape.

### Tâche 1.1 : structure et sémantique

Crée `my-showcase/index.html` avec la structure de base, puis organise le `<body>` avec `header`, `nav`, `main`, une section d'accroche (`class="hero"`), trois `<section>` (`#about`, `#projects`, `#contact`) et un `<footer>`.

### Tâche 1.2 : contenu « À propos »

Dans la section d'accroche : un `<h2>` et une phrase de présentation. Dans « À propos » : un `<h2>`, deux paragraphes de présentation, une liste de ce que tu apprends, et une image (avec `alt`).

### Tâche 1.3 : projets

Dans la section « Projets », ajoute 3 `<article>`, chacun avec un `<h3>`, un `<p>` et un lien `<a>`.

### Tâche 1.4 : navigation et formulaire

Relie les liens du `<nav>` aux sections (`#about`...). Ajoute le formulaire de contact du 1.6 dans la section « Contact ».

### Pour aller plus loin

Ajoute un lien `mailto:` dans le footer et un champ `<select>` (choix du sujet) dans le formulaire.

---

## Livrable

- [ ] La page utilise `header`, `nav`, `main`, `section`, `footer`
- [ ] La section d'accroche (`hero`) est présente
- [ ] Titres, paragraphes, au moins une liste et une image (avec `alt`)
- [ ] La navigation mène aux bonnes sections
- [ ] La section « Projets » contient 3 `<article>`
- [ ] Un formulaire de contact structuré (labels reliés aux champs)

Prochain jour : [Jour 02](./jour-02.md), pour donner du style avec le CSS et maîtriser le box model.
