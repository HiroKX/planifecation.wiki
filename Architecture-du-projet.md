# Frontend

## Schéma

À refaire mieux
![mvc](https://github.com/HiroKX/planifecation/assets/80035757/52b69fd8-de10-4b81-9079-91afdfaf2efc)
![architecture](https://github.com/HiroKX/planifecation/assets/57806687/74385893-4c24-41a7-9124-d8f0dc3b97b0)
![architecutre](https://github.com/HiroKX/planifecation/assets/57806687/ac23cc3c-f496-40a6-b8e7-ee966b6e649c)

## Conception

Le front-end de l'application est le plus déstructuré possible. Nous avons appliqué l'Atomic Design dans le but de rendre un code extensible. Ainsi, tous nos composants sont éclatés en atom, molecules, organisms et pages (nous avons décidé de fusionner pages et templates pour éviter une surcouche trop importante dans le projet).

Pour les composants graphiques, nous nous sommes principalement concentrés sur React-Native-Paper. Sa librairie complète et son respect du standard Material ont rapidement scellé notre choix.

Nous avons intégré notre propre thème graphique. Plusieurs essais de couleurs de thèmes ont été effectués. Nous avons gardé un premier jet pendant très longtemps avant de revoir entièrement l'UI vers la fin du projet.

Nous avons pensé que cette refonte graphique intervenait un peu tard, mais finalement, nous avions une meilleure connaissance du framework et de ses fonctionnements. Il a été plus simple de créer une UI en correspondance avec ce que nous étions capables de développer.

Chaque composant visuel venant de paper possède son template. Nous préférons utiliser un template plutôt que le composant de Paper directement afin d'appliquer un thème par défaut. Il nous est arrivé aussi qu'un composant graphique ne rende pas bien sur iOS, nous avons dû le bricoler pour avoir un rendu différent. Il nous a été plus simple de modifier le template pour correspondre à ce qu'on en faisait dans le code. Cela nous semblait au départ un peu superflu mais finalement cela s'est avéré très utile, même pour des composants très simples.

# Backend


![schema](https://github.com/HiroKX/planifecation/assets/27964078/ebfe5474-3bfb-4afd-a26d-dcb2d81a7bf3)
