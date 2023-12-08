# Contexte

Pour une des features que nous souhaitons implémenter, nous avons besoin de visualiser un calendrier. Un tel composant n'existe pas nativement sous react-native. Nous avons donc dû tester différents modules pour trouver celui qui nous satisfait le plus.

## Premier essai : React Native Paper Dates ❎ 

https://www.reactnativepaperdates.com/

L'application présentait une vue de calendrier sympathique, la posibilité de sélectionner plusieurs dates à la fois qui aurait pu être pratique.
Néanmoins, l'application est plus concentrée autour de la sélection de dates, elle n'était donc pas adaptée pour l'affichage d'un calendrier (celui-ci est forcément affiché dans une pop-up, ce qui ne correspondait pas à l'affichage que l'on souhaitait en faire).

## Deuxième essai : React Native Calendars ❓ 

https://github.com/wix/react-native-calendars

Des features intéressantes, de belles vues et beaucoup de customisation possible. Un candidat qui fut très prometteur jusqu'à la découverte d'un point bloquant assez frustrant : https://github.com/wix/react-native-calendars/issues/982

Le thème ne pouvant donc pas être changé dynamiquement, nous avons estimé que cela allait à l'encontre du principe d'extensibilité de code et du projet. Nous avons donc poussé nos recherches en gardant cette solution sous le coude si aucune autre ne se présentait.

En effet, une solution pourrait être de présenter un style commun à tous les thèmes pour ce composant, qui serait utilisable dans un thème clair ou un thème sombre.

## Troisième essai : React Native Calendario

https://github.com/maggialejandro/react-native-calendario


