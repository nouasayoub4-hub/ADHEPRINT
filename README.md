# ADHEPRINT

Site vitrine d'ADHEPRINT, fabricant algérien de rubans adhésifs publicitaires et techniques.

Le site tient dans `index.html` (HTML, CSS, JavaScript et police intégrée) et dans le dossier `images/`, utilisé par la galerie des poignées. Ouvrez `index.html` dans un navigateur pour le voir : il n'y a rien à installer. Les chemins sont relatifs, donc compatibles avec GitHub Pages.

## Avant la mise en ligne

Remplacez les coordonnées fictives dans le pied de page de `index.html` (cherchez « À REMPLACER ») : adresse, téléphone et e-mail. Pour l'e-mail, changez le texte et le lien `mailto:`. Le formulaire de devis reprend automatiquement cette adresse.

## Formulaire de devis

Le site n'a pas de serveur. Le formulaire vérifie les champs et rédige un e-mail que le visiteur envoie depuis sa propre messagerie.

## Fiches produits et galerie des poignées

Chaque produit a une fiche ouverte par « Plus de détails ». Son adresse peut être partagée : `index.html#fiche-publicitaire` et `index.html#fiche-poignee`.

La galerie utilise `images/messad.jpg`, `images/azaghar.jpg` et `images/ifri.png`, copies exactes des fichiers reçus. Le gros plan et l'image du pack sont des recadrages faits par le CSS ; aucun fichier n'est retouché.

Pour remplacer une image, gardez son nom, puis adaptez dans `index.html` (classe `poignee`) :

- `--l`, `--h` : largeur et hauteur de l'image en pixels, à reporter aussi dans `width` et `height` ;
- `--px`, `--py`, `--pl`, `--ph` : position et taille de la poignée ;
- `--vx`, `--vy`, `--vl`, `--vh` : partie de l'image affichée.

À savoir avant la mise en ligne :

- `ifri.png` contient des métadonnées indiquant une image générée par IA, et son code-barres est illisible. Remplacez-la par une photo du produit.
- Sur `messad.jpg`, la poignée ne fait qu'environ 58 × 90 pixels : le gros plan est flou. L'image porte aussi la signature « L'Empreinte Magique ».
- Ces marques et ces images appartiennent à leurs propriétaires. Demandez leur accord.

## Références clients

La rubrique « Nos références clients » affiche onze logos : Nestlé Pure Life, Candia, Soummam, Saïda, Ichemoul, Messerghine, Aninos, Baniane, Noua, Ayris et Hayat. Les images sont intégrées dans `index.html` ; le dossier `logos/` en garde une copie PNG à fond transparent. Le site fonctionne sans ce dossier.

Les logos Ichemoul, Aninos, Baniane, Noua et Hayat ont été détourés à partir d'images de bouteilles, de packs ou de bannières trouvées en ligne, avec de légères retouches (reflets, bulles). Ceux de Baniane et de Hayat n'ont pas pu être comparés à une photo officielle. Remplacez-les dès que possible par les fichiers fournis par ces clients.

Pour changer un logo, remplacez le `src` de l'image dans la section `id="references"` et adaptez `width`, `height` et `alt`.

Ces logos appartiennent à leurs propriétaires. Demandez l'accord de chaque client avant la mise en ligne.

## Police

Archivo (Omnibus-Type), licence SIL Open Font License 1.1.
