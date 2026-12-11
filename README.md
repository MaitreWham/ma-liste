# Ma liste

Une to-do simple, intuitive, permettant de garder un oeil sur toutes vos tâches ponctuelles et récurrentes. Faites avancer votre quotidien en vous vidant la tête de ces tracas !

## Ce que fait l'application

- Tâches **ponctuelles** (avec date facultative) et **récurrentes** (tous les X jours, semaines ou mois, avec une date limite facultative).
- Filtres : ponctuelles, récurrentes, à faire à deux.
- Un petit singe qui résume ta journée et explique le fonctionnement quand on le touche.
- Installable sur l'écran d'accueil d'un téléphone, et utilisable sans connexion.

## Où sont les données ?

Uniquement **sur l'appareil de chaque personne** (stockage local du navigateur). Rien n'est envoyé à un serveur : chaque personne qui ouvre l'application part d'une liste vierge.
Le menu « Réglages et sauvegarde » permet d'exporter la liste dans un fichier et de la réimporter (changement de téléphone, par exemple).

## Structure du projet

| Fichier | Rôle |
|---|---|
| `index.html` | L'application entière (affichage, style, logique) |
| `manifest.webmanifest` | Nom, couleurs, icônes : ce qui la rend installable |
| `sw.js` | Service worker : fonctionnement hors ligne |
| `icons/` | Icônes de l'application (le singe) |

## Publier une nouvelle version

Après une modification, augmenter le numéro dans `sw.js` (`ma-liste-v1` → `ma-liste-v2`) pour que les téléphones récupèrent la nouvelle version.
