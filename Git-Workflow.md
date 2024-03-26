# Notre Workflow
Explications des différents workflow du projet : 

* [ci_check_prettier.yml](https://github.com/HiroKX/planifecation/blob/dev/.github/workflows/ci_check_prettier.yml)
  > La workflow check_prettier a pour but de vérifier que la syntaxe de code respecte un standard commun à tous pour éviter des habitudes de code qui ne seraient pas les mêmes entre les membres de groupe. Ce workflow se lance sur un ubuntu en dernière version, installe le projet ainsi que ses dépendances et lance la commande prettier check qui vérifie que tous le code respecte bien les standards d'écriture

* [ci_graphql.yml](https://github.com/HiroKX/planifecation/blob/dev/.github/workflows/ci_graphql.yml)
  > La workflow graphql a pour but de vérifier que le serveur est fonctionnel et qu'il se déploie sur un environnement conteneurisé. Il a pour but de vérifier que le code qui est poussé sur la branche de dev est fonctionnel et qu'il compile. Pour cela, il se base sur un ubuntu en dernière version, build les conteneurs via un Dockerfile et un docker-compose et tente de le compiler.

* [ci_test.yml](https://github.com/HiroKX/planifecation/blob/dev/.github/workflows/ci_test.yml)
  > La workflow test a pour but que l'application réponde aux tests de l'application pour vérifier que les interactions avec le code sont supportées et que les entités que nous géront sont couvertes et garantissent des fonctionnements entièrement contrôlés par nos soins. Pour cela, le flow se base sur un ubuntu en dernière version, installe le projet ainsi que ses dépendances et lance la commande de test qui vérifie que tous les tests ne renvoient pas d'erreurs.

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

Nous avons alors essayé de l'implémenter, car oui, nous n'avons pas réussi (Voir [ici](https://github.com/HiroKX/planifecation/blob/dev/.github/workflows/update-packages.yml)). 
La découverte de ce genre de procédure à la fin du projet ne nous a pas permis de l'implémenter rapidement...

Notre workflow fonctionne de la manière suivante : 
1. On utilise l'option "schedule" qui permet d'utiliser un cron afin de planifier ce workflow.
Dans notre cas, nous voulons le lancer dans la nuit à 1h du matin.
2. On s'assure d'être sur la branche dev 
3. On effectue les mêmes commandes pour l'installation du projet dans un environnement ubuntu afin que le projet soit tester sur sa compilation.
4. On effectue les mises à jours des dépendances grâces à une commande.
5. On commit directement sur la branche dev afin de modifier pour tout le monde.
6. Le workflow est fini, au matin, les développeurs se rebase si possible sur la branche dev.