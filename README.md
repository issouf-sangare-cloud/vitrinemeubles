# Vitrine de meubles

1. Créez un projet Firebase (offre gratuite) : Firestore, Authentication (e-mail/mot de passe) et Hosting.
2. Créez dans Authentication le compte du premier administrateur et mettez son e-mail dans `firestore.rules` (fonction `boot`). À sa première connexion sur `#admin`, son profil administrateur se crée seul.
3. Dans `public/index.html`, remplissez `CFG` (nom, numéro WhatsApp au format 226XXXXXXXX, ville) et `FB` (configuration web du projet).
4. Dans `.firebaserc`, remplacez `VOTRE_PROJET`, puis lancez `firebase deploy`.
5. Espace gérant : `votre-site/#admin`. L'administrateur crée ensuite les comptes de l'équipe (onglet Équipe), règle les droits de chacun, suspend ou supprime un accès. Chaque personne peut changer son mot de passe (Mon compte).

Pour réutiliser l'e-mail d'un accès supprimé, supprimez aussi le compte dans Authentication.

Tant que `FB` n'est pas rempli, le site affiche des meubles d'exemple.
