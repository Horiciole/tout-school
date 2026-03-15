# Gestion des droits d'accès

Le système repose sur quatre concepts principaux : utilisateurs, rôles, permissions et périmètres (scopes).

Les permissions représentent les actions possibles sur les différentes entités du système. Elles sont indépendantes de toute structure scolaire. Une permission décrit uniquement une capacité fonctionnelle. Par exemple : lire un élève, modifier une classe, créer un examen ou consulter des notes. Une permission peut être représentée sous une forme normalisée comme `ENTITY.ACTION`, par exemple `STUDENT.READ`, `STUDENT.UPDATE`, `CLASS.MANAGE`, `EXAM.CREATE`.

Les rôles regroupent des permissions afin de représenter les fonctions ou responsabilités dans l’établissement. Un rôle correspond généralement à une fonction métier. Par exemple : directeur, responsable de subdivision, enseignant, secrétaire académique. Chaque rôle contient une liste de permissions qui définit ce que ses membres peuvent faire dans l’application.

Les utilisateurs peuvent recevoir des rôles ou des permissions directes. Les permissions héritées d’un rôle s’ajoutent aux permissions attribuées directement à l’utilisateur. Le système calcule l’ensemble effectif des permissions en combinant ces deux sources.

Cependant, les permissions seules ne suffisent pas à contrôler l’accès aux données dans un système structuré comme un établissement scolaire. Il faut aussi définir **le périmètre dans lequel ces permissions s’appliquent**. Ce périmètre correspond à la hiérarchie académique : subdivision, cycle, niveau et classe, avec un périmètre plus large englobant les éléments situés en dessous dans la hiérarchie. Nous avons également un périmètre personnel qui correspond à l’utilisateur lui-même, permettant d’accéder à ses propres données (par exemple, un élève peut consulter ses propres notes).

Chaque utilisateur peut être associé à un ou plusieurs périmètres. Un périmètre indique la partie de la structure organisationnelle sur laquelle l’utilisateur peut agir. Par exemple, un enseignant peut être rattaché à une classe spécifique, un responsable pédagogique à un cycle complet, et un chef d’établissement à une subdivision entière.

La hiérarchie organisationnelle suit la structure suivante : une subdivision contient plusieurs cycles, chaque cycle contient plusieurs niveaux, et chaque niveau contient plusieurs classes. Les entités pédagogiques (élèves, examens, notes, emplois du temps) sont rattachées à l’un de ces niveaux de la hiérarchie, le plus souvent à une classe ou à un niveau.

Lorsqu’une action est demandée par un utilisateur, le système effectue deux vérifications successives. La première consiste à vérifier que l’utilisateur possède la permission nécessaire pour effectuer l’action demandée. La seconde consiste à vérifier que la ressource sur laquelle porte l’action appartient à un périmètre auquel l’utilisateur a accès. Notons que les utilisateurs peuvent avoir plusieurs périmètres, et que l’accès est accordé si au moins un de ces périmètres couvre la ressource ciblée par l’action. Aussi, un utilisateur n'a pas toujours accès à son pérmimètre personnel (SELF). Par exemple, un enseignant peut être autorisé à consulter les données de sa classe, mais pas nécessairement ses propres données personnelles.

Ainsi, un utilisateur peut posséder la permission `STUDENT.READ`, mais il ne pourra consulter que les élèves appartenant aux classes ou aux niveaux inclus dans son périmètre. Si l’élève appartient à une autre subdivision ou à un autre cycle non autorisé, l’accès sera refusé même si la permission fonctionnelle est présente.

Le périmètre suit également une logique d’héritage hiérarchique. Lorsqu’un utilisateur est autorisé sur un niveau supérieur de la structure, cet accès s’étend automatiquement à tous les éléments situés en dessous. Par exemple, un utilisateur ayant accès à une subdivision peut accéder à tous ses cycles, niveaux et classes. De même, un utilisateur ayant accès à un cycle peut accéder à tous les niveaux et classes de ce cycle.

Certaines fonctions peuvent disposer d’un accès global qui ignore la limitation de périmètre. Cela concerne typiquement les rôles d’administration ou de direction. Dans ce cas, seule la présence de la permission fonctionnelle est vérifiée, sans restriction liée à la structure scolaire.

Ce modèle permet donc de construire un système d’autorisation flexible. Les permissions définissent les actions possibles, les rôles organisent ces permissions selon les responsabilités métier, et les périmètres contrôlent la partie de l’organisation sur laquelle ces actions peuvent s’appliquer. Cette séparation garantit que le système reste extensible même si la structure scolaire ou les besoins de gestion évoluent.
