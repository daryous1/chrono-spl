# Chrono SPL – PWA version 2.6

## Contenu
- `index.html` : application
- `sw.js` : cache et fonctionnement hors connexion
- `manifest.webmanifest` : configuration PWA
- `icons/` : icônes de l'application

## Installation / déploiement
Une PWA doit être servie depuis une adresse HTTPS (ou depuis `localhost` pour les tests).
Tu peux publier le contenu de ce dossier sur GitHub Pages, Netlify ou un autre hébergement HTTPS.
Ensuite, ouvre l'adresse depuis Chrome/Edge/Opera et utilise le menu du navigateur « Installer l'application » ou « Ajouter à l'écran d'accueil ».

## Nouveautés de la version 2.6
- Temps de travail par journée : 12 h maximum, 10 h si une partie du travail se situe entre 00 h et 05 h (indépendamment de la plage de nuit utilisée pour la paie).
- Pauses de travail : au moins 30 min (réglable) avant de dépasser 6 h, 45 min au total avant de dépasser 9 h, en fractions d'au moins 15 min. Les pauses de conduite comptent. Plus de 6 h d'affilée sans pause est aussi signalé.
- Les alertes de temps de travail se mettent à jour pendant la saisie.

## Nouveautés de la version 2.4
- Dans chaque ligne de journée de la page « Saisie chrono », la mention « Fin estimée » est remplacée par trois durées au format `HH:MM` : amplitude, conduite et travail (conduite + autres tâches).
- Suivi de la conduite journalière : 9 h normalement, avec une extension à 10 h au maximum deux fois par semaine (semaine du lundi au dimanche). Une extension autorisée est signalée en orange ; un dépassement de 10 h ou une troisième journée au-delà de 9 h est signalé en rouge.
- Alerte rouge lorsque l'amplitude saisie dépasse 15 h. Il s'agit du seuil d'alerte demandé dans l'application ; le respect des règles applicables dépend aussi du repos, du temps de service et de la situation de travail.
- Dans la synthèse, les repos sont affichés du plus récent au plus ancien.
- Un repos journalier normal fractionné est reconnu lorsqu'une période de repos continue d'au moins 3 h est saisie dans l'amplitude, puis suivie d'au moins 9 h entre deux amplitudes. L'application affiche la durée cumulée des deux périodes.
- Le suivi des réductions de repos hebdomadaire calcule les heures manquantes jusqu'à 45 h et la date limite (fin de la troisième semaine suivant celle du repos réduit).
- Une compensation est reconnue seulement lorsqu'une période de repos normale ultérieure fournit, en un seul bloc, la totalité des heures manquantes : surplus au-delà du repos journalier normal (11 h, ou seconde période de 9 h dans le cas fractionné) ou au-delà du repos hebdomadaire normal de 45 h. La synthèse indique « Compensé le [date] » et identifie le repos qui a servi à la compensation.
- Les totaux hebdomadaires et le compteur des extensions journalières se mettent à jour pendant la saisie.

## Règles et limites du suivi
- Le calcul de conduite journalière regroupe les amplitudes séparées par moins de 9 h de repos ; un repos d'au moins 9 h démarre une nouvelle période journalière. Les extensions au-delà de 9 h sont comptées dans la semaine de début de cette période.
- Pour la compensation hebdomadaire, l'application considère comme repos hebdomadaire tout intervalle d'au moins 24 h entre deux amplitudes. Elle suit la compensation en bloc et le délai de trois semaines, mais ne remplace pas l'analyse complète des cycles de repos ni du chronotachygraphe.
- L'alerte d'amplitude à 15 h est un seuil de surveillance demandé par l'utilisateur, pas une validation juridique universelle. Les limites de temps de service, les pauses, les repos et les éventuelles règles particulières doivent être vérifiés séparément.
- Les résultats dépendent entièrement des horaires et durées saisis. Cette application est un outil de suivi indicatif, pas un appareil de contrôle ni un avis juridique.

## Fonctionnalités conservées
- Saisie des amplitudes et des lignes de conduite, autres tâches et repos.
- Calcul des heures de conduite, autres tâches, repos et temps travaillé.
- Suivi de la conduite continue : pause de 45 minutes ou fractionnement 15 + 30 minutes. Dans la saisie chrono, seuls les dépassements sont affichés, avec la durée constatée.
- Calcul de la conduite hebdomadaire (56 h) et sur deux semaines consécutives (90 h).
- Classement des repos journaliers normaux/réduits et des repos hebdomadaires normaux/réduits.
- Calcul estimatif des heures supplémentaires à partir du nombre d'heures normales mensuelles réglé par l'utilisateur.
- Majorations configurables des heures supplémentaires, du travail de nuit, du dimanche et des jours fériés.
- Reconnaissance automatique des jours fériés nationaux français ; dates supplémentaires saisissables dans les réglages.
- Récapitulatifs de paie hebdomadaires et mensuels, imprimables.
- Synthèse du total estimé : paie de base + majorations + frais et indemnités.
- Export JSON et CSV ; import de sauvegarde.
- Fonctionnement hors connexion après installation.

## Calcul de paie : limites importantes
Les heures supplémentaires hebdomadaires sont estimées en convertissant le seuil mensuel en seuil hebdomadaire. Le récapitulatif mensuel applique le seuil mensuel saisi. Cette méthode facilite le suivi mais ne remplace pas le décompte officiel de l'entreprise, qui peut dépendre de la classification du conducteur, d'une période de référence trimestrielle ou d'un accord collectif.

Le taux horaire, les heures normales mensuelles, les tranches et taux de majoration sont modifiables. Les majorations nuit, dimanche et jours fériés sont à régler selon les dispositions réellement applicables. Les frais sont saisis manuellement et ne constituent pas du salaire.

## Données
Les données restent dans le stockage local du navigateur et ne sont pas envoyées sur un serveur. Les archives sont enregistrées dans la même sauvegarde locale que les amplitudes. Utilise régulièrement l'export JSON pour conserver une sauvegarde.

## Référence réglementaire générale
Ministère chargé des Transports – temps de travail, conduite et repos des conducteurs routiers de transport de marchandises :
https://www.ecologie.gouv.fr/politiques-publiques/temps-travail-conducteurs-routiers-transport-marchandises
