# État du projet à la fin du chapitre 06

Ce document décrit le projet « Mes recettes préférées » tel qu'il doit se présenter à la fin du [chapitre 06](../06-tableaux-et-medias.md). Compare-le avec ton propre dossier. Si ton projet est incomplet ou trop différent, repars de cet état : tu pourras suivre les chapitres suivants sans être bloqué.

Cet état ne contient aucun CSS. Il ne contient pas non plus de classe : tu les ajouteras à partir du [chapitre 07](../07-css-premiers-pas.md).

---

## L'arborescence

```text
recipes/
  index.html
  contact.html
  images/
    crepes.jpg
```

L'image `crepes.jpg` est fournie avec le cours : [télécharge-la ici](../ressources/crepes.jpg) et range-la dans le dossier `images/`. C'est une photo téléchargée gratuitement sur [Pexels](https://www.pexels.com/), recadrée au format 800 × 600 pixels. Tu peux utiliser une autre image à condition de la nommer `crepes.jpg`.

---

## `index.html`

```html
<!DOCTYPE html>
<html lang="fr">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Recettes</title>
  </head>
  <body>
    <header>
      <h1>Mes recettes préférées</h1>
      <nav>
        <a href="index.html">Accueil</a>
        <a href="contact.html">Contact</a>
      </nav>
    </header>

    <main>
      <article id="crepes">
        <h2>Crêpes</h2>
        <p>Une pâte souple, prête en dix minutes.</p>

        <figure>
          <img src="images/crepes.jpg" alt="Deux crêpes pliées en triangle et saupoudrées de sucre glace, sur une assiette bleue, avec des fraises et une feuille de menthe" width="800" height="600">
          <figcaption>Crêpes prêtes à servir.</figcaption>
        </figure>

        <h3>Ingrédients</h3>
        <ul>
          <li>250 g de farine</li>
          <li>3 œufs</li>
          <li>50 cl de lait</li>
        </ul>

        <h3>Préparation</h3>
        <ol>
          <li>Mélange la farine et les œufs.</li>
          <li>Ajoute le lait petit à petit.</li>
          <li>Laisse reposer la pâte.</li>
          <li>Fais cuire les crêpes dans une poêle chaude.</li>
        </ol>

        <p>Laisse reposer la pâte <strong>une heure</strong>.</p>
      </article>

      <article id="notes">
        <h2>Notes</h2>
        <p>Une pincée de sel suffit.</p>
        <p><a href="#crepes">Retour aux crêpes</a></p>
      </article>

      <section id="temps">
        <h2>Temps de préparation</h2>
        <table>
          <caption>Temps de préparation des recettes</caption>
          <thead>
            <tr>
              <th scope="col">Recette</th>
              <th scope="col">Préparation</th>
              <th scope="col">Cuisson</th>
            </tr>
          </thead>
          <tbody>
            <tr>
              <th scope="row">Crêpes</th>
              <td>10 min</td>
              <td>20 min</td>
            </tr>
            <tr>
              <th scope="row">Gaufres</th>
              <td>15 min</td>
              <td>10 min</td>
            </tr>
          </tbody>
        </table>
      </section>
    </main>

    <footer>
      <p>© 2026 Mes recettes préférées</p>
    </footer>
  </body>
</html>
```

---

## `contact.html`

```html
<!DOCTYPE html>
<html lang="fr">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Contact</title>
  </head>
  <body>
    <header>
      <h1>Mes recettes préférées</h1>
      <nav>
        <a href="index.html">Accueil</a>
        <a href="contact.html">Contact</a>
      </nav>
    </header>

    <main>
      <h2>Contact</h2>
      <form action="/contact" method="post">
        <label for="name">Nom</label>
        <input type="text" id="name" name="name" required>

        <label for="email">Adresse e-mail</label>
        <input type="email" id="email" name="email" required>

        <label for="message">Message</label>
        <textarea id="message" name="message" rows="5" required></textarea>

        <button type="submit">Envoyer</button>
      </form>
    </main>

    <footer>
      <p>© 2026 Mes recettes préférées</p>
    </footer>
  </body>
</html>
```

---

## Ce que tu peux avoir en plus

Selon les exercices que tu as faits, ton projet peut contenir d'autres éléments : une vidéo, une `iframe`, un menu de la semaine, des ancres vers les titres « Ingrédients » et « Préparation ». Ils ne sont pas nécessaires pour la suite.
