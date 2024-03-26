# Dépendances à des librairies extérieures, pourquoi on en a besoin et quelles étaient les autres solutions ?

## Apollo

| Nom du module | Besoin | Pourquoi ce choix | Limites ? | Alternatives possibles ? |
| --- | --- | --- | --- | --- |
| Client | Pouvoir communiquer avec le serveur GraphQL | Nous semblait le plus proportionné et fonctionnel avec nos recherches | N/A | N/A |
| Serveur | Avoir un serveur avec API GraphQL | Nous semblait le plus proportionné et fonctionnel avec nos recherches | N/A | N/A |

## Babel

| Nom du module | Besoin | Pourquoi ce choix | Limites ? | Alternatives possibles ? |
| --- | --- | --- | --- | --- |
| Babel Core | N/A | Requis pour Metro | N/A | N/A |
| [dotenv](https://github.com/goatandsheep/react-native-dotenv) | Avoir des Secret locaux | Apparu le plus fonctionnel et à jour lors de nos recherches | Était difficile à configurer | N/A |


## Preact Signals

| Nom du module | Besoin | Pourquoi ce choix | Limites ? | Alternatives possibles ? |
| --- | --- | --- | --- | --- |
| [signals-react](https://github.com/preactjs/signals) | Passer facilement des données variables entre composants | Recherches et veille technique nous a fait découvrir cette solution. Nous avons voulu l'essayer pour prendre la main sur ce concept qui semble être commun à beaucoup de frameworks typescript | Syntaxe qui peut porter à confusion, si l'objet entier n'est pas modifié (signal.value pour un rendu dynamique, signal.value.autre ne render pas dynamiquement) | [mavericks-js/signals](https://github.com/maverick-js/signals) : Moins mis à jour mais syntaxe plus claire pour comprendre le concept |

## react-native-datetimepicker

| Nom du module | Besoin | Pourquoi ce choix | Limites ? | Alternatives possibles ? |
| --- | --- | --- | --- | --- |
| [datetimepicker](https://github.com/react-native-datetimepicker/datetimepicker) | Avoir une sélection simple pour les dates et heures | Seule possibilité qui fonctionnait à cause de Expo | Obligé d'avoir deux composants différents entre iOS et Android car un code commun ne rend pas sous iOS. Obligé d'avoir un picker date et un picker time pour Android | Non à cause d'Expo | 

Expo demande une configuration et du versioning spécifique qui ne permet pas de rajouter tout ce que l'on souhaite

## react-navigation

| Nom du module | Besoin | Pourquoi ce choix | Limites ? | Alternatives possibles ? |
| --- | --- | --- | --- | --- |
| [*](https://github.com/react-navigation/react-navigation) | Pouvoir naviguer facilement entre les composants de l'application | Conseillé par le professeur / trouvé lors de recherches personnelles | N/A | N/A |
| bottom-tabs | Pouvoir faire un sous-menu dans un composant | Était un bon compromis entre customisation de style, mise à jour et fonctionnement | Le nom des tabs ne pouvait pas être dynamique | navigation top-tabs |
| top tabs | Pouvoir faire un sous-menu dans un composant | Permettait de passer outre la limitation technique du bottom-tabs | Fonctionnel mais la mise en place entre 3 librairies trop complexe | Laisser tomber la vue avec tabs et revoir notre plan initial

## Skia

| Nom du module | Besoin | Pourquoi ce choix | Limites ? | Alternatives possibles ? |
| --- | --- | --- | --- | --- |
| [skia](https://github.com/Shopify/react-native-skia) | Pouvoir dessiner su l'écran | Conquis par les différentes démos disponibles, semble ULTRA complet et permet d'énormément jouer avec le front-end | Requiert d'autres libraries qui ont été difficiles à installer sur notre configuration expo | N/A |

## Jest

| Nom du module | Besoin | Pourquoi ce choix | Limites ? | Alternatives possibles ? |
| --- | --- | --- | --- | --- |
| [jest](https://github.com/jestjs/jest) | Faire des tests unitaires | solution la plus répandue pour des tests en JS | Ne fonctionne pas à cause d'une librairie nous servant pour stocker les données, impossible de tester sans | Nécessaire mais non trouvée |

## Luxon

| Nom du module | Besoin | Pourquoi ce choix | Limites ? | Alternatives possibles ? |
| --- | --- | --- | --- | --- |
| [luxon](https://github.com/moment/luxon) | Pouvoir traiter les Date en JS de manière plus simple | Successeur à moment.js qui était la référence jusque là, habitude de moment.js | Syntaxe et documentation pas très claire bien que très fonctionnel, techniquement entièrement uniquement avec les dates JS | Ne pas s'en servir et composer avec les Date de JS

## expo
| Nom du module | Besoin | Pourquoi ce choix | Limites ? | Alternatives possibles ? |
| --- | --- | --- | --- | --- |
| Expo | Un environnement de travail facile et rapide à déployer, entre iOS et Android, expo permet d'avoir une configuration qui peut être compilé sur les deux OS. De plus, il dispose d'un serveur Metro intégré qui permet d'émuler l'application directement sur son téléphone | Proposé par le professeur | Des configurations qui demandent parfois pas mal d'adaptations sur des versions d'autres packages voire des incompatibilités totales | Nous n'en connaissons pas, nous imaginons que oui mais Expo doit avoir les meilleurs compromis |
| Expo-Sensors | Permet d'utiliser les capteurs du téléphone (gyro, notification, haptique, ...) | Nécessaires avec la configuration expo pour utiliser les capteurs du téléphone | Non si Expo utilisé |
| Expo Secure Store | Permet d'avoir un stockage en session de différentes entitées | Nous l'utilisons pour stocker le token de session de l'utilisateur afin de ne pas lui re-demander de se reconnecter à chaque interaction | Pas intégrable avec Jest | Zustand, Redux

## prettier
| Nom du module | Besoin | Pourquoi ce choix | Limites ? | Alternatives possibles ? |
| --- | --- | --- | --- | --- |
| Prettier | Standardiser l'écriture du code en équipe | Référence dans la matière | Nous avons eu quelques cas de faux positifs dans la CI vérifiant le prettier | Nous n'en connaissons pas |

## react-native-awesome-slider
| Nom du module | Besoin | Pourquoi ce choix | Limites ? | Alternatives possibles ? |
| --- | --- | --- | --- | --- |
| react-native-awesome-slider | Avoir un composant slider | Nous ne voulions pas créer manuellement un slider | D'autres dépendances sont requises (reanimated et gesture-handlers) | Pas de bibliothèques récentes ou maintenues activement|

## react-native-calendars
| Nom du module | Besoin | Pourquoi ce choix | Limites ? | Alternatives possibles ? |
| --- | --- | --- | --- | --- |
| react-native-calendars | Avoir un composant calendrier / Agenda | Plus simple à gérer que les créer manuellement | Des problèmes de compatibilité avec d'autres bibliothèques utilisées au même endroit | Était le meilleur compromis des autres bibliothèques, le plus maintenu à jour et avec les vues les plus intéressantes |

## react-native-gesture-handler
| Nom du module | Besoin | Pourquoi ce choix | Limites ? | Alternatives possibles ? |
| --- | --- | --- | --- | --- |
| react-native-gesture-handler | Gère mieux les events de touch que nativement | Nous en avions besoin pour une autre bibliothèque | Nous avons eu un peu de mal à le rendre compatible avec la configuration Expo que nous avions | N/A |

## Paper
| Nom du module | Besoin | Pourquoi ce choix | Limites ? | Alternatives possibles ? |
| --- | --- | --- | --- | --- |
| react-native-paper | Utiliser un framework graphique | Conseillé par le professeur, respecte les standards Material | Pas des composants sur tout, la gestion de styles un peu limitée dans les variantes | UI Kitten / NativeBase |

## react-native-reanimated
| Nom du module | Besoin | Pourquoi ce choix | Limites ? | Alternatives possibles ? |
| --- | --- | --- | --- | --- |
| react-native-reanimated | Gère mieux les animations que React native de base | Nous en avions besoin pour plusieurs autres bibliothèques | Dépendait d'une bibliothèque difficile à intégrer à expo | N/A |

## react-native-svg
| Nom du module | Besoin | Pourquoi ce choix | Limites ? | Alternatives possibles ? |
| --- | --- | --- | --- | --- |
| react-native-svg | Gérer les vecteurs pour le dessin et les events de toucher | Ce choix a été conseillé par la bibliothèque skia pour gérer les vecteurs lors du dessin notamment pour stocker les tracés | N/A | Pas recherché |

## reanimated-color-picker
| Nom du module | Besoin | Pourquoi ce choix | Limites ? | Alternatives possibles ? |
| --- | --- | --- | --- | --- |
| reanimated-color-picker | Avoir une interface sympathique pour choisir une couleur | Était optimisé avec une autre bibliothèque et le meilleur compromis des color-picker que nous avons trouvé | Dépend de reanimated | [react-native-wheel-color-picker](https://github.com/Naeemur/react-native-wheel-color-picker) |

# OLDS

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