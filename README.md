# DOCUMENTATION D'EXPLOITATION : INFRASTRUCTURE DE SUPERVISION ZABBIX

**Projet :** Projet Fil Rouge :Déploiement solution de Monitoring
**Version du document :** 5
**Auteur :** Fraysse Timothé
**Date :** 15 décembre 2024
**Technologie cible :** Linux / Windows


---

## SOMMAIRE DÉTAILLÉ

1. Présentation et contexte
   1.1 Objectifs
   1.2 Choix technologique et comparatif
   1.3 Architecture cible (modes déployés)
2. Prérequis et dimensionnement
   2.1 Matériel
   2.2 Réseau et sécurité
   2.3 Système d'exploitation et tuning
3. Installation pas-à-pas du Backend (Zabbix Server)
   3.1 Préparation et hardening initial
   3.2 MariaDB : installation et tuning
   3.3 Installation des paquets Zabbix
   3.4 Initialisation du schéma et vérifications
   3.5 Configuration avancée du service Zabbix
4. Frontend Web (Apache + PHP)
   4.1 Installation et tuning PHP-FPM / Apache
   4.2 Installation via assistant Web
   4.3 HTTPS / TLS : génération et déploiement
5. Proxy Zabbix & Agents
   5.1 Quand utiliser un proxy
   5.2 Installation Zabbix Proxy
   5.3 Déploiement des agents Linux / Windows à grande échelle
6. Templates, Items, LLD et Triggers
   6.1 Conception de templates réutilisables
   6.2 Low-Level Discovery (LLD)
   6.3 Exemples de triggers complexes
7. Intégrations & Extensions
   7.1 SNMP, JMX, IPMI
   7.2 Intégration API / Webhooks / Grafana
   7.3 Authentification centralisée (LDAP/AD)
8. Sécurisation et conformité
   8.1 Chiffrement des communications (TLS)
   8.2 Hardening OS (SSH, fail2ban, AppArmor/SELinux)
   8.3 Gestion des secrets et rotation
9. Supervision avancée et performances
   9.1 Partitionnement des historiques
   9.2 Housekeeping et purge
   9.3 Tuning des workers et performance tests
10. Procédures de tests (RECETTE)
    10.1 Matrice de tests
    10.2 Scénarios détaillés (CPU, services, réseau)
    10.3 Tests de montée en charge
11. Exploitation & Runbooks
    11.1 Détection incidents communs
    11.2 Playbook : base de données saturée
    11.3 Playbook : Agent unreachable
12. Sauvegardes, DRP et HA
    12.1 Sauvegarde DB, WAL, et restauration
    12.2 Haute disponibilité Zabbix (architecture active/passive)
13. Annexes
    A — Recommandations pour les images (pour atteindre 25–30 pages)
    B — Fichiers de conf exemples
    C — Script de déploiement basique (bash)
    D — Changelog & Tests réalisés

---

## 1. PRÉSENTATION ET CONTEXTE

### 1.1 Objectifs

Le but est de proposer un guide complet, reproductible, sécurisé et testé, permettant le déploiement d'une solution Zabbix 7.0 LTS capable de superviser 50–200 hôtes et extensible.

**Objectifs opérationnels :**

* Détection précoce d'incidents
* Alerting configurable et fiable
* Mesures de performance et capacity planning
* Archivage historique

<img src="./img/Capture1.PNG" alt="Zabbix centreon grafana" width="80%">



### 1.2 Choix technologique et comparatif

Un rapide comparatif des solutions de supervision : Zabbix (agent, proxy, frontend intégré), Prometheus + Grafana (excellente pour métriques temporelles et alerting via Alertmanager), Centreon/Nagios (approches historisées et plugins), etc. Pour ce projet nous retenons **Zabbix 7.0 LTS** pour sa maturité, sa gestion native des agents et proxies, la richesse des templates et sa capacité à superviser à la fois métriques et états (triggers) de façon centralisée — ce qui correspond bien à une cible 50–200 hôtes.

Points à noter :
- Zabbix est adapté aux environnements hétérogènes (Windows/Linux) et supporte nativement SNMP, IPMI, JMX.
- Prometheus est recommandé pour métriques hautement volumiques et microservices; le cas échéant une intégration Grafana + Prometheus peut compléter Zabbix.
- Choix final dépendra de contraintes (temps réel vs stockage historique, équipe, opérabilité).


### 1.3 Architecture cible

Présentez ici le diagramme physique + logique incluant : Zabbix Server(s), MariaDB (replication/cluster), Frontend, Proxy(s), Agents, réseau DMZ si besoin.

<img src="./img/Capture2.PNG" alt="Windows X Linux" width="80%">

---

## 2. PRÉREQUIS ET DIMENSIONNEMENT

### 2.1 Matériel et sizing détaillé

Pour 50–200 hôtes : recommandations détaillées pour IOPS, CPU, Threads, et stockage. Exemple :

* 8 vCPU / 8–16 threads
* 16–32 GB RAM pour DB-heavy workloads
* 500 GB NVMe (RAID 1 ou RAID 10 recommandé) selon besoins d'archivage

<img src="./img/Capture3.PNG" alt="Requirement" width="80%">

### 2.2 Réseau : flux, QoS, et sécurité

Tableau détaillé des ports (incluant Proxy, Trappers, SNMP, JMX) et schéma de segmentation réseau.

Note : documentez et limitez l'exposition des ports Zabbix (10050/10051) et des services management (SSH, API HTTP/HTTPS) au strict nécessaire via des ACLs ou pare-feu réseau.

<img src="./img/Capture4.png" alt="reseau" width="80%">

### 2.3 OS et tuning initial

* Ubuntu Server 22.04 LTS minimal
* Kernel tuning : `vm.swappiness=10`, `fs.file-max=2097152`
* Sysctl extrait recommandé (fichier /etc/sysctl.d/99-zabbix.conf) :

```ini
net.core.somaxconn = 1024
vm.swappiness = 10
fs.file-max = 2097152
```

<img src="./img/Capture5.PNG" alt="99-zabbix.conf" width="80%">

---

## 3. INSTALLATION DU SERVEUR ZABBIX (BACKEND)

### 3.1 Préparation et hardening initial

1. Mettre à jour le système :

```bash
apt update && apt upgrade -y
apt install -y wget curl vim net-tools ufw apt-transport-https ca-certificates gnupg
```

<img src="./img/Capture6.PNG" alt="99-zabbix.conf" width="80%">

Veillez à vérifier les règles de firewall (UFW/iptables) et l'ouverture des ports Zabbix :

- Agent -> port 10050 (par défaut)
- Server/Proxy -> port 10051

Tester également les logs d'installation (ex: `/var/log/installer.log`) pour détecter erreurs de packages.

2. Créer un utilisateur dédié `zabbix` pour l'administration locale si nécessaire.

🔎 **Test d'installation initiale :** journal de sortie (`/var/log/installer.log`) (exemple).


### 3.2 MariaDB : installation & tuning (détaillé)

**Installation :**

```bash
apt install mariadb-server mariadb-client -y
systemctl enable mariadb --now
```

**Sécurisation :**

```bash
mysql_secure_installation
```

**Configuration recommandée (/etc/mysql/mariadb.conf.d/50-server.cnf) :**

```ini
[mysqld]
innodb_buffer_pool_size = 8G
innodb_log_file_size = 512M
innodb_flush_method = O_DIRECT
max_connections = 1000
query_cache_type = 0
character-set-server = utf8mb4
collation-server = utf8mb4_bin
```

**Initialisation DB Zabbix :**

```bash
mysql -u root -p
CREATE DATABASE zabbix CHARACTER SET utf8mb4 COLLATE utf8mb4_bin;
CREATE USER 'zabbix'@'localhost' IDENTIFIED BY 'PasswordAvecPleinDeMots!';
GRANT ALL PRIVILEGES ON zabbix.* TO 'zabbix'@'localhost';
FLUSH PRIVILEGES;
```

<img src="./img/Capture7.PNG" alt="conf" width="80%">

🔎 **Test réalisé :** Connexion DB OK, création tables importées (capture d'exemple).

**Conseil :** évitez d'exposer des mots de passe en clair dans des scripts. Pour les sauvegardes/automatisations, préférez l'utilisation d'un fichier `~/.my.cnf` sécurisé ou d'un gestionnaire de secrets. Pour les dumps, utilisez `--single-transaction --quick` pour limiter l'impact sur la base InnoDB.

### 3.3 Installation des paquets Zabbix

Ajouter le dépôt officiel, puis installer :

```bash
wget https://repo.zabbix.com/zabbix/7.0/ubuntu/pool/main/z/zabbix-release/zabbix-release_7.0-1+ubuntu22.04_all.deb
dpkg -i zabbix-release_7.0-1+ubuntu22.04_all.deb
apt update
apt install -y zabbix-server-mysql zabbix-frontend-php zabbix-apache-conf zabbix-agent zabbix-sql-scripts
```

<img src="./img/Capture8.PNG" alt="add_repo" width="80%">

### 3.4 Initialisation du schéma et vérifs

```bash
zcat /usr/share/zabbix-sql-scripts/mysql/server.sql.gz | mysql --default-character-set=utf8mb4 -uzabbix -p zabbix
```

Vérifier la présence des tables :

```sql
USE zabbix;
SHOW TABLES LIMIT 20;
SELECT COUNT(*) FROM items;
```

<img src="./img/Capture9.PNG" alt="verif_tables" width="80%">

### 3.5 Configuration avancée du service Zabbix

Fichier `/etc/zabbix/zabbix_server.conf` :

```ini
DBHost=localhost
DBName=zabbix
DBUser=zabbix
DBPassword=PasswordSuperSecurise123!
# Tuning
StartPollers=20
StartPollersUnreachable=5
StartTrappers=10
StartPingers=10
CacheSize=128M
HistoryCacheSize=64M
```

Activer et vérifier :

```bash
systemctl restart zabbix-server zabbix-agent apache2
systemctl enable zabbix-server zabbix-agent apache2
systemctl status zabbix-server
```

<img src="./img/Capture10.PNG" alt="status-Zabbix" width="80%">

---

## 4. FRONTEND (APACHE + PHP)

### 4.1 Apache / PHP-FPM tuning

Installer PHP et modules recommandés :

```bash
apt install -y php8.1 php8.1-fpm php8.1-mysql php8.1-gd php8.1-xml php8.1-mbstring php8.1-bcmath
```

PHP-FPM tuning (`/etc/php/8.1/fpm/pool.d/www.conf`) : `pm = dynamic`, `pm.max_children = 50`, etc.



### 4.2 Assistant d'installation Web

URL : `http://<IP>/zabbix` : suivez les étapes classiques (pré-requis, connexion DB, nom d'instance).

<img src="./img/Capture11.PNG" alt="status-Zabbix" width="80%">

### 4.3 HTTPS / TLS

Génération d'un certificat self-signed (exemple) :

```bash
openssl req -x509 -nodes -days 365 -newkey rsa:4096 -keyout /etc/ssl/private/zabbix.key -out /etc/ssl/certs/zabbix.crt
a2enmod ssl
a2ensite default-ssl
systemctl reload apache2
```

**Test :** Page Web accessible en HTTPS.

Pour un déploiement production, privilégiez un certificat valide (Let's Encrypt / ACME) et vérifiez la configuration TLS (suite de chiffrement, HSTS si pertinent). Évitez les certificats auto-signés en production.

---

## 5. PROXY ZABBIX & AGENTS

### 5.1 Quand utiliser un Proxy

* Topologie multi-site
* Agents derrière NAT
* Réduction de charge sur le serveur principal

<img src="./img/Capture12.PNG" alt="status-Zabbix" width="80%">

### 5.2 Installation Zabbix Proxy (SQLite / MySQL)

Extrait d'installation pour un proxy SQLite :

```bash
apt install zabbix-proxy-sqlite3
# config: /etc/zabbix/zabbix_proxy.conf
```

### 5.3 Déploiement agents à grande échelle

* Exemple d'automatisation via Ansible (snippet) pour installer et configurer l'agent sur 100 machines.

Astuce : déployer d'abord un template commun (naming / macros) puis appliquer des variations via des variables Ansible; sécuriser les PSK/clefs via Vault ou Ansible Vault.

<img src="./img/Capture13.PNG" alt="Ansible_logo" width="80%">

---

## 6. TEMPLATES, LLD ET TRIGGERS

### 6.1 Templates réutilisables

* Bonnes pratiques : nommage, macros globales, versioning de templates
* Exemple de template pour Apache, MySQL, Docker

### 6.2 LLD (Low-Level Discovery)

* Exemples : discovery des interfaces réseau, disques montés, volumes Docker
* JSON d'exemple pour un prototype d'LLD

### 6.3 Triggers complexes

* Exemple trigger: détection d'une fuite mémoire via dérivation des métriques de mémoire consommée sur 10 minutes :

```text
{Template OS:system.mem[used].avg(10m)}>80
```

 

---

## 7. INTÉGRATIONS & EXTENSIONS

### 7.1 SNMP / JMX / IPMI

* Exemples d'items SNMP v2c et v3
* Monitoring JMX via zabbix-java-gateway
* IPMI pour hardware management

 

### 7.2 API / Webhooks / Grafana

* Exemple d'appel API pour créer un host via curl

```bash
curl -s -X POST -H 'Content-Type: application/json' -d '{"jsonrpc":"2.0","method":"host.create",...}' http://admin:pass@localhost/zabbix/api_jsonrpc.php
```

* Intégration Grafana : datasource Zabbix + dashboard exemples

### 7.3 LDAP / AD

* Configuration pour authentification via Active Directory (binding, group mapping)

 

---

## 8. SÉCURISATION ET CONFORMITÉ

### 8.1 TLS entre agents et serveur

* Exemple de configuration d'agent pour TLS PSK / Certificat

`/etc/zabbix/zabbix_agentd.conf` :

```ini
TLSConnect=psk
TLSAccept=psk
TLSPSKIdentity=PSK 001
TLSPSKFile=/etc/zabbix/psk.key
```

Remarque : **PSK** est plus simple à déployer pour de petits environnements ; pour une sécurité renforcée, préférez TLS mutualisé (certificats) et automatisez la rotation des clés/certificats.

### 8.2 Hardening OS

* Désactiver les services inutiles
* Configuration de `fail2ban` pour bloquer tentatives hostiles
* Extraits AppArmor profilles pour Apache/MariaDB

 

### 8.3 Gestion des secrets

* Recommandation : utiliser HashiCorp Vault ou solution KMS en cloud

---

## 9. PERFORMANCE & MAINTENANCE

### 9.1 Partitionnement et rétention

* Stratégies : garder 1 an d'historique agrégé, 90 jours détaillés
* Scripts de purge et de partitionnement (exemples SQL)

### 9.2 Housekeeping

* Paramètres Housekeeping dans Zabbix Server
* Scripts pour monitorer la durée des opérations de housekeeping

### 9.3 Tuning workers

* Calcul du nombre optimal de pollers, trappers selon la volumétrie

 

---

## 10. PROCÉDURES DE TESTS ET RECETTE (DÉTAILLÉ)

### 10.1 Matrice de tests

Tableau comportant : scénario, objectif, prérequis, étapes, résultat attendu, log/journal.

 

### 10.2 Scénarios (extraits)

**Scénario A — Charge CPU**

* Outil : `stress-ng`
* Commande : `stress-ng --cpu 0 --timeout 600`
* Résultat attendu : trigger CPU > 90% déclenché, notifications envoyées

**Scénario B — Perte DB**

* Simuler arrêt mariaDB : `systemctl stop mariadb`
* Vérifier bascule ou alerte critique dans dashboard

 

### 10.3 Tests de montée en charge

* Outils recommandés : `locust`, `zabbix-stress`, scripts python via API
* Procédure basique pour générer 10k items/s et observer latences

---

## 11. EXPLOITATION & RUNBOOKS

### 11.1 Incidents courants & remediation rapide

* Agent unreachable : étapes (vérifier port, firewall, logs agent)
* DB timeout : vérifier I/O, connections, slow queries

### 11.2 Playbook : DB saturated

1. Vérifier `SHOW PROCESSLIST`
2. Stopper les jobs non essentiels
3. Activer read-only si nécessaire
4. Restaurer à partir du backup

### 11.3 Playbook : Agent unreachable

1. Vérifier l'accessibilité réseau : ping, port 10050 (`nc -vz <host> 10050`) et firewall local
2. Vérifier le service agent : `systemctl status zabbix-agent` et logs (`/var/log/zabbix/zabbix_agentd.log` ou `journalctl -u zabbix-agent`)
3. Redémarrer l'agent si nécessaire : `systemctl restart zabbix-agent`
4. Si l'agent est derrière NAT ou proxy, vérifier la configuration du proxy et l'IP de l'interface utilisée
5. Documenter la résolution dans le runbook (cause, action, durée) et ajouter un test de validation (vérifier host en ligne côté serveur Zabbix)

 

---

## 12. SAUVEGARDES, DRP ET HA

### 12.1 Sauvegarde MariaDB

Script d'exemple (avec compression et rotation) :

```bash
#!/bin/bash
DATE=$(date +%F_%H%M)
OUT=/backup/zabbix_backup_${DATE}.sql.gz
# Eviter de mettre le mot de passe en clair: utilisez ~/.my.cnf ou un gestionnaire de secrets
mysqldump -u root --single-transaction --quick --databases zabbix | gzip > ${OUT}
find /backup -type f -mtime +30 -delete
```

### 12.2 Haute disponibilité

* Options : Réplication MariaDB, Proxy HA (keepalived), Zabbix server en active/passive

 

---

## 13. ANNEXES


### Annexe A — Recommandations pour les images (pour atteindre 25–30 pages)

Conseils pour les images :

- Utiliser des captures en 16:9, résolution 1200–1600 px de largeur pour lisibilité.
- Privilégier PNG pour les schémas et SVG pour les diagrams vectoriels; compresser les photos en JPEG si besoin.
- Nommez les fichiers de façon descriptive (`archi_zabbix_frontend.png`, `network_ports.png`) et placez-les dans `img/`.
- Documenter la licence et la source si les images sont externes.


### Annexe B — Fichiers de configuration exemples

* `/etc/zabbix/zabbix_server.conf` (extrait fourni)
* `/etc/mysql/mariadb.conf.d/50-server.cnf` (extrait fourni)
* `/etc/apache2/sites-available/zabbix.conf` (extrait fourni)

(Contenu détaillé inclus dans le document)

### Annexe C — Script de déploiement basique (Bash)

* Script pour installer automatiquement Zabbix Server minimal (extrait)

### Annexe D — Changelog & Tests réalisés

Consignes : ajoutez une entrée par version/date avec résumé des changements et références aux tests (nom du test, date, résultat, logs). Exemple :

- 2024-12-15 — v5 : Document initial testé, installation Zabbix 7.0 LTS, tests CPU/DB passés.


