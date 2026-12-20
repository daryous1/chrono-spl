# Chrono SPL – PWA version 2.3

## Contenu
- `index.html` : application
- `sw.js` : cache et fonctionnement hors connexion
- `manifest.webmanifest` : configuration PWA
- `icons/` : icônes de l'application

## Installation / déploiement
Une PWA doit être servie depuis une adresse HTTPS (ou depuis `localhost` pour les tests).
Tu peux publier le contenu de ce dossier sur GitHub Pages, Netlify ou un autre hébergement HTTPS.
Ensuite, ouvre l'adresse depuis Chrome/Edge/Opera et utilise le menu du navigateur « Installer l'application » ou « Ajouter à l'écran d'accueil ».

## Nouveautés de la version 2.3
- Dans la page Saisie chrono, chaque barre de semaine affiche le total de conduite et le total de travail (conduite + autres tâches).
- Dans la Synthèse, les semaines sont regroupées dans une section dédiée, avec le détail quotidien de la conduite, des autres tâches et du travail.
- Le total de conduite hebdomadaire est signalé en rouge au-delà de 56 h.
- Le cumul de conduite sur deux semaines consécutives (semaine affichée + semaine précédente) est calculé et signalé en rouge au-delà de 90 h.
- Les contrôles hebdomadaires utilisent les semaines du lundi au dimanche ; lorsqu’un filtre mensuel est choisi, les semaines qui chevauchent le mois sont affichées avec leurs totaux de semaine complète.

## Nouveautés de la version 2.2
- Les saisies chrono sont regroupées par mois, puis par semaine.
- Un bouton permet d'archiver chaque semaine ou chaque mois après réception du paiement.
- Une période archivée est conservée dans l'historique et ses saisies sont verrouillées pour éviter les modifications accidentelles. Il est possible de la rouvrir.
- Les récapitulatifs hebdomadaires et mensuels affichent le statut « Paiement reçu · archivé » lorsqu'une période correspondante est archivée.
- Sur téléphone, les lignes chrono sont présentées sous forme de blocs compacts avec les champs accessibles sans faire défiler un tableau horizontal.
- Les durées peuvent être saisies au format `HH.MM` (ex. `01.25` pour 1 h 25). Après validation du champ, l'application convertit la valeur en `HH:MM`. Les formats avec `:` et `,` restent acceptés.

## Fonctionnalités conservées
- Saisie des amplitudes et des lignes de conduite, autres tâches et repos.
- Calcul des heures de conduite, autres tâches, repos et temps travaillé.
- Suivi de la conduite continue : pause de 45 minutes ou fractionnement 15 + 30 minutes. Dans la saisie chrono, seuls les dépassements sont affichés, avec la durée constatée.
- Classement des repos journaliers normaux/réduits et des repos hebdomadaires normaux/réduits, avec le manque à compenser jusqu'à 45 heures.
- Calcul estimatif des heures supplémentaires à partir du nombre d'heures normales mensuelles réglé par l'utilisateur.
- Majoration configurable des heures supplémentaires, du travail de nuit, du dimanche et des jours fériés.
- Reconnaissance automatique des jours fériés nationaux français ; dates supplémentaires saisissables dans les réglages.
- Récapitulatifs de paie hebdomadaires et mensuels, imprimables.
- Synthèse du total estimé : paie de base + majorations + frais et indemnités.
- Export JSON et CSV ; import de sauvegarde.
- Fonctionnement hors connexion après installation.

## Calcul de paie : limites importantes
Les heures supplémentaires hebdomadaires sont estimées en convertissant le seuil mensuel en seuil hebdomadaire. Le récapitulatif mensuel applique le seuil mensuel saisi. Cette méthode facilite le suivi mais ne remplace pas le décompte officiel de l'entreprise, qui peut dépendre de la classification du conducteur, d'une période de référence trimestrielle ou d'un accord collectif.

Le taux horaire, les heures normales mensuelles, les tranches et taux de majoration sont modifiables. Les majorations nuit, dimanche et jours fériés sont à régler selon les dispositions réellement applicables. Les frais sont saisis manuellement et ne constituent pas du salaire.

Le suivi 4h30 est indicatif : il dépend de l'exactitude des heures et pauses saisies. Il ne remplace pas le chronotachygraphe.

## Données
Les données restent dans le stockage local du navigateur et ne sont pas envoyées sur un serveur. Les archives sont enregistrées dans la même sauvegarde locale que les amplitudes. Utilise régulièrement l'export JSON pour conserver une sauvegarde.
