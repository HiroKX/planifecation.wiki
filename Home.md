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

### Un booster de connexion

L'utilisateur depuis son profil peut décider de "booster" sa connexion avec des valeurs qui ne semblent pas avoir de sens particulier. En vérité, il s'agit du nombre de millisecondes de chargement qu'il subira au lancement d'une sous-application pour simuler du lag. Il faut éduquer les gens à ne pas cliquer partout pour obtenir des avantages qui n'ont aucun sens !

## Features abandonnées

| Nom | Volonté | État | Raison |
| --- | --- | --- | --- |
| Alarme | Nous voulions créer un système de réveil inversé, dans le sens où une alarme était placé à toutes les minutes et l'utilisateur aurait pu désactiver les alarmes de son choix | Non commencé | Nous voulions nous concentrer sur moins de features mais mieux les soigner, cette feature était donc sous le coude si nous avions le temps de terminer les trois premières.|
| Sélection des dates et heures via gyroscope | Nous voulions que les dates et heures soient choisissables via le gyroscope pour une expérience utilisateur précise et agréable | POC du gyro | Le développement de l'agenda nous a malheureusement pris trop de temps, il ne nous a pas permis d'insérer le gyroscope dans les temps dans ce composant, qui dépendait déjà de 3 bibliothèques différentes. En rajouter une quatrième aurait sans doute été infernale. |
| Pop-ups intempestives | Créer des pop-up de fausses pubs qui viendraient se placer sur les vues à intervales irrégulières, avec des manières non logique pour les enlever | Non commencé | Nous voulions nous concentrer sur moins de features mais mieux les soigner, cette feature était donc sous le coude si nous avions le temps de terminer les trois premières.|
| Gestion d'accessibilité | Embêter c'est bien, mais si on peut embêter tout le monde confortablement, c'est mieux ! Nous aurions voulu implémenter différents thèmes ainsi qu'une option pour agrandir ou rétrécir la police de l'application pour les utilisateurs qui en ressentiraient le besoin | Essais pour les thèmes dynamiques | Nous avons d'abord voulu nous focaliser sur les features principales. De plus, nous avons estimé que notre dernière refonte graphique était plus accessible, grâce à une police plus lisible pour les dyslexiques, ainsi qu'une taille plus grande et des couleurs proches mais jouant beaucoup sur leur contraste |
| Gestion de liste d'adresses | Avoir une liste d'adresses ou de Users stockées, avec un champ aléatoire du formulaire qui irait intervertir la donnée d'un autre user que celui enregistré | Non commencé | Nous voulions nous concentrer sur moins de features mais mieux les soigner, cette feature était donc sous le coude si nous avions le temps de terminer les trois premières.|