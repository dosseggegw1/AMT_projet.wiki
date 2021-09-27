### Github
#### Issues
Les issues seront nommées de la sorte:

- [Verbe] + sujet

Par exemple:
- [Créer|Ajouter|Modifier|Supprimer|...]

#### Branches (basé sur Gitflow Workflow)
La branche **main** est uniquement utilisé pour les releases officiels de l'application alors que la branche **develop** sert de branche d'intégration des features.

Chaque **feature_XX** possède sa propre branche. Lorsqu'elle est terminée, elle est merge avec la branche **develop**. 

Les branches utilisés pour le développement de l'application seront nommées de la sorte:
- feature_[nom de la feature]

#### Release
Les branches utilisés pour les releases seront basées sur la branche **develop** et porterons les noms :
- release/[x.x.x]

#### Commit
Les commit seront nommés de la sorte:

- brève description du commit 

#### PR
Lors de la demande de PR, l'utilisateur doit préciser dans son message:

- Closes #[numéro de l'issue]

***

### Code
L'ensemble des éléments présent dans le code doivent être écrit en anglais. 

#### Variables
Le nom des variables est en camelcase et doit être explicite. 

- exemple...

#### Fonctions
... 

#### Commentaires
...


