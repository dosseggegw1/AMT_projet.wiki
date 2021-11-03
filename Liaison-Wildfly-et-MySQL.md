## Etape 1
Installation du connecteur MySQL, on prend la version `8.0.17` pour qu'elle soit compatible avec notre plugin maven.
```bash
sudo cd /opt
sudo wget https://dev.mysql.com/get/Downloads/Connector-J/mysql-connector-java-8.0.17.tar.gz
```
On peut l'extraire directement afin de récupérer le `.jar`:
```bash
sudo tar -xvzf mysql-connector-java-8.0.17.tar.gz
```
## Etape 2
Setup du MySQL JDBC Driver en tant que module Wildfly:
```bash
sudo mkdir -p /opt/wildfly-22.0.0.Final/modules/system/layers/base/com/mysql/main
```
!! Le chemin de wildfly dépend de votre propre installation !!