# Jour 02 : contenu, sémantique et formulaire

Durée estimée : une journée

## Objectifs

- Créer des liens et insérer des images
- Structurer la page avec les balises sémantiques
- Construire un formulaire de contact
- Comprendre l'importance de l'accessibilité de base

## Dans le cours

Pour revoir ou approfondir les notions de la journée, consulte les chapitres du cours :

- chapitre 03 : [Liens et images](../../03-liens-et-images.md)
- chapitre 04 : [Structurer une page](../../04-structurer-une-page.md)
- chapitre 05 : [Formulaires](../../05-formulaires.md)

---

## 2.1 Les liens

La balise `<a>` (ancre) crée un lien. L'attribut `href` indique la destination :

```html
<!-- Lien vers un autre site -->
<a href="https://developer.mozilla.org">Documentation MDN</a>

<!-- Lien vers une section de la même page (ancre interne) -->
<a href="#contact">Aller au contact</a>

<!-- Lien qui ouvre un nouvel onglet -->
<a href="https://github.com" target="_blank" rel="noopener">Mon GitHub</a>
```

> Remarque : un lien interne (`#contact`) pointe vers l'élément qui a l'`id` correspondant (`<section id="contact">`). On s'en sert pour la navigation du site. Pour un lien qui s'ouvre dans un nouvel onglet (`target="_blank"`), on ajoute `rel="noopener"` par précaution de sécurité.

---

## 2.2 Les images

La balise `<img>` (orpheline) insère une image :

```html
<img src="images/photo.jpg" alt="Portrait de profil">
```

- `src` : chemin vers le fichier image ;
- `alt` : description textuelle de l'image.

> Attention : l'attribut `alt` est obligatoire. Il s'affiche si l'image ne charge pas, et il est lu par les lecteurs d'écran (accessibilité). Décris ce que montre l'image.

Crée un dossier `images/` dans ton projet et places-y une image de taille raisonnable (quelques centaines de ko au plus) : une photo personnelle ou une image libre de droits. Au jour 5, tu la rendras adaptable à la largeur de l'écran.

---

## 2.3 Les balises sémantiques

Plutôt que d'empiler des `<div>` sans signification, on utilise des balises qui décrivent le rôle de chaque zone. C'est meilleur pour l'accessibilité et le référencement.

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
      <p>...</p>
    </section>
  </main>

  <footer>
    <p>© 2026 Mon nom</p>
  </footer>
</body>
```

| Balise | Rôle |
|---|---|
| `<header>` | En-tête de la page (titre, navigation) |
| `<nav>` | Menu de navigation |
| `<main>` | Contenu principal (un seul par page) |
| `<section>` | Section thématique de contenu |
| `<article>` | Contenu autonome (un article, une carte de projet...) |
| `<footer>` | Pied de page |
| `<div>` | Conteneur générique, sans signification : à utiliser seulement quand aucune balise sémantique ne convient (par exemple pour regrouper des cartes dans une mise en page) |

---

## 2.4 Le formulaire de contact

Un formulaire regroupe des champs de saisie dans une balise `<form>` :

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

Points clés :

- Chaque `<label>` est relié à son champ : la valeur de `for` doit correspondre à l'`id` du champ. Cliquer sur le label active le champ (accessibilité).
- `type="email"` vérifie le format de l'email ; `type="text"` convient au texte libre.
- `<textarea>` sert pour un message sur plusieurs lignes.
- `required` rend le champ obligatoire.
- `<button type="submit">` envoie le formulaire.

> Remarque : sans JavaScript ni serveur, ce formulaire ne transmet rien. Cliquer sur « Envoyer » recharge simplement la page, avec les valeurs saisies dans l'adresse : c'est normal à ce stade. Ici, on apprend à le structurer correctement. Pour le rendre fonctionnel plus tard, on utiliserait un service de formulaires en ligne ou du code côté serveur.

---

## Tâches du jour

### Tâche 2.1 : passer en structure sémantique

Réorganise ton `index.html` d'hier avec `<header>` (le `<h1>` et la navigation), `<main>`, plusieurs `<section>` et un `<footer>`. Place le paragraphe de présentation d'hier dans une section d'accroche (`class="hero"`) avec un `<h2>`, et déplace dans `#about` les paragraphes et la liste.

### Tâche 2.2 : navigation

Dans le `<nav>`, ajoute des liens vers chaque section (`#about`, `#projects`, `#contact`). Clique dessus : la page doit défiler vers la bonne section.

### Tâche 2.3 : une image

Ajoute une image dans ta section « À propos » (avec un `alt` descriptif). Vérifie qu'elle s'affiche.

### Tâche 2.4 : section « Projets »

Dans `#projects`, crée 3 `<article>`, chacun contenant un `<h3>` (titre du projet), un `<p>` (description) et un lien `<a>` (vers un projet ou un site).

### Tâche 2.5 : formulaire de contact

Dans la section « Contact », ajoute le formulaire du 2.4 (nom, email, message, bouton). Vérifie que cliquer sur un label active bien le champ correspondant.

### Pour aller plus loin

Ajoute un lien `mailto:` dans le footer (`<a href="mailto:ton@email.fr">Écris-moi</a>`) et un champ `<select>` dans le formulaire pour choisir un sujet.

---

## Livrable

- [ ] La page utilise `header`, `nav`, `main`, `section`, `footer`
- [ ] La section d'accroche (`hero`) est présente
- [ ] La navigation mène aux bonnes sections via les ancres
- [ ] Au moins une image avec un `alt` descriptif s'affiche
- [ ] La section « Projets » contient 3 `<article>`
- [ ] Un formulaire de contact structuré (labels reliés aux champs) est présent

Prochain jour : [Jour 03](./jour-03.md), pour donner du style à tout cela avec le CSS.
