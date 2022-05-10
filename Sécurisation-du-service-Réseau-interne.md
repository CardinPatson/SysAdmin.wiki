# Identification des risques

Les serveurs mails sont exposés aux risques suivants:
        
* **Attaque man in the middle** : récupération du trafic ou redirection de celui-ci vers un autre réseau en s'interposant entre deux communicants . Cette attaque permet de récupérer les données utilisateurs.
   
* **Dénis de service DoS** : surcharge du serveur DNS ou Web en envoyant plusieurs requêtes pour les rendre hors services.

* **Spoofing** : usurpation d'identité. L'attaque consite à se faire passer pour quelqu'un d'autre sur le réseau. 

Le pirate peut récupérer le numéro d'identification du dns en:

1. Sniffant le réseau
2. Prédisant le numéro (faille présente sur les OS et les serveurs DNS)

Une fois le numéro trouvé, le pirate peut répondre à la requête dns du client en falsifiant la réponse, avant l'arrivé de la réponse du serveur. Le client utilisera alors l'ip du pirate qu'il croira être celle du serveur primaire. On a donc un risque de vol de donnée et d'infection du système par malware

* **DNS cache poisonning** : empoisonnement du cache dns.

Le pirate ici utilise une vulnérabilité du serveur DNS qui est de transmettre des informations sans contrôle à celui ci.Il fait alors accepter au serveur DNS des informations incorrectes qu'il va stocker dans son cache.

Lorsque le serveur dns repond à ses clients, il le fait avec des données incorrectes et redirige alors les clients vers la machine du pirate ou des faux site web pour un eventuel **phishing**. Avec un serveur DNS pollué, un attaquant redirige les clients vers bon lui semble.


* **Injection SQL** : l'attaquant peut envoyer ou injecter des instructions SQL de manière malveillante pour accéder ou modifier les informations de la base de données.


[Source](https://www.it-connect.fr/chapitres/dns-et-securite-quels-sont-les-risques/)


# Contre-mesures contrant les risques identifiés

### 1. DNS cache poisonning (empoisonnement du cache dns)

La meilleur façon de contrer les attaque par empoisonnement du cache est:

* La Mise à jour régulière du programme
* La réduction des temps TTL (Time To Live) durée de validité d'une requête DNS mise en cache
* La suppression régulière des caches DNS des machines locales et des systèmes réseau
* La mise en place d'un DNSSEC pour signer les noms de domaine.

### 2. Attaque par deni de service (DDoS)

* Autoriser uniquement les ordinateurs locaux à accéder a votre server DNS
* Mettre en place un serveur secondaire dans le cas ou le primaire tombe
* Mettre en place des mesures de sauvegarde afin de prévenir et de réduire les effets de l'attaque
* Utilisation du protocole DNSSEC pour signer chaque requête DNS
[source](https://blog.nameshield.com/fr/2017/09/06/3-attaques-dns-plus-communes-combattre/)

### 3. DNS Spoofing (Usurpation de dns)

L'utilisation d'un chiffrement est la meilleur façon de se protéger contre le DNS Spoofing:
* Utilisation d'un chiffrement HTTPS sur votre navigateur pour protéger les connexions car l'hôte malveillant ne dispose pas d'un certificat de sécurité
* Chiffre le trafic DNS ([DNSCrypt](https://www.dnscrypt.org/) , [DNSover](https://www.ionos.fr/digitalguide/serveur/know-how/dns-over-https/) [DNS over TLS(DoT)](https://www.ionos.fr/digitalguide/serveur/securite/dns-over-tls/)) qui offre une protection contre l'attaque de l'homme du milieu

**NB** :  le serveur DNS doit également supporter la technologie de sécurité correspondante pour que le chiffrement du DNS fonctionne
* Utilisation d'un résolveur DNS public

###  4. Sécuriser le site intranet avec HTTPS

Le protocole HTTPS utilise le protocole SSL/TLS pour le cryptage et l'authentification.

### 5. Sécurisation du réseau interne

Installation d'un Firewall

## Choix des contre-mesures et justification.

1. Utilisation d'un chiffrement pour signer les connexion DNS ([DNSSEC](https://www.icann.org/resources/pages/dnssec-what-is-it-why-important-2019-03-20-fr#:~:text=Les%20DNSSEC%20renforcent%20l'authentification,par%20le%20propri%C3%A9taire%20des%20donn%C3%A9es.))

### Mise en place 
- Installer  rng-tools (Hardware Random Generator) 
```bash 
apt-get install rng-tools
```
- Editer le fichier `/etc/default/rng-tools` et ajouter ces deux lignes :
```bash 
HRNGDEVICE=/dev/urandom
RNGDOPTIONS="-W 80% -t 20"
```
- Puis on lance le service :
```
/etc/init.d/rng-tools start
```
* On peut maintenant générer les clés très rapidement, déplacez-vous avant dans le répertoire /etc/bind/keys/
* Générer la clé KSK :
```
dnssec-keygen -f KSK -a RSASHA256 -b 2048 -n ZONE m1-3.ephec-ti.be
```
* Générer la clé ZSK :
```
dnssec-keygen -a RSASHA256 -b 2048 -n ZONE hutit.fr
```
* Vérifier les permissions sur les clé privées .private `(chmod 600)` :
```
ls -la /etc/bind/keys
```
### Importation des clés dans le fichier de zone

- Assurer vous que les lignes suivantes se trouvent dans votre fichier de zone
```
$INCLUDE "/etc/bind/keys/m1-3.ephec-ti.be.zsk.key" ;
$INCLUDE "/etc/bind/keys/m1-3.ephec-ti.be.ksk.key" ;
```
- Signer votre zone : Déplacer vous dans le dossier /etc/bind/keys
```
mkdir /etc/bind/keys
cd /etc/bind/keys
dnssec-signzone -e20221020030000 -t -g -k ./m1-3.ephec-ti.be.ksk.key -o m1-3.ephec-ti.be ./db.m1-3.ephec-ti.be ./m1-3.ephec-ti.be.zsk.key
```
- Redémarrer le service bind
```
systemctl restart bind9.service
```
-Tester le dnssec
```
dig +short DNSKEY m1-3.ephec-ti.be
```
### Configurer le SSL/TLS

`ssl_protocols TLSv1.2 TLSv1.3;`

La configuration par défaut de ngnix permet d'utiliser les anciennes versions non sécurisées du protocole TLS. Pour éviter des attaques telles que BEAST, il est recommandé de modifier la configuration afin de ne prendre en charge que les versions plus récentes et sécurisées.

À éditer dans le fichier /etc/nginx/default.conf

### Désactiver les server_token nginx

`server_tokens off`

À éditer dans le fichier /etc/nginx/default.conf

### Définir les limites de la taille de la mémoire tampon

`client_body_buffer_size` : spécifie la taille du tampon d'en-tête

`client_max_body_size` : spécifie la taille de corps maximale acceptée

`large_client_header_buffers` : spécifie le nombre et la taille maximum de tampons à utiliser pour les requêtes clients volumineux

À éditer dans le fichier /etc/nginx/default.conf

### Etablir une politique de mot de passe

Authentification à deux facteurs, mots de passe complexes, date d'expiration, générateur de mot de passe...

### Mettre à jour le serveur régulièrement

Les nouvelles mises à jour contiennent souvent des correctifs pour les vulnérabilités identifiées dans les versions précédentes ainsi que des nouvelles fonctionnalités et améliorations de sécurité.

### Sécuriser le serveur contre les attaques par force brute

Un logiciel comme fail2ban analyse les logs à la recherche de tentatives répétées de connexions afin de bannir l'adresse ip de la source responsable de ces tentatives.

### Installer un pare-feu

De type WAF (Web Application Firewall), il analyse spécifiquement le trafic Web et bloque toute tentative d'exploitation de vulnérabilités. Il
fonctionne comme un antivirus et un antimalware.

### Configuration d'un Firewall:

Le firewall « iptables » a été configuré sur nos VPS selon les besoins et les services qui étaient présents sur ceux-ci.
il existe 3 types de flux :

INPUT : Filtre le flux qui contient l'ensemble des paquets entrant du réseau.

OUTPUT : Filtre le flux qui contient l'ensemble des paquets sortant du réseau.

FORWARD : Filtre le flux qui contient les paquets qui vont être retransmis à une autre entité. (par exemple un routeur)

exemple d'autorisation des connections en HTTP et HTTPS et SSH sur le serveur web, et refuser tout le reste:

`sudo iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT`

`sudo iptables -A INPUT -p tcp --dport ssh -j ACCEPT`

`sudo iptables -A INPUT -p tcp --dport 80 -j ACCEPT`

`sudo iptables -A INPUT -p tcp --dport 443 -j ACCEPT`

`sudo iptables -P INPUT DROP`

L’accès à la base de données est autorisé uniquement au serveur web et au serveur mail. 
L'accès est bloqué à l'aide du firewall iptables.


## Sources

https://info.iweb.com/blog/understanding-distributed-denial-of-service-ddos-attacks

https://info.iweb.com/blog/founders-reading-list-5-security-gaps-in-startups

https://developer.mozilla.org/fr/docs/Learn/Server-side/First_steps/Website_security

https://en.wikipedia.org/wiki/DNS_hijacking

https://en.wikipedia.org/wiki/SQL_injection

https://www.oracle.com/fr/security/defacement-attaque-site.html





