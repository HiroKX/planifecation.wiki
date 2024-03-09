# Dépendances à des librairies extérieures, pourquoi on en a besoin et quelles étaient les autres solutions ?

## Apollo

## Babel

## Preact Signals

## react-native-community

## react-navigation

### bottom-tabs

### material-top-tabs

## Skia

## Jest

## Luxon

## dotenv

## expo
### expo sensors
### expo secure-store

## prettier

## react-native-awesome-slider

## react-native-calendars

## react-native-gesture-handler

## Paper

## react-native-reanimated

## react-native-svg

## reanimated-color-picker

## React-native-color-wheel
Après consultation des différents modules proposant une roue pour choisir les couleurs. Le choix final s'est porté sur react-native-color-wheel, bien que le module n'ait pas eu de mises à jour depuis 2 ans. La seule alternative proposée qui était envisageable en terme de mise à jour récente était Reanimated Color Picker (https://github.com/alabsi91/reanimated-color-picker). Ce dernier est certes mis à jour régulièrement mais demandait des dépendances supplémentaires nécessaires au bon fonctionnement. Peut-être, afin d'améliorer la vue, qu'il serait intéressant de transiter vers Reanimated Color Picker qui propose de plus belles animations à long terme. Le but de ce module est principalement pour en extraire une variable couleur choisie par l'utilisateur, cela ne devrait donc pas présenter de trop grosses difficultés à changer si besoin.

## ~~React-native-Reanimated~~

~~Une librairie qui semblait être assez complète pour la revamp totale des animations de React-Native. Mais après avoir tenté l'implémentation, il semblerait qu'il y ait des problèmes de compatibilité avec la version de typescript utilisé. Nous avons donc décidé de laisser tomber Reanimated pour l'instant et de se servir des animations natives~~

## ~~React-Native-Paper-Tabs~~

~~Une bien belle librairie permettrant de faire des tabs de manière dynamique, nous l'avions bien implémenté avant d'être stoppé net par une fonctionnalité nous déplaisant : Changer dynamiquement le string du label d'une tab faisait re-render tout le composant child. Ce qui était un problème pour nous. Nous avons eu comme idée d'essayer de remplacer le string du label par un <Text> avec sa valeur dynamiquement modifiée en espérant que cela ne render pas tout le child. Paper-Tabs ne permettait pas de mettre un autre type qu'un string, nous nous sommes donc rabattus sur Material Tabs Navigation.~~

## ~~Material Bottom Tabs Navigation~~

~~Module de React-native Navigation que nous avons déjà implémenté et qui a bien fait ses preuves. Après quelques tests et de difficultés à mettre à jour le thème pour qu'il corresponde à nos attentes. Vient au tour du label. Malheureusement, après recherches, il s'avère que Material Bottom Tabs Navigation et Material Top Tabs Navigation ne prennent pas les mêmes types en paramètres et évidemment celle que l'on a choisi en premier pour tester ne prend que des string~~

## Material Top Tabs Navigation

Une chance que les deux librairies soient relativement similaires, l'implémentation fut rapide ET ENFIN, nous avons pu tester de mettre un <Text> en label dynamique. Et test concluant, le composant child ne re-render pas