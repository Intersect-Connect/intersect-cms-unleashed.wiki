# French Version

Mettre à jour votre CMS n'a jamais été aussi simple, suivez les étapes suivantes : 

1. Télécharger le zip de la nouvelle version (update_2.x.zip)
2. Extraire les fichiers
3. Copier coller les dossiers et les fichiers vers le dossier de votre site
4. Rendez-vous sur phpmyadmin, sélectionner votre base de données, importée le fichier update.sql
5. Supprimer le dossier var/cache des dossiers de votre site.
6. Profitez de la nouvelle version !

**Note importante** : 

1. Si vous avez modifier certains fichiers de votre CMS, regardez si celui-ci n'a pas été modifier lors de la mise à jour.
2. **Faites une sauvegarde de votre base de donnée et de l'ensemble de vos fichiers du site avant**.
3. Pour les versions supérieur à la 2.0, voici [obligation pour les images](https://github.com/Thomasfds/intersect-cms-unleashed/wiki/Obligation-on-the-images)
4. Modifier l'url de la configuration de votre dedipass par https://votresite.fr/fr/account/credits

SQL pour les pages mentions légales et autres : 

```
INSERT INTO `cms_pages` (`id`, `category`, `unique_slug`, `name`, `content`, `is_visible`) VALUES (NULL, 'Legal', 'legal-notice', 'Legal Notice', '<p>your text</p>', '1'), (NULL, 'Legal', 'terms-and-conditions', 'Terms and conditions', '<p>your text<p>', '1'), (NULL, 'Legal', 'confidentiality', 'Confidentiality', '<p>your text<p>', '1');
```

# English version


Updating your CMS has never been easier, just follow these steps:

1. Download the zip of the new version (update_2.x.zip)
2. Extract the files
3. Copy paste folders and files to your site folder
4. Go to phpmyadmin, select your database, import the update.sql file
5. Delete the var / cache folder from your site folders.
6. Enjoy the new version!

** Important note **:

1. If you have modified some files of your CMS, see if it was not modified during the update.
2. ** Make a backup of your database and all of your site files before **.
3. For versions greater than 2.0, here is [obligation for images] (https://github.com/Thomasfds/intersect-cms-unleashed/wiki/Obligation-on-the-images)
4. Change the URL of your dedipass configuration to https://yourwebsite.com/en/account/credits 

SQL for legals pages and more : 

```
INSERT INTO `cms_pages` (`id`, `category`, `unique_slug`, `name`, `content`, `is_visible`) VALUES (NULL, 'Legal', 'legal-notice', 'Legal Notice', '<p>your text</p>', '1'), (NULL, 'Legal', 'terms-and-conditions', 'Terms and conditions', '<p>your text<p>', '1'), (NULL, 'Legal', 'confidentiality', 'Confidentiality', '<p>your text<p>', '1');
```