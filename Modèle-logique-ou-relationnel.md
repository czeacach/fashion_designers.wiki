Ce modèle permet de transcrire le modèle conceptuel sous une forme relationnelle pour faciliter la création de la base de données

### n à 1
personne(pk_personne, nom, definition, genre, date_deces, fk_naissance, fk_institution, notes)

appellation(pk_appellation, appellation, langue, type_apellation, fk_personne, notes)

institution(pk_institution, nom_institution, type_institution, fk_lieu, fk_domaine, fk_date_fondation notes)

artefact(pk_artefact, definition, fk_institution, notes)

formation(pk_formation, nom_formation, type_formation, date_debut, date_fin, fk_domaine, fk_personne, fk_institution,  notes)

activite(pk_activite, definition, date_debut, date_fin,role, fk_institution, fk_domaine, fk_metier, fk_personne, notes)

naissance(pk_naissance, date, fk_lieu, fk_relation, notes)

lancement (pk_lancement, type_lancement, date_lancement, fk_artefact, fk_institution, notes)

relation(pk_relation, définition, date_debut, date_fin, fk_type_relation, fk_role_relation_1, fk_role_relation_2, fk_personne_1,fk_personne_2 notes)

### sans clé étrangère
domaine(pk_domaine, nom_domaine, definition, notes)

lieu(pk_lieu, nom_lieu, longitude, latitude, pays, continent, notes)

technique(pk_technique, nom_technique, definition, notes)

style(pk_style, nom_style, definition, notes)

type(pk_type, nom_type, definition, notes)

metier(pk_metier, nom_metier, definition, notes)

type_relation(pk_type_relation, nom_type_relation, définition, notes)

role_relation(pk_role_relation, type_role_relation, définition, notes)

### n à n
provenance_creation(pk_provenance_creation, definition, fk_personne, fk_creation, notes)

technique_artefact(pk_technique_artefact, fk_artefact, fk_technique,  notes)

type_artefact(pk_type_artefact, fk_artefact, fk_type, notes)

style_artefact(pk_style_artefact, fk_artefact, fk_style, notes)

