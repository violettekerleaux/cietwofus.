# TWØFUS · site de la compagnie

Nouvelle version du site de la compagnie de danse contemporaine TWØFUS (Vannes).
Une seule page, sans outil de construction : `index.html` contient tout.

## Mettre à jour l'agenda
Dans `index.html`, cherchez `const AGENDA` et ajoutez une ligne :

    {d:"2027-03", piece:"BRUT", type:"rep", lieu:"Nom du lieu", ville:"Ville"},

`type` : `"rep"` pour une représentation, `"res"` pour une résidence.
Le bloc « Prochaine date » se met à jour tout seul.

## Images
Les photos sont pour l'instant chargées depuis l'ancien site (Wix).
À terme, copiez-les dans un dossier `img/` et remplacez les adresses.
