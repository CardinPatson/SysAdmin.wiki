# Etat de fonctionnement

Toutes les fonctionnalités ont été configurées [ici](https://github.com/CardinPatson/SysAdmin/wiki/Analyse-service-R%C3%A9seau-interne#el%C3%A9ments-de-configuration).  

- Dans le fichier named.conf du SOA interne : 
1. On rajoute les options de configuration suivantes : 
```
options {
        directory "/etc/bind";

        allow-recursion {
                127.0.0.1/32;
                192.168.0.0/24; //Hangar et Atelier
                192.168.1.0/24; //Commerciaux
                192.168.2.0/24; //Compta
                192.168.3.0/24; //Secrétaire
                192.168.4.0/24; //Direction
        };

        // Configure the IPs to listen on here.
        listen-on { any; };
        listen-on-v6 { none; };

        pid-file "/var/run/named/named.pid";

        allow-recursion {none;};
        recursion no;
        //dnssec-enable no;
        //dnssec-validation no;

};
```
2. On précise la zone interne : 
```
//Interne
zone "intranet.woody" IN {
            type master;
            file "/etc/bind/db.intranet.woody";
};
```
3. Et son fichier de zone dans le fichier db.intranet.woody : 
```
$ORIGIN intranet.woody.
$TTL 86400      ; 1 day
@                       IN SOA  ns.intranet.woody. marina.m1-3.ephec-ti.be. (
                                1          ; serial
                                21600      ; refresh (6 hours)
                                3600       ; retry (1 hour)
                                604800     ; expire (1 week)
                                86400      ; minimum (1 day)
                                )
;
@               IN      NS      ns.intranet.woody.

ns              IN      A       176.96.231.202
mail            IN      A       176.96.231.203
voip            IN      A       176.96.231.201
www             IN      A       176.96.231.202
```


Ne fonctionnent pas : 

- Fonctionnalité X : Accès refusés aux clients internes.  Message de log : <..... >.  Pistes suivies : <........ >