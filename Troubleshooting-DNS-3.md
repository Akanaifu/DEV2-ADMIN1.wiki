
***
# 3e situation

## Identification du problème
Avant de tester les commandes de troubleshooting, j'active le dhcp avec `dhcpd`, et `named` pour le resolver et le soa.  
Afin de vérifier si les connectivités réseau fonctionnent, j'ai exécuté les pings vers internet, google et woodytoys. Les pings 1.1.1.1 et www.google.com ont correctement fonctionné mais pour www.woodytoys.lab et mail.woodytoys.lab, l'erreur **_Name or service not known_** a été affichée. Ces différents pings ne permettent d'identifier précisément la source du problème affectant le poste utilisé. 

![image](https://github.com/user-attachments/assets/ed251d62-f53a-4dbb-afdd-24164091e6fd)


## Collecte des symptômes

**Wireshark**

En effectuant une capture wireshark entre le resolveur et le switch, les réponses des requêtes DNS des adresses IP `192.168.0.11`(poste de direction) et `192.168.0.2` (resolver) reviennent avec l'erreur : _No such name_. Normalement, le resolver communique avec le SOA (`192.168.0.3`) sauf que dans la trace, l'adresse IP de ce dernier n'apparait pas, d'où l'erreur _No such name_. Ces erreurs concernent les requêtes IPv4 (A) et IPv6(AAAA). Les adresses IP essayent donc de résoudre les noms `mail.woodytoys.lab` et `www.woodytoys.lab` sans y arriver. Cela indique que le serveur DNS ne connaît pas les zones pour `woodytoys.lab`.

Un autre problème trouvé grâce à cette capture est la tentative résolution des enregistrements pour mail.woodytoys.lab ratée. Le serveur DNS cherche des informations en amont mais ne trouve rien. Cela indique une absence de configuration des zones.



![image](https://github.com/user-attachments/assets/23f55ab2-5536-4d35-b1f2-32edefb69439)


**Logs  du resolver**
Dans les logs du resolver, grâce au `named -g`, nous voyons l'erreur: **_network unreachable resolving_**. 

![image](https://github.com/user-attachments/assets/708c3df2-9c49-4c10-b296-ba4e67cc4040)

## Description du problème

La configuration de `named.conf` du résolveur est incomplète. La partie de zone de woodytoys.lab est manquante. 

Les zones de woodytoys n'ont pas été configurées et les services www et mail ne sont donc pas accessibles.

![image](https://github.com/user-attachments/assets/02d043be-d0bc-40a2-b012-4c5ec8d7a576)



## Proposition de solution

Pour régler ce problème, il faut configurer les zones `woodytoys.lab` et `0.168.192.in-addr.arpa` dans named.conf dans le resolveur. 

![image](https://github.com/user-attachments/assets/a9a05415-989d-4ece-b7ca-9b95133921fa)

En ré-essayant les ping qui ne fonctionnaient pas: www.woodytoys.lab et mail.woodytoys.lab, nous remarquons qu'ils ne renvoient plus d'erreurs. 