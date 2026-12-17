# GUIDO

**Recto cursu** — du conducteur à la fiche plateau 10 × 15.

App web de la Cellule Vidéo de L'Étudiant (dans l'esprit de la Tranquility Suite). On glisse un conducteur d'émission (Word .docx, .txt ou .md) ; GUIDO le découpe en fiches au format carte postale (10 × 15 cm) pour le talk et les interviews multicam, puis les imprime à taille réelle, jusqu'à 3 fiches par A4, avec traits de coupe.

## Utilisation

1. Ouvrir la page, glisser le conducteur.
2. Vérifier le texte dans la zone 2 (chaque modification met les fiches à jour) :
   - `# Titre` : nouvelle partie (nouvelle fiche)
   - `! TEXTE` : repère d'insert (extrait, jingle)
   - `TITRE : Nom` : invité affiché en en-tête
   - une ligne = une question ; `? ` ou `= ` en début de ligne force question / texte
3. Choisir le format, puis **Imprimer / PDF** : A4, échelle 100 %, marges « Aucune ».

## Statut

V0.17.12.26 — prototype. Codes d'erreur : `docs/GUIDO_CODES.md` (préfixe GDO).
