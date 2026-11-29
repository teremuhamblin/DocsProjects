Voici les répertoires que nous utilisons activement dans le développement :

+ [frontend/server/controllers](https://github.com/kylelobo/The-Documentation-Compendium/tree/master/frontend/server/controllers) : 
Les contrôleurs (controllers) contiennent la logique métier et exposent l'API du serveur.
+ [frontend/server/libs](https://github.com/The-Documentation-Compendium/tree/master/frontend/server/libs) : Bibliothèques et 
utilitaires.
+ [frontend/server/libs/dao](https://github.com/The-Documentation-Compendium/tree/master/frontend/server/libs/dao) : Objets 
d'accès aux données [DAO] et objets de valeur [VO]. Classes utilisées pour représenter les schémas de la base de données et 
faciliter leur utilisation par les contrôleurs.
+ [frontend/templates](https://github.com/The-Documentation-Compendium/tree/master/frontend/templates) : Modèles Smarty 
utilisés pour générer le HTML affiché aux utilisateurs.
+ [frontend/www](https://github.com/The-Documentation-Compendium/tree/master/frontend/www) : L'intégralité du contenu de la 
page Internet.

### frontend / www
Contenu :

+ js /
+ css /

#### js
Comme son nom l'indique, c'est ici que résident toutes les polices JavaScript et tous les frameworks JavaScript. Lorsque 
vous souhaitez apporter des modifications, veuillez minifier le JavaScript avant de le téléverser.

#### css
De manière similaire à js, voici les fichiers CSS minifiés.

### frontend / server
Contenu :

* dao /
* controllers /

Aucun de ces modules ne doit être accessible depuis l'extérieur. Le seul qui peut les appeler est l'interface utilisateur. 
C'est pourquoi ils se trouvent sous le dossier www.

#### DAO / VO

Le dossier *dao* contient les classes de la couche d'accès aux données. Il y a 2 choses à savoir : les *objets d'accès aux 
données* (data access objects) et les *objets de valeur* (value objects). Les *objets de valeur* (VO) ne sont rien de plus 
que des classes qui sont mappées directement sur chacune des tables de la base de données. Ainsi, il existe une classe 
appelée Users, puisqu'il y a une table portant le même nom. Cette classe possède ses setters et getters pour chacun des 
champs de la base de données. Les *objets d'accès aux données* (dao) sont des classes statiques pour chacune des tables, et 
elles servent à récupérer et à rendre persistants les objets *vo*.

[Voici plus d'informations sur ce modèle](http://www.ibm.com/developerworks/java/library/j-dao/)

#### Contrôleurs (Controllers)
Les contrôleurs sont l'endroit où les décisions sont prises. Le contrôleur utilise les dao et les vo pour prendre des 
décisions, et n'appelle jamais la base de données directement. De cette façon, nous évitons d'avoir des contrôleurs 
séparés pour chaque module du projet.
