# GUIDO — Catalogue des codes

*Préfixe : **GDO** · Convention : `TRANQUILITY_CODES_ERREUR.md` · V0.17.12.26*

| Code | Ce qu'on voit | Ce qui se passe | Que faire |
|---|---|---|---|
| GDO-401 | Type de fichier non pris en charge | Le fichier déposé n'est ni un Word (.docx) ni un texte (.txt, .md) | Déposer un .docx, un .txt ou un .md |
| GDO-402 | Un passage est trop long pour tenir sur une fiche | Une seule ligne du conducteur dépasse la hauteur d'une fiche (fiche encadrée en orange) | Couper la ligne en deux dans la zone 2, ou baisser la taille du texte |
| GDO-501 | Impossible de lire ce fichier Word | Le .docx est abîmé ou n'est pas un vrai .docx (ex. .doc renommé) | Ouvrir dans Word, « Enregistrer sous » en .docx, réessayer |
| GDO-502 | Aucun texte trouvé | Le fichier est lu mais vide | Vérifier le fichier, ou coller le texte dans la zone 2 |
| GDO-601 | Le module de lecture Word ne s'est pas chargé | Pas d'accès à Internet (bibliothèque JSZip sur cdnjs) | Vérifier la connexion, ou coller le texte du conducteur dans la zone 2 |
