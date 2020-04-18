# Feature

> :pencil2: On dev sur cette branche

Branche tirée de la branche de develop afin de **travailler sur une fonctionnalité** (une user story contenue dans un sprint). Une fois cette feature terminée, on crée un merge request pour faire une demande de validation de la qualité du code de l’US et faire des tests d’acceptances avant de merger dans develop. **Le nom de la branche doit commencer par "feature/"**.

# Release

> :warning: Pas de dev sur cette branche

Branche tirée de la branche develop. Elle regroupe toutes les features ajoutées depuis le début du sprint et que l’on veut mettre en production. C’est à ce moment-là que l’équipe de recette effectuera les tests et remontera des éventuels bugs pour correction. Une fois que l’on a fini, on merge la release dans develop ET dans master. **Le nom de la branche doit commencer par "release/"**.

# Develop

> :warning: Pas de dev sur cette branche

Branche de développement, c’est ici qu’on va tirer les branches pour travailler sur les features. Elle correspond à la version de développement.

# Hotfix

> :pencil2: On dev sur cette branche

Branche dédiée à la **correction de bugs de production**. On la tire de master, une fois le bug corrigé il faudra donc merger le hotfix dans master ET dans develop.

# Master

> :warning: Pas de dev sur cette branche

Branche principale est le miroir de la version de production.

# Schématisation

![image](uploads/c2d8c182d7ecde3ae3d3fbdd0da274e7/image.png)