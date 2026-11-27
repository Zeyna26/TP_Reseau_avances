<div align="center">

<table>
  <tr>
    <td align="center" width="140"><img src="assets/ucad.png" alt="Logo UCAD" width="110"></td>
    <td align="center">
      <b>Université Cheikh Anta Diop de Dakar</b><br>
      <b>École Supérieure Polytechnique</b><br>
      Département Génie Informatique<br>
      <sub>L3 GLSI — Services Réseaux Avancés</sub>
    </td>
    <td align="center" width="140"><img src="assets/esp.png" alt="Logo ESP" width="105"></td>
  </tr>
</table>

# TP : Configuration et utilisation du protocole RDP

**Accès distant au bureau Windows, client Remmina et serveur RDP de VirtualBox**

![Windows](https://img.shields.io/badge/Serveur-Windows%2011%20Pro-0078D6?logo=windows&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Client-Ubuntu%20Server%2024.04-E95420?logo=ubuntu&logoColor=white)
![RDP](https://img.shields.io/badge/RDP-TCP%2FUDP%203389-0078D6)
![Remmina](https://img.shields.io/badge/Remmina-Client%20RDP-2AA849)

| Réalisé par | Sous la direction de | Classe | Année universitaire |
|:---:|:---:|:---:|:---:|
| **Seynabou CISSE** | **Dr Keba GUEYE** | L3-GLSI-C | 2026 – 2027 |

**Machine de TP :** Windows 11 Pro (serveur RDP) – Ubuntu Server sous VirtualBox (client)

</div>

---

## Sommaire

1. [Objectif et environnement du TP](#objectif)
2. [Partie 1 — Activer le Bureau à distance sur le serveur Windows](#partie-1)
3. [Partie 2 — Connexion au serveur RDP depuis un client Windows](#partie-2)
4. [Partie 3 — Connexion au serveur RDP depuis un client Linux](#partie-3)
5. [Partie 4 — Activation du service RDP sous VirtualBox](#partie-4)
6. [Conclusion](#conclusion)

---

<a id="objectif"></a>

## Objectif et environnement du TP

Configurer et utiliser RDP pour accéder à un ordinateur Windows à distance de manière sécurisée, depuis un client Windows et depuis un client Linux, puis activer le serveur RDP intégré de VirtualBox pour accéder à une machine virtuelle. RDP fonctionne sur le port TCP/UDP 3389 : le client envoie la connexion, le serveur authentifie l'utilisateur et chiffre la session, puis le client obtient le bureau distant complet.

| Rôle | Machine | Système | Adresse IP |
|---|---|---|---|
| Serveur RDP | PC portable HP (DESKTOP-QMQOHFS) | Windows 11 Professionnel, version 26H2, build 26300.9974 | 192.168.1.9/24 |
| Client Linux | VM VirtualBox seynabouuserver | Ubuntu Server + XFCE + Remmina | 192.168.1.10/24 (accès par pont) |

Passerelle du réseau : 192.168.1.1.

---

<a id="partie-1"></a>

## I. Partie 1 : Activer le Bureau à distance sur le serveur Windows

### Étape 1.1 — Vérification de la version de Windows

**À faire :** Vérifier que Windows est en édition Pro, Entreprise ou Éducation.

La version Famille ne supporte pas RDP en tant que serveur. La commande `winver` (Win + R) affiche Windows 11 Professionnel, version 26H2 : l'édition Pro permet d'utiliser le PC comme serveur RDP.

![Figure 1 – Version de Windows (winver)](captures/figure-01.png)

*Figure 1 – Version de Windows (winver)*

### Étape 1.2 — Activation du Bureau à distance

**À faire :** Activer l'option Bureau à distance dans Paramètres > Système > Bureau à distance.

L'option Bureau à distance est réglée sur Activé. Le nom du PC à utiliser pour se connecter est `DESKTOP-QMQOHFS`.

![Figure 2 – Bureau à distance activé](captures/figure-02.png)

*Figure 2 – Bureau à distance activé*

### Étape 1.3 — Adresse IP du serveur

**À faire :** Noter l'adresse IP de la machine pour l'utiliser lors de la connexion.

L'adresse IP est relevée avec `ipconfig` : 192.168.1.9, masque 255.255.255.0, passerelle 192.168.1.1.

![Figure 3 – Adresse IP du serveur (ipconfig)](captures/figure-03.png)

*Figure 3 – Adresse IP du serveur (ipconfig)*

### Étape 1.4 — Configuration de l'accès des utilisateurs

**À faire :** Autoriser les utilisateurs pouvant utiliser le Bureau à distance.

Dans Utilisateurs du Bureau à distance, le compte Seynabou CISSE (administratrice) possède déjà l'accès, car les membres du groupe Administrateurs sont autorisés par défaut. Il n'a donc pas été nécessaire d'ajouter d'autre utilisateur.

![Figure 4 – Utilisateurs du Bureau à distance](captures/figure-04.png)

*Figure 4 – Utilisateurs du Bureau à distance*

### Étape 1.5 — Vérification du pare-feu

**À faire :** S'assurer que les règles Bureau à distance (TCP-In) et (UDP-In) sont activées.

Le pare-feu Windows Defender est géré par Avast Antivirus (bandeau orange « Ces paramètres sont gérés par l'application du fournisseur Avast Antivirus ») : les réglages de la page standard sont verrouillés. La vérification a donc été faite dans Pare-feu Windows Defender avec fonctions avancées de sécurité > Règles de trafic entrant. Les règles du groupe Bureau à distance sont activées :

- Bureau à distance - Mode utilisateur (TCP-In) : Activée
- Bureau à distance - Mode utilisateur (UDP-In) : Activée
- Bureau à distance - Contrôle à distance : Activée

![Figure 5 – Règles de trafic entrant du groupe Bureau à distance](captures/figure-05.png)

*Figure 5 – Règles de trafic entrant du groupe Bureau à distance*

### Étape 1.6 — Vérification de l'écoute du service

**À faire :** Vérifier que le service RDP écoute sur le port 3389.

La commande suivante est lancée dans PowerShell en administrateur :

```powershell
PS C:\WINDOWS\system32> netstat -an | findstr 3389
```

```text
TCP      0.0.0.0:3389        0.0.0.0:0          LISTENING
TCP      [::]:3389           [::]:0             LISTENING
UDP      0.0.0.0:3389        *:*
UDP      [::]:3389           *:*
```

Le service RDP écoute bien sur le port 3389, en TCP et en UDP.

![Figure 6 – Résultat de netstat : le port 3389 est à l'écoute](captures/figure-06.png)

*Figure 6 – Résultat de netstat : le port 3389 est à l'écoute*

---

<a id="partie-2"></a>

## II. Partie 2 : Connexion au serveur RDP depuis un client Windows

### Étape 2.1 — Ouverture de l'outil de connexion

**À faire :** Ouvrir l'outil Connexion Bureau à distance sur la machine cliente.

L'outil se lance avec Win + R, puis la commande `mstsc` (ou en tapant « Remote Desktop » dans la barre de recherche).

### Étape 2.2 — Saisie des informations de connexion

**À faire :** Saisir l'adresse du serveur, puis le nom d'utilisateur et le mot de passe d'un compte autorisé.

Dans le champ Ordinateur, on saisit l'adresse IP du serveur (`192.168.1.9`) ou son nom (`DESKTOP-QMQOHFS`), puis on clique sur Connexion. Les identifiants d'un compte autorisé sur le serveur sont alors demandés.

![Figure 7 – Fenêtre Connexion Bureau à distance](captures/figure-07.png)

*Figure 7 – Fenêtre Connexion Bureau à distance*

### Étape 2.3 — Options de connexion

**À faire :** Explorer les options d'affichage, de ressources locales et d'expérience.

Le bouton Afficher les options permet de régler :

- **Affichage :** résolution et profondeur de couleur de la connexion RDP ;
- **Ressources locales :** son, presse-papiers, lecteurs locaux (utile pour transférer des fichiers) ;
- **Expérience :** qualité de connexion selon la bande passante disponible.

---

<a id="partie-3"></a>

## III. Partie 3 : Connexion au serveur RDP depuis un client Linux

### Étape 3.1 — Installation du client Remmina

**À faire :** Installer un client RDP (Remmina) sur la machine Linux.

Sur la VM Ubuntu Server :

```bash
seynabouu@seynabouuserver:~$ sudo apt update

seynabouu@seynabouuserver:~$ sudo apt install remmina remmina-plugin-rdp -y
```

Ubuntu Server n'ayant pas d'interface graphique, un bureau léger a été installé pour pouvoir lancer Remmina, puis la VM a été redémarrée :

```bash
seynabouu@seynabouuserver:~$ sudo apt install xfce4 xfce4-goodies lightdm -y

seynabouu@seynabouuserver:~$ sudo reboot
```

Le réseau de la VM a été configuré en accès par pont dans VirtualBox afin qu'elle soit sur le même réseau que le serveur Windows (192.168.1.10/24).

![Figure 8 – Configuration IP de la VM Ubuntu (ip a)](captures/figure-08.png)

*Figure 8 – Configuration IP de la VM Ubuntu (ip a)*

### Étape 3.2 — Test de connectivité

**À faire :** Vérifier que le serveur est joignable depuis la machine Linux.

```bash
seynabouu@seynabouuserver:~$ ping -c 3 192.168.1.9

seynabouu@seynabouuserver:~$ nc -zv 192.168.1.9 3389
```

3 paquets sont envoyés et 3 sont reçus (0 % de perte). Le port 3389 est joignable : `Connection to 192.168.1.9 3389 port [tcp/ms-wbt-server] succeeded!`

![Figure 9 – Test de ping et du port 3389 depuis la VM Ubuntu](captures/figure-09.png)

*Figure 9 – Test de ping et du port 3389 depuis la VM Ubuntu*

### Étape 3.3 — Configuration de la connexion dans Remmina

**À faire :** Créer une nouvelle connexion RDP : protocole, serveur, utilisateur et mot de passe.

| Champ | Valeur |
|---|---|
| Protocole | RDP - Remote Desktop Protocol |
| Serveur | 192.168.1.9 |
| Nom d'utilisateur | compte Windows autorisé |
| Mot de passe | mot de passe du compte |

La connexion est lancée avec Enregistrer et se connecter.

![Figure 10 – Profil de connexion dans Remmina](captures/figure-10.png)

*Figure 10 – Profil de connexion dans Remmina*

### Étape 3.4 — Acceptation du certificat

**À faire :** Accepter le certificat présenté par le serveur.

Au premier accès, le serveur présente son certificat auto-signé (sujet et émetteur CN = `DESKTOP-QMQOHFS`). Il est accepté avec Oui, après vérification que le nom correspond bien au serveur.

![Figure 11 – Certificat du serveur présenté par Remmina](captures/figure-11.png)

*Figure 11 – Certificat du serveur présenté par Remmina*

### Étape 3.5 — Session distante

**À faire :** Valider que la connexion s'établit correctement.

Une fois connecté, le bureau Windows du serveur s'affiche dans Remmina. Les applications, fichiers et paramètres sont accessibles comme en local.

---

<a id="partie-4"></a>

## IV. Partie 4 : Activation du service RDP sous VirtualBox

### Étape 4.1 — Extension Pack

**À faire :** Préparer VirtualBox pour exposer l'affichage d'une machine virtuelle en RDP.

VirtualBox peut exposer l'affichage d'une VM via son propre serveur RDP (VRDE). L'Extension Pack de VirtualBox, nécessaire pour VRDE, doit être installé.

### Étape 4.2 — Activation du serveur VRDE

**À faire :** Renseigner la rubrique Bureau à distance de la VM.

VM éteinte : Configuration > Affichage > Bureau à distance > Activer le serveur.

- **Port :** 3390 (le 3389 est déjà utilisé par le RDP de l'hôte Windows) ;
- **Méthode d'authentification :** External ou Guest. La valeur Null est à éviter, car elle permet l'accès sans mot de passe.

L'équivalent en ligne de commande est :

```bash
VBoxManage modifyvm "Seynabouu" --vrde on --vrdeport 3390 --vrdeauthtype external
```

### Étape 4.3 — Test de connexion

**À faire :** Démarrer la VM et s'y connecter avec un client RDP.

La VM est démarrée, puis la connexion se fait depuis `mstsc` avec l'adresse de la machine physique suivie du port : `IP_de_l'hôte:3390`.

---

<a id="conclusion"></a>

## Conclusion

Ce TP a permis de configurer un serveur RDP sur Windows 11 Pro, de vérifier son bon fonctionnement (service à l'écoute sur le port 3389, règles de pare-feu actives) et de s'y connecter depuis un client Linux avec Remmina. Il a aussi montré l'importance du réseau (même sous-réseau), du pare-feu et de l'authentification pour un accès distant sécurisé.

---

<div align="center">
<sub>ESP / UCAD — L3 GLSI · Services Réseaux Avancés · 2026 – 2027</sub>
</div>
