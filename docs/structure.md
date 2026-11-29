<h1 align="center">🗂️ Structure – DocsPROJECTS</h1>
<p align="center"><code>v1.0 Stable</code> · Organisation des fichiers et dossiers</p>

---

## 🧭 Sommaire opérationnel

- [🌳 Arborescence](#arborescence)
- [📋 Rôle de chaque fichier](#rôle-de-chaque-fichier)
- [📏 Conventions de nommage](#conventions-de-nommage)
- [📍 Où placer un nouveau fichier ?](#où-placer-un-nouveau-fichier-)
- [🔗 Liens à vérifier](#liens-à-vérifier)
- [🛠️ Maintenance](#maintenance)

---

## 🌳 Arborescence

```text
DocsPROJECTS/
├── 📄 README.md                    # Page d'accueil
├── 📝 CHANGELOG.md                 # Journal des modifications
├── ✅ TODO.md                      # Tâches à venir
├── ⚖️ LICENSE                      # Licence CC0
├── 📁 .github/
│   ├── 💸 FUNDING.yml
│   ├── 📦 dependabot.yml
│   ├── 🤝 CONTRIBUTING.md
│   ├── 📜 CODE_OF_CONDUCT.md
│   ├── 🔀 PULL_REQUEST_TEMPLATE.md
│   └── 📁 ISSUE_TEMPLATE/
│       └── 🎫 issue.md
└── 📁 docs/
    ├── 🏛️ ARCHITECTURE.md
    ├── 🗂️ STRUCTURE.md
    ├── 📐 CODING_GUIDELINES.md
    ├── 🧱 CODEBASE_STRUCTURE.md
    └── 📁 templates/
        ├── 🧩 README_PROJET.md
        ├── 🏆 README_HACKATHON.md
        ├── 🤖 README_BOT.md
        └── 📡 IoT.md
```

## 📋 Rôle de chaque fichier

| Fichier | Rôle | Priorité |
|---------|------|----------|
| `README.md` | Présenter le projet et orienter | 🔴 Essentiel |
| `CHANGELOG.md` | Tracer chaque version | 🔴 Essentiel |
| `LICENSE` | Définir les droits d'usage | 🔴 Essentiel |
| `CONTRIBUTING.md` | Expliquer comment contribuer | 🟠 Recommandé |
| `CODE_OF_CONDUCT.md` | Fixer les règles de comportement | 🟠 Recommandé |
| `ISSUE_TEMPLATE/` | Structurer les signalements | 🟠 Recommandé |
| `FUNDING.yml` | Afficher le bouton « Sponsor » | 🟢 Optionnel |
| `dependabot.yml` | Automatiser les mises à jour | 🟢 Optionnel |

## 📏 Conventions de nommage

- 🔠 Fichiers de gouvernance en **MAJUSCULES** : `README.md`, `CHANGELOG.md`.
- 🔡 Dossiers en **minuscules** : `docs/`, `templates/`.
- ➖ Pas d'espaces ni d'accents dans les noms de fichiers : utilisez `_` ou `-`.
- 🏷️ Branches : `docs/sujet`, `fix/lien-casse`.
- 🔖 Tags : `v1.0`, `v1.1`.

## 📍 Où placer un nouveau fichier ?

| Type de contenu | Emplacement |
|-----------------|-------------|
| Présentation générale | Racine |
| Guide détaillé | `docs/` |
| Modèle réutilisable | `docs/templates/` |
| Configuration GitHub | `.github/` |
| Images et logos | `docs/assets/` |

## 🔗 Liens à vérifier

- ⚠️ `docs//CODEBASE_STRUCTURE.md` : supprimer le double slash.
- ⚠️ `.github/ISSUE_TEMPLATES.md` : le dossier officiel est `.github/ISSUE_TEMPLATE/`.
- ⚠️ `#deployment` : vérifier que la section existe dans chaque modèle.

## 🛠️ Maintenance

1. 🔍 Vérifier les liens avant chaque release.
2. 🗒️ Mettre à jour `CHANGELOG.md` à chaque changement notable.
3. 🧹 Archiver les modèles obsolètes dans `docs/archive/`.
4. 🏷️ Rattacher chaque issue au bon milestone.

---

<p align="center"><sub>📅 Dernière mise à jour : 2026-11-29 · ✍️ DocsPROJECTS</sub></p>
