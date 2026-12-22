# Celo

Logiciel Windows d'animation 2D image par image : cuts d'animation avec timeline et feuille d'exposition, storyboard, illustration, calques raster et calques vecteur.

*Windows application for frame-by-frame 2D animation: animation cuts with a timeline and an exposure sheet, storyboards, illustrations, raster and vector layers. The interface is available in French, English, Japanese, Korean and Simplified Chinese (Édition > Préférences > Langue).*

## Installer

1. Téléchargez **Celo.exe** depuis la dernière version publiée (page « Releases » de ce dépôt).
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
