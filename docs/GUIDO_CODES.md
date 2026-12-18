# GUIDO — Catalogue des codes

*Préfixe : **GDO** · Convention : `TRANQUILITY_CODES_ERREUR.md` · V0.18.12.26*

| Code | Ce qu'on voit | Ce qui se passe | Que faire |
|---|---|---|---|
| GDO-401 | Type de fichier non pris en charge | Le fichier déposé n'est ni un Word (.docx) ni un texte (.txt, .md) | Déposer un .docx, un .txt ou un .md |
| GDO-402 | Un passage est trop long pour tenir sur une fiche | Une seule ligne du conducteur dépasse la hauteur d'une fiche (fiche encadrée en orange). L'avertissement n'apparaît qu'une fois par nouveau passage trop long | Couper la ligne en deux dans la zone 2, ou baisser la taille du texte |
| GDO-403 | Passage à 2 fiches par feuille | La marge A4 dépasse 5 mm, 3 fiches ne tiennent plus, GUIDO en met 2 | Redescendre la marge à 5 mm |
| GDO-501 | Impossible de lire ce fichier Word | Le .docx est abîmé ou n'est pas un vrai .docx (ex. .doc renommé) | Ouvrir dans Word, « Enregistrer sous » en .docx, réessayer |
| GDO-502 | Aucun texte trouvé | Le fichier est lu mais vide | Vérifier le fichier, ou coller le texte dans la zone 2 |
| GDO-503 | Des lignes du script manquent sur les fiches | Le nombre de lignes imprimées ne correspond pas au script, ou le Word n'a pas été lu en entier | Ne pas imprimer, vérifier la zone 2, prévenir l'admin de la Suite |
| GDO-601 | Le module de lecture Word ne s'est pas chargé | Pas d'accès à Internet (bibliothèque JSZip sur cdnjs) | Vérifier la connexion, ou coller le texte du conducteur dans la zone 2 |
