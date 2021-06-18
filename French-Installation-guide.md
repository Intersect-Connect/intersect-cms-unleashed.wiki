# Installation guide

## 1 - Téléchargement
Télécharger le dernier package release disponible ici : 
https://github.com/Thomasfds/intersect-cms-unleashed/releases/tag/2.1

Télécharger uniquement le fichier : **installation.zip** si vous souhaitez faire une première installation.

Pour mettre à jour suivez les instructions de mise à jour :
https://github.com/Thomasfds/intersect-cms-unleashed/wiki/Update-guide-for-2.x-&-more

## 2 - Installation
Upload l'ensemble des fichiers contenu dans le zip que tu as télécharger plus haut.

Une fois tous sa terminé, ouvre le fichier .env.local.php

A la ligne "DATABASE_URL" remplace les informations suivante : 

`mysql://root@127.0.0.1:3306/otda?serverVersion=5.7` 

par les bonnes en respectant le format suivant : 

`mysql://username:password@127.0.0.1:3306/database_name?serverVersion=5.7`

Une fois les données, sauvegarder, rendez-vous dans votre gestionnaire de bases de données MYSQL (PhpMyAdmin dans 99% des cas), sélectionnez votre base de données (qui a été sauvegardé lors de l'étape 1), cliquer sur importer, chercher installation.sql dans le fichier du package que vous avez téléchargé plus haut, et valider l'import.

Si aucune erreur s'affiche sur votre écran, rendez-vous dans le gestionnaire de fichier et videz le cache (voir tips 1).

A la ligne "MAILER_DNS", modifier en respectant le format suivant : 
`smtp://usernameEmail:password@votresmtp:leport`

## 3 - Ressources et paramètres
Le CMS est entièrement personnalisable, la première chose que vous devez modifier sont les paramètres du site (directement depuis l'interface d'administration ou depuis la table cms_setting dans phpmyadmin).

Les ressources tous se passe dans le dossier "public/assets/"

Le dossier général : 
Contient toutes les ressources nécessaires aux fonctionnement de votre site (image d'article, icons d'objets du jeu etc).

Le dossier thème et Britania : 
Contient toutes les ressources du thème, logo, image de fond du site absolument tout, c'est ici que vous devez modifier vos images.


## TIPS 1 : Vider le cache

Rendez-vous dans le gestionnaire de fichier, dans le dossier contenant le CMS, aller dans le dossier var/cache et supprimer le dossier "prod".

## TIPS 2 : Rôle Admin

La façon pour accéder à l'administration à changer dorénavant il faut que dans la table cms_users, au champ "roles" vous modifier les **[]** en  **["ROLE_ADMIN"]**.

## TIPS 3 : Bug fix patchs
Télécharger après l'installation initial le zip "fix.zip" et unzipper le dans le dossier du projet pour remplacer les fichiers rapidements, vider le cache et votre installation aura les dernières mises à jours de la v2.0