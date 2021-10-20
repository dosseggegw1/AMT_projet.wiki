
Wildfly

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
````bash
mysql.service - MySQL Community Server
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

