# Chrono SPL – PWA

## Contenu
- `index.html` : application
- `manifest.webmanifest` : configuration PWA
- `sw.js` : fonctionnement hors connexion
- `icons/` : icônes de l'application

## Installation / déploiement
Une PWA doit être servie depuis une adresse HTTPS (ou depuis `localhost` pour les tests).
Tu peux publier le contenu de ce dossier sur GitHub Pages, Netlify ou un autre hébergement HTTPS.
Ensuite, ouvre l'adresse depuis Chrome/Edge/Opera et utilise le menu du navigateur « Installer l'application » ou « Ajouter à l'écran d'accueil ».

## Fonctionnement
- Les données sont enregistrées localement dans le navigateur de l'appareil.
- Utilise régulièrement « Sauvegarde » ou l'export JSON pour conserver une copie.
- L'import JSON remplace les données locales.
- Les durées de chrono se saisissent au format `HH:MM`.
- L'heure de fin de chaque ligne est calculée automatiquement : début + conduite + autres tâches + repos.
- Le repos entre deux amplitudes est calculé entre la fin de la précédente et le début de la suivante.
- La paie estimée = (conduite + autres tâches) × taux horaire.
- Les indemnités sont cochées manuellement par amplitude. Les montants sont modifiables dans Réglages.

## Limites de la version 1.0
La paie est une estimation de base : pas de calcul automatique des heures supplémentaires, majorations de nuit/dimanche/jours fériés, primes, congés ou cotisations. Les indemnités doivent être cochées selon les règles de l'entreprise et le barème applicable.
