Travail réalisé par Lemaire Nathan et Gavage Arthur

# Situation n°1

## Identification du problème

Dans le poste de direction, nous avons effectué utilisé la commande `links http://www-woodytoys-lab`. La page html concernant le `www` s'est bien affiché sans erreur. 

![image](https://github.com/user-attachments/assets/ecbbe387-b8b9-4e91-b1b2-fcb2eb027196)

Ensuite, on a exécuté la commande pour le blog: `links http://blog-woodytoys-lab`. Cette fois-ci, la même page a été lancée. 

![image](https://github.com/user-attachments/assets/ccff4c95-9e85-42e4-81aa-07633f10c94d)

Normalement, à l'exécution de `links http://blog-woodytoys-lab`, on aurait du voir une page html mentionnant blog. 


## Collecte des symptômes
### Connections internet
Grâce à la commande `netstat -nltu` nous pouvons voir quels ports sont utilisés. La commande indique que le port 80 (port de base) est utilisé mais aussi le port 8000. Afin de vérifier quelle configuration utilise quel port, nous utilisons la commande apache2cl -S. Grâce à cette commande, nous savons maintenant que c'est blog-woodytoys-lab.conf qui utilise le port 8000. 


![image](https://github.com/user-attachments/assets/565ae252-9772-4792-9e02-915b16c563b3)

![image](https://github.com/user-attachments/assets/5349ee27-b1db-4311-8ded-bce107d4d263)


### Wireshark

Nous avons pris une capture wireshark afin de s'assurer des communications entre le poste de direction et le résolveur. Comme le montre l'image ci-dessous, aucune erreur n'est détectée. Il ne s'agit donc pas d'un problème de communication mais le port utilisé lors de la commande `links http://blog-woodytoys-lab` est le port 80 et pas le port 8000. 

![image](https://github.com/user-attachments/assets/a8742132-5588-4721-8d01-19dee6079664)

Nous pouvons confirmer que `http://blog-woodytoys-lab` utilise le port 8000 si on mentionne ce dernier lors de la commande links: `links http://www-woodytoys-lab:8000`

![image](https://github.com/user-attachments/assets/0e459dc4-9765-4f28-ad11-75cbf5ed76c7)


## Description du problème
Le problème que nous rencontrons est le fait qu'en voulant afficher la page html de blog, nous arrivons sur celle de www. Sans mentionner de port, le port 80 sera utilisé par défaut. En allant vérifier le fichier de configuration de `blog-woodytoys-lab`, nous voyons effectivement que le port 8000 est utilisé.  

![image](https://github.com/user-attachments/assets/77e68f97-f3ec-41e0-9efc-5f5d54f9a9db)

## Proposition de solution
Une possibilité serait de changer le port 8000 utilisé dans `blog-woodytoys-lab.conf` par le port 80. 
![image](https://github.com/user-attachments/assets/d0c619a4-82b0-4d8a-81f2-d9ec0c979811)

En réexécutant `links http://blog-woodytoys-lab`, la page concernant blog s'affiche bien.
 
![image](https://github.com/user-attachments/assets/f4e3a0de-24a3-47c5-9573-f8bfcbc509e4)




# Situation n°2

## Identification du problème
En exécutant la commande `links http://www-woodytoys-lab`, une erreur 404 est affichée, indiquant que la page qu'on veut ouvrir n'existe pas. En utilisant la commande links pour `http://www-woodytoys-lab/index.html` et `http://blog-woodytoys-lab`, nos deux pages s'affichent correctement.
![image](https://github.com/user-attachments/assets/c96b87b5-56a1-4a4e-8029-37c112b146a3)
![image](https://github.com/user-attachments/assets/ba16a166-de1a-446e-87e4-b2cb4743096c)
![image](https://github.com/user-attachments/assets/befe8de6-a3bb-4f77-98ca-c265427e256b)

## Collecte des symptômes

Dans le poste de www, nous avons exécuté les commandes `netstat -nltu` et `apache2ctl -S` pour vérifier s'il s'agissait d'un problème de port. Aucune des deux commandes n'a affiché d'informations inhabituelles. 

![image](https://github.com/user-attachments/assets/93cac08f-d141-46aa-b1ab-200004c784d9)
![image](https://github.com/user-attachments/assets/8cdc9f45-1d88-4562-8162-16e94c2866c4)


## Description du problème 
Vu que `netstat -nltu` et `apache2ctl -S` ne renvoient pas d'erreur et qu'on a une erreur 404. Nous pouvons en déduire que la page définie par défaut à l'exécution de `links http://www-woodytoys-lab` est incorrect. En ouvrant le fichier `etc/apache2/sites-available/www-woodytoys-lab.conf`, nous voyons que le DirectoryIndex est incorrect. Il redirige le site vers la page home.html. Vu que ce fichier n'existe pas dans `var/www/html/www`, l'erreur 404 sera affichée.
![image](https://github.com/user-attachments/assets/8851f00a-d7a6-428b-9010-0e4a6b10a0ad)
![image](https://github.com/user-attachments/assets/990c8601-e269-4c11-a548-97cc3b398773)


## Proposition de solution
Afin de résoudre cette erreur 404, il faut changer `home.html` en `index.html`. 

![image](https://github.com/user-attachments/assets/52e63207-3262-4e94-815d-833834b4227f)


Après un `apache2ctl restart`, nous réexécutons `links http://www-woodytoys-lab`. Maintenant, la page web index.html s'affiche correctement.
 
![image](https://github.com/user-attachments/assets/456c11ce-41cf-4530-910a-b3f070a69b3a)
