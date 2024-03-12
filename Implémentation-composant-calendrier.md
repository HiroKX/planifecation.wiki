# Contexte

Pour une des features que nous souhaitons implémenter, nous avons besoin de visualiser un calendrier. Un tel composant n'existe pas nativement sous react-native. Nous avons donc dû tester différents modules pour trouver celui qui nous satisfait le plus.

## Premier essai : React Native Paper Dates ❎ 

https://www.reactnativepaperdates.com/

L'application présentait une vue de calendrier sympathique, la posibilité de sélectionner plusieurs dates à la fois qui aurait pu être pratique.
Néanmoins, l'application est plus concentrée autour de la sélection de dates, elle n'était donc pas adaptée pour l'affichage d'un calendrier (celui-ci est forcément affiché dans une pop-up, ce qui ne correspondait pas à l'affichage que l'on souhaitait en faire).

## Deuxième essai : React Native Calendars ❓ 

Lié au commit : 4a6cb83599c984d5c0a733bf6eb3d2af9c39b0ca

https://github.com/wix/react-native-calendars

Des features intéressantes, de belles vues et beaucoup de customisation possible. Un candidat qui fut très prometteur jusqu'à la découverte d'un point bloquant assez frustrant : https://github.com/wix/react-native-calendars/issues/982

Le thème ne pouvant donc pas être changé dynamiquement, nous avons estimé que cela allait à l'encontre du principe d'extensibilité de code et du projet. Nous avons donc poussé nos recherches en gardant cette solution sous le coude si aucune autre ne se présentait.

En effet, une solution pourrait être de présenter un style commun à tous les thèmes pour ce composant, qui serait utilisable dans un thème clair ou un thème sombre.

## Troisième essai : React Native Calendario ❎ 

Lié au commit : fa292c581c767f25b740e4fd92fc9b1c6113b7b2

https://github.com/maggialejandro/react-native-calendario

Essais d'implémentation peu fructueux, plus difficile à mettre en place que les autres pour moins de features, plus de restrictions et surtout un problème de ressources au moment de lui passer notre thème customisé, qui ne semble pas être settable dynamiquement. Posera donc de gros problèmes à render lors du changement de thème. Non envisageable

![image](https://github.com/HiroKX/planifecation/assets/27964078/312effde-df4e-43a2-be93-38aa8288f4b8)

## Quatrième : On repasse sur React Native Calendars

https://github.com/wix/react-native-calendars

Tant pis, on fera un thème fixe pour ce calendrier, ses features sont intéressantes, elles compenseront ce point négatif.

## Problème de rendu dynamique

La solution que nous avons proposé actuellement comporte des problèmes de rendus dynamiques.

Nous utilisons actuellement des Tabs de react navigation pour dissocier la vue calendrier et la vue agenda du jour. Pour passer des évènements entre les composants et s'assurer qu'ils soient mis à jour, nous utilisons les signaux qui permettent d'optimiser l'affectation de données dynamique entre composants. Malheureusement, ce trio ne fonctionne pas très bien ensemble. Les données se mettent bien à jour avec les signaux mais les rendus ne sont pas automatiquement modifiés par les tabs ou le calendrier / agenda. Les tabs pré-chargent les composants pour gagner en fluidité utilisateur lorsqu'il change de pages, mais cela nous pose problème étant donné qu'ils ne sont pas re-rendus. Les signaux aussi, bien qu'ils optimisent le dynamisme de l'application, ils ne forcent pas le re-render de tout le composant comme pourrait le faire un UseState.

Nous avons donc décidé de laisser tomber la partie tabs, quitte à avoir un rendu qui nous plaît moins, pour avoir un rendu plus fonctionnel


