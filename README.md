# TP Bilan intermédiaire SISR – WordPress et Zabbix avec Docker
 
**Auteur :** Erwan Bouvet – BTS SIO option SISR, 2ème année – Saint-Luc Cambrai
 
## Objectif
 
On déploie **WordPress** (site web) et **Zabbix** (supervision) dans des conteneurs Docker, sur une VM Debian minimale hébergée sur Proxmox. Docker et Docker Compose sont installés avec un script bash.
 
## Contenu du dépôt
 
| Fichier | Rôle |
|---|---|
| `install_docker.sh` | Script qui installe Docker et Docker Compose (dernière version) |
| `docker-compose.yml` | Définit les 5 conteneurs : WordPress, Zabbix et leurs bases de données |
| `.env.example` | Modèle des mots de passe des bases de données |
| `.gitignore` | Empêche d'envoyer le fichier `.env` (mots de passe) sur GitHub |
| `README.md` | Ce document |
| `captures/` | Captures d'écran du TP |
 
## 1. Machine virtuelle
 
On utilise une VM **Debian** sur Proxmox : légère, sans interface graphique et supportée officiellement par Docker.
 
| Paramètre | Valeur |
|---|---|
| Nom | Erwan-Bilan |
| Système | Debian (netinst), sans environnement de bureau |
| CPU / RAM / Disque | 2 cores / 4 Go / 20 Go |
| Réseau | vmbr0 (réseau de la salle), IP en DHCP |
| Logiciels installés | serveur SSH + utilitaires usuels du système |
 
![Configuration de la VM dans Proxmox](captures/01-vm-proxmox.png)
 
À l'installation de Debian, on décoche « environnement de bureau » et « GNOME » pour avoir une VM minimale.
 
![Sélection des logiciels à l'installation de Debian](captures/02-debian-logiciels.png)
 
On administre la VM en SSH avec PuTTY : on se connecte avec un utilisateur standard (Debian bloque la connexion SSH de root par mot de passe), puis on passe en root avec `su -`.
 
![Connexion SSH avec PuTTY](captures/03-putty.png)
 
## 2. Script `install_docker.sh`
 
Le script installe Docker depuis le **dépôt officiel de Docker**, et non le paquet `docker.io` de Debian qui est souvent plus ancien. On a donc toujours la dernière version de Docker et de Docker Compose.
 
Ce que fait le script :
 
| Commande | Rôle |
|---|---|
| `set -e` | Arrête le script dès qu'une commande échoue |
| `apt install -y ca-certificates curl` | Installe curl (téléchargement) et les certificats HTTPS |
| `install -m 0755 -d /etc/apt/keyrings` | Crée le dossier des clés des dépôts |
| `curl ... -o /etc/apt/keyrings/docker.asc` | Télécharge la clé GPG de Docker : apt vérifie que les paquets viennent bien de Docker |
| `echo "deb [...]" > /etc/apt/sources.list.d/docker.list` | Ajoute le dépôt Docker. La version de Debian (`VERSION_CODENAME`) est détectée automatiquement |
| `apt install -y docker-ce docker-ce-cli containerd.io docker-compose-plugin` | Installe le moteur Docker, la commande docker, containerd et Docker Compose |
| `ln -sf ... /usr/local/bin/docker-compose` | Permet d'utiliser `docker-compose` (avec tiret) en plus de `docker compose` |
| `docker --version` / `docker-compose version` | Affiche les versions installées |
 
Résultat à la fin du script :
 
![Versions de Docker et Docker Compose](captures/04-install-docker.png)
 
## 3. WordPress et Zabbix avec Docker
 
Tous les conteneurs sont décrits dans `docker-compose.yml`.
 
| Conteneur | Image | Rôle | Port VM → conteneur |
|---|---|---|---|
| wordpress | wordpress:latest | Site WordPress | **8080** → 80 |
| wordpress-db | mariadb:10.11 | Base de données de WordPress | non exposé |
| zabbix-web | zabbix/zabbix-web-nginx-mysql:alpine-7.0-latest | Interface web Zabbix | **8081** → 8080 |
| zabbix-server | zabbix/zabbix-server-mysql:alpine-7.0-latest | Serveur de supervision | non exposé |
| zabbix-db | mariadb:10.11 | Base de données de Zabbix | non exposé |
 
- **Mapping de ports** : seules les interfaces web sont accessibles depuis le réseau (8080 et 8081). Les bases de données restent dans le réseau interne Docker.
- **Réseau interne** : Docker Compose met les conteneurs dans le même réseau, ils se joignent par leur nom (ex : `wordpress-db`).
- **Volumes** : les données (`wordpress-db`, `wordpress-data`, `zabbix-db`) sont gardées même si on supprime les conteneurs.
- **Mots de passe** : ils sont dans un fichier `.env` qui n'est pas envoyé sur GitHub. On publie seulement le modèle `.env.example`.
- **restart: unless-stopped** : les conteneurs redémarrent tout seuls après un reboot de la VM.
 
## 4. Installation du projet
 
Prérequis : une VM Debian 12 ou 13 avec accès à Internet. Toutes les commandes se lancent en **root**.
 
1. Installer git et récupérer le projet :
 
```bash
apt update && apt install -y git
git clone https://github.com/TropicalMurloc/TP-Bilan.git
cd TP-Bilan
```
 
2. Installer Docker et Docker Compose avec le script :
 
```bash
chmod +x install_docker.sh
./install_docker.sh
```
 
3. Créer le fichier des mots de passe (puis les modifier si besoin) :
 
```bash
cp .env.example .env
nano .env
```
 
4. Lancer les conteneurs :
 
```bash
docker compose up -d
docker compose ps
```
 
Tous les conteneurs doivent être `Up`. Au premier lancement, Zabbix crée sa base de données : il faut attendre 1 à 2 minutes avant que l'interface web fonctionne.
 
## 5. Accès aux services
 
Remplacer `IP_VM` par l'adresse de la VM (`ip a`).
 
| Service | URL | Identifiants |
|---|---|---|
| WordPress | http://IP_VM:8080 | Créés pendant l'assistant d'installation |
| Zabbix | http://IP_VM:8081 | `Admin` / `zabbix` (à changer à la première connexion) |
 
![WordPress sur le port 8080](captures/06-wordpress.png)
 
![Tableau de bord Zabbix sur le port 8081](captures/07-zabbix.png)
 
## 6. Exploitation
 
| Action | Commande |
|---|---|
| Voir l'état des conteneurs | `docker compose ps` |
| Voir les logs d'un conteneur | `docker compose logs -f zabbix-server` |
| Arrêter les services | `docker compose stop` |
| Redémarrer les services | `docker compose start` |
| Mettre à jour les images | `docker compose pull` puis `docker compose up -d` |
| Supprimer les conteneurs (données gardées) | `docker compose down` |
| Tout supprimer, données comprises | `docker compose down -v` |
 
## 7. Dépannage
 
- **Zabbix affiche une erreur de base de données** : la base est encore en création, on suit l'avancement avec `docker compose logs -f zabbix-server`.
- **Page inaccessible** : on vérifie que les conteneurs sont `Up` avec `docker compose ps` et que les ports 8080/8081 sont libres avec `ss -tlnp`.
- **Un conteneur redémarre en boucle** : on regarde ses logs avec `docker compose logs <nom_du_conteneur>`.
