### Premiers pas après l'installation

1. Redirigez **TCP+UDP __PORT__** (jeu) et **UDP __PORT_VOICE__** (voice chat, si le mod est installé) sur votre routeur vers ce serveur — derrière une NAT, un pare-feu ouvert ne suffit pas.
2. Pointez votre client Minecraft vers `votre-domaine-ou-IP:__PORT__`.
3. Les opérations sur les données elles-mêmes (versions, mods, whitelist) se font dans `__DATA_DIR__`, pas dans l'interface d'administration.

### Ports

| Usage | Port | Notes |
|-------|------|-------|
| Jeu (TCP + requêtes UDP) | `__PORT__` | fixe ; redirection TCP+UDP du routeur |
| Simple Voice Chat (UDP) | `__PORT_VOICE__` | utilisé uniquement quand le jar du mod est dans `mods/` |
| Serveur web BlueMap | `__PORT_WEB__` | boucle locale uniquement ; exposé via nginx sur `bluemap_domain` |
| Tableau de bord Voxeldash | `__PORT_DASH__` | boucle locale uniquement ; exposé via nginx sur le domaine de l'application |

### Réglages courants

| Besoin | Méthode |
|--------|---------|
| Changer la mémoire | `yunohost app setting __APP__ ram_mb -v 4096 && systemctl restart __APP__` |
| Redémarrer le serveur | `systemctl restart __APP__` (~30 s d'interruption pour les joueurs ; le monde est sauvegardé proprement) |
| Console en direct | surveillez `journalctl -u __APP__ -f` — aucun RCON n'est activé |
| Réglages du jeu (motd, whitelist, nombre max de joueurs) | éditez `__DATA_DIR__/server.properties`, puis redémarrez |
| Ajouter un mod | déposez le jar dans `__DATA_DIR__/mods/`, puis redémarrez |
| Changer de version de Minecraft | `yunohost app upgrade __APP__ -u <dir>` après avoir modifié `minecraft_version` — uniquement sur un monde **sauvegardé** ; les sauts de version majeure modifient le monde de façon irréversible |

### Données et identité

Tout est dans `__DATA_DIR__` : les mondes (`world*`), `mods/`, `config/` (la base de Voxeldash est dans `config/voxeldash/`), `bluemap/` (tuiles de carte + configuration), les journaux. `yunohost backup create --apps __APP__` archive tout cela ; la restauration remet les fichiers en place et régénère la configuration nginx. Ne synchronisez **pas** ce répertoire avec un client Nextcloud/ownCloud — c'est précisément la raison d'être de ce paquet.

Les mises à jour de l'application re-provisionnent uniquement le JRE et l'installeur Fabric ; vos données et vos mods ne sont jamais réécrits.

### Dépannage

| Symptôme | Cause et solution |
|----------|-------------------|
| Le serveur tourne mais personne ne se connecte depuis l'extérieur | redirection de ports TCP+UDP `__PORT__` manquante sur le routeur (NAT). Depuis le LAN, tout fonctionne |
| `Address already in use` au démarrage | une ancienne unité/container écrite à la main occupe 25565 : `ss -tlnp \| grep 25565`, arrêtez l'autre service |
| Erreur 502 sur le tableau de bord `https://__DOMAIN__/` | le mod Voxeldash n'est pas installé ou démarre encore — le serveur répond avant que les serveurs web des mods soient liés ; attendez `Done (` dans `journalctl -u __APP__` |
| Erreur 502 sur le domaine BlueMap | le mod BlueMap est absent/désactivé, ou le réglage `bluemap_domain` est faux : `yunohost app setting __APP__ bluemap_domain` |
| Carte BlueMap obsolète | le rendu se fait en arrière-plan — vérifiez `__DATA_DIR__/bluemap/logs/` ; les premiers rendus lourds peuvent prendre des heures |
| Le monde ne se charge plus après un changement de version | remettez `minecraft_version` à la version précédente et restaurez une sauvegarde — ne lancez jamais un monde plus récent avec un jar plus ancien |
| Le voice chat fonctionne en LAN mais pas sur le WAN | UDP `__PORT_VOICE__` non redirigé ; la voix a besoin d'UDP de bout en bout |
