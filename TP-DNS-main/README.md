# TP DNS avec BIND9

**Université Cheikh Anta Diop de Dakar, École Supérieure Polytechnique**  
Licence 3 GLSI, cours Services Réseaux Avancés  

**Réalisé par :** Pape Babacar Diouf et Stephane Jean Felix Feliho  
**Groupe :** 3 (domaine groupe3.lab)

---

## 1. Objectif

Ce TP consiste à monter une infrastructure DNS complète pour le domaine `groupe3.lab` sur le réseau 192.168.3.0/24. Il fallait :

- mettre en place un résolveur avec cache
- créer une zone directe et une zone inverse
- ajouter un serveur secondaire
- intégrer le DNS au serveur DHCP Kea
- sécuriser le service

## 2. Environnement

| Machine | Adresse | Rôle | Réalisation chez nous |
|---|---|---|---|
| ns1 | 192.168.3.10 | DNS primaire et cache récursif | BIND9 sur Ubuntu 24.04 (WSL2) |
| ns2 | 192.168.3.11 | DNS secondaire | Seconde instance de named, même machine |
| dhcp | 192.168.3.5 (nom DNS) | Serveur DHCP Kea | Kea sur la machine de ns1, interface ZeroTier |
| srv-web | 192.168.3.20 | SSH et noVNC | Même machine, adresse .20 |
| client1 | DHCP | Poste client | VM Ubuntu (VirtualBox) et poste Windows |

Comme nous travaillons à distance, les machines ne partagent pas de réseau local. Nous avons donc utilisé ZeroTier pour créer un réseau privé nommé groupe3-lab, en 192.168.3.0/24, qui joue le rôle de LAN virtuel. Les serveurs ns1, ns2, srv-web et Kea tournent sur une même machine Ubuntu sous WSL2, les adresses .10 et .20 étant portées par son interface ZeroTier. Les clients sont une VM Ubuntu sous VirtualBox et le poste Windows.

Un détail sur le DHCP : l’enregistrement dhcp pointe bien vers 192.168.3.5, comme le demande la consigne, mais dans notre montage Kea écoute directement sur l’interface ZeroTier de la machine de ns1. C’est donc l’adresse 192.168.3.10 qui répond aux clients.

## 3. Préparation de l’environnement

### Ubuntu 24.04 sous WSL

Nous avons installé une distribution Ubuntu 24.04 dans WSL2 depuis PowerShell, avec l’utilisateur unchk.

```bash
wsl --install -d Ubuntu-24.04
```

### Réseau ZeroTier

Dans la distribution, nous avons installé le client ZeroTier et rejoint le réseau du groupe.

```bash
curl -s https://install.zerotier.com | sudo bash
```

```bash
sudo zerotier-cli join a581878f7dfdcaa6
```

Le client était déjà installé, la commande a simplement répondu 200 join OK. Sur ZeroTier Central, nous avons ensuite attribué à la machine les adresses 192.168.3.10 et 192.168.3.20 à la main, l’attribution automatique étant désactivée. L’interface virtuelle créée s’appelle ztfl6huro3 ; c’est elle que nous retrouverons dans les configurations de Kea et dans les tests.

![zt_ips](images/zt_ips.jpg)

### Installation de BIND9

```bash
sudo apt update && sudo apt install -y bind9 bind9-utils dnsutils
```

```bash
sudo systemctl status named --no-pager
```

Le service named démarre tout seul et reste actif. Les messages « network unreachable » du journal concernent des serveurs racine joints en IPv6, que la machine ne peut pas atteindre ; ils n’empêchent pas le service de fonctionner.

![named_status](images/named_status.jpg)

## 4. Cache récursif

Pour la première étape, nous avons remplacé le contenu de /etc/bind/named.conf.options. L’ACL lan limite les requêtes et la récursion aux adresses autorisées, les requêtes inconnues sont transmises à 8.8.8.8 et 1.1.1.1 (avec forward only), et la validation DNSSEC est laissée en automatique. Au départ, l’ACL ne contenait que la boucle locale, le temps de tester le cache.

```conf
acl "lan" { 127.0.0.1; };
 
options {
    directory "/var/cache/bind";
    listen-on { 127.0.0.1; };
    listen-on-v6 { none; };
    allow-query { lan; };
    recursion yes;
    allow-recursion { lan; };
    forwarders { 8.8.8.8; 1.1.1.1; };
    forward only;
    dnssec-validation auto;
};
```

Après vérification de la syntaxe, nous avons redémarré le service.

```bash
sudo named-checkconf
```

```bash
sudo systemctl restart named
```

Pour mesurer l’effet du cache, nous avons lancé deux fois la même requête vers un nom extérieur au TP.

```bash
dig @127.0.0.1 www.ucad.sn
```

```bash
dig @127.0.0.1 www.ucad.sn
```

La première réponse a pris 254 ms, puisque le serveur a dû interroger les redirecteurs. La seconde est revenue en 0 ms, servie directement depuis le cache. On voit d’ailleurs le TTL de l’enregistrement passer de 19137 à 19126 secondes entre les deux requêtes, preuve que la même réponse est bien conservée.

![cache1](images/cache1.jpg)

![cache2](images/cache2.jpg)

Nous avons aussi vérifié que l’ACL fait son travail, en forçant l’adresse source de la requête à celle de l’interface eth0 de la machine, qui n’est pas dans l’ACL.

```bash
dig @127.0.0.1 -b 172.19.89.53 www.ucad.sn
```

Le serveur répond REFUSED avec le code d’erreur étendu « Prohibited » : la récursion est bien réservée au réseau autorisé. Par la suite, pour que les clients du TP puissent interroger ns1, nous avons ajouté 192.168.3.0/24 à l’ACL et fait écouter named sur 192.168.3.10.

![refused](images/refused.jpg)

## 5. Zone directe

La zone groupe3.lab est déclarée comme primaire dans /etc/bind/named.conf.local, et son contenu est placé dans /etc/bind/zones/db.groupe3.lab.

```bash
sudo mkdir -p /etc/bind/zones
```

```conf
 
zone "groupe3.lab" {
    type primary;
    file "/etc/bind/zones/db.groupe3.lab";
};
```

Le fichier de zone contient l’enregistrement SOA, les deux serveurs de noms, le MX et le TXT, les adresses des machines fixes et les deux alias demandés. Le numéro de série suit le format date + numéro (ici 2026121601). Le poste client1 n’apparaît pas dans la zone : il reçoit une adresse dynamique par DHCP, il n’y a donc pas d’adresse fixe à publier.

```dns
$TTL 86400
@   IN  SOA ns1.groupe3.lab. admin.groupe3.lab. (
        2026121601  ; Serial (AAAAMMJJnn)
        3600        ; Refresh
        900         ; Retry
        604800      ; Expire
        86400 )     ; Negative cache TTL
 
; Serveurs de noms
@       IN  NS      ns1.groupe3.lab.
@       IN  NS      ns2.groupe3.lab.
 
; Serveur de messagerie
@       IN  MX 10   srv-web.groupe3.lab.
 
; Texte libre
@       IN  TXT     "TP DNS groupe3"
 
; Machines fixes
ns1     IN  A       192.168.3.10
ns2     IN  A       192.168.3.11
dhcp    IN  A       192.168.3.5
srv-web IN  A       192.168.3.20
 
; Alias vers srv-web
ssh     IN  CNAME   srv-web
novnc   IN  CNAME   srv-web
```

Avant de recharger quoi que ce soit, nous avons validé le fichier puis l’ensemble de la configuration.

```bash
sudo named-checkzone groupe3.lab /etc/bind/zones/db.groupe3.lab
```

```bash
sudo named-checkconf -z
```

```bash
sudo systemctl restart named
```

Les tests avec dig confirment le bon fonctionnement. Le drapeau aa dans les réponses indique que le serveur répond en tant que faisant autorité sur la zone, et les alias ssh et novnc sont suivis jusqu’à l’adresse de srv-web.

```bash
dig @127.0.0.1 srv-web.groupe3.lab
```

```bash
dig @127.0.0.1 ssh.groupe3.lab
```

```bash
dig @127.0.0.1 groupe3.lab MX
```

```bash
dig @127.0.0.1 groupe3.lab TXT +short
```

```bash
dig @127.0.0.1 groupe3.lab NS +short
```

![dig_a_cname](images/dig_a_cname.jpg)

![dig_mx_txt](images/dig_mx_txt.jpg)

Dernier point de cette étape, se connecter par nom. Depuis la VM cliente, une connexion SSH vers ssh.groupe3.lab aboutit bien sur la machine de srv-web (le nom d’hôte renvoyé est celui du poste WSL).

```bash
ssh unchk@ssh.groupe3.lab
```

![ssh](images/ssh.jpg)

Pour noVNC, l’adresse http://novnc.groupe3.lab:6080/vnc.html ouvre le bureau distant dans le navigateur. Une résolution avec nslookup depuis Windows montre également que novnc.groupe3.lab est un alias de srv-web, et que le serveur interrogé se présente sous le nom ns1.groupe3.lab, ce qui valide au passage la zone inverse.

![novnc](images/novnc.jpg)

![nslookup](images/nslookup.jpg)

## 6. Zone inverse

La zone inverse du réseau s’appelle 3.168.192.in-addr.arpa. Nous l’avons déclarée à la suite de la première dans named.conf.local, puis créé son fichier avec un PTR pour chaque machine fixe.

```conf
zone "3.168.192.in-addr.arpa" {
    type primary;
    file "/etc/bind/zones/db.192.168.3";
};
$TTL 86400
@   IN  SOA ns1.groupe3.lab. admin.groupe3.lab. (
        2026121601 ; Serial
        3600 ; Refresh
        900 ; Retry
        604800 ; Expire
        86400 ) ; Negative cache TTL
 
@   IN  NS  ns1.groupe3.lab.
@   IN  NS  ns2.groupe3.lab.
 
10  IN  PTR ns1.groupe3.lab.
11  IN  PTR ns2.groupe3.lab.
5   IN  PTR dhcp.groupe3.lab.
20  IN  PTR srv-web.groupe3.lab.
sudo named-checkzone 3.168.192.in-addr.arpa /etc/bind/zones/db.192.168.3
sudo named-checkconf -z
sudo systemctl restart named
```

Pour les tests, nous avons interrogé l’adresse de srv-web, puis bouclé sur les trois autres adresses fixes.

```bash
dig @127.0.0.1 -x 192.168.3.20
```

```bash
for ip in 10 11 5; do dig @127.0.0.1 -x 192.168.3.$ip +short; done
```

Les quatre résolutions inverses renvoient les bons noms : srv-web, ns1, ns2 et dhcp.

![rev_dig](images/rev_dig.jpg)

## 7. Intégration avec Kea

### Serveur DHCP

Kea s’installe depuis les dépôts Ubuntu (version 2.4.1). Sa configuration déclare le sous-réseau du TP, un pool allant de 192.168.3.100 à 192.168.3.150, et surtout les options qui nous intéressent ici : les deux serveurs DNS, le nom de domaine et le domaine de recherche. L’écoute est limitée à l’interface ZeroTier.

```bash
sudo apt install -y kea-dhcp4-server
```

```conf
{
"Dhcp4": {
  "interfaces-config": { "interfaces": [ "ztfl6huro3" ] },
  "lease-database": { "type": "memfile", "lfc-interval": 3600 },
  "valid-lifetime": 3600,
  "option-data": [
    { "name": "domain-name-servers", "data": "192.168.3.10, 192.168.3.11" },
    { "name": "domain-name", "data": "groupe3.lab" },
    { "name": "domain-search", "data": "groupe3.lab" }
  ],
  "subnet4": [
    {
      "id": 1,
      "subnet": "192.168.3.0/24",
      "pools": [ { "pool": "192.168.3.100 - 192.168.3.150" } ]
    }
  ]
}
}
```

La configuration est validée avant le redémarrage. Les deux avertissements affichés au lancement concernent le multithreading de Kea et n’ont pas d’incidence ici.

```bash
sudo kea-dhcp4 -t /etc/kea/kea-dhcp4.conf
```

```bash
sudo service kea-dhcp4-server restart
```

```bash
sudo service kea-dhcp4-server status
```

![kea_test](images/kea_test.jpg)

### Vérification sur le client Linux

Sur la VM cliente, nous avons installé le client DHCP d’ISC et demandé un bail sur l’interface ZeroTier.

```bash
sudo apt install -y isc-dhcp-client
```

```bash
sudo dhclient -v ztfl6huro3
```

```bash
ip -br a
```

Le DHCPDISCOVER a dû être renvoyé six fois avant que l’offre n’arrive, ce qui s’explique par la latence d’un réseau ZeroTier qui vient de s’établir. L’échange DORA se termine ensuite normalement : offre de 192.168.3.118 par 192.168.3.10, requête, puis acquittement. L’interface porte bien cette adresse en /24.

![dhclient](images/dhclient.jpg)

Pour que le système utilise les paramètres reçus, nous avons renseigné les serveurs DNS et le domaine sur l’interface avec systemd-resolved, puis contrôlé le résultat.

```bash
sudo resolvectl dns ztfl6huro3 192.168.3.10 192.168.3.11
```

```bash
sudo resolvectl domain ztfl6huro3 groupe3.lab
```

```bash
resolvectl status ztfl6huro3
```

![resolvectl](images/resolvectl.jpg)

Les noms se résolvent alors correctement. Le ping par le nom complet fonctionne, avec 0 % de perte et un temps de réponse moyen d’environ 20 ms.

```bash
ping -c 4 srv-web.groupe3.lab
```

Le ping par le nom court srv-web a en revanche échoué lors de nos essais, avec le message « Temporary failure in name resolution », alors que le nom complet passe sans problème. Le fichier /etc/resolv.conf de la VM indique search home groupe3.lab : le premier suffixe, home, vient du réseau local de la VM et part vraisemblablement vers un autre résolveur, ce qui perturbe la recherche avant que groupe3.lab ne soit essayé. C’est la piste que nous avons retenue ; en attendant, le nom complet reste la façon fiable de joindre la machine.

![ping](images/ping.jpg)

### Vérification sur le poste Windows

Sur le poste Windows, l’adaptateur ZeroTier était d’abord resté sur une adresse APIPA (169.254.62.222) et la liste des serveurs DNS était vide : le DHCP n’était pas activé sur la carte, et ipconfig /renew répondait que la carte n’était pas configurée pour le DHCP.

```bash
Get-NetIPAddress -InterfaceAlias "*ZeroTier*" -AddressFamily IPv4
```

```bash
Set-NetIPInterface -InterfaceAlias "ZeroTier One [a581878f7dfdcaa6]" -Dhcp Enabled
```

```bash
ipconfig /renew "ZeroTier One [a581878f7dfdcaa6]"
```

![win_apipa](images/win_apipa.jpg)

Une fois le DHCP actif sur la carte, la machine a obtenu 192.168.3.122/24 avec une durée de bail d’environ une heure, ce qui correspond au valid-lifetime de 3600 secondes de Kea.

![win_lease](images/win_lease.jpg)

```bash
Get-DnsClientServerAddress -InterfaceIndex 62 -AddressFamily IPv4
```

Les serveurs DNS reçus sont bien 192.168.3.10 et 192.168.3.11.

![win_dns](images/win_dns.jpg)

## 8. Serveur secondaire ns2

ns2 partage la machine de ns1. Pour les faire cohabiter, nous avons lancé une seconde instance de named avec son propre fichier de configuration, ses propres fichiers PID et clé de session, et une écoute limitée à 192.168.3.11. Les deux zones y sont déclarées en secondary, avec ns1 comme serveur primaire.

```bash
sudo mkdir -p /etc/bind-ns2 /var/cache/bind-ns2
```

```bash
sudo chown bind:bind /var/cache/bind-ns2
```

```conf
options {
    directory "/var/cache/bind-ns2";
    pid-file "/run/named-ns2.pid";
    session-keyfile "/run/named-ns2.key";
    listen-on { 192.168.3.11; };
    listen-on-v6 { none; };
    transfer-source 192.168.3.11;
    allow-query { 127.0.0.1; 192.168.3.0/24; };
    recursion no;
};
controls { };
zone "groupe3.lab" {
    type secondary;
    primaries { 192.168.3.10; };
    file "db.groupe3.lab";
};
zone "3.168.192.in-addr.arpa" {
    type secondary;
    primaries { 192.168.3.10; };
    file "db.192.168.3";
};
sudo named-checkconf /etc/bind-ns2/named.conf
sudo named -c /etc/bind-ns2/named.conf -u bind
dig @192.168.3.11 srv-web.groupe3.lab +short
dig @192.168.3.11 -x 192.168.3.20 +short
```

Le choix de transfer-source n’est pas anodin : il force ns2 à se présenter avec l’adresse 192.168.3.11, ce qui permet à ns1 de l’identifier lors des transferts. Les deux requêtes de test reçoivent leur réponse depuis ns2, ce qui prouve que la zone a bien été récupérée.

Côté ns1, les deux zones reçoivent allow-transfer et also-notify pour 192.168.3.11, de sorte que ns2 soit prévenu à chaque modification et seul autorisé à copier la zone.

```conf
zone "groupe3.lab" {
    type primary;
    file "/etc/bind/zones/db.groupe3.lab";
    notify yes;
    allow-transfer { 192.168.3.11; };
    also-notify { 192.168.3.11; };
};
 
zone "3.168.192.in-addr.arpa" {
    type primary;
    file "/etc/bind/zones/db.192.168.3";
    notify yes;
    allow-transfer { 192.168.3.11; };
    also-notify { 192.168.3.11; };
};
sudo named-checkconf && sudo rndc reload
```

## 9. Propagation, transfert de zone et panne de ns1

### Modification de la zone

Pour vérifier la propagation, nous avons ajouté un enregistrement test dans la zone et incrémenté le numéro de série de 2026121601 à 2026121602, étape sans laquelle ns2 ne remarquerait rien.

```bash
echo 'test    IN  A       192.168.3.99' | sudo tee -a /etc/bind/zones/db.groupe3.lab
```

```bash
sudo sed -i 's/2026121601/2026121602/' /etc/bind/zones/db.groupe3.lab
```

```bash
sudo named-checkzone groupe3.lab /etc/bind/zones/db.groupe3.lab
```

```bash
sudo rndc reload groupe3.lab
```

```bash
dig @192.168.3.10 groupe3.lab SOA +short
```

```bash
dig @192.168.3.11 groupe3.lab SOA +short
```

```bash
dig @192.168.3.11 test.groupe3.lab +short
```

Les deux serveurs annoncent le même numéro de série, 2026121602, et ns2 répond 192.168.3.99 pour test.groupe3.lab : la modification s’est propagée grâce au NOTIFY, quelques secondes après le rechargement.

![serial](images/serial.jpg)

### Transfert de zone (AXFR)

Nous avons ensuite tenté un transfert complet de la zone depuis le client.

```bash
dig @192.168.3.10 groupe3.lab AXFR
```

Le résultat est « Transfer failed » : ns1 refuse, car l’adresse du client n’est pas dans la liste allow-transfer.

![axfr_client](images/axfr_client.jpg)

À l’inverse, la même demande émise avec l’adresse source de ns2 est acceptée et renvoie les 13 enregistrements de la zone, du SOA initial au SOA final.

```bash
dig @192.168.3.10 groupe3.lab AXFR -b 192.168.3.11
```

![axfr_ns2](images/axfr_ns2.jpg)

### Arrêt de ns1

Enfin, nous avons arrêté le service de ns1 et interrogé les deux serveurs.

```bash
sudo service named stop
```

```bash
dig @192.168.3.10 srv-web.groupe3.lab +short +time=2 +tries=1
```

```bash
dig @192.168.3.11 srv-web.groupe3.lab +short
```

```bash
sudo service named start
```

ns1 ne répond plus (connexion refusée), mais ns2 renvoie toujours 192.168.3.20. Comme Kea distribue les deux adresses aux clients, ceux-ci basculent automatiquement sur le second serveur quand le premier tombe. Il faut tout de même garder à l’esprit que, dans notre montage, ns1 et ns2 sont sur la même machine : l’arrêt simulé ici ne protégerait pas d’une panne de la machine elle-même.

![stop_ns1](images/stop_ns1.jpg)

## 10. Sécurisation

### Transfert protégé par une clé TSIG

Autoriser les transferts par adresse IP est fragile, puisqu’une adresse peut être usurpée. Nous avons donc ajouté une clé TSIG (HMAC-SHA256) nommée transfer-key, stockée dans /etc/bind/transfer.key et déclarée des deux côtés : ns1 exige la signature pour autoriser le transfert, et ns2 la présente lorsqu’il contacte son primaire.

```bash
dig @192.168.3.10 groupe3.lab AXFR
```

```bash
sudo dig @192.168.3.10 groupe3.lab AXFR -k /etc/bind/transfer.key
```

```bash
dig @192.168.3.11 groupe3.lab SOA +short
```

Sans clé, le transfert échoue. Avec la clé, il aboutit et renvoie les 13 enregistrements, plus l’enregistrement TSIG qui accompagne la réponse. Le secondaire continue de fonctionner : après un nouvel incrément du numéro de série (2026121603), ns2 le récupère en passant lui aussi par la clé, et son SOA affiche bien le nouveau numéro.

![tsig](images/tsig.jpg)

### Masquer la version de BIND

Par défaut, un serveur BIND donne sa version à qui lui pose la question en classe CHAOS, ce qui facilite le travail d’un attaquant. Nous avons ajouté l’option version "none"; dans les deux configurations, rechargé ns1 et relancé ns2.

```bash
sudo sed -i '/^options {/a\    version "none";' /etc/bind/named.conf.options
```

```bash
sudo sed -i '/^options {/a\    version "none";' /etc/bind-ns2/named.conf
```

```bash
sudo named-checkconf && sudo named-checkconf /etc/bind-ns2/named.conf
```

```bash
sudo rndc reconfig
```

```bash
sudo pkill -f "[n]amed -c /etc/bind-ns2"; sleep 2
```

```bash
sudo named -c /etc/bind-ns2/named.conf -u bind
```

```bash
dig @192.168.3.10 version.bind chaos txt +short
```

```bash
dig @192.168.3.11 version.bind chaos txt +short
```

Les deux serveurs répondent désormais « none ».

![version](images/version.jpg)

### Filtrage du port 53

Le port 53 est utilisé à la fois en UDP (requêtes classiques) et en TCP (transferts de zone et grosses réponses). Nous l’avons filtré dans les deux protocoles avec des règles nftables, chacune munie d’un compteur de paquets pour pouvoir constater ce qui est effectivement bloqué. On en voit un extrait, avec ses compteurs à zéro, sur la capture de la section suivante.

### Analyse des journaux

Pour suivre l’activité du serveur, nous avons activé la journalisation des requêtes, émis deux requêtes de test, puis filtré le journal de named.

```bash
sudo rndc querylog on
```

```bash
dig @192.168.3.10 srv-web.groupe3.lab +short
```

```bash
dig @192.168.3.10 groupe3.lab AXFR
```

```bash
sudo journalctl -u named --no-pager | grep -iE "query|denied|transfer" | tail -15
```

Le journal raconte assez fidèlement tout ce que nous avons fait. À 23:12:56, le premier transfert autorisé de ns2 vers ns1 (13 enregistrements, 361 octets). Un peu après 23:28, des refus de transfert pour les clients sans clé. À 23:29:36, un transfert signé par transfer-key qui passe (446 octets, soit 85 de plus à cause de la signature). À 23:32:16, ns2 réclame la nouvelle version de la zone : ns1 n’ayant pas l’historique nécessaire pour un transfert incrémental, il bascule sur un transfert complet, toujours signé. Enfin, à 23:35:39, la journalisation des requêtes est activée et l’on voit passer la requête sur srv-web, puis la tentative d’AXFR sans clé, refusée.

![logs](images/logs.jpg)

## 11. Problèmes rencontrés

- **Machines à distance** : elles ne partagent pas de réseau local. On a utilisé ZeroTier pour en créer un virtuel.
- **Messages « network unreachable »** : ils concernent des serveurs racine joints en IPv6 et n’empêchent pas le service de fonctionner.
- **DHCPDISCOVER renvoyé six fois** : cela s’explique par la latence d’un réseau ZeroTier qui vient de s’établir.
- **Windows en adresse APIPA** : le DHCP n’était pas activé sur la carte ZeroTier. On l’a activé avec `Set-NetIPInterface`.
- **Ping par nom court en échec** : on soupçonne le suffixe de recherche `home` de la VM. Le nom complet fonctionne.

## 12. Conclusion

Ce TP nous a permis de mettre en place l’ensemble de la chaîne : un résolveur avec cache, deux zones (directe et inverse) validées avec les outils de BIND, un secondaire synchronisé par NOTIFY, une distribution automatique des paramètres DNS par Kea, puis une première couche de sécurité avec TSIG, masquage de la version et filtrage du port 53.

Le travail à distance a demandé quelques ajustements : passer par ZeroTier pour simuler un réseau local, loger plusieurs serveurs sur une même machine grâce à deux instances de named, et activer le DHCP sur la carte Windows qui restait en adresse APIPA. Le seul point qui n’a pas abouti lors de nos tests est le ping par nom court depuis la VM, dont nous soupçonnons le suffixe de recherche home hérité du réseau local ; la résolution par nom complet fonctionne sans problème.
