Correction de l'erreur : "No Persistence provider for EntityManager named 'tphibernate'"
* Renommer persistence3.xml en persistence.xml [Done]

Ajouter le numéro de régate dans la table r_course
* ALTER TABLE `r_course` ADD `numero` INT NOT NULL AFTER `id` ; [modif fichier regates.sql : Done; modif BDD Max : Done; modif BDD JS : ?]