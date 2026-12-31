# Portfolio de Jenovic Mutala

Mon site personnel : présentation, compétences, projets, services et contact.

Une seule page en HTML, CSS et JavaScript, sans bibliothèque ni étape de compilation.

## Où modifier

Tout est dans `index.html`. Deux blocs, dans le script en bas de page, suffisent pour les changements courants :

- `PROFIL` : WhatsApp, email, GitHub, LinkedIn et portrait. Une coordonnée laissée vide affiche un emplacement à compléter.
- `SITES` : la galerie de sites web. Ajoutez un bloc par site (nom, adresse, texte, technologies, captures).

Les images sont dans `img/`. `apercu.jpg` est l'image affichée quand on partage le lien.

## Voir le site en local

```bash
python3 -m http.server 8000
```

Puis ouvrir http://localhost:8000.
