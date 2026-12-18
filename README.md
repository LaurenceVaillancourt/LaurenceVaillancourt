Compte créé par LaurenceVaillancourt pour le cours SCI6201 de l’EBSI

Jeu de données structurées en format JSON-LD présentant des événements touristiques et culturels ayant lieu en 2025 dans le Nord-Est canadien. Les informations quant aux événements incluent : titre, dates, lieux, références web, informations sur les organisateurs. 

1. Description du jeu de données
   
Titre : Événements touristiques et culturels 2025 - Nord-Est canadien.
Responsable : Office du tourisme de l'EBSI.
Dates : 2025.
Portée géographique et thématique : Événements touristiques et culturels organisés dans différentes villes du Nord-Est canadien.
Version : 1.0.

2. Structure des fichiers :
   
Variables :
subject : identifiant correspondant à l'événement.
startDate : date de début de l'événement en format W3C-DTF.
organizer : nom de l'organisateur de l'événement sous le format « Prénom Nom ».
name : nom de l'événement en vocabulaire libre.
location : identifiant du lieu de l'événement.
endDate : date de fin de l'événement en format W3C-DTF.
title : titre de l'événement en vocabulaire libre.
spatial : URI Wikidata du lieu lorsque disponible.
isReferencedBy : URL de l'événement.
URL : URI wikidata du lieu de l'événement.

Format et encodage : JSON-LD, encodage UTF-8

Valeurs manquantes : Les valeurs manquantes sont représentées par la valeur ''null''

3. Provenance :

Source : Données préparées par l'Office du tourisme de l'EBSI (déposé sur le Studium du cours SCI6201-A26).
Collecte : Données importées et modifiées dans OpenRefine.
Transformation : Les données ont été transformées en fichier au format JSON-LD.
Limites : Données limitées au événements de l'année 2025 ; un suivi et une mise à jour devra être faite à chaque année.

4. Réutilisation :
   
Format : jeu de données en JSON-LD et fichier de métadonnées (.xml).
Conditions d'accès : accès public sur GitHub.
Licence : licence ouverte Creative Commons CC0 1.0.
Citation : Office du tourisme de l’EBSI. (2025). Événements touristiques et culturels 2025 - Nord-Est canadien [ Jeu de données JSON-LD ]. GitHub : https://github.com/LaurenceVaillancourt/donnees-tourisme-nord-est-canadien-2025/blob/main/evenements_2025.jsonld.
