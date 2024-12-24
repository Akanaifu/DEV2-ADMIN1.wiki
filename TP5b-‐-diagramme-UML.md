### [Vidéo explicative](https://youtu.be/XEFqhNZICUs)
# Animaux 
Chaque animal possede exactement 1 tete et 1 corps (composition). Il peut avoir plusieurs membres. Les membres appartiennent à un seul animal. 
 
Habitat:
Chaque animal habite exactement dans 1 habitat (agrégation). Un habitat peut être partagé par au moins 1 animal. 

Héritage:
Les especes (comme Lapin, Mouton) sont des sous-classes de la classe mere Animal.

![image](https://github.com/user-attachments/assets/8ba8b4de-881b-4e32-8844-e96eee636da5)

# Personne
Class classe:

Les classes eleve et Professeur heritent de la classe mere Personne, qui centralise les informations communes.

Chaque Classe possede un professeur et entre 1 et 30 eleves. Ces elements sont geres directement dans la classe Classe.

Les Coordonnees (adresse et telephone) sont uniques à chaque personne et ne peuvent pas exister independamment d’elle. Cette relation est une composition entre Personne et Coordonnees.

![image](https://github.com/user-attachments/assets/765b91c4-a7e5-421b-bdba-17e6288401c9)

# Email
La classe Email représente un message composé d’un titre et d’un texte, tous deux optionnels. Elle contient également les informations obligatoires de l'expéditeur et du destinataire.

Un Email peut comporter une liste de fichiers joints. Chaque fichier joint est représenté par la classe FichierJoint, qui contient un nom, une taille et un chemin d’accès.

La relation entre Email et FichierJoint est une composition : un email peut posséder de zéro à plusieurs fichiers joints, qui dépendent directement de l'email.

![image](https://github.com/user-attachments/assets/c25ccf28-8c75-42fd-9b86-b734c4823881)



