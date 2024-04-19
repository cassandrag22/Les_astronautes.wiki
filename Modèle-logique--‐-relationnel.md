personne(pk_personne, prenom, nom, genre, date_naissance, fk_lieu_naissance, nationalite, profession_anterieure, nbr_vol, age_recrutement, age_1er_vol, temps_espace, fk_formation, fk_mission, statut, grade, fk_agence, definition)

agence(pk_agence, nom, fk_lieu, definition)

lieu(pk_lieu, pays, longitude, latitude, ville, definition)

organisation(pk_organisation, nom, type, fk_lieu, definition)

mission(pk_mission, nom, type, date_debut, date_fin, objectif, definition)

formation(pk_formation, domaine, fk_organisation, date_debut, date_fin, definition)

profession(pk_profession, poste, organisation,fk_lieu, definition)

exerce(pk_exerce, date_debut, date_fin, fk_personne, fk_profession)

participation(pk_participation, date_debut, date_fin, fk_personne, fk_mission)

a_fait(date_debut, date_fin, fk_personne, fk_formation)