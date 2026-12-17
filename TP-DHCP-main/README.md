# TP DHCP avec ISC Kea

**Université Cheikh Anta Diop de Dakar, École Supérieure Polytechnique**
Licence 3 GLSI, cours Services Réseaux Avancés

**Réalisé par :** Pape Babacar Diouf et Stephane Felix Felhio
**Date :** décembre 2026

---

## 1. Objectif

Le but du TP est de monter un serveur DHCP avec Kea et de voir comment il distribue les adresses. Il fallait :

- installer `kea-dhcp4-server` avec un sous-réseau, un pool d'adresses et une réservation par adresse MAC
- tester la configuration avec `kea-dhcp4 -t` puis redémarrer le service
- observer le cycle DORA avec Wireshark depuis un poste client
- vérifier que le client dont la MAC est réservée reçoit toujours la même adresse
- passer le stockage des baux sur MySQL avec `kea-admin db-init`, puis lire les baux avec l'API REST (`lease4-get-all`)

## 2. Environnement

On a utilisé deux machines virtuelles Ubuntu sous VirtualBox, sur le même réseau privé :

- une VM **serveur** qui fait tourner Kea (interface `enp0s8`)
- une VM **client** qui demande une adresse (interface `enp0s3`)

| Paramètre | Valeur |
|---|---|
| Sous-réseau | 192.168.10.0/24 |
| Adresse du serveur | 192.168.10.2 (enp0s8) |
| Passerelle distribuée | 192.168.10.1 |
| Pool | 192.168.10.100 à 192.168.10.200 |
| Réservation | 192.168.10.50 pour la MAC 08:00:27:cb:3e:75 |
| Durée de bail | 4000 secondes |

## 3. Installation de Kea

On installe le serveur DHCP, l'outil `kea-admin` et l'agent de contrôle (qui servira pour l'API à la fin).

```bash
sudo apt install -y kea-dhcp4-server kea-admin kea-ctrl-agent
```

Vérification des paquets installés :

```bash
dpkg -l | grep kea
```

![](images/01-paquets-kea.jpg)

## 4. Adresse IP du serveur

Kea ne répond que si le serveur a une adresse dans le sous-réseau qu'il sert. On donne donc `192.168.10.2/24` à `enp0s8` avec NetworkManager (avec `ip addr add` l'adresse serait perdue au redémarrage).

```bash
sudo nmcli connection add type ethernet ifname enp0s8 con-name labdhcp ipv4.method manual ipv4.addresses 192.168.10.2/24
```

```bash
sudo nmcli connection up labdhcp
```

```bash
ip a show enp0s8
```

![](images/02-ip-serveur.jpg)

## 5. Configuration de Kea

Le fichier à modifier est `/etc/kea/kea-dhcp4.conf`. Au début on l'a ouvert avec `nano` sans `sudo` et ça donne « File is unwritable », parce que le fichier appartient à root.

```bash
sudo nano /etc/kea/kea-dhcp4.conf
```

![](images/03-nano-unwritable.jpg)

On a mis une configuration courte : l'interface d'écoute, la durée de bail, le sous-réseau avec son pool, la passerelle et la réservation. Pour l'instant les baux sont encore dans un fichier (`memfile`).

```bash
cat /etc/kea/kea-dhcp4.conf
```

![](images/04-config-memfile.jpg)

L'adresse 192.168.10.50 est en dehors du pool, comme ça Kea ne peut pas la donner à une autre machine.

## 6. Test de la configuration et redémarrage

Avant de redémarrer, on fait relire le fichier par Kea. Le test ne lance pas le service, donc une erreur de syntaxe ne coupe pas le serveur.

```bash
sudo kea-dhcp4 -t /etc/kea/kea-dhcp4.conf
```

![](images/05-test-config.jpg)

Pas d'erreur : le sous-réseau 192.168.10.0/24 est chargé et Kea écoute sur `enp0s8`. Les deux `WARN` parlent du multi-threading, ça ne gêne pas.

```bash
sudo systemctl restart kea-dhcp4-server
```

```bash
systemctl status kea-dhcp4-server
```

![](images/06-service-actif.jpg)

Le service est `active (running)`.

## 7. Le client

Sur la VM client, on crée une connexion en mode automatique (c'est l'équivalent d'un client DHCP sur `enp0s3`).

```bash
sudo nmcli connection add type ethernet ifname enp0s3 con-name dhcp-lab ipv4.method auto
```

```bash
sudo nmcli connection up dhcp-lab
```

Au premier essai, la carte du client avait la MAC `08:00:27:56:90:88`, qui n'est pas dans la réservation. Kea lui a donné la première adresse du pool, `192.168.10.100`. Donc le pool marche.

![](images/07-client-pool.jpg)

Ensuite on a mis sur la carte du client la MAC de la réservation, `08:00:27:cb:3e:75`.

```bash
ip link show enp0s3
```

![](images/08-mac-client.jpg)

## 8. Le cycle DORA avec Wireshark

On lance Wireshark sur le serveur, sur l'interface `enp0s8`.

```bash
sudo wireshark
```

![](images/09-wireshark-lance.jpg)

Avec le filtre `bootp` on ne voit que les échanges DHCP (Wireshark dit que ce filtre est remplacé par `dhcp`, mais il marche encore). On a coupé puis relancé la connexion du client pendant la capture.

![](images/10-wireshark-paquets.jpg)

On retrouve les quatre messages de la transaction `0xdc4788e9` :

| Étape | De → vers | Paquet | Rôle |
|---|---|---|---|
| Discover | 0.0.0.0 → 255.255.255.255 | n°73 | le client cherche un serveur DHCP |
| Offer | 192.168.10.2 → 192.168.10.50 | n°74 | le serveur propose 192.168.10.50 |
| Request | 0.0.0.0 → 255.255.255.255 | n°75 | le client accepte |
| ACK | 192.168.10.2 → 192.168.10.50 | n°76 | le serveur confirme, le bail commence |

**Discover** : envoyé en broadcast, du port 68 vers le port 67. On voit l'identifiant de transaction et la MAC du client.

![](images/11-discover.jpg)

**Offer** : vient du serveur (192.168.10.2, port 67) vers 192.168.10.50 (port 68).

![](images/12-offer.jpg)

**Request** : le client répond en broadcast pour accepter l'adresse.

![](images/13-request.jpg)

**ACK** : le serveur valide le bail.

![](images/14-ack.jpg)

Dans la capture il y a aussi une paire Request/ACK plus ancienne (paquets 9 et 11, transaction `0x7e5b5e6d`) sans Discover avant. Le client avait déjà 192.168.10.50 et l'a juste redemandée.

![](images/15-request-ancien.jpg)

## 9. Vérification de la réservation

Avec la bonne MAC, le client reçoit 192.168.10.50, qui n'est pas dans le pool.

```bash
ip a show enp0s3
```

![](images/16-client-ip-50.jpg)

Pour être sûrs, on déconnecte puis on reconnecte la carte. On retombe sur 192.168.10.50.

```bash
sudo nmcli device disconnect enp0s3
sudo nmcli device connect enp0s3
ip a show enp0s3
```

![](images/17-reconnexion-50.jpg)

Côté serveur, le fichier de baux de Kea le confirme. Chaque ligne est un renouvellement : même adresse, même MAC, même durée (4000 s). Seule la date d'expiration change.

```bash
cat /var/lib/kea/kea-leases4.csv
```

![](images/18-leases-csv.jpg)

## 10. Baux dans MySQL

### Création de la base

On crée une base `kea` et un utilisateur `kea`, puis `kea-admin` fabrique les tables.

```bash
sudo mysql
```

```sql
CREATE DATABASE kea;
CREATE USER 'kea'@'localhost' IDENTIFIED BY 'kea_pass';
GRANT ALL PRIVILEGES ON kea.* TO 'kea'@'localhost';
FLUSH PRIVILEGES;
```

```bash
kea-admin db-init mysql -u kea -p kea_pass -n kea
```

### Configuration

Dans `kea-dhcp4.conf`, on remplace le bloc `lease-database` de type `memfile` par un bloc de type `mysql`. On met `127.0.0.1` à la place de `localhost` pour que Kea se connecte en TCP et pas par le socket local, qui posait problème.

```bash
sudo sed -i 's/"host": "localhost"/"host": "127.0.0.1"/' /etc/kea/kea-dhcp4.conf
```

```bash
grep -A6 lease-database /etc/kea/kea-dhcp4.conf
```

```bash
mysql -h 127.0.0.1 -u kea -pkea_pass -e "USE kea; SHOW TABLES;"
```

La connexion marche et les tables sont là, dont `lease4` qui va recevoir les baux IPv4.

![](images/19-mysql-tables.jpg)

### Les baux arrivent bien en base

Après le test de syntaxe et le redémarrage, le service est actif (les messages `MYSQL_OPT_RECONNECT is deprecated` sont juste des avertissements). On relance une demande côté client, puis on regarde la table :

```bash
sudo mysql -e "USE kea; SELECT INET_NTOA(address), HEX(hwaddr) FROM lease4;"
```

![](images/20-lease4.jpg)

Le bail de 192.168.10.50 est enregistré avec la MAC `080027CB3E75`. Kea écrit donc bien dans MySQL et plus dans le fichier CSV.

## 11. API REST

### Commandes sur les baux

Pour que Kea comprenne `lease4-get-all`, il faut charger la bibliothèque `libdhcp_lease_cmds.so` et déclarer un socket de contrôle dans la configuration. Après le test et le redémarrage, la bibliothèque est bien chargée.

```bash
sudo kea-dhcp4 -t /etc/kea/kea-dhcp4.conf
```

```bash
sudo systemctl restart kea-dhcp4-server
```

![](images/21-hook-lease-cmds.jpg)

### L'agent de contrôle

L'API passe par un programme à part, `kea-ctrl-agent`. Il reçoit les requêtes HTTP et les envoie à Kea par le socket de contrôle. À l'installation, une fenêtre demande comment configurer le mot de passe de l'utilisateur de l'API.

![](images/22-ctrl-agent-mdp.jpg)

On active le service, on vérifie qu'il écoute sur le port 8000 et on lit le mot de passe de l'utilisateur `kea-api` (stocké dans `/etc/kea/kea-api-password`).

```bash
sudo systemctl enable --now kea-ctrl-agent
```

```bash
systemctl status kea-ctrl-agent --no-pager
```

```bash
ss -tlnp | grep 8000
```

```bash
sudo cat /etc/kea/kea-api-password
```

![](images/23-ctrl-agent-actif.jpg)

L'agent est actif et écoute sur `127.0.0.1:8000`.

### La requête lease4-get-all

`curl` n'était pas installé sur la machine, on l'installe avec `jq` (pour afficher le JSON proprement).

```bash
sudo apt install -y curl jq
```

![](images/24-install-curl.jpg)

```bash
curl -s -u kea-api:<mot_de_passe> -X POST -H "Content-Type: application/json" \
  -d '{ "command": "lease4-get-all", "service": [ "dhcp4" ] }' http://localhost:8000/ | jq
```

![](images/25-lease4-get-all.jpg)

`"result": 0` veut dire que la commande a réussi, et la réponse annonce un seul bail IPv4 : celui de notre client (192.168.10.50, MAC 08:00:27:cb:3e:75, hostname `client`, `"state": 0` donc actif, durée 4000 s).

## 12. Problèmes rencontrés

- **nano « File is unwritable »** : le fichier appartient à root. Il faut ouvrir avec `sudo nano`.
- **Kea ne répondait pas** tant que le serveur n'avait pas d'adresse dans le sous-réseau. On a mis 192.168.10.2/24 sur `enp0s8` avec nmcli.
- **Connexion à MySQL par `localhost`** : le socket local posait problème. On est passé à `127.0.0.1` (TCP).
- **`curl: command not found`** : il fallait l'installer (`sudo apt install -y curl jq`).
- **Le client recevait .100 au lieu de .50** : sa MAC n'était pas celle de la réservation. On a corrigé la MAC de la carte.

## 13. Conclusion

Les objectifs sont atteints : Kea distribue des adresses sur 192.168.10.0/24, le client à la MAC réservée a toujours 192.168.10.50, on a vu les quatre messages DORA dans Wireshark, les baux sont dans MySQL et l'API REST permet de les lire.

## Annexe : configuration finale

Fichier `/etc/kea/kea-dhcp4.conf` :

```json
{
  "Dhcp4": {
    "interfaces-config": { "interfaces": ["enp0s8"] },
    "control-socket": {
      "socket-type": "unix",
      "socket-name": "/run/kea/kea4-ctrl-socket"
    },
    "hooks-libraries": [
      { "library": "/usr/lib/x86_64-linux-gnu/kea/hooks/libdhcp_lease_cmds.so" }
    ],
    "lease-database": {
      "type": "mysql",
      "name": "kea",
      "user": "kea",
      "password": "kea_pass",
      "host": "127.0.0.1"
    },
    "valid-lifetime": 4000,
    "subnet4": [
      {
        "id": 1,
        "subnet": "192.168.10.0/24",
        "pools": [ { "pool": "192.168.10.100 - 192.168.10.200" } ],
        "option-data": [
          { "name": "routers", "data": "192.168.10.1" }
        ],
        "reservations": [
          { "hw-address": "08:00:27:cb:3e:75", "ip-address": "192.168.10.50" }
        ]
      }
    ]
  }
}
```
