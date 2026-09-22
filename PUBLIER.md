# Publier le site

Le dossier `site/` est la source des pages publiques (politique de
confidentialité, conditions d'utilisation). Il est publié tel quel par GitHub
Pages depuis le dépôt **public** `sapremo-app/sapremo-app.github.io` : un
dépôt privé ne peut pas servir GitHub Pages avec un compte gratuit.

Après une modification de `site/`, commiter dans le dépôt privé, puis :

    git subtree push --prefix site pages main

(`pages` est le remote `https://github.com/sapremo-app/sapremo-app.github.io.git`.)

URL publiques (les liens de l'app en dépendent, voir `lib/config/liens.dart`) :
- https://sapremo-app.github.io/confidentialite/
- https://sapremo-app.github.io/conditions/
