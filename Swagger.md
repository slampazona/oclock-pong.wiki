# La doc de l'API

![](https://github.com/slampazona/oclock-pong/blob/master/.assets/api_swagger.png)

Et vui ! Il y a une doc pour l'api, elle est faite en swagger ! Tu peux y acceder en prod directement à l'adresse [http://adopteundev.fr:1331/api-docs/](http://adopteundev.fr:1331/api-docs/), et en dev à la même adresse forcément, mais en remplaçant le nom de domaine hein ?

## Le maintient de la doc

Bon du coup la doc c'est sympa c'est fonctionnel youpie, par contre pour continuer à l'utiliser, il faut penser à la mettre à jour.
Pour la mettre à jour c'est pas très compliqué, il suffit de créer des annotations soit : 
- Sur les models pour créer des schemas comme ça a été fait sur le [model Score](https://github.com/slampazona/oclock-pong/blob/master/src/models/Score.js)
- Sur les routes pour créer ... bah des routes, comme ça a été fait sur [les routes d'api](https://github.com/slampazona/oclock-pong/blob/master/src/routes/api.js#L9)

Et c'est globalement tout, la doc se génèrera à chaque lancement de serveur.  
Quand tu créé une nouvelle route, pense à vérifier qu'elle est fonctionnelle dans swagger :wink:

Si t'a besoin d'info pour savoir quoi mettre dans les annotates, il te suffit d'aller voir la doc dans la section `component` notamment, [ça se passe ici](https://swagger.io/specification/#components-object)