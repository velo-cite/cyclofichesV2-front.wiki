# Installation de l'IDE

1.  Télécharger la dernière version de [VS Codium](https://vscodium.com) (version open source) ou [VS Code](https://code.visualstudio.com/Download) (version Microsoft)
2.  Démarrer l'application
3.  Dans "_Fichier_" > "_Open Folder..._", ouvrir le dossier du projet

# Configuration

## Installation des extensions

Dans le menu à gauche "_Extensions_", installer les extensions :
* Bracket Pair Colorizer
* CodeMetrics
* Debugger for Chrome
* Document This
* EditorConfig for VS Code
* ESLint
* GitLens
* Import Cost
* Prettier Code formatter
* vscode-icons

## Modification des paramètres communs

Le plus gros de la configuration commune est portée par les fichiers `.editorconfig` et `.prettierrc`.

## Paramétrage des "save actions" pour le formatage du code

1.  Dans le menu "*File*", cocher "*Auto Save*".

![image](uploads/a1cf992938c5bb31e03c7cc8f774aeb0/image.png)

2.  Dans "*File > Preferences > Settings*", accéder aux paramétrages de l'IDE. Modifier le type de auto save en "*onFocusChange*". Le fichier sera automatiquement enregistré dès qu'un autre fichier sera consulté.

![image](uploads/86f0dcfaa45ddab7e6c30e99b86da3c8/image.png)

3.  Toujours dans "*Settings*", dans "*Text Editor > Formatting*", cocher "*Format On Save*".

![image](uploads/f79a8a6a2cf98f85aa2da18fe181581e/image.png)

## Les linters

VS Code détecte automatiquement la configuration dans le fichier `.eslintrc.js` du dossier.

Les erreurs sont affichées directement dans le code ainsi que dans la console "_Problèmes_".

# Debug

## Configuration

### Dans Chrome

1.  Cliquer droit sur le raccourci de Chrome puis "_Propriétés_"
2.  Dans "_Cible_", ajouter `--remote-debugging-port=9222`

![image](uploads/557eb432a0c739f921723269225542c1/image.png)

Pour vérifier que le navigateur est bien configuré, accéder à l'adresse [localhost:9222](http://localhost:9222) qui liste les onglets ouverts et possiblement accessibles en debug.

### Dans VS Code

1.  Accéder au menu "_Déboguer_" (Ctrl+Shift+D ou View/Debug ou icone debug menu gauche)
2.  Cliquer sur la roue grise pour "_Configurer ou corriger 'launch.json'_"
3.  Choisir l'environnement "_Chrome_"
4.  Remplacer la configuration par défaut par celle-ci :

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "type": "chrome",
      "request": "attach",
      "name": "debug",
      "port": 9222,
      "url": "http://localhost:8080/*",
      "webRoot": "${workspaceFolder}/src",
      "breakOnLoad": true,
      "sourceMapPathOverrides": {
        "webpack:///./src/*": "${webRoot}/*"
      }
    },
  ]
}
```

> La configuration du debugger est enregistrée dans le fichier `launch.json` contenu dans le dossier `.vscode`.

## Utilisation

1.  Démarrer l'application avec `npm run serve`
2.  Dans Chrome, accéder à l'application à `localhost:8080` 
3.  Dans VS Code, accéder au menu "_Déboguer_"
4.  Cliquer sur la flèche verte pour "_Démarrer le débogage_"

![image](uploads/845751a21bc353243ec8201433c3cf65/image.png)

La barre en bas de VS Code devient orange, les breakpoints de VS Code fonctionnent désormais.