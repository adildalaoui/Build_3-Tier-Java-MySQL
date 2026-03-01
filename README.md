
# Application Bancaire

Application bancaire full-stack développée en Java avec MySQL.

## Table des matières

- Fonctionnalités
- Prérequis
- Instructions d’installation
  1. Configuration du serveur MySQL
  2. Configuration et exécution de l'application
- Utilisation


## Fonctionnalités

- Ajouter de nouveaux utilisateurs avec un nom et un mot de passe.
- Affiche le solde.
- Modifier les informations, ajouté, diminuer le soldes ainsi qu'un onglet transaction.
- Interface utilisateur responsive et conviviale.
- Animations fluides et design minimaliste.

## Prérequis

Avant d’installer ce projet, assurez-vous d’avoir les éléments suivants installés sur votre machine :

JAVA (version 17)
Maven
MySQL (version 5.7 ou supérieure)

## Instructions d’installation

### 1. Configuration du serveur MySQL

Tout d’abord, vous devez configurer un serveur MySQL sur votre machine locale.

1. **Mettre à jour l’index des paquets:**

   ```bash
   sudo apt update
   ```

2. **Installer MySQL server:**

   ```bash
   sudo apt install mysql-server
   ```

3. **Se connecter au shell MySQL en tant que root:**

   ```bash
   sudo mysql -u root
   ```

4. **Définir un mot de passe pour l’utilisateur root et mettre à jour la méthode d’authentification:**

   ```sql
   ALTER USER 'adil'@'localhost' IDENTIFIED WITH mysql_native_password BY 'Test@123';
   FLUSH PRIVILEGES;
   ```



5. **Quitter MySQL shell:**

   ```sql
   exit;
   ```

6. **Reconnectez-vous au shell MySQL avec le nouveau mot de passe.:**

   ```bash
   sudo mysql -u adi -p
   ```

   Saisissez le mot de passe que vous avez défini à l’étape précédente.


### 1.Configuration et exécution du client

Le côté client de l’application est développé avec JavaScript moderne, HTML et CSS. Pour configurer et exécuter le client :

1. **Accédez au dossier du client :**

   ```bash
   cd client
   ```

2. **Effectuer le BUILD:**

   ```bash
   mvn package
   ```

3. **Construisez l’application client:**

Se rendre dans le dossier target:

   ```bash
   java -jar "nom de l'app.jar"
   ```
   
Le serveur s’exécutera par défaut sur `http://localhost:8080`.

## Usage

Après avoir suivi les instructions d’installation, vous pouvez accéder à l’application en ouvrant http://localhost:8080 dans votre navigateur web.

### Utilité du BUILD:

Le build permet de générer un fichier executable de l'application JAVA, facilitant son déploiement et son partage.
Grace a Maven, toutes les dépendances (notamment le driver MYSQL)
Cela permet d'executer l'application sur n'importe quelle machine disposant de Java, sans avoir besoin du code source.




