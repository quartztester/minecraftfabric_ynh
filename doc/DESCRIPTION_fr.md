Cette application installe un serveur dédié Minecraft Java Edition utilisant le chargeur de mods Fabric, avec les données du serveur (mondes, mods, configurations, tuiles de la carte web) stockées dans le répertoire de données standard des applications YunoHost — entièrement géré par `yunohost backup` et en dehors de tout répertoire de données Nextcloud.

Fonctionnalités :

- Chargeur de mods Fabric, toute version de Minecraft Java connue de l'installeur Fabric
- Environnement Java Temurin épinglé (aucune dépendance à une Java système)
- URL du tableau de bord web pour le mod Voxeldash (quand il est installé)
- Domaine dédié optionnel pour la carte web en direct BlueMap (quand le mod est installé), servi publiquement pour que les joueurs sans compte YunoHost puissent voir la carte
- Ports de jeu (TCP+UDP) et de Simple Voice Chat (UDP) gérés, ouverts automatiquement dans le pare-feu
- Import d'un répertoire de serveur Minecraft existant à l'installation (monde, mods, configurations et données de carte conservés ; les binaires sont re-provisionnés)
- Prise en charge complète de la sauvegarde/restauration de toutes les données de jeu

Prérequis :

- Environ 4 Go d'espace disque libre pour un petit serveur typique (monde + tuiles de carte)
- 3 Go ou plus de RAM libre pour la JVM sur un serveur légèrement moddé
- Derrière une NAT, vous devez quand même rediriger les ports TCP+UDP 25565 (et UDP 24454 pour le voice chat) sur votre routeur
