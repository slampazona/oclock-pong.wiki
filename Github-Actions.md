# Le déploiement automatique

Il faut savoir que Github met à disposition une merveilleuse technologie, permettant d'automatiser la mise en ligne d'un projet, et là même 2 projets en l'occurrence.

Pour faire ça il faut créer un fichier  yaml dans le dossier `.github/workflows`. Celui qui est déjà en place est accessible à [cet emplacement](https://github.com/slampazona/oclock-pong/blob/master/.github/workflows/CD-Prod.yml)

## Le fichier YAML

3 parties représentent se fichier, la première c'est les infos sur le fichier, là, le nom
```yaml
name: Prod - CD/CI
```

Vient ensuite l'évènement déclencheur : 
```yaml
on:
  push:
    branches: [master]
```
Qui indique que ce workflow sera déclenché sur le push de la branch `master`

Et enfin les `jobs` qui vont définir les différentes étapes de mise en place de notre application

## Le self-hosted

Il se trouve qu'il faut bien mettre en place cette app quelque pars. Github nous met à disposition des instances limitées, mais ici on va préférer hoster nous même l'application. J'ai donc configuré mon serveur pour qu'il soit en attente de github actions, et il s'appelle donc : `[self-hosted, linux, x64]`

Ce qui veut dire que tout ce qui va se passer dans les `jobs`, va donc s'exécuter sur mon serveur.

## Les secrets

Dans le fichier yaml, on peut voir des lignes comme `${{ secrets.FRONT_PRODUCTION_ENV}}`, ce sont en fait des variables mises à disposition par github, afin de pouvoir avoir des fichiers de configuration comme ici des fichier env, mais pourquoi pas des clés privées, qu'on ne voudrait pas voir se balader sur le dépôt github.

Ces secrets sont donc configurés dans les [settings du projet](https://github.com/slampazona/oclock-pong/settings/secrets/actions). Et ils sont en write-only, c'est à dire, que on ne peut pas les lires ni les modifier, on les remplace entièrement à chaque fois.