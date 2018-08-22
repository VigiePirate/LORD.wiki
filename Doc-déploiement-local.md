Pour déployer le site en local :

1. Il vous faudra une install serveur Apache + PHP 7 + MySQL
2. Créer les users SQL (lordrat_api, lordrat et lord_api) avec les mots de passe correspondant (à trouver dans les fichiers de config)
3. Importer les bases SQL lordrat_V1, lordrat_v2, lord_api, geonames (me demander un lien de téléchargement)
4. Donner les droits aux users sur ces bases
5. Ajouter vos IP dans la base lord_api, table app_keys, colonne IP
6. Editer les fichiers de configurations pour remplacer le domaine actuel (brobdingnag.pw, qui correspond au déploiement local chez Artefact) par le vôtre
7. Créer les hôtes, config DNS etc. Dans le fonctionnement actuel les URL front.brobdingnag.pw, admin.brobdingnag.pw, api.brobdingnag.pw et migrate.brobdingnag.pw correspondent chez Artefact à un path local /lamp0/web/vhosts/lord/front/, /lamp0/web/vhosts/lord/admin/ etc., à adapter à votre config locale
8. Générer et installer un certificat SSL local (si vous voulez rester en https) ou remplacer tous les https du code par http
9. Copier le code sur votre serveur

Warnings : 
1. La séparation du code en front / api / admin fait que des informations sont à dupliquer dans les fichiers *config.php de chaque partie (attention il y en a aussi dans les dossiers classes/)
2. Mettre un / à la fin des define d'URL (sinon concaténation foireuse des appels ultérieurs à l'API)

Pensez à faire une branche ou à exclure les fichiers de config de vos contrôles de version sinon l'édition des noms d'hôtes et des paths seront à refaire à chaque pull !