# Fiche ouvrages à vison : application Android et Windows

Une seule application web installable (PWA). Elle fonctionne hors ligne une fois installée,
sur Android comme sur Windows, et apparaît comme une application normale (icône, fenêtre à part).

Contenu du dossier, à garder tel quel :

- index.html : l'application
- manifest.webmanifest, sw.js : installation et fonctionnement hors ligne
- icons/, fonts/ : icônes et polices (aucune connexion nécessaire)

## 1. Mettre l'application en ligne (une seule fois)

L'installation demande une adresse en https. Le plus simple et gratuit : GitHub Pages.

1. Créer un compte sur github.com.
2. Nouveau dépôt (« New repository »), public, par exemple `fiche-vison`.
3. « Add file » puis « Upload files » : glisser tout le contenu du dossier (avec les sous-dossiers icons et fonts), puis « Commit changes ».
4. Settings, Pages, « Deploy from a branch », branche `main`, dossier `/ (root)`, Save.
5. Après une ou deux minutes, l'adresse est `https://VOTRE-PSEUDO.github.io/fiche-vison/`.

Seul le code de l'application est public. Les fiches remplies restent sur chaque appareil et ne sont jamais envoyées en ligne.

Autre solution : Netlify Drop (app.netlify.com/drop), en glissant le dossier, avec un compte gratuit pour garder le site.

## 2. Installer sur Android

1. Ouvrir l'adresse dans Chrome, avec du réseau.
2. Menu ⋮, puis « Installer l'application » (selon la version : « Ajouter à l'écran d'accueil », puis « Installer »).
3. L'icône apparaît avec les autres applications. Elle fonctionne ensuite sans réseau, au bord de l'eau.

## 3. Installer sur Windows

- Edge : ouvrir l'adresse, cliquer sur l'icône « Application disponible » dans la barre d'adresse, ou menu …, Applications, « Installer ce site en tant qu'application ».
- Chrome : ouvrir l'adresse, puis l'icône d'installation dans la barre d'adresse (ou menu ⋮, « Caster, enregistrer et partager », « Installer la page en tant qu'application »).

L'application s'ouvre dans sa propre fenêtre et peut être épinglée au menu Démarrer ou à la barre des tâches.

Pour seulement essayer sans rien mettre en ligne : double-cliquer sur index.html sur le PC. Ça fonctionne dans le navigateur, mais sans installation.

## 4. Les données

- Les fiches et leurs photos sont enregistrées sur l'appareil où on les remplit. Le téléphone et le PC ne se synchronisent pas.
- Les photos sont réduites (1600 px de côté maximum) pour ne pas saturer la mémoire.
- « Exporter toutes les fiches » crée un fichier .json qui contient aussi les photos. « Importer un fichier » le recharge sur un autre appareil, ce qui permet de passer du terrain au bureau. Une fiche déjà présente est mise à jour, pas dupliquée.
- « Exporter en tableur (CSV) » donne une ligne par fiche et une colonne par champ (sans les photos), à ouvrir dans Excel ou LibreOffice.
- « Compte rendu » affiche la fiche avec les photos à leur place. « Télécharger » enregistre un fichier HTML qui s'ouvre dans le navigateur et s'imprime en PDF. Sur Android, « Partager » l'envoie par mail, messagerie, etc.
- Exporter régulièrement : effacer les données du navigateur ou désinstaller l'application supprime les fiches et les photos.
- La position GPS automatique ne fonctionne que dans l'appli installée (adresse en https), pas dans la version Claude.

## 5. Mettre à jour l'application

Remplacer les fichiers sur GitHub, et dans sw.js changer `VERSION` (par exemple `vison-v2`).
Les appareils reçoivent la nouvelle version à la prochaine ouverture avec du réseau. Les fiches enregistrées sont conservées.

## 6. Option : une vraie appli Google Play ou Microsoft Store

pwabuilder.com (outil gratuit de Microsoft) part de l'adresse GitHub Pages et génère un paquet Android (.aab/.apk) et un paquet Windows (.msix).
Ce n'est utile que pour une diffusion dans les magasins d'applications. Pour un usage personnel ou en équipe, l'installation décrite plus haut suffit.
