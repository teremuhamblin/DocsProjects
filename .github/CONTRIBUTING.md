# Guide de contribution

- Contribuer à The Documentation Compendium est assez simple. Ce document vous montre comment démarrer.

## Généralités
- La [Structure de la base de code](./CODEBASE_STRUCTURE.md) contient des informations détaillées sur la manière dont les différents fichiers de ce projet sont organisés.
- Veuillez vous assurer que toute modification que vous apportez est conforme aux [Directives de codage](./CODING_GUIDELINES.md) de ce dépôt.

## Soumettre des modifications

- Forkez le dépôt
  - <https://github.com/kylelobo/The-Documentation-Compendium/fork>
- Créez une nouvelle branche et nommez-la d'après ce que vous comptez faire :
  - Exemple :
    ````
    $ git checkout -b NOM_DE_BRANCHE
    ````
    Si vous obtenez une erreur, vous devrez peut-être d'abord récupérer fooBar en utilisant
    ````
    $ git remote update && git fetch
    ````
  - Utilisez une branche par correction / fonctionnalité
- Committez vos modifications
  - Veuillez fournir un message git qui explique ce que vous avez fait
  - Veuillez vous assurer que vos commits respectent les [conventions](https://gist.github.com/robertpainsi/b632364184e70900af4ab688decf6f53#file-commit-message-guidelines-md)
  - Commitez vers le dépôt forké
  - Exemple :
    ````
    $ git commit -am 'Ajout de quelques fooBar'
    ````
- Poussez vers la branche
  - Exemple :
    ````
    $ git push origin NOM_DE_BRANCHE
    ````
- Créez une pull request
  - Assurez-vous d'envoyer la PR vers la branche <code>fooBar</code>
  - Travis CI vous observe !

Si vous suivez ces instructions, votre PR atterrira en toute sécurité dans le dépôt principal !
