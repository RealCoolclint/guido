## V0.20.12.26 — 20 décembre 2026
- Feat patch GUIDO · RECTO CURSU dans l'en-tête et icône d'onglet (assets/patch-guido-entete.png, dérivé du patch maître assets/PATCH_Guido.png)
- Feat ouverture Mercury commune de la Suite (splash et animation d'ouverture, patch animé assets/ambiance-guido.mp4), masquée à l'impression

## V0.18.12.26 — 18 décembre 2026
- Fix conformité charte (couleurs et rayons officiels, messages en majuscules)
- Fix insert en gras reconnu comme insert
- Fix avertissement GDO-402 sans répétition
- Feat GDO-403 (passage à 2 fiches par A4 signalé)
- Sécurité empreinte d'intégrité sur JSZip
- Fix « rien ne se perd » (parties vides gardées, lignes « TITRE : » du Word conservées)
- Feat preuve « lignes du script → lignes sur les fiches » et code GDO-503
- Feat bande scotch (4 côtés par défaut ou haut et bas, 5 à 20 mm, repère pointillé)
- Fix texte des fiches en noir pur à 100 % (la couleur grise de l'interface ne déteint plus sur le papier)
- Changement taille de texte par défaut 11 pt
- Fix texte d'aide 12 px
- Ajout réglages Impeccable versionnés (.impeccable/config.json) : la charte de la Suite prime (Lato, liseré des toasts, contraste papier)
- Feat deux niveaux de titres (Titre 1 = fiche, Titre 2 et lignes en gras = intertitres dans la fiche ; « ## » dans la zone 2)
- Changement texte en continu : les thèmes ne forcent plus de nouvelle fiche, séparation nette (trait + titre) dans le flux, titre jamais seul en bas de fiche · Changement en-tête réduit au titre du document et au numéro de fiche, pied « Suite » / « Fin du conducteur »
- Changement densité : en-tête réduit à une ligne fine, pied de fiche supprimé, interligne et espaces resserrés, taille par défaut 9 pt, bande scotch par défaut 6 mm (objectif 5 à 6 fiches pour un conducteur d'interview)
- Changement densité (2e passe) : questions à 8 pt par défaut, contexte et lancements à 87,5 % de la taille des questions, côtés à 6 mm minimum, marge de sécurité du découpage réduite à une demi-ligne (à valider sur papier)
- Fix taille et police des questions : la feuille commune imposait 14,4 px Open Sans aux textes de la fiche (le curseur de taille n'agissait pas sur les questions) ; la fiche reprend sa propre taille et Lato

## V0.17.12.26 — 17 décembre 2026
- Feat : dépôt d'un conducteur Word (.docx), .txt ou .md, détection invité, parties et inserts
- Feat : découpage automatique en fiches 10 × 15 (portrait ou paysage), numérotation, « Ensuite : … » en pied de fiche
- Feat : impression à taille réelle, 1 fiche par A4 (haut droite) ou 3 fiches par A4 avec traits de coupe
- Feat : messages lisibles avec codes GDO
