# Celo

**Logiciel d'animation 2D image par image pour Windows**, pensé pour la façon de travailler des animateurs japonais : clés, intervalles, feuille d'exposition, storyboard, cadrages de caméra.

### [⬇ Télécharger Celo pour Windows](https://github.com/incerd00/celo/releases/latest/download/Celo.exe)

Un seul fichier, rien à installer, pas de compte. Windows 10 ou 11, 64 bits. · [Nouveautés](https://github.com/incerd00/celo/releases) · [English](README.en.md)

![La fenêtre de Celo : la feuille, les outils, la timeline, les calques et la feuille d'exposition](images/animation.png)

## Ce que Celo sait faire

### Animer

- **Timeline par dessins** : un dessin se tient sur 1, 2, 3 images ou plus, et se glisse pour changer le rythme.
- **Pelure d'oignon** et **table lumineuse** pour dessiner entre deux clés.
- **Lecture préparée d'avance**, en boucle, avec le son (WAV, MP3, M4A…).
- Import d'une vidéo, images et son, pour s'en servir de référence.

### La feuille d'exposition s'écrit toute seule

Vous placez vos dessins sur la timeline, Celo remplit la feuille avec les notations des studios japonais : ① clé, △ référence, 、 intervalle, 止メ, リピート, 逆シート, ×, mouvements de caméra, glissements et fondus. Dialogues, bruitages et mémo s'ajoutent d'un double-clic.

Export en PDF, PNG et XDTS.

### Storyboard

La page se remplit pendant que vous dessinez : image, action, dialogue et durée de chaque cadre. Le storyboard se lit aussi comme une animatique dans la timeline, et s'exporte en PDF ou PNG.

![Le storyboard : le cadre en cours et la page complète](images/storyboard.png)

### Colorier vite et proprement

**Le seau ne laisse pas de trous.** Un clic, et les cheveux sont pleins jusqu'à la pointe de chaque mèche, sans pixel blanc oublié le long des traits. On entoure ensuite les reflets, et ils prennent leur couleur d'un coup.

![Le seau dans Celo : un clic remplit les cheveux jusqu'au bout des mèches, le zoom montre qu'il ne reste pas de trou, puis les reflets sont entourés et remplis](images/seau.gif)

- **Seau** qui va jusqu'au bout des mèches et passe sous les traits.
- **Pinceau de remplissage** : passez sur les petits vides oubliés, ils se remplissent quand vous relâchez. Les traits et les couleurs déjà posées ne bougent pas.
- **Entourer et remplir** : entourez une zone, tout ce qui est fermé dedans prend la couleur.
- **Aérographe et dégradé** dans une zone.

**Palette de colo** : posez une image de référence et piochez dedans à la pipette, ou laissez Celo ranger ses couleurs principales toutes seules.

<img src="images/palette-image.png" width="330" align="top" alt="Palette de colo, onglet Image : la référence reste sous les yeux, la pipette pioche dedans"> <img src="images/palette-couleurs.png" width="330" align="top" alt="Palette de colo, onglet Couleurs : les couleurs principales de l'image, prêtes à poser">

**Remplacer les couleurs** : Celo liste toutes les couleurs du dessin. Changez-en une à droite de la flèche, elle change partout où elle est posée, sur ce dessin ou sur tous ceux de la piste.

![Remplacer les couleurs : la liste numérotée des couleurs, à côté du dessin](images/remplacer-couleurs-1.jpg)

Un autre ton de peau ou une ambiance plus sombre se règle sans rien recolorier à la main.

![Remplacer les couleurs : plusieurs teintes changées d'un coup sur un personnage](images/remplacer-couleurs-2.jpg)

### Caméra

Panoramiques, zooms, rotations et secousses par images clés. Les cadrages sont notés Ⓐ, Ⓑ, Ⓒ sur le layout comme sur la feuille d'exposition.

### Dessiner

- Pinceaux de crayonné, d'encrage et de peinture, réglables, avec stabilisation et pression du stylet (Windows Ink ou WinTab).
- **Calques raster et calques vecteur** : sur un calque vecteur, les traits restent modifiables.
- Symétrie, règle de perspective, fluidité, sélection, transformation, courbes et figures.
- Fenêtre de référence pour garder des images à côté du dessin.
- **Mode illustration**, sans timeline.

![Le mode illustration, sans timeline](images/illustration.png)

### Avec vos autres logiciels

| | Formats |
|---|---|
| **Ouvrir** | projets Celo, fichiers Clip Studio Paint `.clip` (calques, dossiers d'animation, durées), images PNG, JPEG, WebP, TIFF… |
| **Importer** | pinceaux Clip Studio Paint `.sut` / `.sutg`, sons, vidéos |
| **Exporter** | images et séquences PNG, JPEG, BMP, TGA, TIFF · GIF et PNG animés · vidéo MP4 · cellulos rangés par dossier · XDTS |

Tout n'est pas repris d'un fichier `.clip` ou d'un pinceau `.sut` : certains modes de fusion et effets de pinceau n'ont pas d'équivalent. Celo signale à l'ouverture d'un `.clip` ce qui manque, et ne modifie jamais le fichier d'origine.

### Et aussi

- Interface en français, anglais, japonais, coréen et chinois simplifié (**Édition > Préférences > Langue**).
- Sauvegarde automatique, proposée au démarrage suivant après un arrêt brutal.
- Raccourcis, panneaux et modèles de cut à votre façon.
- Mises à jour automatiques, sans jamais toucher à vos réglages.

## Installer

1. Téléchargez **[Celo.exe](https://github.com/incerd00/celo/releases/latest/download/Celo.exe)**.
2. Double-cliquez dessus : c'est tout. Rien à installer, pas de compte, pas de connexion à faire. Windows 10 ou 11, 64 bits.

Celo n'est pas signé numériquement. Au premier lancement, Windows peut afficher « Windows a protégé votre ordinateur » : cliquez **Informations complémentaires**, puis **Exécuter quand même**.

Le fichier contient toute l'application. Au premier lancement il se déplie dans `%LOCALAPPDATA%\Celo` (quelques secondes), puis démarre directement les fois suivantes. Vous pouvez ranger `Celo.exe` où vous voulez et en faire un raccourci.

## Mises à jour

À chaque lancement, Celo regarde si une version plus récente a été publiée ici. Si oui, il la télécharge en arrière-plan, vérifie le fichier reçu (taille et empreinte SHA-256), et l'utilise **au lancement suivant**. Vous n'avez rien à retélécharger à la main.

Une mise à jour ne change que le logiciel : vos réglages, raccourcis, pinceaux, préréglages, modèles de cut et projets ne sont jamais touchés.

Pour ne pas recevoir les mises à jour, créez un fichier vide nommé `sans-mise-a-jour` dans `%LOCALAPPDATA%\Celo`.

Pour essayer Celo avec des réglages neufs sans toucher aux vôtres, créez un fichier vide nommé `profil-a-part` dans `%LOCALAPPDATA%\Celo` : Celo range alors ses réglages dans `%LOCALAPPDATA%\Celo\profil`. Supprimez le fichier pour retrouver vos réglages habituels.

## Vos fichiers

| Quoi | Où |
|---|---|
| Vos projets | fichiers `.genga`, là où vous les enregistrez |
| Vos réglages, raccourcis, espaces de travail, préréglages | `%APPDATA%\GengaStudio\GengaStudio.ini` |
| Vos pinceaux et vos modèles de cut | `%APPDATA%\GengaStudio\GengaStudio\` |
| Sauvegardes automatiques | `%LOCALAPPDATA%\GengaStudio\GengaStudio\autosave\` |

Celo démarre avec des réglages de base : les formats d'animation usuels (HD, Full HD, 2K, 4K…), les raccourcis par défaut, aucun modèle de cut. Chacun crée les siens ; ils restent sur son ordinateur.

## Aide

- Tous les raccourcis, modifiables : **Aide > Raccourcis clavier** (F1).
- Vérifier la pression et l'inclinaison du stylet : **Aide > Calibration du stylet…**
- Ce qui a changé dans chaque version : notes de chaque version sur la page « Releases ».

## Désinstaller

Supprimez `Celo.exe` et le dossier `%LOCALAPPDATA%\Celo`. Vos réglages et vos projets restent ; pour retirer aussi les réglages, supprimez `%APPDATA%\GengaStudio`.

---

Clip Studio Paint est une marque de son éditeur ; Celo n'a aucun lien avec lui.
