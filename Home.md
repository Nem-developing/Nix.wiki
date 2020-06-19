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

### Créer un utilisateur pour apache : 

Nous n'utiliserons pas l'utilisateur par défaut d'apache, pour des raisons de permissions, nous allons créer un nouvel utilisateur. 

1. Création d'un nouvel utilisateur  
> adduser mwsrv-user

Vous allez devoir spécifier un mot de passe et, s'il vous plais, veuillez en choisir un sécurisé. J'en profite pour prôner le logiciel KeePass qui peut vous être très utile.  
  
--> 10 Caractères au minimum avec lettres spéciales : "+=})@^ç etc..."

***

### Affecter l'utilisateur à apache : 

Nous allons installer un paquet qui nous permettra de modifier un fichier de configuration d'apache.

1. Téléchargement du paquet   
> sudo apt-get install nano  

2. Modification du fichier de configuration  
--> Pour cette étapes, faites TRES attention, nous allons modifier un fichier qui est très sensible. A la moindre erreur, vous pouvez réinitialiser Apache.

> sudo nano /etc/apache2/envvars

**Dans ce fichier vous n'avez qu'à changer deux paramètres.**  

Avant : 
> export APACHE_RUN_USER=www-data  
> export APACHE_RUN_GROUP=www-data  

Après :  
> export APACHE_RUN_USER=mwsrv-user  
> export APACHE_RUN_GROUP=mwsrv-user  

3. Redémarrage d'Apache  
> service apache2 restart  
  
_Aucune erreur ne s'affiche ? **Bravo !** Vous avez correctement suivi les instructions !_  

***  
  
### Installation de Java  

La nécessite de Java est plus qu'évidente ! Nous allons donc l'installer via la commande suivante :  
> sudo apt install default-jre

**Bravo ! Vous avez fini l'installation ! **