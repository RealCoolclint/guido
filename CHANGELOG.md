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

## V0.17.12.26 — 17 décembre 2026
- Feat : dépôt d'un conducteur Word (.docx), .txt ou .md, détection invité, parties et inserts
- Feat : découpage automatique en fiches 10 × 15 (portrait ou paysage), numérotation, « Ensuite : … » en pied de fiche
- Feat : impression à taille réelle, 1 fiche par A4 (haut droite) ou 3 fiches par A4 avec traits de coupe
- Feat : messages lisibles avec codes GDO
