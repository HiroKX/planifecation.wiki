# Introduction

Cette page vise à détailler notre choix quant à la structure de dossiers du projet. Il a vocation à permettre de retrouver facilement un type de fichier que vous souhaiteriez trouver

# Structure Serveur

* prisma
 > contient les différents schémas des entités gérées ainsi que leur type en DB
* src
  * mutation
    > Le dossier mutation contient pour chaque entité un fichier contenant les requêtes vers le serveur qui permettent de modifier des valeurs en base
  * queries
    > Le dossier queries contient pour chaque entité un fichier contenant les requêtes vers le serveur qui renvoient de la donnée à l'utilisateur
  * tools
    > Contient des fonctions utils pour les autres fichiers
  * types
    > Définition des types nécessaires pour gérer les entités voire les types complexes dont ils sont composés

# Structure Application

* __tests__
 > Contient les différents tests, unitaires, d'intégration et E2E de l'application. Ils sont lançable dans la command line grâce à la commande `yarn test`
* src
 > Contient les fichiers sources du projet
   * assets
     > Contient les données qui ne sont pas du code et nécéssaires au bon fonctionnement de l'application
     * fonts
      > Dossier contenant les polices d'écriture customisées utilisées dans le projet
     * images
      > Dossier contenant les images dont l'application a besoin (les images du check Todo, le logo)
   * components
     > Dossier contenant les différents composants utilisés dans l'application, ils sont séparés en sous-catégories
     * atoms
      > Composants de plus bas niveau qui n'ont qu'une seule interaction. Sert de templates et est intégré aux autres composants
     * molecules
      > Composants composés de plusieurs composants de bas niveau. Ils servent de templates pour les composants de plus haut niveau
     * organisms
      > Composants comportants des interactions de plus haut niveau, ils servent de templates pour les composants pages.
     * pages
      > Les composants de vue de notre application, organisés en sous-dossier si une fonctionnalité a besoin de plusieurs vues
   * controllers
     > Composants de passerelle logique. Ils s'occupent de faire l'intermédiaire entre les vues et les services qui traitent les interactions avec le serveur
   * models
     > Contient les fichiers model des différentes entités que nous traitons dans l'application 
   * navigation
     > Contient les différentes routes utilisées dans l'application et leur gestion
   * services
     > Contient les services liés aux différents composants. Ils exécutent les requêtes graphQL pour contacter le serveur
     * __tests__
      > Contient les tests effectués sur les services
     * utils
       > Dossier comportant des fonctions / méthodes utiles à plusieurs endroit dans l'application
   * types
     > À investiguer, contient actuellement un model mais est peut-être nécessaire pour la library dotenv