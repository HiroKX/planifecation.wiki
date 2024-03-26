Explications des différents workflow du projet : 

# Versioning

# Flows

* [ci_check_prettier.yml](https://github.com/HiroKX/planifecation/blob/dev/.github/workflows/ci_check_prettier.yml)
  > La workflow check_prettier a pour but de vérifier que la syntaxe de code respecte un standard commun à tous pour éviter des habitudes de code qui ne seraient pas les mêmes entre les membres de groupe. Ce workflow se lance sur un ubuntu en dernière version, installe le projet ainsi que ses dépendances et lance la commande prettier check qui vérifie que tous le code respecte bien les standards d'écriture

* [ci_graphql.yml](https://github.com/HiroKX/planifecation/blob/dev/.github/workflows/ci_graphql.yml)
  > La workflow graphql a pour but de vérifier que le serveur est fonctionnel et qu'il se déploie sur un environnement conteneurisé. Il a pour but de vérifier que le code qui est poussé sur la branche de dev est fonctionnel et qu'il compile. Pour cela, il se base sur un ubuntu en dernière version, build les conteneurs via un Dockerfile et un docker-compose et tente de le compiler.

* [ci_test.yml](https://github.com/HiroKX/planifecation/blob/dev/.github/workflows/ci_test.yml)
  > La workflow test a pour but que l'application réponde aux tests de l'application pour vérifier que les interactions avec le code sont supportées et que les entités que nous géront sont couvertes et garantissent des fonctionnements entièrement contrôlés par nos soins. Pour cela, le flow se base sur un ubuntu en dernière version, installe le projet ainsi que ses dépendances et lance la commande de test qui vérifie que tous les tests ne renvoient pas d'erreurs.