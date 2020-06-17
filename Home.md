# Bienvenue sur le minecraft-web-srv wiki !  

## Installation : 

### Base de données : 

1. Connectez-vous en tant que root sur votre serveur.

2. Accédez à mysql ou mariadb
> mysql

3. Créez une nouvelle base de donnée
> CREATE DATABASE \`MW-SRV\`;

4. Créer un nouvel utilisateur & mettez-lui un mot de passe sécurisé.
> CREATE USER 'MW-SRV-USER'@'localhost' IDENTIFIED BY 'MW-SRV-PASSWORD';

5. Donnez tout les droits sur la base de donnée "MW-SRV" à l'utilisateur précédemment créé.
> GRANT ALL PRIVILEGES ON \`MW-SRV\`.* TO 'MW-SRV-USER'@'localhost';
  
  
  
  
  

***
