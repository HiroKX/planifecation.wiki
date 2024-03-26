# Qu'est ce qu'une "Nightly"
Il s'agit d'un workflow de CI qui permet de réaliser un ensemble de fonctionnalités pendant la nuit.
Cela permet de réaliser des actions de façon à ne pas déranger le développement durant la journée.
Elle peut réaliser des opérations de 
* Compilation : vérifier que le projet se build correctement
* Lint : Vérifier que le code est correct de façon statique
* StyleCheck : Vérifier que le code est correctement former
Et encore d'autres...

# Ce que nous avons voulu faire
Dans notre cas, nous avons voulu l'implémenter afin de mettre à jour les patchs des packages que nous utilisons.
Cela nous permet de renforcer la sécurité de notre application de façon automatisé.

Nous avons alors essayé de l'implémenter, car oui, nous n'avons pas réussi.
La découverte de ce genre de procédure à la fin du projet ne nous a pas permis de l'implémenter rapidement...
