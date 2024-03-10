personne(pk_personne, prenom, nom, genre, date_naissance, nationalite, profession_anterieure, nbr_vol, age_recrutement, temps_espace, formation, fk_mission, statut)

agence(pk_agence, nom, fk_lieu)

lieu(pk_lieu, pays)

organisation(pk_organisation, nom, type, fk_lieu)

mission(pk_mission, nom, type, duree)