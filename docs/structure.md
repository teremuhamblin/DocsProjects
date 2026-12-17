# Structure du dépôt

Ce guide décrit l'organisation actuelle du dépôt. Les liens et noms de fichiers sont écrits avec la casse exacte utilisée dans Git.

```text
DocsProjects/
├── README.md
├── CHANGELOG.md
├── LICENSE
├── ROADMAP.md
├── .markdownlint-cli2.jsonc
├── lychee.toml
├── .github/
│   ├── CODE_OF_CONDUCT.md
│   ├── CONTRIBUTING.md
│   ├── FUNDING.yml
│   ├── PULL_REQUEST_TEMPLATE.md
│   ├── SECURITY.md
│   ├── dependabot.yml
│   ├── ISSUE_TEMPLATE/
│   └── workflows/
├── docs/
│   ├── architecture.md
│   ├── structure.md
│   ├── CODEBASE_STRUCTURE.md
│   ├── CODING_GUIDELINES.md
│   └── TODO.md
└── templates/
    ├── README.md
    ├── Minimal.md
    ├── Standard.md
    ├── Hackathon.md
    ├── Bot.md
    └── IoT.md
```

## Où contribuer ?

| Type de changement | Emplacement |
| --- | --- |
| Présentation et liens principaux | `README.md` |
| Modèles de documentation | `templates/` |
| Principes, structure et repères | `docs/` |
| Signalement, sécurité ou contribution | `.github/` |
| Changements notables et pistes futures | `CHANGELOG.md`, `ROADMAP.md` |
| Contrôles automatisés | `.github/workflows/` et fichiers de configuration à la racine |

Les répertoires `docs/` et `templates/` contiennent des contenus distincts : les guides expliquent le dépôt, tandis que les modèles sont destinés à être copiés et adaptés à d'autres projets.
