### n à 1
personne(pk_personne, nom, genre, date_deces, fk_naissance, notes)

appellation(pk_appellation, appellation, langue, type_apellation, fk_personne, notes)

institution(pk_institution, nom_institution, type_institution, fk_lieu, fk_domaine, notes)

artefact(pk_artefact, fk_institution, notes)

formation(pk_formation, nom_formation, date_debut, date_fin, fk_domaine, fk_personne, fk_institution,  notes)

activite(pk_activite, date_debut, date_fin, fk_institution, fk_domaine, fk_metier, notes)

naissance(pk_naissance, date, fk_lieu, fk_parent)

creation ( pk_creation, date_debut, date_fin, fk_artefact, notes)

### n à n
diffusion_artefact (pk_diffusion_artefact, fk_artefact, fk_institution, notes)

technique_artefact(pk_technique_artefact, fk_artefact, fk_technique,  notes)

type_artefact(pk_type_artefact, fk_artefact, fk_type, notes)

style_artefact(pk_style_artefact, fk_artefact, fk_style, notes)

soustype_pere(pk_soustype_pere, fk_pere, fk_parent, notes)

soustype_mere(pk_soustype_mere,  fk_mere, fk_parent, notes)

type_parent (pk_type_parent, fk_relation, fk_parent, notes)

type_collegue (pk_type_collegue, fk_relation, fk_collegue, notes)

relation_personne ( pk_relation_personne, fk_relation, fkpersonne, notes)

### Sans clé étrangère

domaine(pk_domaine, nom, definition, notes)

lieu(pk_lieu, nom, longitude, latitude, pays, continent, notes)

technique(pk_technique, nom_technique, definition, notes)

style(pk_style, nom_style, definition, notes)

type(pk_type, nom_type, definition, notes)

relation(pk_relation, personne_cible, personne_source, notes)

metier(pk_metier, nom_metier, definition, notes)

parent (pk_parent, notes)

mere (pk_mere notes)

pere(pk_pere, notes)

collegue(pk_collegue, notes)

