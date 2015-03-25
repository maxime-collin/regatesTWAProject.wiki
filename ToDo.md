Correction de l'erreur : "No Persistence provider for EntityManager named 'tphibernate'"
* Renommer persistence3.xml en persistence.xml [Done]

Ajouter le numéro de régate dans la table r_course
* ALTER TABLE `r_course` ADD `numero` INT NOT NULL AFTER `id` ; [modif fichier regates.sql : Done; modif BDD Max : Done; modif BDD JS : ?]


* Sérialisation ou désérialisation (?) des objets dans le sens Client -> Serveur : erreur du serveur renvoyée au client : 415 Type de Support Non Supporté. Dans les logs de la console : 
mars 25, 2015 9:02:15 PM org.springframework.http.converter.json.MappingJackson2HttpMessageConverter canRead
AVERTISSEMENT: Failed to evaluate deserialization for type [simple type, class bean.Course]: java.lang.IllegalArgumentException: Can not handle managed/back reference 'defaultReference': back reference type (java.util.Set) not compatible with managed type (bean.Bateau)

Quelque soit l'objet renvoyé ? Le fait avec les régates (bateaux dans régates, ok) mais aussi avec Course ! Piste : sérialisation jackson hibernate ?


* Ajout currentUser aux vues et contrôleurs : contrôle de l'affichage et des méthodes [Jean-Sébastien]

* Création vue visualisation d'un compte [Max]

* Revue des vues et du contrôleur de user [Max]

* Revue du code : code mort, code commenté inutile...

* Suppression des entités et impact sur les autres : régate, course, user, bateau et bateau inscrit

* Gestion inscription bateau

* ng-init sur l'affichage des listes : actuellement $scope.$watch('$viewContentLoaded', function(){...} Mais du coup appelé sur toutes les vues du contrôleur...