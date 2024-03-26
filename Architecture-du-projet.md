# Frontend

## Schéma

![Diagramme front drawio](https://github.com/HiroKX/planifecation/assets/80035757/8b9de72f-48d0-4ce8-a00c-5474fe91c83c)


## Conception

Le front-end de l'application est le plus déstructuré possible. Nous avons appliqué l'Atomic Design dans le but de rendre un code extensible. Ainsi, tous nos composants sont éclatés en atom, molecules, organisms et pages (nous avons décidé de fusionner pages et templates pour éviter une surcouche trop importante dans le projet).

Pour les composants graphiques, nous nous sommes principalement concentrés sur React-Native-Paper. Sa librairie complète et son respect du standard Material ont rapidement scellé notre choix.

Nous avons intégré notre propre thème graphique. Plusieurs essais de couleurs de thèmes ont été effectués. Nous avons gardé un premier jet pendant très longtemps avant de revoir entièrement l'UI vers la fin du projet.

Nous avons pensé que cette refonte graphique intervenait un peu tard, mais finalement, nous avions une meilleure connaissance du framework et de ses fonctionnements. Il a été plus simple de créer une UI en correspondance avec ce que nous étions capables de développer.

Chaque composant visuel venant de paper possède son template. Nous préférons utiliser un template plutôt que le composant de Paper directement afin d'appliquer un thème par défaut. Il nous est arrivé aussi qu'un composant graphique ne rende pas bien sur iOS, nous avons dû le bricoler pour avoir un rendu différent. Il nous a été plus simple de modifier le template pour correspondre à ce qu'on en faisait dans le code. Cela nous semblait au départ un peu superflu mais finalement cela s'est avéré très utile, même pour des composants très simples.

# Backend

## Schéma

![architecutre](https://github.com/HiroKX/planifecation/assets/57806687/ac23cc3c-f496-40a6-b8e7-ee966b6e649c)


## Conception

Le back-end de l'application est structuré autour d'un seul serveur ExpressJS. Celui-ci est le point d'entrée de notre back-end qui permet de réaliser plusieurs opérations que nous pouvons résumer en 3 : Les opérations CRUD à travers une API GraphQL, l'authentification et le refresh. Tout ce serveur est relié à une base de données PostgreSQL. 

Il est possible de lancer le back-end grâce à Docker. Ce dernier contiendra 2 conteneurs : Application (Le serveur ExpressJS) et la Base de données (PostgreSQL).

### Authentification
La route d'authentification permet de se connecter à l'application, elle n'a pas besoin d'être dans l'api GraphQL puisqu'elle n'affecte pas directement les données de l'application. La route permet de générer un couple de JWT, l'un permet d'être authentifié et l'autre de pouvoir rafraichir le premier jeton.

### Refresh
La route de refresh, accessible depuis "/refresh" permet de réaliser un rafraichissement de JWT afin de pouvoir rester connecter dans l'application.
Cette méthode n'est pas parfaite et nous en sommes conscient. Il faudrait rafraichir ce dernier à chaque rafraichissement du JWT d'authentification mais cela ne règle pas totalement le problème, les JWT générer précédemment sont encore valide et ne peuvent être invalidé. Il faut alors créer une liste permettant de bloquer les jetons de manière à ce qu'ils ne puissent plus être utilisé.

### CRUD
Les opérations de CRUD se font à travers l'API GraphQL, accessible à travers la route "/graphql". Certains fonctionnalités sont protégées grâces à des jwt qui sont gérer dans le back-end. Il y en a 2, un qui permet une utilisation régulière et un second qui permet de rafraichir le premier lorsque ce dernier est expiré. Il s'agit d'un couple de données qui permet de s'assurer que l'utilisateur qui souhaite effectuer une opération est bien le propriétaire des données.
