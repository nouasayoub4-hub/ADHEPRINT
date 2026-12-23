# ADHEPRINT

Site vitrine d'ADHEPRINT, fabricant algérien de rubans adhésifs publicitaires et techniques.

Le site tient dans `index.html` (HTML, CSS, JavaScript et police intégrée) et dans le dossier `images/`, utilisé par la galerie des poignées. Ouvrez `index.html` dans un navigateur pour le voir : il n'y a rien à installer. Les chemins sont relatifs, donc compatibles avec GitHub Pages.

## Vos coordonnées, la carte et l'itinéraire

Au début du script de `index.html`, cherchez `COORDONNEES` et remplissez les champs entre les guillemets :

```js
var COORDONNEES = {
  adresse: "",     // adresse complète
  telephone: "",   // +213 …
  whatsapp: "",    // 0550… ou +213550…
  email: "",
  position: ""     // GPS « latitude, longitude » ou lien Google Maps complet
};
```

- Le pied de page et le formulaire utilisent ces valeurs. La mention « Coordonnées fictives » disparaît quand l'adresse, le téléphone et l'e-mail sont remplacés.
- `whatsapp` ajoute un bouton « Envoyer par WhatsApp » à la demande de devis.
- `position` affiche la rubrique « Venir chez ADHEPRINT » avec la carte Google Maps, l'itinéraire et Waze. Vide, la rubrique reste cachée.

Dans Google Maps, un clic droit sur votre bâtiment donne les coordonnées GPS. Les liens courts `maps.app.goo.gl` ne contiennent pas la position : utilisez les coordonnées GPS.

## Formulaire de devis

Le site n'a pas de serveur. Le formulaire vérifie les champs et rédige un e-mail que le visiteur envoie depuis sa propre messagerie.

## Fiches produits et galerie des poignées

Chaque produit a une fiche ouverte par « Plus de détails ». Son adresse peut être partagée : `index.html#fiche-publicitaire` et `index.html#fiche-poignee`.

La galerie utilise deux sortes d'images :

- `images/poignee-*.webp` : gros plans agrandis avec Real-ESRGAN à partir des images reçues, puis recalés sur leurs couleurs. Les textes ont été contrôlés à l'œil.
- `images/messad.jpg`, `images/azaghar.jpg` et `images/ifri.webp` : images entières. `ifri.webp` est une version allégée de `ifri.png`, conservée comme original.

Pour remplacer une image, adaptez dans `index.html` (classe `poignee`) :

- `--l`, `--h` : largeur et hauteur de l'image en pixels, à reporter aussi dans `width` et `height` ;
- `--px`, `--py`, `--pl`, `--ph` : position et taille de la poignée ;
- `--vx`, `--vy`, `--vl`, `--vh` : partie affichée de l'image entière.

À savoir :

- `ifri.png` contient des métadonnées indiquant une image générée par IA, et son code-barres est illisible. Remplacez-la par une photo du produit.
- `messad.jpg` porte la signature « L'Empreinte Magique ».
- Ces marques et ces images appartiennent à leurs propriétaires. Demandez leur accord.

## Atelier 3D

La rubrique « Créez votre poignée en 3D » affiche un pack et sa poignée avec le texte, le logo et les couleurs du visiteur. La poignée a trois parties : deux bouts transparents avec la colle, posés sur le fardeau, et une partie centrale imprimée. Leurs longueurs sont indicatives ; pour les adapter, changez `BAS` (bas des bouts) et `JOINT` (début de l'impression) dans la section 11 du script. Elle est écrite en WebGL, sans bibliothèque. Le logo choisi n'est envoyé nulle part. Sans WebGL, seule la bande à plat s'affiche.

## Références clients

La rubrique « Nos références clients » fait défiler onze logos : Nestlé Pure Life, Candia, Soummam, Saïda, Ichemoul, Messerghine, Aninos, Baniane, Noua, Ayris et Hayat. Les images sont intégrées dans `index.html` ; le dossier `logos/` en garde une copie PNG à fond transparent. Le site fonctionne sans ce dossier.

Les logos Ichemoul, Aninos, Baniane, Noua et Hayat ont été détourés à partir d'images de bouteilles, de packs ou de bannières trouvées en ligne, avec de légères retouches (reflets, bulles). Ceux de Baniane et de Hayat n'ont pas pu être comparés à une photo officielle. Remplacez-les dès que possible par les fichiers fournis par ces clients.

Le défilement s'arrête au survol ou avec le bouton prévu. Il est désactivé pour les visiteurs qui ont demandé à réduire les animations.

Pour changer un logo, remplacez le `src` de l'image dans la section `id="references"` et adaptez `width`, `height` et `alt`.

Ces logos appartiennent à leurs propriétaires. Demandez l'accord de chaque client avant la mise en ligne.

## Police

Archivo (Omnibus-Type), licence SIL Open Font License 1.1.
