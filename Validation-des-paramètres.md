# La validation des paramètres

Chaque route a possiblement des paramètres, sauf qu'il faut pas les laisser sans surveillance les garnements.  
Pour ça y'a une librairie en place : `express-validator`, qui est relativement simple d'utilisation.

Tu aura un exemple [sur les routes d'api](https://github.com/slampazona/oclock-pong/blob/master/src/routes/api.js#L41), ce sont des ensembles de middlewares qui permettent de vérifier l'intégrité d'une donnée.

Tu as la liste des validators dans [la doc](https://express-validator.github.io/docs/validation-chain-api.html), mais en fait ils y sont pas tous, puisque la lib utilise elle même une autre lib, c'est marqué dessus c'est comme le port salut, je cite : 
> For a complete list of standard validators and their options, please check validator.js' docs.

La fameuse seconde doc sus nommée est accessible à [cet emplacement](https://github.com/validatorjs/validator.js#validators)

De plus il est possible de créer ses propres validators, qu'on va bien sure tester avec des tests unitaires hein ?
- Un exemple d'appel se trouve dans [routes/api.js#L102](https://github.com/slampazona/oclock-pong/blob/master/src/routes/api.js#L102)
- Un exemple de déclaration se trouve dans le fichier [validators/index.js](https://github.com/slampazona/oclock-pong/blob/master/src/validators/index.js#L3)

On oublie pas de rajouter un dernier middleware, le `validationResult` qui vient de `src/middlewares/validationResult`, et qui sert stopper le endpoint avant de rentrer dans la méthode du controller. Il permet aussi d'afficher les erreurs détectées par les middlewares de validations utilisé précédemment.