personne(pk_personne, prenom, nom, genre, date_naissance, fk_lieu_naissance, nationalite, fk_profession, nbr_vol, age_recrutement, age_1er_vol, temps_espace, fk_formation, fk_mission, statut, grade, fk_agence, definition)

agence(pk_agence, nom, fk_lieu, definition)

lieu(pk_lieu, pays, longitude, latitude, definition)

organisation(pk_organisation, nom, type, fk_lieu, definition)

mission(pk_mission, nom, definition)

formation(pk_formation, domaine, definition)

profession(pk_profession, poste_occupe, definition)

exerce(pk_exerce, date_debut, date_fin, fk_personne, fk_profession)

participation(pk_participation, date_debut, date_fin, fk_personne, fk_mission)

a_fait(date_debut, date_fin, fk_personne, fk_formation)