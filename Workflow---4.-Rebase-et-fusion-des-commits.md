# Contexte

Une fois que le développement est considéré comme fini, on souhaite aligner le code de la branche avec celui de la branche de livraison.

# En ligne de commande 
## Création de la branche release (s'il n'en existe pas déjà une pour la version cible)

```
git checkout develop
git checkout -b release/MyProject-1.2.3
git push origin release/MyProject-1.2.3
```

## Fusion des commits

Pour limiter les risques de conflits, il est préférable de fusionner les commits d'une feature en un seul et même commit.

> :bulb: Faire ceci fréquemment permet de réduire la criticité de l'étape de gestion des conflits.

```shell
git rebase --interactif release/MyProject-1.2.3
```

![image](uploads/e11f303d7f3c2e9b67ff9f996ad0de47/image.png)

Pour fusionner les commits, il faut remplacer le terme "*pick*" par "*fixup*" (ou "*f*") pour tous les commits à l'exception du premier.

> :warning: Il est important de bien analyser les commits listés. Si des commits apparaissent alors qu'ils ne sont pas liés au développement de la feature, il faudra les supprimer en remplacant le terme "*pick*" par "*delete*" (ou "*d*").

> :book: Lors d'un rebase en mode interactif, il est possible de fusionner les commits (`fixup`), de les éditer (`reword`), de les supprimer (`delete`) ou tout simplement de les laisser ainsi (`pick`).

Si tout se passe bien, les commits devraient être fusionnés correctement.

## Gestion des conflits

En cas de conflits, le rebase s'arrête. Il faut alors gérer les conflits un à un dans VS Code.

Une fois les conflits gérés, il faut ajouter ces modifications manuelles au code existant :

```shell
git add *
```

Ensuite, il faut reprendre le rebase là où il s'est arrêté :

```shell
git rebase --continue
```

Une fois tous les commits déroulés, le rebase sera terminé.

## Dernière phase de test

Il est primordial de vérifier que le rebase n'a pas affecté le fonctionnement de l'application. Il faudra alors relancer le serveur pour vérifier qu'aucune erreur n'est apparue.

## Mise à jour de la branche distante

Il est nécessaire de publier ce nouveau code fusionné. Puisque l'historique du code a été modifié suite au rebase, il faut forcer la publication en ajoutant l'option `--force`.

```shell
git push --force origin feature/828-Page-Login
```

> :warning: Forcer un push est définitif, attention à bien tester le code à mettre à jour.