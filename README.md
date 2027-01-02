[![CI](https://github.com/teremuhamblin/DocsProjects/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/teremuhamblin/DocsProjects/actions/workflows/ci.yml)
[![Release](https://github.com/teremuhamblin/DocsProjects/actions/workflows/release.yml/badge.svg)](https://github.com/teremuhamblin/DocsProjects/actions/workflows/release.yml)

<div align="center">

# 📚 DocsProjects

### Le recueil de documentation

[![Version](https://img.shields.io/badge/version-1.1.0-2563EB?style=for-the-badge)](https://github.com/teremuhamblin/DocsProjects/releases)
[![CI](https://img.shields.io/github/actions/workflow/status/teremuhamblin/DocsProjects/ci.yml?branch=main&style=for-the-badge&label=CI)](https://github.com/teremuhamblin/DocsProjects/actions/workflows/ci.yml)
[![Licence](https://img.shields.io/badge/licence-GPL--3.0-green?style=for-the-badge)](LICENSE)
[![Langue](https://img.shields.io/badge/langue-Fran%C3%A7ais-0d1117?style=for-the-badge)](https://github.com/teremuhamblin/DocsProjects)

</div>

Des modèles et des repères pratiques pour créer une documentation claire, utile et facile à maintenir.

---

DocsProjects s'adresse aux personnes qui publient un projet, maintiennent un dépôt ou souhaitent contribuer à une documentation existante. Le contenu est principalement en français et s'applique à des projets de tailles et de technologies variées.

## Parcourir le dépôt

| Besoin | Ressource |
| --- | --- |
| Créer un README | [Modèles README](templates/README.md) |
| Choisir un modèle spécialisé | [Projet standard](templates/Standard.md), [minimal](templates/Minimal.md), [hackathon](templates/Hackathon.md), [bot](templates/Bot.md) ou [IoT](templates/IoT.md) |
| Comprendre l'organisation du dépôt | [Structure](docs/structure.md) |
| Comprendre les principes du projet | [Architecture éditoriale](docs/architecture.md) |
| Rédiger ou contribuer | [Guide de contribution](.github/CONTRIBUTING.md) |
| Voir les évolutions envisagées | [Feuille de route](ROADMAP.md) |
| Consulter les changements publiés | [Journal des modifications](CHANGELOG.md) |
| Signaler une vulnérabilité | [Politique de sécurité](.github/SECURITY.md) |

## Utiliser un modèle

1. Choisissez un fichier dans [`templates/`](templates/README.md) et copiez-le dans votre projet.
2. Remplacez les indications entre crochets par des informations vérifiées sur votre projet.
3. Supprimez les sections qui ne s'appliquent pas et ajoutez uniquement celles qui aident les personnes utilisatrices.
4. Vérifiez les liens, les commandes, les prérequis, les badges et la licence avant publication.

Les modèles sont des points de départ, pas des spécifications à remplir intégralement. N'annoncez pas une fonctionnalité, un statut, une licence ou une procédure qui n'existe pas.

## Principes de rédaction

- **Commencer par le besoin** : expliquez ce que fait le projet et à qui il s'adresse.
- **Faciliter le premier succès** : donnez les prérequis et un parcours de démarrage vérifiable.
- **Être précis** : préférez des exemples exécutables, des termes définis et des liens pertinents.
- **Rester accessible** : structurez le texte avec des titres descriptifs, des paragraphes courts et un langage inclusif.
- **Maintenir la documentation** : corrigez-la avec le projet et retirez les informations périmées.

Pour approfondir, consultez le [guide de rédaction technique de Write the Docs](https://www.writethedocs.org/guide/) et le [guide de style pour les développeurs de Google](https://developers.google.com/style).

## Contribuer

Les corrections, suggestions et nouveaux modèles sont les bienvenus. Consultez le [guide de contribution](.github/CONTRIBUTING.md), puis ouvrez une [issue](https://github.com/teremuhamblin/DocsProjects/issues/new/choose) ou une pull request.

Les vérifications automatisées contrôlent notamment les liens et la qualité Markdown. Les détails sont visibles dans les [workflows GitHub Actions](.github/workflows/).

## Licence

Le contenu de ce dépôt est distribué sous licence [GNU General Public License v3.0](LICENSE). Consultez le texte de la licence pour connaître les droits et obligations applicables.

## 🧪 Exemples vérifiables

- Toute commande citée dans un modèle doit avoir été exécutée telle quelle, depuis un clone propre, avant publication.
- Indiquer les prérequis et versions à côté de l'exemple, pas seulement dans une page séparée.
- Préférer des liens relatifs vers les fichiers du dépôt : ils survivent aux renommages de branche et sont contrôlés par le vérificateur de liens.
- Lorsqu'un exemple produit une sortie, montrer la sortie attendue pour que le lecteur puisse confirmer qu'il obtient le même résultat.
