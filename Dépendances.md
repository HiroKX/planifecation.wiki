# Dépendances à des librairies extérieures, pourquoi on en a besoin et quelles étaient les autres solutions ?

## React-native-color-wheel
Après consultation des différents modules proposant une roue pour choisir les couleurs. Le choix final s'est porté sur react-native-color-wheel, bien que le module n'ait pas eu de mises à jour depuis 2 ans. La seule alternative proposée qui était envisageable en terme de mise à jour récente était Reanimated Color Picker (https://github.com/alabsi91/reanimated-color-picker). Ce dernier est certes mis à jour régulièrement mais demandait des dépendances supplémentaires nécessaires au bon fonctionnement. Peut-être, afin d'améliorer la vue, qu'il serait intéressant de transiter vers Reanimated Color Picker qui propose de plus belles animations à long terme. Le but de ce module est principalement pour en extraire une variable couleur choisie par l'utilisateur, cela ne devrait donc pas présenter de trop grosses difficultés à changer si besoin.

## ~~React-native-Reanimated~~

~~Une librairie qui semblait être assez complète pour la revamp totale des animations de React-Native. Mais après avoir tenté l'implémentation, il semblerait qu'il y ait des problèmes de compatibilité avec la version de typescript utilisé. Nous avons donc décidé de laisser tomber Reanimated pour l'instant et de se servir des animations natives~~