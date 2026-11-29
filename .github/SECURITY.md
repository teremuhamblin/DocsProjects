<h1 align="center">🔒 Politique de sécurité</h1>
<p align="center">DocsPROJECTS · Le Recueil de Documentation · <code>v1.0 Stable</code></p>

<div align="center">

[![Sécurité](https://img.shields.io/badge/Sécurité-signalement%20privé-FF4500?style=for-the-badge&labelColor=0D1117&logo=github&logoColor=white)](https://github.com/teremuhamblin/DocsPROJECTS/security/advisories/new)
[![Dependabot](https://img.shields.io/badge/Dependabot-actif-FF4500?style=flat-square&labelColor=0D1117&logo=dependabot&logoColor=white)](dependabot.yml)
[![Licence](https://img.shields.io/badge/Licence-CC0-FF4500?style=flat-square&labelColor=0D1117)](http://creativecommons.org/publicdomain/zero/1.0/)

</div>

Merci de contribuer à la sécurité de DocsPROJECTS. Ce document explique comment signaler une vulnérabilité de manière responsable.

---

## 🧭 Sommaire

- [📦 Versions prises en charge](#versions-prises-en-charge)
- [🎯 Périmètre](#périmètre)
- [📨 Signaler une vulnérabilité](#signaler-une-vulnérabilité)
- [⏱️ Délais de traitement](#délais-de-traitement)
- [🛡️ Mesures en place](#mesures-en-place)
- [✅ Bonnes pratiques](#bonnes-pratiques)
- [⚖️ Divulgation responsable](#divulgation-responsable)

---

## 📦 Versions prises en charge

| Version | Statut | Correctifs de sécurité |
|---------|:------:|:----------------------:|
| `v1.1.0-rc.1` (pré-version) | 🚧 En préparation | ✅ |
| `v1.0` | ✅ Stable | ✅ |
| Versions antérieures | ❌ Non publiées | ❌ |

> [!NOTE]
> Seule la dernière version stable et la pré-version en cours reçoivent des correctifs. Une fois la `v1.1.0` publiée, ce tableau sera mis à jour.

## 🎯 Périmètre

DocsPROJECTS est un dépôt de **documentation** (fichiers Markdown, modèles, configuration GitHub). Voici ce que couvre cette politique.

| ✅ Dans le périmètre | ❌ Hors périmètre |
|---------------------|-------------------|
| Lien malveillant ou redirection suspecte dans un fichier | Fautes d'orthographe, liens simplement cassés (utilisez une [issue](https://github.com/teremuhamblin/DocsPROJECTS/issues/new/choose)) |
| Secret ou donnée personnelle publié par erreur (jeton, clé, e-mail) | Vulnérabilités des services tiers (GitHub, shields.io, imgur, etc.) |
| Faille dans un workflow GitHub Actions ou une configuration (`dependabot.yml`, `FUNDING.yml`) | Failles des projets cités en exemple dans les modèles |
| Script ou commande dangereux dans un modèle ou un exemple | Demandes d'aide générale sur la sécurité |
| Dépendance vulnérable détectée dans le dépôt | |

## 📨 Signaler une vulnérabilité

> [!WARNING]
> **N'ouvrez pas d'issue publique** pour un problème de sécurité. Cela exposerait la faille avant sa correction.

### Méthode recommandée : signalement privé GitHub

1. Ouvrez l'onglet [**Security**](https://github.com/teremuhamblin/DocsPROJECTS/security) du dépôt.
2. Cliquez sur **Report a vulnerability** (ou ouvrez directement le [formulaire de signalement](https://github.com/teremuhamblin/DocsPROJECTS/security/advisories/new)).
3. Remplissez le formulaire en suivant le modèle ci-dessous.

### Autre méthode : contact direct

Si le signalement privé n'est pas disponible, contactez la personne mainteneuse via son profil [@teremuhamblin](https://github.com/teremuhamblin) en demandant un canal privé, sans détailler la faille dans un message public.

### 📝 Contenu du signalement

```markdown
**Résumé** : description courte du problème
**Fichier ou lien concerné** : chemin, ligne ou URL
**Type** : lien malveillant / secret exposé / workflow / autre
**Étapes pour reproduire** :
1. …
2. …
**Impact potentiel** : qui est concerné et comment
**Correctif proposé** (facultatif) : …
**Captures d'écran ou preuves** (facultatif) : …
```

## ⏱️ Délais de traitement

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#FF4500','primaryTextColor':'#FFFFFF','lineColor':'#FF4500'}}}%%
flowchart LR
    A["📨 Signalement"] --> B["📬 Accusé de réception"]
    B --> C["🔍 Analyse"]
    C --> D{"Faille confirmée ?"}
    D -->|"Oui"| E["🛠️ Correctif"]
    D -->|"Non"| F["💬 Réponse motivée"]
    E --> G["🚀 Publication"]
    G --> H["🙏 Remerciements"]
```

| Étape | Délai visé |
|-------|:----------:|
| 📬 Accusé de réception | 72 heures |
| 🔍 Première analyse | 7 jours |
| 🛠️ Correctif ou réponse motivée | 30 jours |

> [!NOTE]
> Ces délais sont des objectifs raisonnables pour un projet maintenu bénévolement, pas des engagements contractuels.

## 🛡️ Mesures en place

- 📦 **Dependabot** met à jour chaque semaine les GitHub Actions utilisées par le dépôt (voir [`dependabot.yml`](dependabot.yml)).
- 🔗 **Vérification des liens** et **lint Markdown** : prévus dans la v1.1 pour repérer les liens suspects ou cassés.
- 👀 **Relecture** obligatoire de chaque Pull Request avant fusion (voir [CONTRIBUTING.md](CONTRIBUTING.md)).

## ✅ Bonnes pratiques

Avant de contribuer, vérifiez que votre modification :

- [ ] ne contient aucun mot de passe, jeton, clé d'API ou adresse e-mail privée
- [ ] ne renvoie pas vers un site que vous n'avez pas vérifié
- [ ] ne propose pas de commande destructrice sans avertissement explicite
- [ ] utilise `https://` plutôt que `http://` quand le site le permet

> [!TIP]
> Vous avez publié un secret par erreur ? Révoquez-le immédiatement chez le service concerné, puis signalez-le en privé. Supprimer le fichier ne suffit pas : l'historique Git conserve l'information.

## ⚖️ Divulgation responsable

- 🤝 Laissez un délai raisonnable pour corriger avant toute publication.
- 🚫 N'accédez pas à des données qui ne vous appartiennent pas et ne dégradez pas le service.
- 🙏 Avec votre accord, votre nom sera cité dans les remerciements et le [journal des modifications](../CHANGELOG.md) après correction.

---

<p align="center">Merci de protéger la communauté DocsPROJECTS ! 🧡</p>
<p align="center"><sub>📅 Dernière mise à jour : 2026-11-29 · ✍️ DocsPROJECTS · v1.0 Stable</sub></p>
