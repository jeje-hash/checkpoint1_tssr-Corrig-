# Pseudo-code du script addUsers.sh

Début du script

1. Vérifier s'il y a au moins un argumen
- Si le nombre d'arguments est égal à 0 :
      
- Afficher Il manque les noms d'utilisateurs en argument Fin du scrip
      
- Quitter le script

2. Pour chaque argument passé au script chaque nom d'utilisateur :
   
- Récupérer le nom d'utilisateur courant

- Vérifier si l'utilisateur existe déjà dans le système
       
- Si l'utilisateur existe 
           
- Afficher  L'utilisateur nom_utilisateur existe déjà
          
- Passer à l'utilisateur suivant

- Sinon l'utilisateur n'existe pas :
           
- Créer l'utilisateur avec la commande équivalente à useradd nom_utilisateur
           
- Vérifier si la commande de création a réussi
              
- Si la création est un succès :

- Afficher : L'utilisateur mom_utilisateur a été créé
                        
- Afficher : "Erreur à la création de l'utilisateur nom_utilisateur

3. Fin de la boucle sur les utilisateurs

Fin du script
