# Rapport de travaux pratiques
**TP : Service DHCP avec Kea (serveur, base de données MariaDB et API REST)**

Université Cheikh Anta Diop de Dakar – École Supérieure Polytechnique (ESP)  
Département Génie Informatique – Licence 3 GLSI – Services Réseaux Avancés – 2026-2027  
Professeur : Dr Keba GUEYE  
Étudiante : Seynabou CISSE (L3-GLSI-C)  
Machine de TP : Ubuntu Server 24.04 (VirtualBox) – compte seynabouu


## Objectif et environnement du TP

Installer et configurer un serveur DHCP avec Kea (successeur d’isc-dhcp-server) sur Ubuntu Server, stocker les baux dans une base de données (MariaDB) et piloter le service à chaud grâce à l’API REST du Control Agent. Le serveur distribue ensuite les paramètres TCP/IP à deux machines clientes (voir le rapport sur l’infrastructure des machines).

| Rôle | Machine | Détails |
|---|---|---|
| Serveur DHCP | VM VirtualBox seynabouuserver (utilisateur seynabouu) | Ubuntu Server 24.04 LTS, Kea 2.4.1, MariaDB 10.11.14, kea-ctrl-agent |
| Clients | VM Client1 et VM Debian | Reçoivent leur adresse par DHCP sur le réseau interne intnet |
| Poste hôte | PC portable HP | Windows 11, VirtualBox, PowerShell (client SSH) |

| Port | Rôle |
|---|---|
| 67/UDP et 68/UDP | DHCP (serveur / client) |
| 3306/TCP | Base de données MariaDB |
| 8000/TCP | API REST du Control Agent (127.0.0.1) |

| Paramètre DHCP | Valeur |
|---|---|
| Interface d’écoute | enp0s8 (réseau interne intnet) |
| Sous-réseau | 192.168.10.0/24 |
| Plage d’adresses (pool) | 192.168.10.100 – 192.168.10.200 |
| Passerelle (routers) | 192.168.10.1 |
| Serveurs DNS | 1.1.1.1, 8.8.8.8 |
| Nom de domaine | glsi.local |
| Durée du bail / renew / rebind | 3600 s / 900 s / 1800 s |


## I. Partie 1 : Installation et configuration de Kea


### Étape 1.1 — Pourquoi Kea

*À faire : Comprendre le choix du logiciel*

isc-dhcp-server est en fin de vie ; l’ISC recommande Kea DHCP. Kea est modulaire (kea-dhcp4, kea-dhcp6, kea-dhcp-ddns, kea-ctrl-agent, kea-admin), se configure en JSON, accepte des greffons (hooks) et expose une API REST. Le protocole reste celui du DHCP classique : cycle Discover / Offer / Request / Ack (DORA) en UDP sur les ports 67 et 68.


### Étape 1.2 — Vérification des paquets disponibles

*À faire : Vérifier la disponibilité de Kea dans les dépôts*

```
apt-cache policy kea-admin kea-dhcp4-server mysql-server
```

![Figure 1 – Paquets Kea disponibles (version 2.4.1)](images/figure01.jpg)

*Figure 1 – Paquets Kea disponibles (version 2.4.1)*


### Étape 1.3 — Installation et vérification

*À faire : Installer kea-dhcp4-server et contrôler la version et le service*

```
sudo apt install kea-dhcp4-server -y
kea-dhcp4 -V
systemctl status kea-dhcp4-server
```

![Figure 2 – Version de Kea (2.4.1)](images/figure02.jpg)

*Figure 2 – Version de Kea (2.4.1)*

![Figure 3 – Service kea-dhcp4-server actif](images/figure03.jpg)

*Figure 3 – Service kea-dhcp4-server actif*


### Étape 1.4 — Identification du réseau

*À faire : Relever l’interface réseau et les routes*

```
ip -br a
ip a
ip route
```

![Figure 4 – Interfaces de la VM (ip -br a)](images/figure04.jpg)

*Figure 4 – Interfaces de la VM (ip -br a)*

![Figure 5 – Détail des interfaces (ip a)](images/figure05.jpg)

*Figure 5 – Détail des interfaces (ip a)*

![Figure 6 – Table de routage (ip route)](images/figure06.jpg)

*Figure 6 – Table de routage (ip route)*


### Étape 1.5 — Sauvegarde de la configuration initiale

*À faire : Copier le fichier d’origine avant toute modification*

```
sudo cp /etc/kea/kea-dhcp4.conf /etc/kea/kea-dhcp4.conf.bak
ls -l /etc/kea/
```

![Figure 7 – Sauvegarde kea-dhcp4.conf.bak](images/figure07.jpg)

*Figure 7 – Sauvegarde kea-dhcp4.conf.bak*


### Étape 1.6 — Configuration initiale et test de syntaxe

*À faire : Remplacer le contenu par une configuration JSON complète puis la valider*

Le copier-coller étant impossible dans la console VirtualBox, la configuration a été écrite depuis une session SSH (PowerShell) avec la commande `sudo tee`. Plusieurs erreurs de frappe (guillemets manquants, « valide-lifetime », « domaine-name ») avaient auparavant fait échouer le test ; l’écriture du fichier en une seule commande les a supprimées.

![Figure 8 – Écriture de la configuration JSON (version initiale, backend memfile)](images/figure08.jpg)

*Figure 8 – Écriture de la configuration JSON (version initiale, backend memfile)*

| Directive | Rôle |
|---|---|
| interfaces-config | Interface sur laquelle Kea écoute |
| lease-database | Stockage des baux (memfile au départ, puis mysql) |
| valid-lifetime / renew-timer / rebind-timer | Durée du bail et délais de renouvellement (T1) et de rattachement (T2) |
| authoritative | Le serveur fait autorité sur le sous-réseau |
| subnet4 / pools | Sous-réseau et plage d’adresses distribuée |
| option-data | Options envoyées aux clients : routers, domain-name-servers, domain-name |

```
sudo kea-dhcp4 -t /etc/kea/kea-dhcp4.conf
```

![Figure 9 – Test de syntaxe réussi](images/figure09.jpg)

*Figure 9 – Test de syntaxe réussi*


### Étape 1.7 — Journalisation

*À faire : Suivre le service*

```
sudo journalctl -fu kea-dhcp4-server
```

![Figure 10 – Journaux du service Kea](images/figure10.jpg)

*Figure 10 – Journaux du service Kea*

![Figure 11 – Service actif depuis plus d’une heure](images/figure11.jpg)

*Figure 11 – Service actif depuis plus d’une heure*


## II. Partie 2 : Backend base de données


### Étape 2.1 — Choix de MariaDB

*À faire : Remplacer le fichier de baux (memfile) par une base de données*

Le cours propose MySQL. Le paquet mysql-server a bien été installé, mais le service refusait de démarrer (conflit avec une installation MariaDB déjà présente sur la machine). MariaDB 10.11.14, compatible avec Kea, a donc été utilisé ; dans la configuration de Kea, le type reste `mysql`.

![Figure 12 – Service MariaDB actif](images/figure12.jpg)

*Figure 12 – Service MariaDB actif*


### Étape 2.2 — Création de la base et de l’utilisateur

*À faire : Créer la base kea et l’utilisateur kea*

```
sudo mysql
CREATE DATABASE kea;
CREATE USER 'kea'@'localhost' IDENTIFIED BY 'Passer123';
GRANT ALL PRIVILEGES ON kea.* TO 'kea'@'localhost';
SET GLOBAL log_bin_trust_function_creators = 1;
```

![Figure 13 – Création de la base kea et de l’utilisateur](images/figure13.jpg)

*Figure 13 – Création de la base kea et de l’utilisateur*

![Figure 14 – Variable log_bin_trust_function_creators activée](images/figure14.jpg)

*Figure 14 – Variable log_bin_trust_function_creators activée*


### Étape 2.3 — Initialisation du schéma

*À faire : Créer les tables de baux avec kea-admin*

```
sudo kea-admin db-init mysql -u kea -p 'Passer123' -n kea
```

![Figure 15 – Initialisation de la base (version de schéma 19.0)](images/figure15.jpg)

*Figure 15 – Initialisation de la base (version de schéma 19.0)*


### Étape 2.4 — Configuration de Kea

*À faire : Pointer le bloc lease-database vers MariaDB*

Avec `"host": "localhost"`, Kea passait par le socket Unix de MariaDB et obtenait l’erreur « Can’t connect to local MySQL server through socket … (13) » (permission refusée). Une connexion TCP locale a résolu le problème :

```
"lease-database": {
  "type": "mysql",
  "name": "kea",
  "user": "kea",
  "password": "Passer123",
  "host": "127.0.0.1",
  "port": 3306
}
```


## III. Partie 3 : Adaptation au réseau interne


### Étape 3.1 — Interface et domaine

*À faire : Faire écouter Kea sur enp0s8 et passer le domaine de lab.local à glsi.local*

Conformément à la consigne du professeur, le nom de l’interface et le domaine ont été modifiés dans le fichier de configuration, puis la syntaxe a été testée et le service redémarré. Kea écoute désormais sur le réseau interne où se trouvent les clients (`listening on interface enp0s8`).

```
sudo sed -i 's/enp0s3/enp0s8/; s/lab.local/glsi.local/' /etc/kea/kea-dhcp4.conf
sudo kea-dhcp4 -t /etc/kea/kea-dhcp4.conf
sudo systemctl restart kea-dhcp4-server
sudo systemctl status kea-dhcp4-server --no-pager
```

![Figure 16 – Kea à l’écoute sur enp0s8 (service actif)](images/figure16.jpg)

*Figure 16 – Kea à l’écoute sur enp0s8 (service actif)*

Configuration finale utilisée :

```
{
 "Dhcp4": {
  "interfaces-config": { "interfaces": ["enp0s8"] },
  "control-socket": { "socket-type": "unix",
                      "socket-name": "/run/kea/kea4-ctrl-socket" },
  "hooks-libraries": [ { "library": "/usr/lib/x86_64-linux-gnu/kea/hooks/libdhcp_lease_cmds.so" } ],
  "lease-database": { "type": "mysql", "name": "kea", "user": "kea",
                      "password": "Passer123", "host": "127.0.0.1", "port": 3306 },
  "valid-lifetime": 3600, "renew-timer": 900, "rebind-timer": 1800,
  "authoritative": true,
  "subnet4": [ { "id": 1, "subnet": "192.168.10.0/24",
    "pools": [ { "pool": "192.168.10.100 - 192.168.10.200" } ],
    "option-data": [
      { "name": "routers", "data": "192.168.10.1" },
      { "name": "domain-name-servers", "data": "1.1.1.1, 8.8.8.8" },
      { "name": "domain-name", "data": "glsi.local" } ] } ]
 }
}
```


## IV. Partie 4 : Control Agent et API REST


### Étape 4.1 — Installation du Control Agent

*À faire : Installer kea-ctrl-agent et configurer l’authentification*

```
sudo apt install kea-ctrl-agent
```

![Figure 17 – Installation de kea-ctrl-agent](images/figure17.jpg)

*Figure 17 – Installation de kea-ctrl-agent*

Pendant l’installation, l’agent exige une authentification : l’option `configured_password` a été choisie. L’utilisateur de l’API est `kea-api` et son mot de passe est stocké dans `/etc/kea/kea-api-password`. Les commandes `curl` doivent donc inclure l’option `-u kea-api:motdepasse`.

```
sudo systemctl status kea-ctrl-agent
```

![Figure 18 – Control Agent actif](images/figure18.jpg)

*Figure 18 – Control Agent actif*


### Étape 4.2 — Socket de contrôle et hook lease_cmds

*À faire : Permettre à l’agent de dialoguer avec kea-dhcp4*

Le bloc `control-socket` et la bibliothèque `libdhcp_lease_cmds.so` (commandes sur les baux) ont été ajoutés à kea-dhcp4.conf. Leur présence est vérifiée ci-dessous, ainsi que celle du fichier du hook sur le disque.

```
grep -n "hooks-libraries\|control-socket\|lease-database" /etc/kea/kea-dhcp4.conf
find /usr -name "libdhcp_lease_cmds.so" 2>/dev/null
```

![Figure 19 – Blocs présents dans kea-dhcp4.conf](images/figure19.jpg)

*Figure 19 – Blocs présents dans kea-dhcp4.conf*

![Figure 20 – Hook lease_cmds présent sur le disque](images/figure20.jpg)

*Figure 20 – Hook lease_cmds présent sur le disque*

```
sudo systemctl restart kea-dhcp4-server kea-ctrl-agent
```

![Figure 21 – Redémarrage des services Kea](images/figure21.jpg)

*Figure 21 – Redémarrage des services Kea*


### Étape 4.3 — Tests de l’API

*À faire : Envoyer des commandes JSON au Control Agent*

Les commandes du cours ont été écrites sur une seule ligne (le caractère « \ » de fin de ligne posait problème au collage) et complétées par l’authentification. Avant le redémarrage des services, la commande `lease4-get-all` répondait « command not supported » : la nouvelle configuration n’était pas encore chargée.

```
curl -s -u kea-api:Passer123 -X POST -H "Content-Type: application/json" -d '{ "command": "lease4-get-all", "service": ["dhcp4"] }' http://127.0.0.1:8000 | python3 -m json.tool
```

![Figure 22 – lease4-get-all avant la prise en compte du hook (result 2)](images/figure22.jpg)

*Figure 22 – lease4-get-all avant la prise en compte du hook (result 2)*

![Figure 23 – lease4-get-all après redémarrage (result 3 : aucun bail à ce moment)](images/figure23.jpg)

*Figure 23 – lease4-get-all après redémarrage (result 3 : aucun bail à ce moment)*

Le code `result: 3` signifie « aucun résultat » : la commande est bien exécutée et la base répond, mais aucun client n’avait encore reçu d’adresse. La commande `reservation-add` (réservation à chaud) répond en revanche « command not supported » : elle nécessite le hook `host_cmds`, qui n’est pas chargé par le serveur.

![Figure 24 – reservation-add : commande non supportée (hook host_cmds absent)](images/figure24.jpg)

*Figure 24 – reservation-add : commande non supportée (hook host_cmds absent)*


## Conclusion et limites

Ce TP a permis de déployer un serveur DHCP Kea sur Ubuntu Server avec un backend MariaDB, de l’adapter à un réseau interne (interface enp0s8, domaine glsi.local) et de le piloter par l’API REST du Control Agent. Le fonctionnement avec les machines clientes est décrit dans le rapport sur l’infrastructure des machines.

Limites : la réservation d’adresse par l’API (`reservation-add`) n’a pas pu être réalisée faute du hook `host_cmds` ; la réservation écrite directement dans le fichier JSON (section 1.4.1 du cours) n’a pas été testée. L’observation du cycle DORA avec Wireshark n’a pas non plus été réalisée.

