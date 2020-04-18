# Création de la merge request

Sur l'interface Gitlab du projet, créer la merge request pour la branche vers la branche de livraison. Dans l'onglet "_Demandes de fusion_" de GitLab, il est possible de créer une nouvelle "merge request".

1.  Dans "_Source branch_", sélectionner la branche feature
2.  Dans "_Destination branch_", sélectionner la branche de la release

Cliquer sur "_Compare branch and continue_", puis à la page suivante sur "_Submit demande de fusion_".

> :bulb: Si le message du premier commit de la branche à fusionner a été correctement rédigé, le titre de la demande de fusion aura lui aussi une forme convenable.

La branche est désormais en étape de revue de code.

# Application de labels

Des labels sont mis à disposition afin d'illustrer le thème de la merge request.

On retrouve surtout :

*  vX.Y.Z : numéro de version cible (ex: v1.2.3)
*  Objectif : si la feature est liée à l'objectif du sprint, la rendant prioritaire

Mais aussi :

*  A résoudre : appliqué par un.e membre quand il y a des suggestions apportées
*  Approuvé : quand au moins un.e membre a validé la merge request

# Suivre la revue de code

Une fois le code modifié suite à une suggestion apportée par un.e autre membre, il est nécessaire de mettre à jour la branche dont la fusion est demandée.

> :bulb: Il est préférable de ne pas fusionner les nouveaux commits avant la toute fin du code review afin de facilité la récupération du code de la branche par les autres membres.


```shell
git commit -a -m "fixup! (CR) Ma correction"
```

Il faudra alors mettre à jour la version distante :

```shell
git push origin feature/XXX-Ma-Feature
```

La branche en cours de fusion sera alors mise à jour et les commentaires liés à une suggestion de modification seront clôturées.

Le développeur doit alors enlever le label "A résoudre" afin d'indiquer aux autres membres que les suggestions ont été prises en comptes.

# Appliquer la merge request

Pour effectuer le merge, il faut :
* [x] que les commits soient fusionnés
* [x] que au moins un.e membre ait approuvé la demande de fusion
* [x] que la branche feature soit toujours à niveau par rapport à la branche release

![image](uploads/dc85dddfd92e5dedbac13453e8eb2035/image.png)

Dans GitLab, le bouton "_Merge_" sera ainsi cliquable.

> :warning: Ne pas cocher la case "_Remove source branch_".

Une fois le merge effectué, le commit correspondant à la feature sera accessible dans l'historique de la branche de la release.