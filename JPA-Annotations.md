Pour les classes modèles du code, nous avons utiliser la méthode JPA (Java Persistence API) qui consiste à ajouter des annotations afin de mapper la classe pour le serveur applicatif.

Il existe beaucoup d'annotations différentes (voir liens en bas de la page). Dans ce wiki, nous allons expliquer quelques annotations souvent utilisées dans le cadre de la programmation J2EE.

Exemple d'une classe annotée:
````java
@NamedQueries({
        @NamedQuery(name="selectUserEmail", query = "SELECT emailAddress from User")
})

@Entity
@Table(name = "User")
public class User {
    @Id
    @GeneratedValue(strategy=GenerationType.AUTO)
    @Column(name = "idUser")
    private int idUser;
    @Column(name = "emailAddress", length=50)
    private String emailAddress;
    @Column(name = "password")
    private String password;
    @Column(name = "firstName", length=50)
    private String firstName;
    @Column(name = "lastName", length=50)
    private String lastName;


    public User() {}
//...
}
````
Description des annotations:
|   Annotation   |   Description   |  Exemple  |
| ---- | ---- | ---- |
|  @Entity    |  Précise que la classe actuelle est une entité (le mapping entre le modèle de domaine persistant et une table de la base de données)    |  @Entity(name="User")    |
|  @Table    |  Spéicifie la table primaire de la classe annotée    |   @Table(name="User")   |
|   @Id   |      |      |
| @GeneratedValue||
| @Column ||
| @NamedQuery ||
| @NamedQueries||



> sources:
* [All JPA Annotations](https://dzone.com/articles/all-jpa-annotations-mapping-annotations)