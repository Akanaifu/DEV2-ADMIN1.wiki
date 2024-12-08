# 2e situation

## Identification du problème

Afin de vérifier si les connectivités réseau fonctionnent, j'ai exécuté les pings vers internet, google et woodytoys. Les pings `1.1.1.1` et `www.google.com` ont correctement fonctionné mais pour `www.woodytoys.lab` et `mail.woodytoys.lab`, l'erreur `Name or service not known` a été affichée. Ces différents pings permettent de comprendre que l'accès internet la résolution DNS externe fonctionnent correctement mais qu'il y a une erreur pour le DNS interne.  

![image](https://github.com/user-attachments/assets/78c69871-2b60-4efd-8758-1c2e0d0213bf)


## Collecte des symptômes

**Wireshark**

Afin de comprendre d'où viendrait le problème, une capture wireshark a été effectuée entre le resolver et le switch pour vérifier l'échanger resolver-SOA.  

- `ping www.woodytoys.lab`
![image](https://github.com/user-attachments/assets/8b362cd1-b307-4d36-a0e9-b0b12e4bd43a)

- `ping mail.woodytoys.lab`
![image](https://github.com/user-attachments/assets/2ea4e314-8200-481e-8d08-87083f0ec418)

L'adresse IP _192.168.0.11_ (client) envoie plusieurs requêtes DNS pour résoudre l'adresse IP lié à `mail.woodytoys.lab`. Cependant, le serveur DNS _192.168.0.3_ renvoie des messages **_ICMP Destination Unreachable (Port unreachable)_** à _192.168.0.2_. Cela signifie que la machine _192.168.0.2_ a tenté de contacter _192.168.0.3_ sur un port qui n'est pas ouvert ou sur lequel aucun service ne répond.


**Logs  du resolver**
Grâce à la commande named -g, il est possible de directement voir de quelle type il s'agit au ping. Dans notre cas, il y a deux erreurs qui sont affichées: 
- **_Timed out resolving_** 
Cette erreur concerne `www.woodytoys.lab` `mail.woodytoys.lab`. Elle indique que le résolveur n'obtient pas de réponse du serveur SOA (_192.168.0.3_) dans le délai imparti.

![image](https://github.com/user-attachments/assets/9985f927-9132-4043-9ef6-5c9d0b75d5d0)

- **_Network unreachable_**
Sûrement à cause d'un problème de connectivité réseau IPv6, le résolveur DNS ne parvient pas à atteindre les serveurs DNS publics.

## Description du problème

Dû à une mauvaise configuration du SOA, ce dernier ne sait pas répondre aux requêtes du DNS. Deux hypothèses peuvent être émises : 
- Le résolveur ne redirige pas correctement les requêtes vers le SOA ou
- Un problème de gestion de la zone dans le SOA

![image](https://github.com/user-attachments/assets/ceec2c42-3ac9-4fd8-93f1-3b127c9b20cc)


## Proposition de solution
Afin de régler ce problème, il faut modifier les adresses IP dans le **_allow-query_** et le **_listen-on_**. Dans le **_listen-on_**, il faut ajouter l'adresse IP du SOA et dans le **_allow-query_** , changer _127.0.0.1- en localhost.

![image](https://github.com/user-attachments/assets/40214347-aa58-45d6-b4cc-696a714bd811)

En ré-exécutant tous les pings qui ont été utilisés pour trouver le problème, maintenant, tous les paquets sont transmis 

