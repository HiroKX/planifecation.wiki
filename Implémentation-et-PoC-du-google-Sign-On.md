# Implémentation et PoC du Google Sign On.
Pour cette application, nous avons besoin d'un moyen de connexion. En référence à la User Story XX, nous avons voulu utiliser Google afin de permettre à l'utilisateur de se connecter à notre application grâce à son compte google.

## Premier essai.
J'ai alors porté mes recherches sur des packages déjà existant afin de pouvoir implémenter cette fonctionnalité.
Le tutoriel que j'ai sélectionné durant cette phase afin d'effectuer cette implémentation est disponible sur Youtube : https://www.youtube.com/watch?v=BDeKTPQzvR4

Le premier tutoriel fonctionne très bien et tout semble aller pour le mieux.
L'application sur un navigateur affiche bien la page google et je peux même sélectionné mon compte !
Mais lorsque je veux utiliser mon simulateur iPhone, Google m'indique que mes chemins de redirect son incorrect.
En effet, l'application utilise son propre protocole et possède donc une adresse comme exp://ip:port.

Hors Google interdit l'utilisation de ce genre d'adresse ! Il m'est alors impossible d'utiliser ce tutoriel pour finaliser mon travail.

## Deuxième essai.

On m'a alors indiqué un tutoriel en ligne sur un forum : https://medium.com/@reneortega2468/log-in-with-google-in-react-native-using-oauth-2-0-protocol-with-expo-4ffb6c0123d1

Ce tutoriel est complet mais si il manque de précision. Toute la partie du début est claire et précise mais arriver à la partie ou il y a un routing express, ce n'était pas le plus facile à comprendre au début pour un débutant. J'ai alors demandé de l'aide sur un discord React.

J'ai alors pu comprendre ce qui était énoncé dans cette partie : Faire un serveur back-end express.

Il s'agit de créer une application web qui me permet de rediriger vers mon application après avoir sélectionné mon compte google.
Celle-ci s'occupe également d'envoyer les informations à mon application React.

Elle fonctionne de cette façon : 

![Diagramme sans nom drawio](https://github.com/HiroKX/planifecation/assets/57806687/3fa15442-22d6-4630-970d-40b7e0316e0d)

Lors d'un Click sur le bouton de connexion SSO sur l'appli react, celle-ci va ouvrir une page internet qui amène vers l'API de Google afin de pouvoir se connecter à son compte Google. L'application react aura préciser le chemin de redirection vers le back-end express.

Google ira donc à la fin de ce premier processus fournir un code dans un json qu'il passe dans sa requête GET à notre back end Express.

Celui-ci effectue une autre requête API à Google avec les paramètres nécessaire (Le code d'authorisation, le client_id, le client_secret, le grant_type et l'uri de redirection.) Afin de récupérer un token d'authorization.

Pour vérifier ce token, il nous faut un nouvel appel GET à l'API Google, celle-ci nous retournera les informations de notre utilisateur.
Il ne nous reste plus qu'a retourner ces informations à la vue grâce à une redirection et le tour est joué !



