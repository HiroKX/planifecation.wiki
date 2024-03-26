# Material UI ❎ 

L'idée initiale a été d'implémenter Material Design à l'application, nos premières recherchent nous ont amené à MUI.
C'est seulement après quelques essais que nous avons compris que MUI n'est utilisable que pour React et non React Native.

# Équivalence React-Native
  ##  Premier essai ❎ 
Tentative de trouver différents modules dans la librairie react-native. Tests sur quelques-uns mais pas convainquant : Pas de syntaxes communes entre les différents composants, beaucoup de dépendances à des modules externes. Modules externes pas forcément bien maintenus

  ## Deuxième essai ✅ 
React-native-paper sélectionné, meilleur rapport qualité / quantité de composants Material + maintenu + bien documenté
Implémenter dans le projet et override de tous les composants pour créer des templates afin d'avoir une configuration commune et que ce soit simple à implémenter dans les vues.

# Thème sombre et gestion du thème sombre

  ## Génération
Génération d'un thème graphique MD3 (adaptable sous react-native-paper) avec une couleur principale, une couleur d'asset et une couleur de warning, leurs contrastes ont été auto-générés

https://m3.material.io/styles/color/static/custom-brand

Les couleurs sélectionnées : https://coolors.co/edf7fd-062333-a09db9-8aae1e-041825

 ### Test 1 - ❎ 
![image](https://github.com/HiroKX/planifecation/assets/27964078/b9404546-ab22-47a9-9e3f-09d72547e6c8)
~~Lié au commit : f4a9511857a17af7736b9b1d8e4f53bbcd9592d0~~ (disparu suite à une manipulation de git faite par un cascadeur débutant)
Le thème généré par le générateur fourni par Material Design n'est pas convaincant car il est assez éloigné des couleurs utilisées pour générer

 ### Test 2 - ✅ 
~~Lié au commit : 1e124fc108987a4b07d779a7b0753df3f189b5de~~ (disparu suite à une manipulation de git faite par un cascadeur débutant)

[x] Tentative d'implémentation avec la doc de Paper : https://callstack.github.io/react-native-paper/docs/guides/theming/#simple-built-in-theme-overrides

[x] Le type n'est pas adapté pour React Native Navigation mais création d'un type spécial découlant du thème pour l'implémenter au Provider de React Native Navigation

[x] Customisation du thème généré pour correspondre aux envies initiales

![image](https://github.com/HiroKX/planifecation/assets/27964078/89cdb03e-2e27-4e5c-ba46-4d0486e6818e)

[X] S'assurer que le thème soit homogène, lisible et ne comporte pas de problèmes visuels sur l'application

[ ] Customisation d'un deuxième thème pour en faire un thème sombre

[ ] Créer la logique pour passer d'un thème à l'autre selon les envies de l'utilisateur.


  ## Implémentation

Beaucoup d'essais et de recherches pour comprendre et réussir à faire des composants paper avec les styles variants (secondary / tertiary / error) car les composants le permettant sont un peu léger
https://blog.logrocket.com/comprehensive-guide-dark-mode-react-native/
https://m3.material.io/styles/color/static/custom-brand

  ## Finalité
Au final, nous avons préféré mettre de côté l'implémentation d'un autre thème pour se concentrer sur un unique thème que nous avons généré.