Requête SQL sélectionnant les personne ayant exercé une activité dans le cadre du métier de couturière

     
    SELECT DISTINCT nom_personne
        FROM metier m
        LEFT JOIN
        activite a ON (pk_metier = fk_metier)
        LEFT JOIN
        personne p ON (fk_personne = pk_personne)
        WHERE nom_metier = 'couturiere';

