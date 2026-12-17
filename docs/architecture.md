# Architecture éditoriale

DocsProjects est un recueil de documentation et de modèles, pas une application logicielle. Son organisation sépare l'orientation générale, les ressources détaillées, les modèles réutilisables et les règles de contribution.

## Composants

```mermaid
flowchart TD
    README["README.md<br/>Présentation et parcours de lecture"]
    Templates["templates/<br/>Modèles à adapter"]
    Guides["docs/<br/>Structure et règles éditoriales"]
    Community[".github/<br/>Contribution et gestion de communauté"]
    Lifecycle["CHANGELOG.md + ROADMAP.md<br/>Historique et évolutions"]

    README --> Templates
    README --> Guides
    README --> Community
    README --> Lifecycle
```

| Emplacement | Responsabilité |
| --- | --- |
| `README.md` | Expliquer la valeur du dépôt et orienter vers la bonne ressource. |
| `templates/` | Fournir des exemples de README réutilisables et adaptables. |
| `docs/` | Décrire l'organisation et les conventions rédactionnelles du dépôt. |
| `.github/` | Définir les règles de contribution, les formulaires et les contrôles automatisés. |
| `CHANGELOG.md`, `ROADMAP.md` | Tracer les changements publiés et les pistes d'évolution. |

## Principes de conception

- **Utilité avant décoration** : chaque section doit aider à comprendre, utiliser ou maintenir un projet.
- **Modèles adaptables** : les exemples signalent clairement les éléments à remplacer et n'imposent pas de technologie.
- **Références cohérentes** : les noms, liens et procédures doivent refléter les fichiers réellement présents.
- **Maintenance continue** : les contenus doivent être relus lorsque les pratiques, les outils ou le dépôt évoluent.
- **Accessibilité** : une structure claire et des formulations inclusives priment sur les effets visuels.

## Cycle de contribution

1. Une proposition ou un problème est décrit dans une issue.
2. Une pull request modifie les fichiers concernés et met à jour le journal des modifications si nécessaire.
3. Les contrôles automatisés vérifient la structure, les liens et la qualité Markdown.
4. Une personne mainteneuse relit le changement avant sa fusion.

Les étapes détaillées figurent dans le [guide de contribution](../.github/CONTRIBUTING.md).
