# Application PWA — Les tables de multiplication

Ce dossier est prêt à être publié sur un hébergement HTTPS statique (par exemple GitHub Pages).
L'application sera installable sur iPhone via Safari et pourra fonctionner hors ligne après son premier chargement.

## Installation sur iPhone
1. Publie le contenu de ce dossier sur une adresse HTTPS. Ne partage pas seulement le ZIP ou le fichier HTML : le service worker exige HTTPS.
2. Sur l'iPhone, ouvre l'adresse publiée dans Safari.
3. Appuie sur Partager → Ajouter à l'écran d'accueil.
4. Appuie sur Ajouter. Lance ensuite l'icône « Tables ».

## Contenu
- `index.html` : application de multiplication.
- `manifest.webmanifest` : nom, icônes et comportement d'application.
- `service-worker.js` : cache pour usage hors connexion.
- `icon-192.png`, `icon-512.png`, `icon.svg` : icônes.

Les scores utilisent le stockage local du navigateur/appareil. L'application n'envoie pas de données à un serveur.
