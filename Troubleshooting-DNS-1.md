# 1ère situation

## Identification du problème

Afin de vérifier si les connectivités réseau vers internet fonctionnait, j'ai exécuté la commande `ping 1.1.1.1` dans la console d'un client. Aucune erreur s'est produite mais en effectuant un ping vers google et woodytoys : `ping www.google.com` et `ping www.woodytoys.lab`, l'erreur `Temporary failure in name resolution` a été affichée. Cette erreur indique que le client n'arrive pas à résoudre les noms de domaine internes et externes. Vu que le ping vers internet n'a pas retourné d'erreur, cela veut dire qu'il y a un problème avec le DNS.  
![image](https://github.com/user-attachments/assets/93ba090c-c14e-4abe-9eb2-9a3b6cdebc8e)

## Collecte des symptômes

**Wireshark**

- Afin de vérifier si le resolver recevait bien les requêtes envoyées par le client, une capture entre ce dernier et le switch a été effectuée.

- Dans le screenshot ci-dessous, représentant la capture wireshark, il est indiqué que le ping est immédiatement **_REFUSED_**

![image](https://github.com/user-attachments/assets/9f874ba0-53fd-4608-b134-ff2477f74444)

**Logs du resolver**
- Grâce à la commande `named -g`, il est possible de directement voir de quelle type il s'agit au ping. Dans notre cas, il s'agit d'un `allow-query-cache dit not match` pour les logs du resolver.  

![image](https://github.com/user-attachments/assets/f8209c06-e625-4b79-afcb-de8857342293)

## Description du problème

Grâce à la collecte des symptômes, il est possible de trouver le fichier où se trouve l'erreur. Vu qu'il s'agit d'un `allow-query-cache dit not match`, il faut vérifier le fichier __named.conf__, dans la partie option. Dans le __allow-recursion__, l'une des deux adresses ip n'a pas bien été écrite: __192.168.1.1/24__. A cause de cette mauvaise adresse ip, les requêtes provenant de notre client (__192.168.0.0/24__) n'étaient jamais acceptées.

![image](https://github.com/user-attachments/assets/f9d85146-5125-4495-96ff-9a0c6b114466)

## Proposition de solution

Afin de régler ce problème, il faut changer le __192.168.1.0/24__ en __192.168.0.0/24__.
Pour vérifier si le problème a été résolu, les différents pings peuvent être à nouveau exécutés. 

![image](https://github.com/user-attachments/assets/9c67932d-427f-4509-a9cb-26d6b9dc4f46)

Pour chaque ping, tous les paquets ont été transmis sans aucune perte. Le resolver arrive donc bien a "discuté" avec le client.
