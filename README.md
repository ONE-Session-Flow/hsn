# HSN · Holy Scriptures Navigation (app installable)

Page d'installation de l'app HSN sur téléphone. Chrome l'installe comme une application (icône, plein écran) et y
affiche l'app, servie par Google Apps Script. L'app et ses données restent privées : sans le compte autorisé, la page
reste vide.

- `index.html` : l'app en pleine page, dans un cadre ; les paramètres de l'adresse (`?v=map`...) lui sont transmis.
- `manifest.webmanifest` : nom, icônes, affichage plein écran.
- `sw.js` : garde la page et les icônes pour un lancement rapide ; l'app passe toujours par le réseau.
- `icons/` : Bible ouverte et globe, en carré arrondi et en version ronde (source `icon.svg`).

Installer : ouvrir la page dans Chrome sur Android, menu ⋮, "Installer l'application".
