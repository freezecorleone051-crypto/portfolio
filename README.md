# Portfolio de Jenovic Mutala

Mon site personnel : présentation, compétences, projets, services et contact.

Deux pages en HTML, CSS et JavaScript, sans bibliothèque ni étape de compilation :

- `index.html` : le portfolio.
- `demo-boutique.html` : Rangi, une boutique de pagnes inventée. Elle montre à quoi peut ressembler le site d'un commerce.

## Où modifier

Le portfolio est dans `index.html`. Deux blocs, dans le script en bas de page, suffisent pour les changements courants :

- `PROFIL` : WhatsApp, email, GitHub, LinkedIn et portrait. Une coordonnée laissée vide affiche un emplacement à compléter.
- `SITES` : la galerie de sites web. Ajoutez un bloc par site (nom, adresse, texte, technologies, captures).

Les images sont dans `img/`. `apercu.jpg` et `apercu-demo.jpg` sont les images affichées quand on partage un lien.

## Voir le site en local

```bash
python3 -m http.server 8000
```

Puis ouvrir http://localhost:8000.
