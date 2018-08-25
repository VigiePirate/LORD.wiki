(Attention, la numérotation des fonctionnalités a été modifiée par rapport au 1.0 diffusé en privé en pdf, pour faciliter la création des cartes dans le projet. Mise à jour du pdf en cours. Je n'ai repris ici que les fonctionnalités, il y aura une autre page wiki pour la BDD.)

1. Présentation
1. Bases de données
1. Fonctionnalités utilisateurs
    * 3.1 S'enregistrer 
    > Champs obligatoires : pseudo, mail, mot de passe, code postal, ville, pays, acceptation
des conditions générales d’utilisation du service. Le pseudonyme et l’adresse mail doivent être uniques. Le
mail est enregistré en minuscules. Gestion des caractères spéciaux dans les pseudonymes à améliorer
apostrophes, tirets... (soit les interdire, soit vérifier qu’ils ne posent plus de problèmes d’affichage, recherche etc.)

    * 3.2 S'identifier
    > Identification par mail + mot de passe. Mail insensible à la casse. Lors de la connexion, si
l’utilisateur possède des fiches en attente d’action de sa part, un popup, une notification en ligne
ou un texte voyant s’affiche pour lui signaler.

    * 3.3 Modifier son compte
    > Changer son mot de passe  
    Changer ses informations personnelles  
    Changer son adresse mail  
    Demander à changer son pseudonyme (soumis à validation par un modérateur)

    * 3.4 Réinitialiser son mot de passe
    > Envoi de mail avec un lien. Pas d’envoi de mot de passe en clair !

    * 3.5 Afficher un utilisateur
    > Afficher son avatar, son site, sa description, son nombre de rats enregistrés. Liens vers la liste de ses rats et vers sa fiche raterie si existante.

1. Fonctionnalités rats
    * 4.1 Enregistrer une fiche
    > Voir CDC complet et annexes pour workflow et liste des tests.

    * 4.2 Modifier une fiche
    > Tous les champs peuvent être modifiés par l’utilisateur. En particulier la fiche peut être cédée à un autre
utilisateur (modification du champ « propriétaire ».) Les modifications apportées par l’utilisateur n’écrasent pas les valeurs précédentes de la fiche tant qu’elles n’ont pas été validées au SAV (stockage dans une table de swap rats_sav) pour protection contre le vandalisme. Appliquer les mêmes vérifications automatiques qu’à l’enregistrement d’une nouvelle fiche.

    * 4.3 Consulter une fiche
    > Afficher les informations sur le rat, sa photo, la liste de ses descendants, le lien vers sa généalogie. Liens vers la fiche de l'éleveur, la fiche des parents, la fiche du propriétaire.

    * 4.4 Lister les fiches
    > Lister ses rats depuis son compte (onglets « Tous mes rats », « Mes femelles », « Mes mâles », « Mes rats décédés », « Mes fiches à corriger »)
    Lister les enfants d’un rat (à insérer lors de la consultation de la fiche)
    Afficher les rats dont les fiches sont au SAV, avec une mention (fiche non validée)
    Lister tous les rats d’un propriétaire depuis sa fiche utilisateur
    Lister tous les rats nés dans une raterie depuis sa fiche raterie
    Lister tous les rats d’une portée depuis la fiche portée

    * 4.5 Générer la généalogie
    > Visualisation à améliorer (coloriage des ancêtres communs, aspect ratio...)

    * 4.6 Rechercher un ou des rats
    > Maintien des possibilités actuelles de recherche et ajout d’une recherche par fourchette de date de naissance
(né avant le..., après le...).

1. Fonctionnalités rateries
    * 5.1 Enregistrer une raterie
    > Vérification que l’affixe et le nom sont disponibles, prise en charge des caractères spéciaux (apostrophes, tirets)

    * 5.2 Modifier une raterie

    * 5.3 Afficher une raterie
    > Afficher nom du propriétaire, site web, localisation (département ou code postal), présentation. 
    Boutons pour lister les portées, lister les rats nés sous cet affixe.

    * 5.4 S’enregistrer dans l’annuaire
    > Signaler que le code postal est obligatoire si la raterie souhaite être affichée dans la carte des rateries.

1. Fonctionnalités portées
    * 6.1 Enregistrer une portée
    * 6.2 Modifier une de ses portées
    * 6.3 Afficher une portée
    * 6.4 Ajouter un raton à une de ses portées
    > Lorsque les informations communes d’une portée ont été saisies (origine, date de naissance, ID des parents), possibilité de générer depuis la fiche portée un formulaire pré-rempli avec ces informations pour l’enregistrement d’un rat de la portée. (Bouton « ajouter un raton » ouvrant un nouvel onglet ?)

1. Fonctionnalités back-office
    * 7.1 Se connecter au back office
    > Affichage d’un « dashboard » et accès aux listes de rats par statut (validé, en attente action utilisateur, en attente action modérateur)

    * 7.2 Lister les fiches jamais traitées (premier passage au SAV)
    > Afficher la date d’arrivée de la fiche au SAV.

    * 7.3 Lister les fiches en attente de validation par un modérateur (après réponse de l’utilisateur)
    > Afficher la date d’arrivée de la fiche au SAV, la date de la dernière réponse de l’utilisateur, le pseudo du
modérateur qui traite la fiche. 

    * 7.4 Lister les fiches en attente de modification par l’utilisateur
    > Afficher la date d’arrivée de la fiche au SAV, la date de la dernière intervention d’un modérateur, le pseudo
du modérateur qui traite la fiche. 

    * 7.5 Intervenir sur une fiche rat
    > Changer le statut d’une fiche (« en attente d’action d’un modérateur », « en attente de modification
par l’utilisateur ».) 
    Déclencher une communication avec l’utilisateur (envoi d’un mail et/ou d’un message privé.)
    Les actions déclenchent la mise à jour de la « date de dernière modification. »

    * 7.6 Intervenir sur une fiche portée
    > Idem

    * 7.7 Intervenir sur une fiche raterie
    > Idem

    * 7.8 Intervenir sur un utilisateur
    > Editer les informations de la fiche (pseudo, mail, etc.), déclencher une procédure de régénération de mot de
passe. Ajout d’un commentaire consultable uniquement par les modérateurs. (Informations confidentielles, avertissements...)

    * 7.9 Communiquer avec un utilisateur
    > Envoyer un message privé ou un mail à l’utilisateur depuis une de ses fiches en attente, depuis son profil.

1. Fonctionnalités autres
    * 8.1 Messagerie interne
    > Possibilité d’envoyer un message privé à un autre utilisateur depuis sa fiche. Consultation des messages reçus,
suppression d’un message, etc.

    * 8.2 Calcul et affichage de statistiques
    > Onglet statistiques du site. Voir annexes.

    * 8.3 Responsiveness
    * 8.4 Edition des pages statiques depuis le SAV
    * 8.5 Courbe de poids
    * 8.6 Autres fonctionnalités mineures
    > Redimensionnement auto des photos (avec imagemagick ?)
    Génération d’un PDF pour les généalogies
    Impression d’une fiche
    Conserver des brouillons de fiches avant envoi au SAV