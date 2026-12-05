# TP : Configuration et Utilisation de Remote Desktop Protocol (RDP)

**Établissement :** DGI-ESP, L3 GLSI, année 2026-2027
**Module :** Services Réseaux Avancés
**Enseignant :** Dr. GUEYE

**Binôme :**
- Stephane Jean Felix Feliho
- Pape Babacar Diouf

---

## 1. Objectif

Configurer et utiliser RDP pour accéder à un ordinateur à distance, depuis un client Windows ou Linux, puis activer l'accès distant sur une machine virtuelle VirtualBox.

## 2. Environnement de travail

| Rôle | Machine | Système | Adresse IP |
|---|---|---|---|
| Serveur RDP | PC physique `DESKTOP-G43OQCR` | Windows 11 Pro | `192.168.1.14` |
| Client RDP | VM VirtualBox `Stephane` | Ubuntu 24.04 | `192.168.1.60` |

- La VM utilise le mode réseau **Accès par pont** (carte Wi-Fi de l'hôte), ce qui la place dans le même réseau `192.168.1.0/24` que Windows.
- Le serveur RDP exige une édition Pro, Enterprise ou Education de Windows. Windows Famille ne peut pas jouer ce rôle.

---

## 3. Partie 1 : Activer le Bureau à distance sur Windows

1. Vérification de l'édition : Windows 11 **Pro** (version 23H2), donc compatible avec le rôle de serveur RDP.

   ![Édition de Windows](captures/00-windows-edition.jpeg)
2. Activation : **Paramètres > Système > Bureau à distance**, interrupteur sur **Activé**. Le nom du PC à utiliser pour se connecter est `DESKTOP-G43OQCR`.

   ![Bureau à distance activé](captures/01-bureau-a-distance-active.jpeg)

   L'option « Exiger l'authentification au niveau du réseau » (NLA) est cochée et le port du Bureau à distance est `3389` :

   ![NLA et port 3389](captures/18-bureau-a-distance-nla-port.png)

3. Accès des utilisateurs : seuls les administrateurs peuvent se connecter par défaut. Le compte utilisé est celui de l'administrateur de la machine, auquel nous avons ajouté un mot de passe (voir section 6).

   ![Utilisateurs du Bureau à distance](captures/13-utilisateurs-bureau-a-distance.png)
4. Pare-feu : les règles du groupe « Bureau à distance » ont été activées en PowerShell (administrateur) :

   ```powershell
   Enable-NetFirewallRule -DisplayGroup "Bureau à distance"
   ```

   ![Activation des règles de pare-feu](captures/03-pare-feu-bureau-a-distance.jpeg)

5. Vérification du service et du profil réseau (le réseau Wi-Fi était en profil **Public** et a été passé en **Privé**) :

   ```powershell
   Get-Service TermService
   netstat -an | findstr 3389
   Get-NetConnectionProfile
   Set-NetConnectionProfile -NetworkCategory Private
   ```

   ![Service TermService, netstat et profil réseau](captures/02-service-port-profil-reseau.jpeg)

   > Sur cette capture, `netstat` ne renvoie encore rien : le port 3389 n'écoutait pas avant le redémarrage de Windows (voir section 6).

6. Adresse IP du serveur : `192.168.1.14` (carte Wi-Fi).

   ![ipconfig, carte Wi-Fi](captures/14-ipconfig-wifi.png)

---

## 4. Partie 2 : Connexion depuis un client (iPhone)

Nous n'avions pas de deuxième PC Windows (travail à distance, chacun sur son propre réseau). Le client est donc un **iPhone** avec l'application **Windows App** (Microsoft), connecté au **même Wi-Fi** que le serveur.

### 4.1 Configuration du client

1. Installation de **Windows App** depuis l'App Store.
2. Ajout d'un PC avec `+` puis *Add PC* :
   - **Nom du PC** : `192.168.1.14` (le nom `DESKTOP-G43OQCR` peut aussi servir)
   - **Compte** : nom d'utilisateur et mot de passe du compte Windows autorisé
3. Connexion et acceptation de l'avertissement de certificat.

### 4.2 Résultat

Après l'authentification, l'écran d'accueil de la session s'affiche, puis le bureau Windows complet, avec une application ouverte pour vérifier le contrôle à distance.

![Ouverture de session sur l'iPhone](captures/10-iphone-ecran-connexion.jpeg)

![Bureau Windows affiché sur l'iPhone](captures/11-iphone-bureau-windows.jpeg)

![Bloc-notes ouvert dans la session](captures/12-iphone-bloc-notes.jpeg)

Comme avec Remmina, l'écran physique de Windows est verrouillé pendant la session.

### 4.3 Difficultés rencontrées

- **« Connexion impossible »** lors du premier essai, avec seulement l'adresse IP renseignée. Le client mobile doit être sur le même réseau que le serveur (Wi-Fi, pas la 4G) et autorisé à accéder au réseau local.
- **« Les informations d'identification n'ont pas fonctionné »** : le nom d'utilisateur avait été mal saisi. Le nom du compte Windows contient un espace et doit être saisi exactement comme Windows le connaît (commande `whoami`). Avec le bon nom, la connexion a abouti.

---

## 5. Partie 3 : Connexion depuis un client Linux (Remmina)

### 5.1 Installation de Remmina

```bash
sudo apt update
sudo apt install remmina remmina-plugin-rdp -y
```

![Installation de Remmina](captures/04-remmina-installation.jpeg)

### 5.2 Test de connectivité

Avant de configurer Remmina, test du port 3389 depuis la VM :

```bash
ip a
nc -zv 192.168.1.14 3389
```

La VM est en `192.168.1.60` et le port 3389 de Windows répond (`succeeded`).

![ip a et test nc réussi](captures/05-test-nc-port-3389.jpeg)

### 5.3 Configuration de la connexion

Dans Remmina : **Nouvelle connexion**, protocole **RDP**, serveur `192.168.1.14`, nom d'utilisateur et mot de passe du compte Windows. Les champs *Domaine* et *Dossier partagé* sont laissés vides.

Au premier accès, Remmina présente le certificat du serveur (`CN = DESKTOP-G43OQCR`), que nous acceptons :

![Certificat du serveur](captures/06-remmina-certificat.jpeg)

La connexion est ensuite enregistrée dans la liste de Remmina :

![Connexion enregistrée](captures/07-remmina-connexion-enregistree.jpeg)

### 5.4 Résultat

Un double-clic sur la connexion ouvre le bureau Windows dans la fenêtre Remmina. Pendant la session, l'écran physique de Windows est verrouillé : Windows 11 Pro n'autorise qu'une session interactive à la fois.

Capture prise depuis Ubuntu : Remmina est connecté à `192.168.1.14` (RDP) et le Bloc-notes de Windows s'exécute dans la session.

![Session Windows dans Remmina](captures/15-remmina-bloc-notes-windows.png)

---

## 6. Problèmes rencontrés et solutions

| Problème | Cause | Solution |
|---|---|---|
| `nc` : « Connection failed » vers le port 3389 | Le service `TermService` était lancé mais le port 3389 n'écoutait pas (`netstat` vide, `Test-NetConnection` en local négatif). `SessionEnv` et `UmRdpService` étaient arrêtés et `Restart-Service TermService` échouait. | **Redémarrage complet de Windows.** Ensuite `netstat` affiche `LISTENING` sur le TCP et l'UDP 3389. |
| Profil réseau Wi-Fi en **Public** | Le pare-feu Windows est plus restrictif sur les réseaux publics. | `Set-NetConnectionProfile -NetworkCategory Private` |
| Impossible de s'authentifier avec le compte local | Windows refuse par défaut le RDP pour un compte **sans mot de passe**. | Ajout d'un mot de passe au compte (Paramètres > Comptes > Options de connexion). Plus sûr que d'autoriser les mots de passe vides. |
| Conflit potentiel de port | Windows utilise déjà le 3389. | Le serveur d'affichage distant de VirtualBox a été placé sur le port **3390** (Partie 4). |
| Écran noir ou gris au démarrage de la VM | Démarrage lent après une mise en veille. | Patienter, ou augmenter la mémoire vidéo de la VM. |

---

## 7. Partie 4 : RDP avec VirtualBox (accès à une machine virtuelle)

VirtualBox embarque son propre serveur RDP, qui donne accès à l'écran de la VM sans passer par le RDP de Windows.

### 7.1 Configuration

VM éteinte : **Configuration > Affichage > Affichage distant**
- **Activer le serveur** : coché
- **Port du serveur** : `3390` (le 3389 est déjà utilisé par Windows)
- **Méthode d'authentification** : *Aucune* (équivalent de `Null`, comme dans le sujet)
- **Délai d'authentification** : 5000 (valeur par défaut)
- **Méthode de sécurité** : TLS

![Affichage distant de VirtualBox](captures/16-vbox-affichage-distant.png)

Au démarrage de la VM, le pare-feu Windows demande l'autorisation pour « VirtualBox Virtual Machine » : nous avons cliqué sur **Autoriser**.

### 7.2 Connexion depuis Windows

Sur le PC Windows, `mstsc` avec l'adresse de la **machine physique** et le port choisi :

```
192.168.1.14:3390
```

![mstsc avec l'adresse et le port](captures/17-mstsc-adresse.png)

### 7.3 Résultat

Le bureau de la VM s'affiche dans la fenêtre de connexion Bureau à distance (barre bleue `192.168.1.14`). L'écran de verrouillage d'Ubuntu apparaît d'abord :

![Écran de verrouillage Ubuntu](captures/09-vbox-ecran-verrouille-ubuntu.jpeg)

Après déverrouillage, un terminal ouvert dans la session confirme que nous contrôlons bien la VM `Stephane` (`ip a` renvoie `192.168.1.60` sur `enp0s3`) :

![Bureau Ubuntu et ip a via RDP](captures/08-vbox-bureau-ubuntu-ip-a.jpeg)

---

## 8. Points de sécurité

- Ne **jamais** exposer le port 3389 directement sur Internet. Passer par un **VPN** (par exemple Tailscale ou WireGuard) ou par une passerelle Bureau à distance.
- Utiliser des **mots de passe forts** et garder l'authentification au niveau du réseau (**NLA**) activée (elle l'est sur notre PC).
- Limiter la liste des utilisateurs autorisés et laisser le pare-feu actif, avec le profil réseau **Privé** pour les accès locaux.
- L'authentification *Aucune* du serveur VirtualBox permet à toute machine joignant le port 3390 de se connecter à la VM : acceptable en laboratoire, à proscrire ailleurs. Les modes *Externe* (comptes de l'hôte) ou *Invité* (comptes de la VM) sont préférables.
- Un compte sans mot de passe ne doit pas être ouvert au RDP.

## 9. Conclusion

Le serveur RDP de Windows 11 Pro a été activé et testé depuis un client Linux (Remmina) et depuis un iPhone (Windows App), puis l'accès distant de VirtualBox a été configuré et testé depuis `mstsc`. La Partie 2 a été réalisée avec un client mobile, faute de deuxième PC Windows. Le principal obstacle technique a été le port 3389 qui n'écoutait pas malgré un service démarré, résolu par un redémarrage complet de Windows.

---

## Contenu du dépôt

```
TP-RDP/
├── README.md
└── captures/
    ├── 00-windows-edition.jpeg
    ├── 01-bureau-a-distance-active.jpeg
    ├── 02-service-port-profil-reseau.jpeg
    ├── 03-pare-feu-bureau-a-distance.jpeg
    ├── 04-remmina-installation.jpeg
    ├── 05-test-nc-port-3389.jpeg
    ├── 06-remmina-certificat.jpeg
    ├── 07-remmina-connexion-enregistree.jpeg
    ├── 08-vbox-bureau-ubuntu-ip-a.jpeg
    ├── 09-vbox-ecran-verrouille-ubuntu.jpeg
    ├── 10-iphone-ecran-connexion.jpeg
    ├── 11-iphone-bureau-windows.jpeg
    ├── 12-iphone-bloc-notes.jpeg
    ├── 13-utilisateurs-bureau-a-distance.png
    ├── 14-ipconfig-wifi.png
    ├── 15-remmina-bloc-notes-windows.png
    ├── 16-vbox-affichage-distant.png
    ├── 17-mstsc-adresse.png
    └── 18-bureau-a-distance-nla-port.png
```
