# Bellanopolis · Kollektiv : site web

Site statique publié avec GitHub Pages.

- `index.html` : page d'accueil
- `bellano_studios.html` : location de studio (hub)
- `studio_*.html` : pages studio (photo, vidéo, fond vert, casting, fitting, webcast)
- `bellano_casting.html`, `bellano_content_creation.html` : pages services
- `panier.html` : réservation
- `404.html` : page affichée pour les pages pas encore en ligne
- `mentions-legales.html`, `politique-de-confidentialite.html`, `cgv.html` : pages légales, liées depuis le pied de page

Toutes les pages portent `noindex, nofollow` tant que le site n'est pas lancé officiellement.

## Langues

Chaque page existe en deux fichiers HTML statiques, avec le texte écrit directement dans le HTML (lisible par Google et les IA sans JavaScript) :

- `page.html` : version française
- `page-en.html` : version anglaise

Le sélecteur FR / EN mène d'un fichier à l'autre et mémorise le choix (`localStorage` `bl-lang`). Un petit script en tête de page renvoie vers l'autre langue si le visiteur l'a choisie auparavant, ou si l'adresse contient `?lang=fr` / `?lang=en`. Dans les pages anglaises, les liens internes pointent vers les fichiers `-en.html`.

Pour modifier un texte, il faut donc modifier les deux fichiers.
