# Contexte

A delà de l'activité de développement, il est nécessaire de valider le code créé par les autres membres au travers de leurs Merge Request.

# Tests croisés

Mettre à jour la liste des branches accessibles en local :

```shell
git fetch
```

Chargement de la branche à tester :

```shell
git checkout feature/XXX-La-Feature-A-Tester
```

Une fois le serveur relancé, il s'agira de valider les tests d'acceptances liés à l'évolution testée.

# Revue de code

Lors de l'ouverture d'une demande de fusion, le code est exposé dans l'onglet "_Merge Requests_" de GitLab.

Il est alors possible d'ajouter des commentaire et de proposer une modification au développeur qui a créé la demande de fusion.

Le label "✗ A résoudre" permet à la personne qui fait la revue d'indiquer au développeur de la feature que des suggestions ont été apportées.

![image](uploads/202a162feb44525e37e9f5e9bd43793d/image.png)

# Suivi des corrections

Si la branche en cours de fusion a été mise à jour, les commentaires liés à une suggestion de modification seront clôturées.

Il faudra aussi mettre à jour le code local pour confirmer les tests croisés :

```shell
git pull
```

# Approbation de la demande de fusion

Il est nécessaire d'approuver la demande de fusion une fois qu'un.e membre juge que sont validés :
* [x] les tests croisés
* [x] la revue de code

Le membre approbateur pourra alors ajouter le label "Approuvé" sur la merge request.

Le développeur à l'origine de la demande de fusion pourra ainsi fusionner la branche feature avec la branche de la release.