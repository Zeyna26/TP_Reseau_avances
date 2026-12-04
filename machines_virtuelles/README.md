# Rapport de travaux pratiques
**TP : Infrastructure de trois machines virtuelles (serveur DHCP et deux clients)**

Université Cheikh Anta Diop de Dakar – École Supérieure Polytechnique (ESP)  
Département Génie Informatique – Licence 3 GLSI – Services Réseaux Avancés – 2026-2027  
Professeur : Dr Keba GUEYE  
Étudiante : Seynabou CISSE (L3-GLSI-C)  
Machines de TP : Ubuntu Server 24.04 et Debian (VirtualBox) – compte seynabouu


## Objectif et environnement du TP

Créer trois machines virtuelles reliées par un réseau interne VirtualBox : un serveur DHCP (Kea) et deux clients qui reçoivent automatiquement leurs paramètres TCP/IP. La base de données du serveur doit enregistrer l’adresse IP, l’adresse MAC et le bail de chaque client.

| Machine VirtualBox | Rôle | Système | Réseau |
|---|---|---|---|
| Seynabouu (seynabouuserver) | Serveur DHCP Kea + MariaDB | Ubuntu Server 24.04 LTS | enp0s3 : accès par pont (192.168.1.x attribuée par la box, et 192.168.50.254)<br>enp0s8 : réseau interne intnet, 192.168.10.1/24 fixe |
| Client1 | Client DHCP (clone du serveur) | Ubuntu Server 24.04 LTS | enp0s8 : réseau interne intnet, adresse par DHCP |
| zeyna_debian (Client 2) | Client DHCP | Debian | enp0s8 : réseau interne intnet, adresse par DHCP |


## I. Partie 1 : Architecture réseau

Chaque machine possède deux cartes : la première pour l’accès extérieur, la seconde reliée au réseau interne **intnet** (192.168.10.0/24) sur lequel le DHCP est distribué. Les notes du professeur indiquent la première interface en NAT ; elle a été mise en accès par pont sur le serveur afin de conserver l’accès SSH depuis Windows.

```
                      Box / réseau local 192.168.1.0/24
                               |  enp0s3
                  +--------------------------+
                  | Seynabouu (Kea+MariaDB)  |
                  | enp0s8 : 192.168.10.1/24 |
                  +------------+-------------+
                               |
  ===== Réseau interne intnet – 192.168.10.0/24 =====
        |                                  |
  Client1 (DHCP .100)             Debian / Client 2 (DHCP .101)
```

*Figure 1 – Schéma de l’infrastructure*


## II. Partie 2 : Préparation du serveur


### Étape 2.1 — Cartes réseau du serveur (VirtualBox)

*À faire : Configurer les deux adaptateurs de la VM Seynabouu éteinte*

Adapter 1 : accès par pont (carte Wi-Fi de l’hôte). Adapter 2 : réseau interne nommé **intnet**, câble branché.

![Figure 2 – Adapter 1 du serveur : accès par pont](images/figure02.jpg)

*Figure 2 – Adapter 1 du serveur : accès par pont*

![Figure 3 – Adapter 2 du serveur : réseau interne intnet](images/figure03.jpg)

*Figure 3 – Adapter 2 du serveur : réseau interne intnet*


### Étape 2.2 — Adresse fixe sur enp0s8

*À faire : Donner l’adresse 192.168.10.1/24 à la carte du réseau interne avec netplan*

Après démarrage, la seconde carte apparaît (`enp0s8`) mais est **DOWN** et sans adresse. Un fichier netplan lui attribue une adresse fixe, car un serveur DHCP doit avoir une IP statique dans le sous-réseau qu’il dessert.

```
sudo tee /etc/netplan/60-interne.yaml > /dev/null << 'EOF'
network:
  version: 2
  ethernets:
    enp0s8:
      addresses: [192.168.10.1/24]
EOF
sudo chmod 600 /etc/netplan/60-interne.yaml
sudo netplan apply
ip -br a
```

![Figure 4 – enp0s8 DOWN puis création du fichier netplan](images/figure04.jpg)

*Figure 4 – enp0s8 DOWN puis création du fichier netplan*

Les avertissements sur `00-installer-config.yaml` (droits trop ouverts) sont sans conséquence. Résultat :

![Figure 5 – enp0s8 : 192.168.10.1/24](images/figure05.jpg)

*Figure 5 – enp0s8 : 192.168.10.1/24*


### Étape 2.3 — Kea sur l’interface interne

*À faire : Adapter Kea : interface enp0s8 et domaine glsi.local*

```
sudo sed -i 's/enp0s3/enp0s8/; s/lab.local/glsi.local/' /etc/kea/kea-dhcp4.conf
sudo kea-dhcp4 -t /etc/kea/kea-dhcp4.conf
sudo systemctl restart kea-dhcp4-server
```

![Figure 6 – Kea à l’écoute sur enp0s8](images/figure06.jpg)

*Figure 6 – Kea à l’écoute sur enp0s8*


## III. Partie 3 : Client 1 (clone du serveur)


### Étape 3.1 — Clonage

*À faire : Cloner la VM Seynabouu pour créer Client1*

Le serveur est éteint puis cloné (clone intégral). La politique d’adresses MAC est réglée sur **« Générer de nouvelles adresses MAC pour toutes les interfaces réseau »** : sans cela, le clone garderait les mêmes adresses MAC que le serveur et le DHCP serait faussé.

![Figure 7 – Fenêtre de clonage de la machine virtuelle](images/figure07.jpg)

*Figure 7 – Fenêtre de clonage de la machine virtuelle*


### Étape 3.2 — Passage de enp0s8 en DHCP

*À faire : Remplacer l’adresse fixe héritée du serveur par une demande DHCP*

Le clone a hérité du fichier netplan du serveur, donc de l’adresse 192.168.10.1 : il ne faut jamais laisser deux machines avec cette adresse. Le fichier est remplacé, l’ancienne adresse est retirée de l’interface et la configuration est réappliquée :

```
network:
  version: 2
  ethernets:
    enp0s8:
      dhcp4: true
```

```
sudo chmod 600 /etc/netplan/60-interne.yaml
sudo ip addr flush dev enp0s8
sudo netplan apply
sleep 5
ip -br a
```

![Figure 8 – Client1 : enp0s8 reçoit 192.168.10.100/24 par DHCP](images/figure08.jpg)

*Figure 8 – Client1 : enp0s8 reçoit 192.168.10.100/24 par DHCP*

Dans cette capture, l’invite affiche encore « seynabouuserver » car le clone conserve le nom d’hôte du serveur tant qu’il n’est pas modifié. L’adresse 192.168.10.100 est la première de la plage distribuée par Kea : le DHCP fonctionne.


## IV. Partie 4 : Client 2 (machine Debian)


### Étape 4.1 — Choix de la machine

*À faire : Disposer d’un second client*

Un second clone n’a pas pu être créé : le disque C: de l’hôte ne disposait que de 6,18 Go libres, alors qu’un clone intégral demande une douzaine de Go (les clones obtenus étaient vides, sans disque). La VM Debian déjà existante (zeyna_debian) a donc été utilisée comme second client, sans clonage : son Adapter 2 est placé en réseau interne **intnet** et la carte demande une adresse DHCP.

![Figure 9 – Debian : enp0s8 reçoit 192.168.10.101/24 par DHCP](images/figure09.jpg)

*Figure 9 – Debian : enp0s8 reçoit 192.168.10.101/24 par DHCP*


## V. Partie 5 : Vérification côté serveur


### Étape 5.1 — Baux enregistrés dans la base

*À faire : Vérifier que la base stocke l’adresse IP, l’adresse MAC et le bail*

```
sudo mysql -e "SELECT INET_NTOA(address) AS ip, HEX(hwaddr) AS mac, expire FROM kea.lease4;"
```

![Figure 10 – Table lease4 de la base kea](images/figure10.jpg)

*Figure 10 – Table lease4 de la base kea*

| Client | Adresse MAC | Adresse IP attribuée | Expiration du bail (UTC) |
|---|---|---|---|
| Client1 | 08:00:27:96:25:A0 | 192.168.10.100 | 2026-12-03 02:15:42 |
| Debian (Client 2) | 08:00:27:0A:54:C7 | 192.168.10.101 | 2026-12-03 02:38:20 |

`INET_NTOA` convertit l’adresse stockée sous forme d’entier en notation pointée et `HEX` affiche l’adresse MAC. La date d’expiration correspond à l’heure d’attribution plus la durée du bail (valid-lifetime = 3600 s). Le deuxième client a reçu l’adresse suivante de la plage, ce qui confirme que le serveur distribue bien des adresses distinctes aux deux machines.


## Conclusion

L’infrastructure demandée est en place : un serveur DHCP Kea et deux clients (Client1 et une machine Debian) reliés par le réseau interne intnet. Les deux clients ont reçu automatiquement leur adresse IP dans la plage 192.168.10.100 – 192.168.10.200, et la base MariaDB du serveur conserve pour chacun l’adresse IP, l’adresse MAC et la date d’expiration du bail. La configuration détaillée de Kea, de MariaDB et de l’API REST est décrite dans le rapport « Service DHCP avec Kea ».

