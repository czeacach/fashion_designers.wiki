# Exploration et visualisation des données

## Visualiser les créateurs de mode 
### Requête SQL servant à sélectionner les personnes ayant exercé une activité de créateur de mode et à afficher leur nom et leurs différentes appellations

    SELECT DISTINCT nom_personne, appellation
    FROM metier m 
    JOIN activite a
    ON (pk_metier=fk_metier)
    JOIN personne p
    ON (fk_personne=pk_personne)
    LEFT JOIN appellation a2 
    ON (fk_personne_a=pk_personne)
    WHERE nom_metier= 'createur de mode '
    ORDER BY nom_personne ASC

## Vue correspondante de cette même requête SQL

    CREATE VIEW v_personne_exercant_activite_createur_de_mode_2 as
    SELECT DISTINCT nom_personne as nom_createur_de_mode
    FROM metier m 
    JOIN activite a
    ON (pk_metier=fk_metier)
    JOIN personne p
    ON (fk_personne=pk_personne)
    WHERE nom_metier= 'createur de mode '
    ORDER BY nom_personne ASC
