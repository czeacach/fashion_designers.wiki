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

### Vue correspondante de cette même requête SQL

    CREATE VIEW v_personne_exercant_activite_createur_de_mode_2 as
    SELECT DISTINCT nom_personne as nom_createur_de_mode
    FROM metier m 
    JOIN activite a
    ON (pk_metier=fk_metier)
    JOIN personne p
    ON (fk_personne=pk_personne)
    WHERE nom_metier= 'createur de mode '
    ORDER BY nom_personne ASC

## Visualisation des lieux de naissance
### Requête SQL servant à sélectionner les  lieux de naissance et les noms de toutes les personnes 

    SELECT nom_lieu, nom_personne
    FROM lieu
    JOIN naissance n 
    ON (fk_lieu=pk_lieu)
    JOIN personne p
    ON (fk_naissance=pk_naissance)
    ORDER BY nom_personne ASC


### Requête sélectionnant les lieux de naissance, les dates de naissance, les noms et les différentes appellations de de tous les créateurs de mode 
        SELECT nom_personne, appellation, nom_lieu, date
    FROM lieu
    JOIN naissance n 
    ON (fk_lieu=pk_lieu)
    JOIN personne p
    ON (fk_naissance=pk_naissance)
    LEFT JOIN appellation a2 
    ON (fk_personne_a=pk_personne)
    WHERE nom_personne IN (SELECT DISTINCT nom_personne
    FROM metier m 
    JOIN activite a
    ON (pk_metier=fk_metier)
    JOIN personne p
    ON (fk_personne=pk_personne)
    WHERE nom_metier= 'createur de mode ')
    ORDER BY nom_personne ASC

## Visualiser les formations des créateurs de mode
### Requête SQL servant à sélectionner les lieux de formations, les noms des institutions, le début des formations académiques réalisées par les créateurs de mode

    SELECT nom_personne, nom_domaine, nom_lieu ,nom_institution, date_debut
            FROM domaine d 
            JOIN formation f 
            ON (fk_domaine_f=pk_domaine)
            JOIN personne p 
            ON (fk_personne=pk_personne)
            JOIN institution i 
            ON (pk_institution=fk_institution_f)
            JOIN lieu l 
            ON (pk_lieu=fk_lieu)
            WHERE type_formation = 'formation académique' AND nom_personne IN (SELECT DISTINCT nom_personne
            FROM metier m 
            JOIN activite a
            ON (pk_metier=fk_metier)
            JOIN personne p
            ON (fk_personne=pk_personne)
            WHERE nom_metier= 'createur de mode ')
            ORDER BY nom_personne ASC

On peut ensuite exporter les données en format CSV comme [ici](https://github.com/czeacach/fashion_designers/blob/c0d1d3d6812de7bf6ac7df00985abee3b290775d/Visualisation_donnees_formation_createurs.csv) et analyser les données grâce à un tableau croisé dynamique.

On peut par exemple observer les domaines d'études les plus fréquents des créateurs/trices de mode:
![les domaines d'études les plus fréquents des créateurs de mode.](https://github.com/czeacach/fashion_designers/blob/39ac5098d19b082bf95cfa1b1572901ac069cb14/graphique_domaine_etudes_createurs%20de%20mode.png)

On peut également observer les institutions où ont étudié les créateurs/trices de mode:
![](https://github.com/czeacach/fashion_designers/blob/39ac5098d19b082bf95cfa1b1572901ac069cb14/graphique_institution_formation_createurs.png)

## Visualiser les rapports professionnels entre une personne et une institution
Requête SQL permettant de visualiser les personne ayant exercé une activité chez Dior, leur rôle au sein de la maison et les dates extrême de leur activité

    SELECT DISTINCT nom_personne, appellation, role_activite, date_debut , date_fin  
    FROM personne p 
    LEFT JOIN appellation a2 
    ON (fk_personne_a=pk_personne)
    JOIN activite a 
    ON(fk_personne=pk_personne)
    JOIN institution i 
    ON (fk_institution_act =pk_institution)
    WHERE nom_institution='Dior'

### Requête SQL permettant de calculer le nombre de femmes ayant travaillé pour la Maison Doucet
    SELECT COUNT (DISTINCT nom_personne)  
    FROM personne p 
    LEFT JOIN appellation a2 
    ON (fk_personne_a=pk_personne)
    JOIN activite a 
    ON(fk_personne=pk_personne)
    JOIN institution i 
    ON (fk_institution_act =pk_institution)
    WHERE (nom_institution='Maison Doucet')AND(genre="F")

## Visualiser les types d'artefact réalisés par les institutions

### Requête SQL sélectionnant les noms et les lieux des institutions ayant créé des collections de haute couture

    SELECT DISTINCT nom_institution, nom_lieu
    FROM artefact
    JOIN type_artefact ta2 
    ON (fk_artefact=pk_artefact)
    JOIN "type" t 
    ON (fk_type=pk_type)
    JOIN institution i 
    ON (fk_institution =pk_institution)
    JOIN lieu l 
    ON (fk_lieu=pk_lieu)
    WHERE nom_type='haute couture'
    ORDER BY nom_institution ASC

### Requête SQL sélectionnant les noms et les lieux des institutions ayant créé des collections de prêt-à-porter masculin et féminin
    SELECT DISTINCT nom_institution
    FROM artefact
    JOIN type_artefact ta2 
    ON (fk_artefact=pk_artefact)
    JOIN "type" t 
    ON (fk_type=pk_type)
    JOIN institution i 
    ON (fk_institution =pk_institution)
    WHERE nom_type='prêt-à-porter féminin'
    INTERSECT  
    SELECT DISTINCT nom_institution
    FROM artefact
    JOIN type_artefact ta2 
    ON (fk_artefact=pk_artefact)
    JOIN "type" t 
    ON (fk_type=pk_type)
    JOIN institution i 
    ON (fk_institution =pk_institution)
    WHERE nom_type='prêt-à porter masculin'
    ORDER BY nom_institution ASC