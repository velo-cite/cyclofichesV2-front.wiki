# Convention de nommage

> :bulb: Dans la pratique, c'est surtout le premier commit qu'il est préférable de correctement nommer. A terme, tous les commits seront fusionnés.

Le premier message de commit doit respecter le pattern suivant :
**<feat|fix|perf|refactor|style|test>: [NumeroUS] Mots clés du sujet**

Par exemple : `feat: [828] Page de login`

Les suivants doivent respecter le pattern suivant :
**fixup! Mots clés du sujet**

Par exemple : `fixup! modification de la couleur`

# En ligne de commande

## Vérifier les fichiers modifiés

En local, on liste les fichiers qui ont subit une modification pour s'assurer que tout est correct

```shell
git status
```

## Commit du code modifié

Toujours en local, on sauvegarde notre avancée.

```shell
### 1. Premier commit
git commit -a -m "feat: [828] Page de login"
```

> :bulb: Si des fichiers ont été créés, il faut d'abord faire un `git add *`.

```shell
### 2. Commits suivants
git commit -a -m "fixup! modification de la couleur"
```

## Publication du code modifié

Le plus fréquemment possible, il est nécessaire de publier le code local vers le repository distant.

```shell
git push origin feature/828-Page-Login
```