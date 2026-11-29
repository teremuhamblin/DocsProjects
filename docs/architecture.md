<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://i.imgur.com/rSyq3MW.png">
    <source media="(prefers-color-scheme: light)" srcset="https://i.imgur.com/rSyq3MW.png">
    <img src="https://i.imgur.com/rSyq3MW.png" alt="Le Recueil de Documentation" width="200">
  </picture>
</p>

<h1 align="center">🏛️ Architecture – DocsPROJECTS</h1>
<p align="center"><code>v1.0 Stable</code> · Le Recueil de Documentation</p>

<div align="center">

[![Version](https://img.shields.io/badge/version-v1.0%20Stable-2ea44f.svg)]()
[![Docs](https://img.shields.io/badge/type-documentation-0A66C2.svg)]()
[![Licence](https://img.shields.io/badge/licence-CC0-lightgrey.svg)](http://creativecommons.org/publicdomain/zero/1.0/)

</div>

---

## 🧭 Sommaire opérationnel

| # | Section | Objectif | Pour qui ? |
|---|---------|----------|------------|
| 1 | [🎯 Vision](#vision) | Comprendre le but du dépôt | Tout le monde |
| 2 | [🧱 Principes](#principes) | Connaître les règles de conception | Mainteneurs |
| 3 | [🗺️ Vue d'ensemble](#vue-densemble) | Visualiser les composants | Contributeurs |
| 4 | [🔄 Flux de contribution](#flux-de-contribution) | Savoir comment proposer un changement | Contributeurs |
| 5 | [🚀 Cycle de release](#cycle-de-release) | Publier une version | Mainteneurs |
| 6 | [🤖 Automatisation](#automatisation) | Comprendre les fichiers `.github/` | Mainteneurs |
| 7 | [🎨 Thème et typographie](#thème-et-typographie) | Garder un style homogène | Rédacteurs |
| 8 | [✅ Checklist](#checklist-de-qualité) | Valider avant publication | Tout le monde |

> 💡 **Astuce** : utilisez <kbd>Ctrl</kbd> + <kbd>F</kbd> pour retrouver un terme, ou le sommaire automatique de GitHub (icône ☰ en haut à droite du fichier).

---

## 🎯 Vision
DocsPROJECTS rassemble des **modèles** et des **conseils** pour rédiger une documentation de haute qualité que les gens ont envie de lire. Le dépôt est en français, sous licence CC0.

## 🧱 Principes
- 📖 **Lisibilité d'abord** : ton clair, phrases courtes, titres fréquents.
- 🔗 **Liens utiles** : l'information essentielle est intégrée, les liens servent au complément.
- 🌍 **Inclusivité** : langage épicène, pas d'expressions idiomatiques.
- 🧩 **Modularité** : un fichier = un sujet.
- 🔒 **Stabilité** : la v1.0 évolue par versions, tracées dans le [journal des modifications](../CHANGELOG.md).

## 🗺️ Vue d'ensemble

```mermaid
flowchart TD
    A[📄 README.md<br/>Page d'accueil] --> B[📚 docs/]
    A --> C[⚙️ .github/]
    A --> D[📝 CHANGELOG.md]
    A --> E[✅ TODO.md]
    B --> B1[ARCHITECTURE.md]
    B --> B2[STRUCTURE.md]
    B --> B3[CODING_GUIDELINES.md]
    B --> B4[templates/]
    C --> C1[ISSUE_TEMPLATE/]
    C --> C2[PULL_REQUEST_TEMPLATE.md]
    C --> C3[FUNDING.yml]
    C --> C4[dependabot.yml]
```

| Couche | Rôle | Emplacement |
|--------|------|-------------|
| 🏠 Accueil | Présenter et orienter | `README.md` |
| 📚 Référence | Guides détaillés | `docs/` |
| 🧪 Modèles | README projet, hackathon, bot, IoT | `docs/templates/` |
| 🤖 Automatisation | Issues, PR, financement, dépendances | `.github/` |
| 🕓 Historique | Versions et tâches | `CHANGELOG.md`, `TODO.md` |

## 🔄 Flux de contribution

1. 🍴 Créer un fork du dépôt.
2. 🌿 Créer une branche : `docs/nom-du-sujet`.
3. ✍️ Modifier ou ajouter le fichier concerné.
4. 🔍 Vérifier la [checklist](#checklist-de-qualité).
5. 📬 Ouvrir une Pull Request liée à une issue.
6. 👀 Attendre la relecture, puis la fusion.

## 🚀 Cycle de release

| Étape | Action | Résultat |
|-------|--------|----------|
| 1️⃣ | Clore les issues du milestone | Milestone terminé |
| 2️⃣ | Mettre à jour `CHANGELOG.md` | Version datée |
| 3️⃣ | Créer le tag `v1.0` | Tag sur `main` |
| 4️⃣ | Publier la release | Notes de version |

Le versionnage suit le [Versionnage sémantique](http://semver.org/) : `MAJOR.MINOR.PATCH`.

## 🤖 Automatisation

- 💸 `FUNDING.yml` : affiche le bouton « Sponsor ».
- 📦 `dependabot.yml` : met à jour les GitHub Actions chaque semaine.
- 🎫 `ISSUE_TEMPLATE/` : formulaire d'issue en français.
- 🔀 `PULL_REQUEST_TEMPLATE.md` : checklist de relecture.

## 🎨 Thème et typographie

| Élément | Convention |
|---------|------------|
| 🌗 Thème | Images adaptées au mode clair et sombre avec `<picture>` |
| 🔤 Titres | `#` pour le titre, `##` pour les sections, 1 emoji en début de titre |
| 💻 Code | Blocs ``` avec langage indiqué (`bash`, `yaml`, `markdown`) |
| ⌨️ Touches | `<kbd>Ctrl</kbd>` |
| 📌 Notes | Citations `>` avec emoji (💡 astuce, ⚠️ attention, ℹ️ info) |
| 🎨 Couleurs | Badges : vert `2ea44f`, bleu `0A66C2`, orange `FF8C00` |

## ✅ Checklist de qualité
- [x] Titre clair et emoji cohérent
- [x] Sommaire à jour
- [x] Liens testés
- [x] Langage inclusif et formel
- [x] Entrée ajoutée au `CHANGELOG.md`

---

<p align="center"><sub>📅 Dernière mise à jour : 2026-11-29 · ✍️ DocsPROJECTS</sub></p>
