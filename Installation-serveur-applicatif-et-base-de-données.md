## WildFly
Ci-dessous, vous trouverez comment nous avons installé le serveur applicatif Wildfly sur Debian 11 afin qu'il soit facile de reproduire son installation. Nous nous sommes basé sur le tuto suivant [source](https://linuxize.com/post/how-to-install-wildfly-on-debian-9/). 

### Prérequis
L'utilisation avec lequel nous allons installer les paquets doit posséder les privilèges sudo.

### Configuration de l'environnement
Dans un premier temps, il faut installer Java pour que WildFly puisse fonctionner.
````bash
sudo apt update
sudo apt install default-jdk
````

On crée ensuite un utilisateur et un groupe `wildfly` avec un home directory `/opt/wildfly` qui sera utilisé par le service.
````bash
sudo groupadd -r wildfly
sudo useradd -r -g wildfly -d /opt/wildfly -s /sbin/nologin wildfly
````

### Installation de WildFly
Pour ce projet, nous avons utilisé la version 22.0.0 de WildFly. Pour avoir plus d'informations sur les versions disponibles, veuillez vérifier la [page de téléchargement](https://www.wildfly.org/downloads/). Si vous souhaitez utiliser une autre version, il suffit de modifier la variable `WILDFLY_VERSION`. 
La première étape est le téléchargement l'archive comme suit :
````bash
WILDFLY_VERSION=22.0.0.Final
wget https://download.jboss.org/wildfly/$WILDFLY_VERSION/wildfly-$WILDFLY_VERSION.tar.gz -P /tmp
````
Une fois le téléchargement effectué, on extrait les fichiers et on les place dans le directory `/opt` : 
````bash
sudo tar xf /tmp/wildfly-$WILDFLY_VERSION.tar.gz -C /opt/
````
Ensuite, on crée un lien symbolique `wildfly` qui pointe sur le répertoire d'installation : 
````bash
sudo ln -s /opt/wildfly-$WILDFLY_VERSION /opt/wildfly
````
Pour finir, on veut que WildFly tourne avec l'utilisateur `wildfly` a qui il faut donner accès au répertoire d'installation. On change donc le propriétaire (user + groupe) du répertoire. 
````bash
sudo chown -RH wildfly: /opt/wildfly
````

#### Configurer WildFly comme service
Cette configuration suivante permet à WildFly de s'executer en tant que service : 
````bash
sudo mkdir -p /etc/wildfly
sudo cp /opt/wildfly/docs/contrib/scripts/systemd/wildfly.conf /etc/wildfly/
````
On modifie ensuite le fichier `/etc/wildfly/wildfly.conf` de la manière suivante :  
````bash
# The configuration you want to run
WILDFLY_CONFIG=standalone.xml

# The mode you want to run
WILDFLY_MODE=standalone

# The address to bind to
WILDFLY_BIND=0.0.0.0
````
XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXxx
````bash
sudo cp /opt/wildfly/docs/contrib/scripts/systemd/launch.sh /opt/wildfly/bin/
sudo sh -c 'chmod +x /opt/wildfly/bin/*.sh'
sudo cp /opt/wildfly/docs/contrib/scripts/systemd/wildfly.service /etc/systemd/system/
sudo systemctl daemon-reload
````
Pour finir, on démarre le service et lui permet d'être automatiquement lancé lors du boot : 
````bash
sudo systemctl start wildfly
sudo systemctl enable wildfly

# On peut vérifier le statut du service avec cette commande
sudo systemctl status wildfly
````
### Ajuster le Firewall
Dans le cas où le serveur serait protégé par un Firewall, il est nécessaire de permettre l'accès à l'interface de WildFly depuis un réseau extérieur. On autorise donc le trafic sur le port 8080 avec la commande suivante : 
````bash
sudo ufw allow 8080/tcp
````

### Tester l'installation de WildFly
Pour accéder à la page par défaut de WildFly, lancer un navigateur et utiliser l'adresse suivante : 
`http://<your_domain_or_IP_address>:8080`. Dans le cas où le serveur est fonctionnel, une page de bienvenue sera affiché.

### Configuration du pannel administrateur




## MySQL
Nous allons expliquer comment installer MySQL sur une distribution Linux (sur Debian), la mise en place de l'environnement, ainsi qu'ajouter une petit documentation pour les commandes.
### Installation MySQL
La première étape est de télécharger le package `gnupg`:
````bash
sudo apt update
sudo apt install gnupg
````
La seconde étape est de télécharger le repository de MySQL à l'aide `wget`:
````bash
cd /tmp
wget http://repo.mysql.com/mysql-apt-config_0.8.15-1_all.deb
````
Puis on l'installe:
````bash
sudo dpkg -i mysql-apt-config_0.8.15-1_all.deb
````
Une fois le repository installé:
````bash
sudo apt update
````
A présent, on peut installer le paquet officiel du serveur MySQL:
````bash
sudo apt install mysql-server
````
Pendant l'installation, on vous demandera de paramétrer un mot de passe du root, choisissez de mettre `root`.
Une fois tout cela terminé, entrez cette commande pour vérifier que le système est actif:
````bash
sudo systemctl status mysql
````
````
● mysql.service - MySQL Community Server
     Loaded: loaded (/lib/systemd/system/mysql.service; enabled; vendor preset:>
     Active: active (running) since Wed 2021-10-20 17:05:29 CEST; 1s ago
       Docs: man:mysqld(8)
             http://dev.mysql.com/doc/refman/en/using-systemd.html
    Process: 25474 ExecStartPre=/usr/share/mysql-8.0/mysql-systemd-start pre (c>
   Main PID: 25509 (mysqld)
     Status: "Server is operational"
      Tasks: 38 (limit: 18970)
     Memory: 360.5M
        CPU: 689ms
     CGroup: /system.slice/mysql.service
             └─25509 /usr/sbin/mysqld

oct 20 17:05:29 debian systemd[1]: Starting MySQL Community Server...
oct 20 17:05:29 debian systemd[1]: Started MySQL Community Server.
````
Si l'était est inactif, tentez d'entrer cette commande:
````bash
sudo systemctl restart mysql
````

