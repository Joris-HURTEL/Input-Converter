# Input Converter

Application Windows qui transforme les mouvements de votre souris (ou du pavé tactile, ou du
TrackPoint d'un portable) en mouvements du **stick droit d'une manette Xbox 360** virtuelle.
Le clavier et les boutons de la souris peuvent piloter le reste de la manette.

Ce dépôt contient uniquement les versions publiées de l'application (fichier `.exe`).

## Télécharger

**[Télécharger la dernière version](https://github.com/Joris-HURTEL/Input-Converter/releases/latest/download/Input-Converter.exe)**

Les versions précédentes et les nouveautés de chaque version sont sur la page
[Releases](https://github.com/Joris-HURTEL/Input-Converter/releases).

## Installation

1. Installez le pilote **ViGEmBus**, qui crée la manette virtuelle :
   <https://github.com/nefarius/ViGEmBus/releases> (lancez le `.exe`, puis redémarrez si
   Windows le demande). Sans lui, l'application s'ouvre mais indique que ViGEmBus n'est pas installé.
2. Placez `Input-Converter.exe` où vous voulez (par exemple dans `Documents`) et lancez-le.

Au premier lancement, Windows peut afficher « Windows a protégé votre ordinateur », car
l'application n'est pas signée. Cliquez sur **Informations complémentaires**, puis sur
**Exécuter quand même**.

Configuration : Windows 10 ou 11, 64 bits.

### Facultatif : débrancher la souris pendant la conversion

Pour que la souris ne bouge plus le curseur (ni la caméra du jeu) pendant qu'elle pilote le
stick, l'application utilise le pilote **Interception** :

1. Téléchargez `Interception.zip` sur <https://github.com/oblitum/Interception/releases> et
   décompressez-le.
2. Copiez `library\x64\interception.dll` à côté de `Input-Converter.exe`.
3. Dans un terminal **administrateur**, lancez
   `"command line installer\install-interception.exe" /install`, puis redémarrez Windows.

Sans lui, seul le curseur est bloqué. Interception est gratuit pour un usage non commercial.

## Utilisation

1. Choisissez l'appareil d'entrée (une souris, le pavé tactile, le TrackPoint, ou toutes les souris).
2. Activez la conversion et réglez la vitesse, l'anti zone morte, le lissage et la courbe de
   réponse. Chaque réglage est expliqué en survolant son « ? ».
3. Assignez des touches du clavier et des boutons de la souris aux boutons, gâchettes, à la
   croix ou au stick gauche de la manette.

### Raccourcis

| Touche | Action |
|---|---|
| **F7** | Capturer : couper ou rendre la souris et les touches assignées |
| **F8** | Quitter l'application, même depuis un jeu |

Les deux touches se changent dans le menu **Options**. Quand Input Converter est au premier
plan, la souris et le clavier fonctionnent normalement.

### Ce que vous pouvez faire

- **Trois modes** : vitesse (le stick suit la vitesse de la souris), position (la souris déplace
  un point central, le stick reste penché) et, pour un pavé tactile, doigt (la position du doigt
  est celle du stick).
- **Un profil par appareil**, et des profils nommés à enregistrer et recharger.
- **Courbe de réponse** à points, avec des formes toutes faites et vos propres courbes.
- **Thème clair ou sombre**, qui suit celui de Windows par défaut.
- **Anglais ou français** : l'application est en anglais par défaut ; le bouton **FR / EN** en haut
  de la fenêtre change la langue, qui est gardée pour les prochains lancements.

Pour vérifier la manette : `Windows + R`, `joy.cpl`, puis *Propriétés* de la manette.

## Mises à jour

Au démarrage, l'application regarde si une nouvelle version est publiée ici. Si c'est le cas, un
bandeau vert apparaît en haut de la fenêtre. Depuis la v1.1.0, cliquez sur **Mettre à jour et
redémarrer** : l'application télécharge la nouvelle version, vérifie qu'elle est intacte, remplace
le fichier au même endroit et redémarre. La version précédente est gardée en une seule copie de
secours dans `%APPDATA%\InputConverter\update`. Le menu **Options** permet de couper cette
recherche au démarrage, ou de la lancer à la main avec **Vérifier maintenant**.
Avec la v1.0.0, téléchargez la nouvelle version ci-dessus, quittez l'application et remplacez
l'ancien fichier par le nouveau.
Vos réglages sont conservés.

Double-cliquer à nouveau sur `Input-Converter.exe` alors que l'application est ouverte ramène
simplement sa fenêtre au premier plan.

## Vos réglages

Les réglages sont enregistrés dans `%APPDATA%\InputConverter\config.toml`, les profils dans
`%APPDATA%\InputConverter\profils` et vos courbes dans `%APPDATA%\InputConverter\courbes`.

Pour désinstaller : quittez l'application, supprimez le fichier `.exe` et le dossier
`%APPDATA%\InputConverter`.

## Licence

Copyright (c) 2026 Joris Hurtel. Distribué sous la licence
[PolyForm Strict 1.0.0](LICENSE) : utilisation libre à des fins non commerciales, sans
redistribution ni modification.
