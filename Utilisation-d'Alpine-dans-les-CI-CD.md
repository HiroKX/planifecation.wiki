# Qu'est ce qu'Alpine Linux
Alpine Linux est une distribution Linux légère et orientée sécurité, conçue principalement pour les environnements serveur et les conteneurs. Alpine offre un système très compact qui minimise l'utilisation des ressources. 
Cette caractéristique le rend particulièrement bien adapté pour les déploiements dans des conteneurs Docker. 
C'est pourquoi son utilisation dans les CI/CD est tout particulièrement recommandé.

# Pourquoi ça pose problème
Github permet de lancer nos propres CI/CD avec ses "runners". 
Les "runners" sont des serveurs qui exécutent les workflows. Il en existe 2 types, les hébergés par GitHub et ceux Auto-Hébergés.

## 1. Runners GitHub
Il s'agit d'un moyen simple de créer des workflows. Ils sont préconfigurés avec beaucoup de langages et ne nécessitent aucune maintenance.

Le problème est qu'ils ne sont disponible que sur certaines machines : Windows, MacOS et Ubuntu.

Il n'est donc pas possible d'utiliser Alpine sur ce genre d'environnement à cause de cela.
[Source GitHub](https://docs.github.com/fr/actions/using-github-hosted-runners/about-github-hosted-runners/about-github-hosted-runners#using-a-github-hosted-runner)

## 2. Runners GitHub

