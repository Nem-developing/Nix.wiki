# Bienvenue sur le minecraft-web-srv wiki !  

## Installation : 

### Serveur Web : 

1. Mettez à jour votre machine
> sudo apt-get update
> sudo apt-get upgrade

2. Installez votre serveur LAMP  
> sudo apt-get install apache2 php libapache2-mod-php mariadb-server php-mysql

3. Installez les modules les plus utilisés  
> sudo apt-get install php-curl php-gd php-intl php-json php-mbstring php-xml php-zip

***

### Clonez le projet Minecraft-Web-Srv  

1. Installer Git  
> apt-get install git  

2. Déplacez-vous dans les fichiers du serveur web  
> cd /var/www/html/  

3. Clonez le projet Minecraft-Web-Srv
> git clone https://github.com/Nem-developing/minecraft-web-srv.git

***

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

