# TWØFUS · site de la compagnie

Site de la compagnie de danse contemporaine TWØFUS (Vannes). Une seule page, sans outil de construction.

- `index.html` : toute la page (styles et script compris)
- `img/` : photos de scène (© Garance Li, © Guy Coste) et visuels du dossier WELCOME (`welcome-*`, portraits)
- `fonts/` : polices hébergées sur place (Chakra Petch, Archivo)

## Mettre à jour
Dans `index.html` :
- `const WORKS` : les projets (titre, photo, texte, distribution)
- `const AGENDA` : les dates. Une ligne par date :
  `{d:"2027-03", piece:"BRUT", type:"rep", lieu:"Nom du lieu", ville:"Ville"},`
  (`"rep"` = scène, `"res"` = résidence). Le bloc « Prochaine date » se met à jour seul.

## Mise en ligne
Aucune étape de construction : le dossier se publie tel quel (Cloudflare Pages, GitHub Pages, Netlify).
