Cette API permet de gérer des tournois sportifs, incluant les équipes, les matchs, les arbitres, les phases, les poules et les vestiaires.

### Aperçu technique
* Backend: Node.js avec Express.js
* Base de données: MySQL
* Authentification: UUID pour les arbitres

### Structure de l'API
* [`/api/tournaments`](tournaments) - Gestion des tournois
* [`/api/phases`](phases) - Gestion des phases du tournoi
* [`/api/pools`](pools) - Gestion des poules
* [`/api/teams`](teams) - Gestion des équipes participantes
* [`/api/games`](games) - Gestion des matchs
* [`/api/referees`](referees) - Gestion des arbitres
* [`/api/locker-rooms`](locker-rooms) - Gestion des vestiaires

Pour plus de détails sur l'installation, consultez le fichier [readme.MD](https://github.com/AC-AVIRON-CASTRAIS-RUGBY/api/blob/main/readme.MD)