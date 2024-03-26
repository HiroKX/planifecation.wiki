# Qu'est ce qu'un OS Linux léger
Il s'agit d'un OS qui sont spécialement conçue pour minimiser l'utilisation des ressources système. 
Il s'agit de distribution optimisé (comprendre qui ne contiennent que l'essentiel).

# Qu'est ce qu'Alpine Linux
Alpine Linux est une distribution Linux légère et orientée sécurité, conçue principalement pour les environnements serveur et les conteneurs. Alpine offre un système très compact qui minimise l'utilisation des ressources. 
Cette caractéristique le rend particulièrement bien adapté pour les déploiements dans des conteneurs Docker. 
C'est pourquoi son utilisation dans les CI/CD est tout particulièrement recommandé.

# Les Runners
Github permet de lancer nos propres CI/CD avec ses "runners". 
Les "runners" sont des serveurs qui exécutent les workflows. Il en existe 2 types, les hébergés par GitHub et ceux Auto-Hébergés.

## 1. Runners GitHub
Il s'agit d'un moyen simple de créer des workflows. Ils sont préconfigurés avec beaucoup de langages et ne nécessitent aucune maintenance.

Le problème est qu'ils ne sont disponible que sur certaines machines : Windows, MacOS et Ubuntu.

Il n'est donc pas possible d'utiliser Alpine sur ce genre d'environnement à cause de cela.
[Source GitHub](https://docs.github.com/fr/actions/using-github-hosted-runners/about-github-hosted-runners/about-github-hosted-runners#using-a-github-hosted-runner)

## 2. Runners Self-Hosted
Pour éviter ce genre de problème, il existe les runners Self-Hosted. 
Il s'agit d'utiliser son propre serveurs et d'indiquer à GitHub d'utiliser son serveur pour lancer ses workflows.
Voici la liste des OS supportés par les runners Self-Hosted : 
* Red Hat Enterprise Linux 7 ou version ultérieure
* CentOS 7 ou version ultérieure
* Oracle Linux 7 ou version ultérieure
* Fedora 29 ou version ultérieure
* Debian 9 ou version ultérieure
* Ubuntu 16.04 ou version ultérieure
* Linux Mint 18 ou version ultérieure
* openSUSE 15 ou version ultérieure
* SUSE Enterprise Linux (SLES) 12 SP2 ou version ultérieure

Comme vous pourrez le remarquer, ces systèmes d'exploitation ne sont pas aussi léger qu'Alpine.

Cela permet de résoudre ce genre de problème, il est malheureusement impossible d'utiliser Alpine Linux sur ces derniers également.