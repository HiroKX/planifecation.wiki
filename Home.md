# Présentation du projet

Le projet Planifécation est principalement un sandbox pour nous apprendre et nous entraîner sur la technologie mobile et plus spécifiquement le framework React Native. Il nous a été demandé dans le cadre du cours de Développement Mobile du Master 2 GI de l'UFR MIM de METZ durant l'année 2023-2024

Nous avons eu l'idée d'une application centrale permettant de gérer plusieurs sous-applications le tout avec un système d'authentification. Ainsi, un utilisateur souhaitant récupérer ses informations depuis un autre appareil mobile pourrait le faire sans problèmes. La petite subtilité que nous souhaitions ajouter au projet était de revoir les fonctionnalités pour leur donner un comportement illogique ou peu pratique d'un point de vue utilisateur. Tout en ne détruisant pas entièrement l'expérience utilisateur, uniquement en la rendant plus embêtante.

# Features

## Authentification

Une première feature est la gestion de users, il est possible de s'inscrire, éditer son compte, le supprimer. Et évidemment de se connecter afin d'accéder à l'application. Étant donné que les données sont stockés sur un serveur et non pas en local, nous n'avons pas prévu de mode hors-ligne à l'application.

## Bloc Notes

Une sous-application de prise de notes avec la possibilité de stocker différentes notes dans une liste, les modifier, supprimer. Une autre vue permet de créer ou d'éditer une note. Ce magnifique bloc-note offre une expérience utilisateur dantesque avec un clavier virtuel customisé intégré manuellement par nos soins dont les touches sont... aléatoires. Il n'y a pas d'autres moyens d'écrire une note sans passer par ce clavier virtuel. Le titre de la note peut quant à lui être écrit normalement, ce qui accentue la frustration de l'utilisateur ne comprenant pas pourquoi il est forcé d'utiliser le clavier virtuel.

## Agenda

Une sous-application de gestion de rendez-vous avec la possibilité d'ajouter, éditer ou supprimer des évènements. On y trouve une vue sous forme de calendrier, une vue journalière sous forme d'agenda et enfin une vue pour créer ou éditer un évènement. Les vues sont accessibles facilement et rapidement via un menu d'onglets disponibles sous le menu classique. Il n'y a pas de fonctionnalités sortant de l'ordinaire dans cette feature. Nous avions penser à éditer la date et l'heure via le gyroscope du téléphone. Nous pensons toujours que cela aurait été possible. Malheureusement, l'optimisation et le rendu de cette feature n'est pas parfaite dans son état actuel et a demandé beaucoup de temps de développement, nous avons préféré abandonner l'idée d'altérer l'expérience si son rendu initial n'était pas parfait.

## Liste de choses à faire

Une sous-application de gestion de choses à faire avec la possibilité d'ajouter, d'éditer ou de supprimer des choses à faire. Une vue permet de lister les choses à faire. On peut directement tout faire depuis cette vue. La particularité de cette feature est la coche des choses à faire. Un petit dessin vient s'afficher sur l'écran, pour cocher ou décocher sa tâche, l'utilisateur est obligé de dessiner le petit dessin et de le remplir à plus de 80% s'il souhaite modifier l'état de la tâche.

## Mini-jeu gyroscopique

Il nous a été demandé dans le cahier des charges d'utiliser des capteurs du téléphone. Nous avons souhaité expérimenter sur le gyroscope, que nous souhaitions implémenter à une de nos features. Malheureusement, par manque de temps elle n'a pas pu être implémenté, nous avons néanmoins laissé notre POC sous forme de mini-jeu pour montrer que nous avions réussi à implémenter les fonctionnalités et les calculs résultant des données récupérées par le capteur gyroscopique du téléphone.

## Features secondaires

### Retours haptiques

Afin de rajouter d'autres capteurs, nous avons également ajouté des retours haptiques sur différents endroits de l'application (accès à une sous-appli), création, edit et suppression d'une entité dans une sous-application, accès au profil et enfin sur le clavier virtuel).

### Messages d'erreurs

Des messages d'erreurs sont envoyés à l'utilisateur qui envoie des mauvaises requêtes vers le serveur. Nous avons décidé de les mettre en vert, toujours dans l'optique de tromper l'expérience de l'utilisateur.
