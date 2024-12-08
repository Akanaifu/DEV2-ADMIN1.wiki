
***
# 3e situation

## Identification du problème

Afin de vérifier si les connectivités réseau fonctionnent, j'ai exécuté les pings vers internet, google et woodytoys. Les pings 1.1.1.1 et www.google.com ont correctement fonctionné mais pour www.woodytoys.lab et mail.woodytoys.lab, l'erreur Name or service not known a été affichée. Ces différents pings permettent de comprendre que l'accès internet la résolution DNS externe fonctionnent correctement mais qu'il y a une erreur pour le DNS interne.

![image](https://github.com/user-attachments/assets/ed251d62-f53a-4dbb-afdd-24164091e6fd)


## Collecte des symptômes

**Wireshark**

En effectuant une capture wireshark entre le resolver et le switch, des erreurs concernant les requêtes infructueuses ont été affichées. Il s'agit de l'erreur: **_No such name_** pour IPv4 et IPv6 car le DNS ne répond pas aux requêtes DNS des adresses IP _192.168.0.11_ et _192.168.0.2_. 

Ces erreurs proviendraient d'une mauvaise configuration des zones de woodytoys.lab ou qu'il n'est pas accessible par le serveur.

![image](https://github.com/user-attachments/assets/692a244f-d14c-4ae6-a875-14a89e6cf8a3)


**Logs  du resolver**
Dans les logs du resolver, grâce au `named -g`, il y a un soucis de ping: **_network unreachable resolving_**

![image](https://github.com/user-attachments/assets/93a35da8-3bd2-4fcd-8151-e4667b03c551)

## Description du problème

Le problème vient d'une configuration incomplète dans le fichier named.conf du resolver. En analysant le fichier, on remarque qu'il manque les zones en lien avec le domaine `woodytoys.lab`. A cause de cet oubli, les services mails et www ne sont pas acccesibles.

![image](https://github.com/user-attachments/assets/02d043be-d0bc-40a2-b012-4c5ec8d7a576)



## Proposition de solution

Pour régler ce problème, il faut configurer les zones forward et inverse lié au domaine `woodytoys.lab`

![image](https://github.com/user-attachments/assets/a9a05415-989d-4ece-b7ca-9b95133921fa)

En ré-exécutant tous les pings qui ont été utilisés pour trouver le problème, maintenant, tous les paquets sont transmis 