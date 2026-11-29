<p align="center">
  <a href="" rel="noopener">
 <img width=200px height=200px src="https://i.imgur.com/FxL5qM0.jpg" alt="Logo du bot"></a>
</p>

<h3 align="center">Nom du bot</h3>

<div align="center">

  [![Status](https://img.shields.io/badge/status-active-success.svg)]()
  [![Platform](https://img.shields.io/badge/platform-reddit-orange.svg)](https://www.reddit.com/user/Wordbook_Bot)
  [![GitHub Issues](https://img.shields.io/github/issues/kylelobo/The-Documentation-Compendium.svg)](https://github.com/kylelobo/The-Documentation-Compendium/issues)
  [![GitHub Pull Requests](https://img.shields.io/github/issues-pr/kylelobo/The-Documentation-Compendium.svg)](https://github.com/kylelobo/The-Documentation-Compendium/pulls)
  [![License](https://img.shields.io/badge/license-MIT-blue.svg)](/LICENSE)

</div>

---

<p align="center"> 🤖 Quelques lignes décrivant ce que fait votre bot.
    <br> 
</p>

## 📝 Table des matières
+ [À propos](#about)
+ [Démo / Fonctionnement](#demo)
+ [Comment ça marche](#working)
+ [Utilisation](#usage)
+ [Pour commencer](#getting_started)
+ [Déployer votre propre bot](#deployment)
+ [Technologies utilisées](#built_using)
+ [TODO](../TODO.md)
+ [Contribuer](../CONTRIBUTING.md)
+ [Auteurs](#authors)
+ [Remerciements](#acknowledgement)

## 🧐 À propos <a name = "about"></a>
Rédigez un ou deux paragraphes décrivant l'objectif de votre bot.

## 🎥 Démo / Fonctionnement <a name = "demo"></a>
![Fonctionnement](https://media.giphy.com/media/20NLMBm0BkUOwNljwv/giphy.gif)

## 💭 Comment ça marche <a name = "working"></a>

Le bot extrait d'abord le mot du commentaire, puis récupère les définitions, la nature grammaticale, un exemple et la source depuis l'API de l'Oxford Dictionary.

Si le mot n'existe pas dans l'Oxford Dictionary, l'API Oxford renvoie une réponse 404, et le bot tente alors de récupérer des résultats depuis l'API d'Urban Dictionary.

Le bot utilise l'API Pushshift pour récupérer les commentaires, le module PRAW pour y répondre, et Heroku comme serveur.

Le bot est entièrement écrit en Python 3.6.

## 🎈 Utilisation <a name = "usage"></a>
Pour utiliser le bot, saisissez : **!dict mot**
- La première partie, c'est-à-dire « !dict », **n'est pas** sensible à la casse.

- Le bot vous répondra alors par un commentaire contenant la définition du mot selon l'Oxford Dictionary (ou l'Urban Dictionary si le mot n'existe pas dans l'Oxford Dictionary).

### Exemple :

> !dict what is love

**Définition :**

Baby, dont hurt me~
Dont hurt me~ no more.

**Exemple :**

Dude1: Bruh, what is love?
Dude2: Baby, dont hurt me, dont hurt me- no more!
Dude1: dafuq?

**Source :** https://www.urbandictionary.com/define.php?term=what%20is%20love

---

<sup>Bip boup. Je suis un bot. En cas de problème, contactez mon [Maître](https://www.reddit.com/message/compose/?to=PositivePlayer1&subject=/u/Wordbook_Bot)</sup>

<sup>Envie de créer un bot Reddit similaire ? Consultez : [GitHub](https://github.com/teremuhamblin/Reddit-Bot)</sup>

## 🏁 Pour commencer <a name = "getting_started"></a>
Ces instructions vous permettront d'obtenir une copie du projet en état de fonctionnement sur votre machine locale, à des fins de développement et de test. Consultez la section [déploiement](#deployment) pour savoir comment déployer le projet sur un système en production.

### Prérequis
Les éléments dont vous avez besoin pour installer le logiciel et comment les installer.

## Donner des exemples
### Installation
1. Une série d'exemples étape par étape qui vous indiquent comment mettre en place un environnement de développement.
2. Décrivez ce que fera l'étape

### Donner l'exemple
> ET RECOMMENCER

### Jusqu'à la fin 
- Terminez par un exemple d'extraction de données du système ou d'utilisation pour une petite démonstration.

### 🚀 Déployer votre propre bot <a name = "deployment"></a>
- Pour voir un exemple de projet expliquant comment déployer votre bot, consultez ma propre configuration :
+ **Heroku** : https://github.com/teremuhamblin/Reddit-Bot#deploying_the_bot

## ⛏️ Technologies utilisées <a name = "built_using"></a>
+ [PRAW](https://praw.readthedocs.io/en/latest/) - Wrapper Python pour l'API Reddit
+ [Heroku](https://www.heroku.com/) - Plateforme d'hébergement SaaS

## ✍️ Auteurs <a name = "authors"></a>
+ [@teremuhamblin](https://github.com/teremuhamblin) - Idée et travail initial

Consultez également la liste des [contributeurs](https://github.com/teremuhamblin/DocsPROJECTS/contributors) qui ont participé à ce projet.

## 🎉 Remerciements <a name = "acknowledgement"></a>
+ Un grand merci à toute personne dont le code a été utilisé
+ Inspiration
+ Références
