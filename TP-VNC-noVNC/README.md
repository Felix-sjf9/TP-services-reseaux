# TP : Configuration et utilisation de VNC et noVNC

DGI-ESP · 2026-2027 · L3 GLSI · Services Réseaux Avancés

**Étudiants :** Pape Babacar Diouf et Stephane Jean Felix Feliho
**Enseignant :** Dr GUEYE

## 1. Objectif du TP

Ce TP a pour but de configurer un serveur VNC sur une machine Linux afin de permettre une prise de contrôle à distance, de s'y connecter depuis une machine cliente Windows, puis de sécuriser la connexion avec un tunnel SSH. Dans un second temps, il s'agit de rendre ce bureau accessible depuis un navigateur web grâce à noVNC et Websockify.

## 2. Environnement de travail

- Serveur : machine virtuelle Debian 12 (bookworm) sous VirtualBox, nom d'hôte Babacar
- Serveur VNC : TigerVNC 1.12.0
- Environnement de bureau : XFCE4
- Adresse IP du serveur : 192.168.1.7 (réseau 192.168.1.0/24)
- Client (partie 1 et test de connectivité) : PC Windows 11 (192.168.1.4) avec TigerVNC Viewer
- Parties 2 et 3 (connexion et tunnel SSH) : réalisées sur la VM Ubuntu 24.04 de mon binôme (hôte Stephane, 192.168.1.60, TigerVNC) depuis son PC Windows 11 (192.168.1.14) avec TigerVNC Viewer

![Version de TigerVNC et adresse IP de la machine serveur](images/01-version-tigervnc-ip.jpg)

## 3. Partie 1 : installation et configuration du serveur VNC

### 3.1 Mise à jour de la machine

La liste des paquets est mise à jour avec la commande ci-dessous. Une erreur 404 apparaît sur le dépôt security.debian.org de bookworm, sans conséquence pour la suite : les dépôts principaux sont bien lus.

```bash
apt update && apt upgrade -y
```

![Mise à jour de la liste des paquets](images/02-apt-update.jpg)

### 3.2 Installation du serveur TigerVNC

```bash
apt install tigervnc-standalone-server -y
```

![Installation de tigervnc-standalone-server : paquets et téléchargement](images/03-install-tigervnc-1.jpg)

![Fin de l'installation de TigerVNC](images/04-install-tigervnc-2.jpg)

### 3.3 Installation de l'environnement de bureau XFCE

La machine virtuelle affiche un bureau GNOME, peu adapté à une session VNC légère. XFCE, plus économe en ressources, est donc installé.

```bash
apt install xfce4 xfce4-goodies -y
```

![Fin de l'installation de XFCE4](images/05-install-xfce.jpg)

### 3.4 Initialisation du serveur VNC

Le premier lancement de vncserver demande de définir le mot de passe de connexion. Le serveur est créé sur l'affichage :2, soit le port 5902 (5900 + numéro d'affichage).

```bash
vncserver :2
```

![Premier lancement de vncserver :2 et définition du mot de passe](images/06-vncserver-premier-lancement.jpg)

### 3.5 Arrêt du serveur pour la configuration avancée

```bash
vncserver -kill :2
```

![Arrêt de la session VNC](images/07-vncserver-kill.jpg)

### 3.6 Personnalisation du fichier xstartup

Le fichier ~/.vnc/xstartup est édité avec nano pour lancer XFCE au démarrage de la session, puis rendu exécutable.

```bash
nano ~/.vnc/xstartup
chmod +x ~/.vnc/xstartup
```

![Contenu du fichier xstartup dans nano](images/08-xstartup-nano.jpg)

![Édition du fichier puis chmod +x](images/09-nano-chmod.jpg)

![Vérification du contenu du fichier avec cat](images/10-cat-xstartup.jpg)

### 3.7 Relance du serveur VNC

Après la relance, la session s'arrêtait en moins de trois secondes, avec le message « Session startup via '/root/.vnc/xstartup' cleanly exited too early ». Le log signalait aussi que le fichier ~/.Xresources était introuvable : il a été créé avec touch, mais cet avertissement de xrdb ne suffit pas à lui seul à faire échouer la session.

La vraie cause se trouvait dans la dernière ligne du xstartup. Avec `startxfce4 &`, le script lance XFCE en arrière-plan puis se termine aussitôt, et TigerVNC en déduit que la session est finie. En remplaçant cette ligne par `exec startxfce4`, le script reste actif tant que le bureau tourne. Le fichier corrigé est le suivant :

```bash
#!/bin/bash
xrdb $HOME/.Xresources
exec startxfce4
```

La session a ensuite été relancée. L'affichage :1 étant déjà utilisé sur la machine (message « A X11 server is already running for display :1 »), c'est l'affichage :2 qui a servi. La commande `vncserver -list` confirme que la session tourne sur le port 5902, sans la mention « stale » qui apparaissait avant la correction.

```bash
touch ~/.Xresources
vncserver :2
vncserver -list
```

![Log de l'erreur, création de .Xresources, relance et liste des sessions VNC](images/11-relance-vncserver.jpg)

## 4. Partie 2 : connexion depuis la machine cliente

### 4.1 Test de connectivité

Depuis le PC Windows, la connectivité vers le port VNC est testée avec PowerShell. Le résultat `TcpTestSucceeded : True` montre que le port 5902 du serveur est joignable sur le réseau.

```powershell
Test-NetConnection 192.168.1.7 -Port 5902
```

![Test de connexion TCP vers le port 5902 du serveur](images/12-test-netconnection.jpg)

### 4.2 Préparation du serveur utilisé pour la connexion

Pour la connexion et le tunnel SSH, mon binôme a travaillé sur sa propre machine virtuelle Ubuntu 24.04 (hôte Stephane, 192.168.1.60). Son fichier xstartup est minimal : un fond gris et une simple fenêtre xterm à la place de XFCE, ce qui suffit pour vérifier la prise de contrôle à distance et demande beaucoup moins de mémoire.

```bash
printf '#!/bin/bash\nxsetroot -solid grey\nexec xterm -geometry 100x30+50+50\n' > ~/.vnc/xstartup
chmod +x ~/.vnc/xstartup
rm -f /tmp/.X2-lock /tmp/.X11-unix/X2
vncserver -localhost no :2
vncserver -list
```

Les anciens verrous de l'affichage :2 sont d'abord supprimés. L'option `-localhost no` autorise ensuite les connexions venant du réseau, ce qui est nécessaire pour se connecter directement depuis le PC. La session tourne sur l'affichage :2, donc sur le port 5902 (PID 21844).

![Création du xstartup, lancement de vncserver -localhost no :2 et liste des sessions](images/13-serveur-xstartup-localhost-no.jpeg)

### 4.3 Connexion avec TigerVNC Viewer

Sur le PC Windows, TigerVNC Viewer est lancé avec l'adresse IP du serveur (192.168.1.60) et le numéro d'affichage :2, soit le port 5902. Le client affiche en rouge « Cette connexion n'est pas sécurisée » : avec l'authentification par mot de passe VNC utilisée ici, les échanges ne sont pas chiffrés. Le mot de passe défini à la création du serveur est saisi, puis validé.

![Fenêtre d'authentification VNC avec le mot de passe saisi](images/14-authentification-vnc.jpeg)

### 4.4 Test de la connexion

Une fois connecté, le bureau du serveur s'affiche dans une fenêtre intitulée « Stephane:2 (vboxuser) ». On y voit le fond gris et la fenêtre xterm ouverte par le script xstartup.

![Bureau distant affiché dans TigerVNC Viewer](images/15-bureau-distant.jpeg)

Pour tester les interactions, la commande `ip a` est tapée dans le terminal distant. L'interface enp0s3 affiche l'adresse 192.168.1.60, celle du serveur : c'est bien la machine virtuelle qui est contrôlée depuis Windows.

```bash
ip a
```

![Résultat de la commande ip a exécutée à distance](images/16-ip-a-distant.jpeg)

## 5. Partie 3 : sécurisation avec un tunnel SSH

### 5.1 Création du tunnel

Pour chiffrer le trafic VNC, un tunnel SSH est ouvert depuis PowerShell sur le PC Windows. L'option `-L` relie le port local 5902 du PC au port 5902 du serveur, à travers la connexion SSH.

```powershell
ssh -L 5902:localhost:5902 vboxuser@192.168.1.60
```

Le premier mot de passe saisi est refusé (« Permission denied, please try again »), le second est accepté et la bannière d'Ubuntu 24.04.3 LTS s'affiche. Cette fenêtre doit rester ouverte tant que le tunnel sert. TigerVNC Viewer est ensuite lancé avec l'adresse `localhost:5902`.

![Ouverture du tunnel SSH et saisie de localhost:5902 dans TigerVNC Viewer](images/17-tunnel-ssh.jpeg)

### 5.2 Connexion à travers le tunnel

Le client ne s'adresse plus à l'IP du serveur mais à son propre port local 5902, que SSH transporte jusqu'à la VM. Le même bureau distant apparaît, avec l'adresse 192.168.1.60 affichée par `ip a`. Comme dans le TP, TigerVNC peut continuer à signaler une connexion non sécurisée : il ne voit que le lien local vers localhost et ne sait pas que SSH chiffre le trafic entre les deux machines.

![Bureau distant affiché à travers le tunnel SSH](images/18-bureau-via-tunnel.jpeg)

### 5.3 Vérification dans les journaux SSH

Sur le serveur, les journaux du service SSH sont consultés avec journalctl, qui remplace ici le fichier /var/log/auth.log cité dans le TP.

```bash
sudo journalctl -u ssh -n 15 --no-pager
```

On y lit que sshd écoute sur le port 22 et que plusieurs lignes « Accepted password for vboxuser from 192.168.1.14 » ont été enregistrées, la dernière le 4 décembre à 00:30. 192.168.1.14 est l'adresse du PC client : les sessions SSH viennent bien de lui, ce qui confirme que la connexion passe par SSH.

![Journaux du service SSH sur le serveur](images/19-journaux-ssh.jpeg)

**Remarque.** Le serveur ayant été lancé avec `-localhost no`, le port 5902 reste aussi joignable directement depuis le réseau, sans passer par le tunnel. Pour n'autoriser que l'accès par SSH, il faut le relancer avec `-localhost yes` : seules les connexions venant de la machine elle-même, donc de l'extrémité du tunnel, sont alors acceptées.

## 6. TP noVNC

noVNC permet d'accéder au même bureau depuis un simple navigateur, sans installer de client. Il repose sur Websockify, qui fait le lien entre le navigateur et le serveur VNC. Cette partie a été réalisée sur la VM Ubuntu de mon binôme (hôte Stephane, 192.168.1.60), où la session VNC de la partie 2 tourne déjà sur le port 5902.

### 6.1 Installation de noVNC et de Websockify

Le dépôt noVNC est cloné dans /opt, puis Websockify est installé.

```bash
sudo apt install git websockify -y
cd /opt
sudo git clone https://github.com/novnc/noVNC.git
```

Le clonage récupère bien les 13955 objets du dépôt.

![Clonage du dépôt noVNC dans /opt](images/20-novnc-clonage.jpg)

Le contenu du dossier /opt/noVNC confirme que le dépôt est complet : on y trouve notamment la page vnc.html, le dossier utils et le dossier app.

```bash
cd /opt/noVNC && ls
```

![Contenu du dossier /opt/noVNC](images/21-novnc-contenu-depot.jpg)

### 6.2 Lancement du proxy noVNC

Le proxy est lancé en lui indiquant le port de la session VNC, ici 5902.

```bash
cd /opt/noVNC
./utils/novnc_proxy --vnc localhost:5902
```

La sortie donne plusieurs informations utiles. Websockify est trouvé dans /usr/bin/websockify, ce qui montre qu'il a été installé avec apt. Le proxy écoute sur le port 6080, sert les fichiers de /opt/noVNC et redirige le trafic vers localhost:5902. L'avertissement « could not find self.pem » et la mention « No SSL/TLS support » indiquent qu'aucun certificat n'est utilisé : la connexion se fait donc en HTTP, sans chiffrement.

![Lancement de novnc_proxy et paramètres du serveur WebSocket](images/22-novnc-proxy.jpg)

### 6.3 Accès depuis le navigateur

Sur le PC Windows, le navigateur est ouvert à l'adresse http://192.168.1.60:6080/vnc.html (c'est l'adresse IP du serveur, car le nom Stephane affiché par le proxy n'est pas résolu par le PC). La page noVNC s'affiche avec le bouton « Connecter ». Une bannière rouge prévient que lancer noVNC sans HTTPS n'est pas recommandé, ce qui correspond à l'absence de certificat vue plus haut.

![Page d'accueil noVNC dans le navigateur](images/23-novnc-page-connexion.jpg)

Un clic sur « Connecter » ouvre la fenêtre qui demande le mot de passe VNC, celui défini à la création du serveur.

![Saisie du mot de passe VNC dans noVNC](images/24-novnc-mot-de-passe.jpg)

Une fois le mot de passe validé, le bureau distant s'affiche dans l'onglet « Stephane:2 (vboxuser) - noVNC ». La commande `ip a` tapée dans le terminal distant affiche l'adresse 192.168.1.60 : c'est bien la machine virtuelle qui est contrôlée, cette fois sans aucun logiciel client, seulement avec le navigateur.

![Bureau distant affiché dans le navigateur avec noVNC](images/25-novnc-bureau-distant.jpg)

### 6.4 Sécurisation et stabilité

Comme le lien noVNC n'est pas chiffré, il peut être protégé de la même manière qu'en partie 3, avec un tunnel SSH vers le port 6080, puis un accès à `http://localhost:6080/vnc.html`.

```bash
ssh -L 6080:localhost:6080 vboxuser@192.168.1.60
```

Pour la stabilité, VNC et noVNC sont ici lancés à la main. Ils ne repartent donc pas tout seuls après un redémarrage de la machine : il faut relancer `vncserver` puis `novnc_proxy`, ou bien créer un service systemd pour automatiser ce démarrage.

## 7. Questions de réflexion

**Quelle est l'utilité de Websockify dans l'architecture de noVNC ?**

Un navigateur ne sait pas ouvrir une connexion TCP brute : il ne parle que HTTP et WebSocket. Un serveur VNC, lui, utilise le protocole RFB sur un port TCP (5900 + numéro d'affichage). Websockify sert de traducteur. Il reçoit les connexions WebSocket du navigateur sur le port 6080 et transmet les données au port du serveur VNC, et inversement. Avec novnc_proxy, il distribue aussi les fichiers de la page noVNC.

**Quelles sont les différences entre noVNC et les autres clients VNC standards ?**

Un client standard comme TigerVNC Viewer, RealVNC Viewer ou Remmina est un logiciel à installer, qui parle directement le protocole RFB au serveur. noVNC est un client écrit en HTML5 et JavaScript qui s'exécute dans le navigateur. Il n'a rien à installer côté poste, mais il a besoin de Websockify entre lui et le serveur, et il est limité à ce que le navigateur permet.

**Quels sont les avantages et inconvénients de noVNC par rapport à une application VNC native ?**

Côté avantages, noVNC fonctionne sur tout appareil qui a un navigateur (PC, tablette, téléphone), sans installation ni droits administrateur, et un lien suffit pour donner accès au bureau. Côté inconvénients, les performances sont un peu en retrait à cause de la couche WebSocket et de JavaScript, les fonctions avancées sont plus limitées (transfert de fichiers, presse-papiers, certains raccourcis clavier interceptés par le navigateur), et il faut installer et protéger un composant de plus sur le serveur. Sans certificat SSL/TLS, comme dans ce TP, le trafic circule en clair : il faut donc le tunnel SSH ou un accès en HTTPS.

## 8. Conclusion

Ce TP a permis d'installer un serveur VNC (TigerVNC) avec le bureau XFCE sur une machine Debian, en corrigeant le fichier xstartup qui faisait s'arrêter la session. La connexion depuis Windows avec TigerVNC Viewer a ensuite été testée, puis sécurisée avec un tunnel SSH dont les journaux du serveur confirment l'utilisation. Enfin, noVNC et Websockify ont rendu le même bureau accessible depuis un simple navigateur, sans logiciel client. Cette solution est pratique et multiplateforme, mais le lien reste en clair tant qu'il n'est pas protégé par un tunnel SSH ou par HTTPS.
