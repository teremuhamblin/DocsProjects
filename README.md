<p align="center">
 <img src="https://i.imgur.com/rSyq3MW.png" alt="Le Recueil de Documentation"></a>
</p>

<h3 align="center">Le Recueil de Documentation</h3>

---

<div align="center">

   [![Tweet](https://img.shields.io/twitter/url/https/shields.io.svg?style=social)](https://twitter.com/intent/tweet?text=%F0%9F%93%A2%20Various%20README%20templates%20and%20tips%20on%20writing%20high-quality%20documentation%20that%20people%20want%20to%20read.&url=https://github.com/race2infinity/The-Documentation-Compendium)

   [![Partager sur X](https://img.shields.io/badge/Partager-X-FF4500?logo=x&logoColor=white)](https://twitter.com/intent/tweet?text=%F0%9F%93%A2%20Mod%C3%A8les%20README%20et%20conseils%20pour%20une%20documentation%20de%20qualit%C3%A9&url=https%3A%2F%2Fgithub.com%2Fteremuhamblin%2FDocsPROJECTS)

   [![Partager sur Facebook](https://img.shields.io/badge/Partager-Facebook-FF4500?logo=facebook&logoColor=white)](https://www.facebook.com/sharer/sharer.php?u=https%3A%2F%2Fgithub.com%2Fteremuhamblin%2FDocsPROJECTS)

   [![Partager sur LinkedIn](https://img.shields.io/badge/Partager-LinkedIn-FF4500?logo=linkedin&logoColor=white)](https://www.linkedin.com/shareArticle?mini=true&url=https%3A%2F%2Fgithub.com%2Fteremuhamblin%2FDocsPROJECTS)

   [![Partager sur Reddit](https://img.shields.io/badge/Partager-Reddit-FF4500?logo=reddit&logoColor=white)](https://www.reddit.com/submit?url=https%3A%2F%2Fgithub.com%2Fteremuhamblin%2FDocsPROJECTS)

--- 
 
  [![Status](https://img.shields.io/badge/status-active-success.svg)]()
  [![GitHub Issues](https://img.shields.io/github/issues/teremuhamblin/DocsPROJECTS.svg)](https://github.com/teremuhamblin/DocsPROJECTS/issues)
  [![GitHub Pull Requests](https://img.shields.io/github/issues-pr/teremuhamblin/DocsPROJECTS.svg)](https://github.com/teremuhamblin/DocsPROJECTS/pulls)
  [![License](https://img.shields.io/badge/license-CC0-blue.svg)](http://creativecommons.org/publicdomain/zero/1.0/)

<!--   <a href="https://www.producthunt.com/posts/the-documentation-compendium?utm_source=badge-top-post-badge&utm_medium=badge&utm_souce=badge-the-documentation-compendium" target="_blank"><img src="https://api.producthunt.com/widgets/embed-image/v1/top-post-badge.svg?post_id=157965&theme=dark&period=daily" alt="The Documentation Compendium - Beautiful README templates that people want to read. | Product Hunt Embed" style="width: 250px; height: 54px;" width="250px" height="54px" /></a> -->

</div>

---

<p align = "center">💡 Divers modèles et conseils pour rédiger une documentation de haute qualité que les gens ont envie de lire.</p>

---

## Table des matières

- [Pourquoi devez-vous documenter votre projet](#why_document)
- [Bonnes pratiques](#best_practices)
- [Modèles](#templates)
- [L'art de la rédaction technique](#art)
  - [Rédacteurs techniques débutants](https://www.writethedocs.org/guide/#new-to-caring-about-documentation)
  - [Rédacteurs techniques expérimentés](https://www.writethedocs.org/guide/#experienced-documentarian)
  - [Documentation d'API](https://www.writethedocs.org/guide/#api-documentation)
  - [Ajouter des badges](https://github.com/badges/shields/blob/master/README.md#examples)
  - [Outils](https://www.writethedocs.org/guide/#tools-of-the-trade)
- [Programmes de rédaction technique](#programs)
- [Excellentes sources sur la rédaction technique](#sources)
- [Obtenir des retours](#feedback)
- [Remerciements](#acknowledgements)

---

## Pourquoi devez-vous documenter votre projet ? <a name = "why_document"></a>
```text
- Peu importe la qualité de votre logiciel :
   - Si la documentation n'est pas assez bonne, les gens ne l'utiliseront pas.
   - Et même si, pour une raison quelconque, ils sont obligés de l'utiliser, sans une bonne documentation, ils ne l'utiliseront pas de manière efficace ni de la façon dont vous le souhaiteriez.

> **LA MAJORITÉ DES PERSONNES JETTENT UN COUP D'ŒIL PUIS PARTENT** :
- Rendez votre projet attrayant pour qu'il leur soit plus facile de le mettre en favori (star) avant de partir. Plus vous avez d'étoiles, plus il est probable que des développeurs sérieux utilisent votre dépôt.

- Vous réutiliserez votre code dans 6 mois. Le code que vous avez écrit il y a 6 mois est souvent indiscernable d'un code écrit par quelqu'un d'autre.

- Vous voulez que les gens utilisent votre code car vous pensez qu'il pourrait leur être utile. Cependant, les gens doivent comprendre pourquoi votre code pourrait leur être utile avant de décider de l'utiliser.
   - Vous voulez que les gens contribuent. Si vous n'avez pas de documentation, vous passerez à côté de toute une catégorie de contributeurs.
   - Vous voulez devenir un meilleur rédacteur.
```

---

## Bonnes pratiques<a name = "best_practices"></a>
> **Choses à retenir :**
```markdown
- Adoptez un ton léger et amical. Considérez le lecteur comme quelqu'un qui n'a pas beaucoup de connaissances sur le sujet mais qui s'y intéresse vivement.
   - Restez concis.
   - Utilisez fréquemment des titres. Cela aère la lecture et permet souvent de créer des liens vers des informations spécifiques.

- Faites souvent des liens vers d'autres endroits de la documentation, mais uniquement pour des informations complémentaires.
   - Les lecteurs ne devraient pas avoir à naviguer entre plusieurs pages pour trouver une information précise.
   - Intégrez directement l'information essentielle et ajoutez un lien s'ils veulent en savoir plus.

- Utilisez autant que possible des extraits de code, des exemples de ligne de commande (CLI), etc. Montrez au lecteur ce que vous voulez dire.
   - Introduisez doucement un guide avant d'entrer dans les détails techniques. Cela donne du contexte et les lecteurs sont plus susceptibles de rester attentifs plus longtemps.
   - Il est toujours utile de décrire la fonctionnalité des différents fichiers de votre projet.
   - Utilisez toujours des pronoms épicènes (neutres en genre). Un pronom épicène est un pronom qui n'associe pas de genre à la personne dont on parle. Par exemple, en français, utiliser des formulations comme « la personne » ou « il ou elle » plutôt qu'un seul genre.

> **Choses à éviter :**
- Ne partez pas du principe que le lecteur connaît déjà le sujet. Si vous voulez toucher un large public, vous aurez des personnes aux profils très divers.

- N'utilisez pas d'expressions idiomatiques. Écrivez avec des termes plus formels et bien définis. Cela facilite la lecture pour les personnes non francophones et la traduction du contenu.

- N'alourdissez pas les explications avec des exemples trop détaillés.

- N'utilisez pas de termes offensants envers un groupe quelconque. Il n'y aura jamais de bonne raison de le faire.
```

---

## Modèles <a name = "templates"></a>
- [README](README.md)
- [Pull Request](.github/PULL_REQUEST_TEMPLATE.md)
- [Issues](.github/ISSUE_TEMPLATE/issue.md)
- [Contribuer](.github/CONTRIBUTING.md)
- [Code de conduite](.github/CODE_OF_CONDUCT.md)
- [Directives de codage](docs/CODING_GUIDELINES.md)
- [Structure de la base de code](docs//CODEBASE_STRUCTURE.md)
- [Journal des modifications](CHANGELOG.md)
- [TODO (À faire)](docs/TODO.md)

---

## L'art de la rédaction technique <a name = "art"></a>
- Lectures complémentaires sur la rédaction technique depuis [www.writethedocs.org](https://www.writethedocs.org)

- [Rédacteurs techniques débutants](https://www.writethedocs.org/guide/#new-to-caring-about-documentation)
- [Rédacteurs techniques expérimentés](https://www.writethedocs.org/guide/#experienced-documentarian)
- [Documentation d'API](https://www.writethedocs.org/guide/#api-documentation)
- [Ajouter des badges](https://github.com/badges/shields/blob/master/README.md#examples)
- [Outils](https://www.writethedocs.org/guide/#tools-of-the-trade)

---

## Programmes de rédaction technique <a name = "programs"></a>

1. [Google Season of Docs](https://developers.google.com/season-of-docs/)
2. [Une liste de projets open source offrant des opportunités de documentation bénévole](https://www.reddit.com/r/technicalwriting/comments/800a9a/a_list_of_open_source_projects_with_volunteer/)

---

## Excellentes sources sur la rédaction technique <a name = "sources"></a>

1. [r/technicalwriting](https://www.reddit.com/r/technicalwriting/)
2. [Mon processus de rédaction technique](https://amrutaranade.com/2018/03/07/my-writing-process/) - Amruta Ranade
3. [De développeur à rédacteur technique](https://www.reddit.com/r/technicalwriting/comments/a1x6c8/) - r/technicalwriting
4. [awesome-github-templates](https://github.com/devspace/awesome-github-templates) - devspace
5. [makeareadme](https://www.makeareadme.com/) - dguo
6. [Ce que personne ne vous dit sur la documentation](https://www.divio.com/blog/documentation/) - Daniele Procida
7. [3 composantes essentielles d'une grande documentation](https://dev.to/eli/3-essential-components-of-great-documentation-2cih) - Eli B
8. [Inspirer les techniciens à devenir d'excellents rédacteurs](http://cameronshorter.blogspot.com/2019/02/inspiring-techies-to-become-great.html) - Cameron Shorter
9. [Principes de rédaction de la documentation technique](http://cameronshorter.blogspot.com/2018/06/technical-documentation-writing.html) - Cameron Shorter
10. [Construire notre site de documentation sur platformOS — Partie 2 : Production de contenu et mises en page](https://www.platformos.com/blog/post/blog/building-our-documentation-site-on-platformos-part-2-content-production-and-layouts) - Diana Lakato
11. [Guide de style de la documentation développeur de Google](https://developers.google.com/style/) - Google
12. [Modèle de maturité des README](https://github.com/LappleApple/feedmereadmes/blob/master/README-maturity-model.md) - LappleApple
13. [Guide de style Markdown](http://www.cirosantilli.com/markdown-style-guide/) - Ciro Santilli

---

## Obtenir des retours <a name = "feedback"></a>

- [feedmereadmes](https://github.com/LappleApple/feedmereadmes) - Édition et retours gratuits sur vos README pour faire grandir vos projets open source. Consultez le modèle de maturité des README pour vous aider à avancer.
- [maintainer.io](https://maintainer.io/) - Standardisation et retours gratuits sur votre README si vous cliquez sur « Book an audit ».

---

## Remerciements <a name = "acknowledgements"></a>

1. [Documenter vos projets sur GitHub](https://guides.github.com/features/wikis/) - GitHub Guides
2. [documentation-handbook](https://github.com/jamiebuilds/documentation-handbook) - jamiebuilds
3. [Guide de la documentation](https://www.writethedocs.org/guide/) - Write the Docs

---

## P.S. <a name = "ps"></a>

- Ce dépôt est en développement actif. Si vous avez des améliorations ou des suggestions, veuillez ouvrir une [issue](https://github.com/teremuhamblin/DocsPROJECTS/issues/new/choose) ou soumettre une [Pull Request](.github/CONTRIBUTING.md).
- La page des [issues](https://github.com/teremuhamblin/DocsPROJECTS/issues) est un bon endroit à visiter si vous souhaitez prendre en charge une tâche. Elle contient une liste des fonctionnalités à implémenter prochainement.


<p xmlns:dct="http://purl.org/dc/terms/" xmlns:vcard="http://www.w3.org/2001/vcard-rdf/3.0#">
  <a rel="license"
     href="http://creativecommons.org/publicdomain/zero/1.0/">
    <img src="http://i.creativecommons.org/p/zero/1.0/88x31.png" style="border-style: none;" alt="CC0" />
  </a>
  <br />
  Dans la mesure permise par la loi,
  <a rel="dct:publisher"
     href="https://github.com/race2infinity/">
    <span property="dct:title">TheMadDoG.tmdg</span></a>
  a renoncé à tous les droits d'auteur et droits voisins ou connexes relatifs à
  <span property="dct:title">Le Recueil de Documentation</span>.
</p>
