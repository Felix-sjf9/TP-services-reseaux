# TP : Mise en place du protocole SSH

**DGI-ESP / UCAD 2026-2027 : L3 GLSI : Services Réseaux Avancés**
**Enseignant :** Dr. GUEYE
**Étudiants :** Stephane Jean Felix FELIHO et Pape Babacar Diouf (bigbabs)
**Date :** 18/11/2026

---

## Objectif

Comprendre comment utiliser SSH pour sécuriser l'accès à une machine distante : installation du serveur, connexion, authentification par clés, et tunnel SSH.

## Environnement

| Élément | Machine 1 (Stephane) | Machine 2 (bigbabs) |
|---|---|---|
| Hyperviseur | VirtualBox (Windows 11) | VirtualBox (...) |
| Système | Ubuntu 24.04.3 LTS | Ubuntu 20.04.6 LTS |
| Mode réseau | Accès par pont | Accès par pont |
| Utilisateur | `vboxuser` | `bigbabs` |
| Adresse IP | `192.168.1.60` | `192.168.1.5` |

Configuration réseau de la VM de la machine 1 (accès par pont, carte Wi-Fi) :

![Configuration réseau VirtualBox](images/00-config-reseau-vbox.png)

---

# Partie A : Machine 1 (Stephane)

## 1. Installation de SSH (serveur)

```bash
sudo apt update
sudo apt install openssh-server apache2 mariadb-server
sudo systemctl enable --now ssh
sudo systemctl status ssh --no-pager
sudo ss -tlnp | grep :22
```

- `apt install openssh-server` installe le serveur SSH.
- `systemctl enable --now ssh` active le service au démarrage et le lance immédiatement.
- `ss -tlnp | grep :22` vérifie que le port 22 est en écoute.

**Résultat :** le service est `active (running)` et `sshd` écoute sur `0.0.0.0:22` et `:::22` (journal : « Server listening on 0.0.0.0 port 22 »).

![Statut du service SSH](images/01-status-ssh.png)

Le port 22 est bien en écoute (`sshd`, en IPv4 sur `0.0.0.0:22` et en IPv6 sur `[::]:22`) :

![Port 22 en écoute](images/02-port-22.png)

Adresse IP de la VM (accès par pont) : `192.168.1.60/24` sur l'interface `enp0s3`.

![Adresse IP de la VM](images/02-ip-a.png)

## 2. Connexion SSH depuis le client

```bash
ssh utilisateur@adresse_ip_du_serveur
```

À la première connexion, SSH demande de confirmer l'empreinte du serveur (`yes`), qui est ensuite enregistrée dans `~/.ssh/known_hosts`. Puis le mot de passe est demandé.

**Résultat :** la connexion à `vboxuser@localhost` réussit et ouvre une session sur le serveur (`Last login ... from 127.0.0.1`). Sur la capture ci-dessous, la clé publique étant déjà installée (voir la section 3), aucun mot de passe n'est demandé.

![Connexion SSH réussie](images/08-connexion-sans-mdp.png)

## 3. Configuration des clés SSH

### 3.1 Génération de la paire de clés

```bash
ssh-keygen -t ed25519
```

Emplacement par défaut (`~/.ssh/id_ed25519`), sans passphrase.

La paire de clés est créée (ici une clé de démonstration `id_demo`, pour ne pas écraser la clé réellement utilisée dans la suite du TP). La capture montre l'empreinte de la clé et son « randomart » :

![Génération de la clé](images/04-ssh-keygen.png)

### 3.2 Vérification des fichiers

```bash
ls -a /home/vboxuser/.ssh
cat /home/vboxuser/.ssh/id_ed25519.pub
```

- `id_ed25519` : clé **privée** (ne jamais la partager).
- `id_ed25519.pub` : clé **publique**.
- `authorized_keys` : clés autorisées à se connecter.
- `known_hosts` : empreintes des serveurs déjà contactés.

![Contenu du dossier .ssh](images/05-ls-ssh.png)

### 3.3 Copie de la clé publique

```bash
ssh-copy-id vboxuser@localhost
cat /home/vboxuser/.ssh/authorized_keys
```

`ssh-copy-id` ajoute la clé publique dans le fichier `~/.ssh/authorized_keys` de la machine cible. Le message `Number of key(s) added: 1` confirme l'ajout, et `authorized_keys` contient bien la clé `ssh-ed25519 AAAA... vboxuser@Stephane`.

![ssh-copy-id et authorized_keys](images/06-ssh-copy-id-authorized-keys.png)

Variante demandée par le TP, avec `scp` :

```bash
scp ~/.ssh/id_ed25519.pub utilisateur@IP_cible:/home/utilisateur/
```

### 3.4 Test de connexion sans mot de passe

```bash
ssh vboxuser@localhost
```

**Résultat :** la connexion s'établit directement, sans demande de mot de passe (visible aussi sur la capture du tunnel ci-dessous).

![Connexion sans mot de passe](images/08-connexion-sans-mdp.png)

## 4. Tunnel SSH

Le tunnel SSH fait transiter un autre protocole (HTTP, MySQL, FTP...) à travers la connexion SSH chiffrée.

### 4.1 Tunnel vers le serveur web (Apache)

```bash
ssh -L 1024:127.0.0.1:80 vboxuser@localhost
```

- `-L 1024:127.0.0.1:80` : le port local **1024** est redirigé, via le tunnel, vers le port **80** du serveur.
- Dans le navigateur : `http://localhost:1024`.

**Résultat :** la session s'ouvre sans mot de passe (« Last login ... from 127.0.0.1 »), le tunnel est actif.

![Tunnel dans le terminal](images/09-tunnel-terminal.png)

Le tunnel étant actif, la page par défaut d'Apache s'affiche dans le navigateur de la VM (document root `/var/www/html`, fichiers de configuration `apache2.conf` et `ports.conf`) :

![Page par défaut d'Apache](images/10-tunnel-apache.jpg)

### 4.2 Tunnel vers la base de données (MariaDB)

```bash
ssh -L 3307:127.0.0.1:3306 vboxuser@localhost
mysql -h 127.0.0.1 -P 3307 -u utilisateur -p
```

On utilise `127.0.0.1` (et non `localhost`) pour forcer le passage par le tunnel au lieu du socket local.

<!-- À AJOUTER : images/11-tunnel-mariadb.png -->

---

# Partie B : Machine 2 (bigbabs)

Cette partie reprend les mêmes étapes que la partie A, faites sur la VM de bigbabs (Ubuntu 20.04.6 LTS, utilisateur `bigbabs`, adresse `192.168.1.5`).

## 1. Installation du serveur SSH

On met d'abord à jour la liste des paquets, puis on installe `openssh-server`.

```bash
sudo apt update
sudo apt install openssh-server
```

![apt update](images/binome/01-apt-update.jpg)

![Installation d'openssh-server](images/binome/02-install-openssh-server.jpg)

On vérifie ensuite que `sshd` écoute bien sur le port 22, en IPv4 (`0.0.0.0:22`) comme en IPv6 (`[::]:22`).

```bash
sudo ss -tlnp sport = :22
```

![Port 22 en écoute](images/binome/03-port-22.jpg)

L'adresse IP de la VM est `192.168.1.5/24`, sur l'interface `enp0s3`.

![Adresse IP de la VM](images/binome/04-ip-a.jpg)

## 2. Installation d'Apache

Apache sert de service de test pour le tunnel SSH plus bas.

```bash
sudo apt install apache2
sudo systemctl status apache2
```

![Installation d'Apache](images/binome/13-install-apache.jpg)

![Fin de l'installation](images/binome/14-apache-fin-install.jpg)

Le service est bien `active (running)`.

![Statut d'Apache](images/binome/15-status-apache.jpg)

La page par défaut d'Apache s'affiche dans Firefox sur la VM, à l'adresse `127.0.0.1`.

![Page par défaut d'Apache](images/binome/17-page-apache.jpg)

## 3. Connexion SSH vers la VM bigbabs

Depuis la machine Windows, le ping vers `192.168.1.5` passe sans aucune perte.

```bash
ping 192.168.1.5
ssh bigbabs@192.168.1.5
```

![Ping depuis Windows](images/binome/05-ping-windows.jpg)

À la première connexion, SSH demande de confirmer l'empreinte du serveur (`yes`), puis le mot de passe de `bigbabs`.

![Connexion SSH depuis Windows](images/binome/06-ssh-windows.jpg)

Depuis une seconde VM cliente de bigbabs (`vboxuser@Babacar`, sur son réseau local), le ping fonctionne aussi.

```bash
ping -c 4 192.168.1.5
```

![Ping depuis la VM cliente vboxuser@Babacar](images/binome/07-ping-vm.jpg)

## 4. Configuration des clés SSH

Sur la VM cliente de bigbabs (`vboxuser@Babacar`), on génère la paire de clés, avec l'emplacement par défaut et sans passphrase.

```bash
ssh-keygen -t ed25519
```

![Génération de la clé](images/binome/08-ssh-keygen.jpg)

On copie ensuite la clé publique vers la VM de bigbabs. Le message `Number of key(s) added: 1` confirme l'ajout.

```bash
ssh-copy-id bigbabs@192.168.1.5
```

![ssh-copy-id](images/binome/09-ssh-copy-id.jpg)

La connexion se fait maintenant sans mot de passe.

```bash
ssh bigbabs@192.168.1.5
```

![Connexion sans mot de passe](images/binome/10-connexion-sans-mdp.jpg)

`hostname -I` confirme qu'on est bien sur la machine `192.168.1.5`, et `exit` ramène sur la VM cliente `vboxuser@Babacar`.

![hostname -I](images/binome/11-hostname-i.jpg)

![exit](images/binome/12-exit.jpg)

## 5. Tunnel SSH

Le tunnel est lancé depuis PowerShell sur Windows. Le premier mot de passe est refusé (erreur de saisie), le second passe, et la session s'ouvre : le tunnel est actif.

```bash
ssh -L 1024:127.0.0.1:80 bigbabs@192.168.1.5
```

![Tunnel dans le terminal](images/binome/16-tunnel-terminal.jpg)

---

# Partie C : Test entre les deux machines

Deux situations sont à distinguer, selon l'endroit où se trouvent les machines.

## C.1 Machines situées sur le même réseau local (côté bigbabs)

Les machines de bigbabs (son PC Windows `192.168.1.8`, sa VM cliente `vboxuser@Babacar` et sa VM serveur `192.168.1.5`) sont sur le même réseau domestique. Les tests y fonctionnent : ping sans perte (0 %), connexion SSH, authentification par clés, tunnel vers Apache (voir la Partie B).

## C.2 Entre la VM de Stephane et la VM de bigbabs (réseaux distincts)

Le TP a été réalisé à distance : Stephane et bigbabs sont chacun sur leur propre réseau local. Les adresses `192.168.1.x` sont des adresses **privées** propres à chaque réseau domestique, elles ne sont pas joignables d'un réseau à l'autre.

Depuis la VM de Stephane (`192.168.1.60`), le test vers la VM de bigbabs (`192.168.1.5`) a échoué :

```bash
ping -c 4 192.168.1.5
ip neigh | grep 192.168.1.5
```

Résultat : `Destination Host Unreachable`, et la table de voisinage indique `FAILED`. Ce n'est pas un problème de configuration SSH, la machine ne répond tout simplement pas à cette adresse depuis un autre réseau. Pour relier directement ces deux machines à distance, il faudrait un VPN (par exemple Tailscale), ce qui n'est pas demandé par l'énoncé.

Les commandes du TP ont donc été validées de deux façons : en `localhost` sur la VM de Stephane (Partie A), et entre les machines du réseau de bigbabs (Partie B).

![Échec du ping depuis la VM de Stephane](images/12-ping-echec.png)

Sur la capture, le ping vers `192.168.1.5` donne `Destination Host Unreachable` avec 100 % de perte, alors que le ping vers la passerelle `192.168.1.1` fonctionne (0 % de perte) : la VM de Stephane est bien connectée à son réseau, c'est la machine `192.168.1.5` qui n'existe pas sur ce réseau. La ligne `FAILED` dans `ip neigh` le confirme (la seconde ligne, `192.168.1.55`, est une autre machine du réseau de Stephane, simplement captée par le `grep`).

---

## Conclusion

SSH permet d'accéder à une machine distante de façon chiffrée. L'authentification par clés évite la saisie répétée du mot de passe et renforce la sécurité : la clé privée reste chez le client, la clé publique est déposée dans `authorized_keys` du serveur. Les tunnels SSH permettent de faire passer d'autres services (HTTP, base de données) à travers une connexion sécurisée, en n'exposant que le port 22.
