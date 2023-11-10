

**1 à n**

personne(_pk_personne_, nom, genre, date_naissance, date_deces, metier_pere, metier_mere, _fk_lieu,_ notes)

appellation(_pk_appellation_, nom, langue, _fk_personne_, notes)

institution(_pk_institution_, nom, date_fondation, type_institution, _fk_lieu_, notes)

creation(_pk_creation,_ _date_debut, date_fin, fk_personne,_ notes)

formation(_pk_formation_, nom, date_debut, date_fin, _fk_domaine_, notes)

**pas de relation**

domaine(_pk_domaine_, nom, definition, notes)

lieu(_pk_lieu_, nom, longitude, latitude, pays, continent, notes)

technique(_pk_technique_, nom, definition, notes)

style(_pk_style_, nom, definition, notes)

type(_pk_technique_, nom, definition, notes)

**n à n**

institution_de_formation(_pk_institution_formation_, _fk_formation_, _fk_institution_, notes)

decouverte_personne(_pk_decouverte_personne_, _fk_personne,_ _fk_institution_, notes)

diffusion_creation(_pk_diffusion_creation_, _fk_creation,_ _fk_institution_, notes)

commanditaire_creation(_pk_commanditaire_creation,_ _fk_creation,_ _fk_institution_, notes)

technique_creation(_pk_technique_creation,_ _fk_creation,_ _fk_technique_, notes)

type_creation(_pk_type_creation,_ _fk_creation,_ _fk_type_, notes)

style_creation(_pk_style_creation,_ _fk_creation,_ _fk_style_, notes)

collaboration_personne(_pk_collaboration_personne_, _fk_personne1,_ _fk_personne1_, notes)