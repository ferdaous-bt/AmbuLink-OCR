# Test PFE AmbuLink – ING-02

Pour ce test, j’ai créé deux fiches d’entreprise avec des données fictives, [une en français](images/fiche_fr.png) et [une en arabe](images/fiche_arb.png). Le but était de récupérer automatiquement le nom de l’entreprise, le matricule fiscal et l’adresse, puis de les enregistrer dans un [fichier JSON](resultats.json).

## Ma démarche

J’ai commencé par lire les deux images avec Tesseract. Pour la fiche arabe, j’ai utilisé `ara+eng` car le matricule contient aussi des lettres latines. Comme chaque information est sur une ligne, j’ai écrit une fonction qui repère le nom du champ et récupère le texte après les deux-points.

Pour la fiche française, les trois valeurs étaient correctes dès le premier essai. Pour la fiche arabe, j’ai dû comparer le matricule caractère par caractère pour voir l’erreur. Tesseract avait lu `DEM0004218` au lieu de `DEMO004218`.

J’ai alors découpé la partie de l’image qui contient le matricule avec OpenCV. En relisant cette ligne seule avec Tesseract en anglais, j’ai obtenu le bon matricule. J’ai fixé les coordonnées du découpage dans le code. Si la position du matricule change sur une autre fiche, il faudra les adapter.

## Résultats

J’ai comparé les six valeurs avec celles que j’avais écrites sur les fiches.

- Au premier essai, 4 champs sur 6 étaient corrects (66,67 %).
- Après le recadrage, 5 champs sur 6 étaient corrects (83,33 %).

La seule différence qui reste est dans l’adresse arabe. Tesseract a lu un point à la place de la virgule arabe. J’ai gardé le point dans le JSON et compté cette adresse comme incorrecte, car j’ai choisi de tenir compte de la ponctuation.

## Lancer le notebook

J’ai travaillé sur VS Code avec Python 3.12. Pour créer l’environnement avec Conda, lancer ces commandes dans le dossier du projet.

```bash
conda create -n ambulink-ocr -c conda-forge python=3.12 opencv pillow matplotlib tesseract pytesseract ipykernel
conda activate ambulink-ocr
tesseract --list-langs
```

Vérifier que `fra`, `ara` et `eng` sont dans la liste. Ouvrir [test.ipynb](test.ipynb) dans VS Code avec l’extension Jupyter, choisir le noyau `ambulink-ocr` et cliquer sur **Run All**. Le notebook génère `resultats.json` et affiche les erreurs et les scores.
