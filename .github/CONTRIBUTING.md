<h1 align="center">🤝 Guide de contribution</h1>
<p align="center">DocsPROJECTS · Le Recueil de Documentation · <code>v1.0 Stable</code></p>

<div align="center">

[![Contributions](https://img.shields.io/badge/Contributions-bienvenues-FF4500?style=for-the-badge&labelColor=0D1117)](https://github.com/teremuhamblin/DocsPROJECTS/pulls)
[![Licence](https://img.shields.io/badge/Licence-CC0-FF4500?style=for-the-badge&labelColor=0D1117)](http://creativecommons.org/publicdomain/zero/1.0/)
[![SemVer](https://img.shields.io/badge/SemVer-2.0.0-FF4500?style=flat-square&labelColor=0D1117)](http://semver.org/)

</div>

Merci de l'intérêt que vous portez à DocsPROJECTS ! 🎉 Ce guide explique comment signaler un problème, proposer une amélioration ou soumettre une modification de façon claire et efficace.

---

## 🧭 Sommaire

| # | Section | Objectif |
|:-:|---------|----------|
| 1 | [📜 Code de conduite](#code-de-conduite) | Respecter la communauté |
| 2 | [🎯 Comment contribuer](#comment-contribuer) | Choisir un type de contribution |
| 3 | [🎫 Signaler ou proposer](#signaler-ou-proposer) | Ouvrir une issue |
| 4 | [🚀 Soumettre une modification](#soumettre-une-modification) | Fork, branche, Pull Request |
| 5 | [✍️ Conventions](#conventions) | Branches, commits, rédaction |
| 6 | [🕓 Journal des modifications](#journal-des-modifications) | Documenter votre changement |
| 7 | [✅ Checklist](#checklist-avant-envoi) | Valider avant l'envoi |
| 8 | [👀 Relecture](#relecture-et-fusion) | Comprendre le processus |
| 9 | [❓ Aide](#besoin-daide-) | Poser une question |

---

## 📜 Code de conduite

En participant à ce projet, vous vous engagez à respecter le [Code de conduite](CODE_OF_CONDUCT.md). Soyez courtois, constructif et inclusif.

> [!IMPORTANT]
> Les propos offensants envers un groupe ou une personne ne sont jamais acceptés.

## 🎯 Comment contribuer

| Type | Exemple | Où ? |
|------|---------|------|
| 🐛 Corriger | Faute, lien cassé, traduction incorrecte | [Issue](https://github.com/teremuhamblin/DocsPROJECTS/issues/new/choose) puis Pull Request |
| 💡 Améliorer | Reformuler une section, enrichir un modèle | Pull Request |
| 🧩 Ajouter | Nouveau modèle (API, bibliothèque, mobile) | Issue de proposition, puis Pull Request |
| 📚 Référencer | Nouvelle source ou ressource de rédaction technique | Pull Request |
| 🌍 Traduire | Traduction complémentaire | Issue, puis Pull Request |
| ⭐ Soutenir | Mettre une étoile, partager le projet | [Page du dépôt](https://github.com/teremuhamblin/DocsPROJECTS) |

> [!TIP]
> Pas d'idée ? Consultez la [feuille de route](../ROADMAP.md) et les [issues ouvertes](https://github.com/teremuhamblin/DocsPROJECTS/issues) pour prendre une tâche en charge.

## 🎫 Signaler ou proposer

1. 🔍 Vérifiez qu'aucune [issue similaire](https://github.com/teremuhamblin/DocsPROJECTS/issues) n'existe déjà.
2. 📝 Ouvrez une [nouvelle issue](https://github.com/teremuhamblin/DocsPROJECTS/issues/new/choose) avec le modèle fourni.
3. 🎯 Donnez un titre précis, par exemple `[Docs] Lien cassé dans la section Modèles`.
4. 📎 Indiquez le fichier, la ligne ou le lien concerné, et la solution proposée si vous en avez une.

## 🚀 Soumettre une modification

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#FF4500','primaryTextColor':'#FFFFFF','lineColor':'#FF4500'}}}%%
flowchart LR
    A["🍴 Fork"] --> B["🌿 Branche"]
    B --> C["✍️ Modification"]
    C --> D["✅ Vérifications"]
    D --> E["🔀 Pull Request"]
    E --> F{"👀 Relecture"}
    F -->|"Validée"| G["🎉 Fusion"]
    F -->|"À corriger"| C
```

### Étapes détaillées

1. **Forkez** le dépôt depuis le bouton « Fork » de GitHub.
2. **Clonez** votre fork :

   ```bash
   git clone https://github.com/VOTRE_COMPTE/DocsPROJECTS.git
   cd DocsPROJECTS
   ```

3. **Ajoutez** le dépôt d'origine pour rester à jour :

   ```bash
   git remote add upstream https://github.com/teremuhamblin/DocsPROJECTS.git
   git fetch upstream
   ```

4. **Créez une branche** à partir de `main` :

   ```bash
   git checkout -b docs/nom-du-sujet upstream/main
   ```

5. **Modifiez** les fichiers, puis **enregistrez** vos changements :

   ```bash
   git add .
   git commit -m "docs: corrige le lien vers CODEBASE_STRUCTURE"
   ```

6. **Poussez** votre branche :

   ```bash
   git push origin docs/nom-du-sujet
   ```

7. **Ouvrez une Pull Request** vers `main` et liez l'issue concernée (`Closes #12`).

> [!NOTE]
> Une Pull Request par sujet. Les petites modifications ciblées sont relues plus vite.

## ✍️ Conventions

### 🌿 Branches

| Préfixe | Usage | Exemple |
|---------|-------|---------|
| `docs/` | Contenu et rédaction | `docs/modele-api` |
| `fix/` | Correction (lien, faute) | `fix/lien-casse` |
| `feat/` | Nouveau fichier ou fonctionnalité | `feat/contributing` |
| `ci/` | Automatisation GitHub | `ci/lint-markdown` |

### 💬 Messages de commit

Format : `type: description courte à l'impératif`

| Type | Signification |
|------|---------------|
| `docs` | Contenu de documentation |
| `fix` | Correction |
| `feat` | Ajout |
| `style` | Mise en forme sans changement de sens |
| `ci` | Configuration GitHub (Actions, Dependabot) |
| `chore` | Maintenance |

### 📝 Règles de rédaction

Elles reprennent les [bonnes pratiques du README](../README.md#best_practices) :

- ✅ Ton clair, amical et concis, avec des titres fréquents.
- ✅ Information essentielle intégrée, liens uniquement pour aller plus loin.
- ✅ Exemples de code et de ligne de commande quand c'est utile.
- ✅ Pronoms et formulations épicènes.
- ❌ Pas d'expressions idiomatiques ni de termes offensants.
- ❌ Pas de supposition sur les connaissances du lecteur.

### 🏷️ Format Markdown

- Un seul titre `#` par fichier, puis une hiérarchie `##`, `###`.
- Blocs de code avec le langage indiqué (`bash`, `yaml`, `markdown`).
- Noms de fichiers sans espace ni accent, en `MAJUSCULES` pour les fichiers de gouvernance.
- Liens relatifs pour les fichiers du dépôt (`docs/STRUCTURE.md`) et sans double slash.
- Ancres existantes conservées pour ne pas casser les liens internes.

## 🕓 Journal des modifications

Tout changement notable doit être ajouté dans la section `[Non publié]` du [CHANGELOG](../CHANGELOG.md), sous la bonne catégorie :

| Catégorie | Usage |
|-----------|-------|
| `Ajouté` | Nouvelle fonctionnalité ou nouveau fichier |
| `Modifié` | Changement d'un contenu existant |
| `Corrigé` | Correction d'erreur |

Indiquez le niveau de version concerné, selon le [Versionnage sémantique](http://semver.org/) :

- `MAJOR` : changement qui casse la compatibilité (restructuration majeure).
- `MINOR` : ajout rétrocompatible (nouveau modèle, nouveau guide).
- `PATCH` : correction rétrocompatible (faute, lien).

Exemple :

```markdown
### Corrigé
- PATCH Lien `docs//CODEBASE_STRUCTURE.md` (double slash).
```

## ✅ Checklist avant envoi

- [ ] J'ai lu le [Code de conduite](CODE_OF_CONDUCT.md)
- [ ] Ma branche est à jour avec `main`
- [ ] Mon changement répond à une issue (ou en crée une)
- [ ] J'ai relu mon texte (orthographe, ton, langage inclusif)
- [ ] J'ai testé tous les liens modifiés ou ajoutés
- [ ] Mes diagrammes Mermaid s'affichent correctement dans l'aperçu GitHub
- [ ] J'ai mis à jour le `CHANGELOG.md`
- [ ] J'ai mis à jour le `README.md` ou la `ROADMAP.md` si nécessaire

> [!TIP]
> Quand elles seront en place (prévues dans la v1.1), les Actions GitHub de vérification des liens et de `markdownlint` s'exécuteront automatiquement sur votre Pull Request. En local, vous pouvez utiliser [markdownlint](https://github.com/DavidAnson/markdownlint) et [lychee](https://github.com/lycheeverse/lychee).

## 👀 Relecture et fusion

1. 🤖 Les vérifications automatiques s'exécutent (liens, style).
2. 👀 Une personne mainteneuse relit votre Pull Request, en général sous quelques jours.
3. 💬 Des modifications peuvent être demandées : poussez-les sur la même branche.
4. 🎉 Une fois validée, la Pull Request est fusionnée et l'issue liée est fermée.
5. 🚀 Votre contribution paraît dans la prochaine release, mentionnée dans le [journal des modifications](../CHANGELOG.md).

> [!WARNING]
> Ne modifiez pas les tags ni les releases existants. Toute correction passe par une nouvelle version.

## ⚖️ Licence

Le projet est placé dans le domaine public sous [CC0](http://creativecommons.org/publicdomain/zero/1.0/). En contribuant, vous acceptez que votre contribution soit publiée sous cette même licence.

## ❓ Besoin d'aide ?

- 🎫 Ouvrez une [issue](https://github.com/teremuhamblin/DocsPROJECTS/issues/new/choose) avec le label `question`.
- 🗺️ Consultez la [feuille de route](../ROADMAP.md) et la [structure du dépôt](../docs/STRUCTURE.md).
- 🏛️ Lisez l'[architecture](../docs/ARCHITECTURE.md) pour comprendre l'organisation générale.

---

<p align="center">Merci de contribuer à rendre la documentation meilleure ! 🧡</p>
<p align="center"><sub>📅 Dernière mise à jour : 2026-11-29 · ✍️ DocsPROJECTS · v1.0 Stable</sub></p>
