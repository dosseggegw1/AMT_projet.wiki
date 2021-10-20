## Hibernate ?
Un ORM (Object-Relational Mapping) est un outil qui permet de convertir des bases de données relationnelles en langage de programmation orientée objets (-> Java).

> IMAGE SCHEMA HIBERNATE

Donc la base de données et liée directement au code Java à l'aide d'un driver (JTA, JDBC ou JNDI).

## Fichiers du code
### Liaison avec MySQL Database
Afin de pouvoir faire la connexion avec la base de donnée, il est nécessaire de préciser toute la configuration dans un fichier, `hibernate.cfg.xml`. Il y a plusieurs balises à utiliser dans le fichier.

Voilà un exemple de configuration:

````xml
<?xml version = "1.0" encoding = "utf-8"?>
<!DOCTYPE hibernate-configuration SYSTEM 
"http://www.hibernate.org/dtd/hibernate-configuration-3.0.dtd">
<hibernate-configuration>
   <session-factory>

     <!-- Propriété de la base de données (ici on précise qu'on utilise MySQL) -->
      <property name = "hibernate.dialect">
         org.hibernate.dialect.MySQLDialect
      </property>
      
      <!-- Propriété du driver pour la connexion -->
      <property name = "hibernate.connection.driver_class">
         com.mysql.jdbc.Driver
      </property>
      
      <!-- Propriété de l'URL de la connexion de la bdd -->
      <property name = "hibernate.connection.url">
         jdbc:mysql://localhost:3306/test
      </property>

      <!-- Propriété de l'utilisateur de la bdd -->      
      <property name = "hibernate.connection.username">
         root
      </property>

      <!-- Propriété du mot de passe de la bdd -->      
      <property name = "hibernate.connection.password">
         root
      </property>
      
      <!-- List of XML mapping files -->
      <mapping resource = "User.hbm.xml"/>
      
   </session-factory>
</hibernate-configuration>
````
### Mapping d'une table

On voit que dans le fichier `hibernate.cfg.xml`, on précise nos classes de mapping. Cette classe de mapping sert à faire l'entre-deux entre la table de la base de données et la classe POJO (classe modèle).
````xml
<?xml version = "1.0" encoding = "utf-8"?>
<!DOCTYPE hibernate-mapping PUBLIC 
"-//Hibernate/Hibernate Mapping DTD//EN"
"http://www.hibernate.org/dtd/hibernate-mapping-3.0.dtd"> 

<hibernate-mapping>
   <class name = "Employee" table = "EMPLOYEE">
      
      <meta attribute = "class-description">
         This class contains the employee detail. 
      </meta>
      
      <id name = "id" type = "int" column = "id">
         <generator class="native"/>
      </id>
      
      <property name = "firstName" column = "first_name" type = "string"/>
      <property name = "lastName" column = "last_name" type = "string"/>
      <property name = "salary" column = "salary" type = "int"/>
      
   </class>
</hibernate-mapping>
````


> sources
* https://www.tutorialspoint.com/hibernate/orm_overview.htm
* https://access.redhat.com/documentation/en-us/red_hat_jboss_enterprise_application_platform/7.1/html/developing_hibernate_applications/introduction