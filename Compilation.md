# Développement continue
Pour compiler l'application en partant de rien il faut passer par plusieurs étapes, ce que va faire la github action

## La récupération du code

Le projet il va falloir le cloner, et mettre à jour ses sous modules, il se trouve que github, pars du principe que le projet est là, donc il clone tout seul grâce à :
```yaml
- uses: actions/checkout@v2
     with:
          submodules: "recursive"
```
Cela dit il a préparé la récupération du sous module mais il l'a pas fait, alors on lui dit de le faire
```bash
git submodule update --init
```

Là on devrait avoir un dossier front-react avec des fichiers dedans, ceux du front.
Une fois que c'est fait, on passe à la suite pour le front

## Le traitement du front

On commence par le font, on fera le back aprés. Là y'a plusieurs étapes, la première on installe les dépendances.
Notez que à chaque `run`, on est positionné sur le dossier racine, il faut à chaque fois retourner sur le dossier `front-react`, c'est ce qui est fait dans le fichier `yaml`

```bash
cd front-react
yarn install
```

Puis on créé le fichier `.env.production` à partir des configs du projet github.

```bash
cd front-react
echo '${{ secrets.FRONT_PRODUCTION_ENV}}' > .env.production
```
Et là, il est temps de vérifier que tout est OK avant de livrer vraiment quoi que ce soit. Alors on lance les tests
```bash
cd front-react
yarn test
```
Si les tests passent, alors le code est fonctionnel, on peut build le nouveau front
```bash
cd front-react
yarn build
```
C'est finit pour le front, on passe au back

## Le traitement du back

Concernant le traitement du back, on est quasiment sur les même opérations que le front à quelques détails près.  
On commence par installer les dépendances :
```bash
yarn install
```

Puis on créé le fichier `.env.production` à partir des configs du projet github.

```bash
echo '${{ secrets.PRODUCTION_ENV}}' > .env.production
```
Et là, il est temps de vérifier que tout est OK avant de livrer vraiment quoi que ce soit. Sauf qu'il nous faut ici un fichier de config de tests aussi, pour configurer l'accès à la base de données en mode test :

```bash
echo '${{ secrets.TEST_ENV}}' > .env.test
```
Le fichier  `.env.test` est créé, on lance les tests
```bash
yarn test
```
Si les tests passent, alors le code est fonctionnel, on peut build le nouveau back
```bash
yarn build
```

## On reboot !

C'est fini ! Enfin ! Bon tout est build y'a plus qu'a relancer le service qui a été configuré sur le serveur : 

```bash
sudo systemctl restart pong_game.service
```