# Site ΞLYS1UM Collective

Site statique d'une page : tout est dans `index.html`.

- Hébergement : Netlify, branché sur ce dépôt GitHub. Chaque modification poussée sur la branche `main` est publiée automatiquement en 1 minute environ.
- Modifier le site : demander à Claude dans le projet « Elysium system », qui modifie `index.html` et pousse la modification.
- Photos (Fragments) : à ajouter dans un dossier `images/`.

## Annoncer le prochain événement

En bas de `index.html`, remplir le bloc `const EVENT = { ... }` (nom, Maison, date et heure, lieu, billetterie, flyer, line-up). Tant que `debut` est vide, le site affiche « Le prochain portail s'ouvre bientôt ». Une fois l'événement passé, il revient tout seul à ce message. Le flyer va dans `images/` (format portrait 4:5 idéal).
