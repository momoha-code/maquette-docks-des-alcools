# Docks des Alcools, maquette 3D : sources et hypothèses

Fichier : `Maquette 3D - Docks des Alcools.html` (même dossier). Il s'ouvre dans Chrome, Edge ou Safari (iPad compris), avec une connexion internet pour charger le moteur 3D (three.js 0.170, jsDelivr). La géométrie des bâtiments et des variantes est embarquée dans le fichier (environ 3,4 Mo).

Repère de la maquette : X le long du bâtiment, de la file M (sud) à la file A (nord) ; Y en travers, de la façade SNCF (0) vers l'avenue ; hauteurs comptées depuis 39,90 NGF.

Établi le 09/12/2026. Mise à jour : 09/12/2026 (deuxième version).

## Ce qui a changé depuis la première version

1/ Les bâtiments ne sont plus redessinés à partir des plans : ils sont tirés de la maquette Revit du projet d'Ahmad (voûtes, verrières, murs, menuiseries, planchers, poteaux, poutres, escaliers, noyaux, garde-corps), soit 480 000 triangles après simplification au centimètre.

2/ Les niveaux ont été corrigés d'après cette maquette : R+1 de B à 44,00 NGF (et non 42,83), mezzanines de B à 47,04, R+2 sous la voûte K-L à 48,36 ; A2 à 42,57, 45,81, 48,96 et 51,74 ; A1 à 42,57 et 45,54 ; C à 42,10. A1 occupe toute la profondeur jusqu'à A2 : le « jardin en creux » de la première version est supprimé.

3/ Trame recalée : files K à D à 31,7 / 41,7 / 51,7 / 61,8 / 71,8 / 81,9 / 91,9 / 101,9 m de la file M, file L à 12,4, file A à 127,2.

4/ Façades : enduit clair et tympans vitrés côté avenue, brique jaune sur A1, brique sur C, d'après la perspective du PCM3 et les photographies (la première version prenait une plaquette sombre).

5/ Contexte refait : A1 et périphérique à leur position et à leur hauteur relevées, bretelle de l'A1 vers le périphérique ajoutée, chaussées de l'avenue de part et d'autre de l'A1, parvis un mètre au-dessus du trottoir.

6/ Orientation : l'axe du bâtiment est pris à 8,3° à l'ouest du nord (boussole et soleil corrigés).

7/ Nouvelles commandes : périphérique et A1 affichés ou masqués ; phasage (conservé, créé, démoli) ; niveaux créés affichés ou masqués ; choix du projet futur au-dessus (aucun, rooftop RDI, toit padel et basket, extension Paris Gate, hôtel). Le rooftop n'est plus affiché par défaut : il n'est pas autorisé.

## Pièces exploitées, élément par élément

| Élément | Pièce exploitée | Ce qui en est tiré |
|---|---|---|
| Bâtiments A1, A2, B, C (géométrie complète) | `T:\Ahmad\DOCKS_PARIS BASKET BALL\DOCKS_TOIT PADEL.3dm` (maquette Revit exportée, calques « Vue 3D ») ; contrôle sur `DOCKS_DALLS.3dm`, même bâtiment | maillages des voûtes, verrières, murs, murs-rideaux, portes, planchers, poteaux, poutres, escaliers, ascenseurs ; altitudes : sous-sol 36,7, parvis 39,64, RDC 39,6, niveaux listés ci-dessus |
| Calage de la maquette d'Ahmad | même fichier : poteaux et planchers | décalage de 77,15 m le long de l'axe, 71,8 m en travers, 40,30 m en hauteur (sous-sol à 36,7 NGF, RDC à 39,6 NGF) ; files K à D retrouvées à 0,2 m près |
| Altitudes des toitures | `7 - Etudes et intervenants\8 - SECC (...)\1- PLANS\plans EP+verrière+désenfumage.pdf` | inchangé : contrôle des noues et des clés |
| Chiffres clés | plaquette 2025, formulaire du PCM (`00_FORMULAIRE cerfa_13411-11_PCM 2023 DEC.pdf`), notice du PCM2 (`PCM2\101-Dock_Notice archi_PCM2024 JUIN.pdf`) | ajout de la date du permis initial (23/03/2018) et des 37 places de la notice de juin 2024 à côté des 31 du formulaire |
| Façades et teintes | `7 - Etudes et intervenants\1 - ARCHI CDP ( AHMAD)\DDA_PCM3 _JPG.jpg` (perspective depuis l'avenue) ; photographies de l'état existant dans `0 - Archives\Projet Futur\1 PC2\200202\Docks des Alcools - Présentation projet- V2.pdf` | enduit clair, tympans vitrés à meneaux, brique jaune sur A1 ; brique sur C ; quatre tours d'escalier devant la façade est de B dans l'état existant |
| Phasage : démolitions | `2 - PC PCM AT DP\PC obtenu 2018\PROJET.zip`, plan `A1_PC27_PL MASSE DEMOLITIONS.pdf` | quatre tours d'escalier cylindriques démolies ; zones de planchers démolies repérées mais non représentées (niveau non lisible) |
| Phasage : créations | notice architecturale du PCM (`03_NOTICE ARCHITECTURALE (recu 2024-02-06).pdf`) et notice du PCM2 | mezzanines nouvelles côté SNCF dans B, noyau neuf et mezzanine de A2, menuiseries et verrières neuves |
| A1, périphérique, bretelle | `0 - Archives\Projet Futur\1 PC2\191120_LBSK\191119_Paris Gate SOURCE.3dm` (calques ROADS), recalé sur le bâtiment (écart moyen 0,3 m) ; notice du PCM2 : « avenue du Président Wilson surplombée par l'autoroute A1 », périphérique au contact | A1 entre 62 et 84 m de la façade SNCF, tablier à 5,5 m au sud du site, 4,2 m au milieu, 1,6 m au nord, puis tranchée ; périphérique en viaduc, dessus à 14,6 m au-dessus du RDC, 66 à 98 m au sud de la file M ; bretelle de 10 m passant à 25 à 50 m au sud de C |
| Orientation | repère de la même maquette Libeskind | axe du bâtiment à 8,3° à l'ouest du nord |
| Projet futur : rooftop | `11 - Valorisation\Rooftop ALCOV\1299-DDA plateforme-Faisabilite.pdf` (RDI, 17/03/2026) | inchangé, désormais en variante |
| Projet futur : toit padel et basket 3x3 | `DOCKS_TOIT PADEL.3dm` (calques « 3D », « Default », « Proposition facade ») ; `11 - Valorisation\Padel en toiture\DOCKS_PADEL.pdf` (janvier 2026) | poutres entre voûtes, dalle dessus à 51,90 NGF de 27,3 à 104,7 m, édicules d'accès, écran côté avenue ; quatre terrains de padel 20 x 10 m, demi-terrain de basket 3x3 15 x 11 m (option avec le basket en toiture) |
| Projet futur : extension Paris Gate | `191119_Paris Gate SOURCE.3dm` (calques EXTENSION UPDATED) ; `1 PC2\200202\Docks des Alcools - Présentation projet- V2.pdf` ; `0 - Archives\Projet Futur\14 - Images\Perspective extension validée PJ.jpg` (juin 2021) | trois barres vitrées, treillis, quatre noyaux, porte-à-faux nord et sud, jusqu'à 35 m ; 10 500 m² existants et 9 000 m² d'extension |
| Projet futur : hôtel | `0 - Archives\Projet Futur\DDA_Faisabilité Hotel.pdf` (décembre 2023) | 103 chambres dans le bâtiment A, par niveau |
| Abords | notice paysagère du PCM (Atelier Paul Arène, juin 2023) | inchangé ; arbres déplacés hors de l'emprise d'A1 |

## Hypothèses restantes

1/ Orientation : le repère de la maquette Libeskind est supposé géographique ; l'angle de 8,3° n'est pas contrôlé sur un plan cadastral.

2/ Simplification : sommets regroupés à 2 cm (5 cm pour les menuiseries, garde-corps et escaliers) ; les petits profils sont adoucis. Les matériaux de la maquette Revit ne sont pas transmis par l'export : les teintes sont choisies.

3/ Phasage : la maquette Revit ne porte pas les phases. Voûtes, poteaux, murs et planchers bas sont comptés conservés ; menuiseries, verrières et noyaux, créés ; les mezzanines côté SNCF, la passerelle centrale de B et la mezzanine haute de A2, créées (bouton « Niveaux créés »). Les deux voûtes démolies du lot A citées par la notice ne sont pas situées par les pièces lues.

4/ Tours démolies : diamètre 6,4 m et hauteur 8,4 m estimés sur le plan PC27 et les photographies.

5/ Voies : tracés et hauteurs relevés sur une maquette d'architecte de 2019, à environ 1 m près ; nombre de voies, piles, écrans et murs de soutènement schématiques ; avenue et trottoirs approchés.

6/ Variante padel : le dossier présente trois options ; celle retenue place le basket 3x3 en toiture. La grille de protection côté périphérique n'est pas dessinée dans la maquette d'Ahmad : seul l'écran côté avenue est repris.

7/ Variante Paris Gate : la maquette Libeskind de 2019 est antérieure à la perspective validée de 2021 ; les formes peuvent différer.

8/ Variante hôtel : volume inchangé ; les plateaux éclairés signalent les niveaux occupés, pas l'implantation des chambres.

9/ Contexte urbain : immeubles voisins en volumes simples, Adidas Arena en volume approché.

10/ Pavillon ALCOV (27 m de diamètre) non représenté : implantation non arrêtée.

## Contrôles effectués

Chargement vérifié dans Chrome sans interface, au format iPad (1 180 x 820) : aucune erreur dans la console ; chaque bascule (périphérique, A1, phasage, niveaux créés, contexte, étiquettes) activée puis désactivée, chacune des cinq positions du sélecteur de projet futur, les sept vues, le mode soir et les quatre onglets. Contrôle des volumes par cartes de matériaux générées par script (vue de dessus et vues de la maquette). Second avis Gemini indisponible (quota épuisé), second avis Codex indisponible (limite d'usage) : sept images réduites (perspective du PCM3, perspective d'extension 2021, éclaté du toit padel, photographies du site, plan des démolitions de 2018) ont été examinées directement.

## Audit Gemini du 09/12/2026 (version 3)

Deux passes d'audit par Gemini sur captures d'écran, comparées aux pièces du permis (plan de masse A01, coupe A08, façades A09, perspective du permis modificatif, insertion PC6 du 14/06/2017).

Corrigé après la première passe :
1/ panneaux repliables, fiche du projet fermée au départ, menu fermé sous 1 280 px de large ;
2/ commandes en trois blocs (« Points de vue », « Explorer le bâtiment », « Variantes étudiées »), libellés sans sigle ;
3/ bouton « Accueil », aide gestuelle au premier écran, boussole qui remet le nord en haut ;
4/ étiquettes masquées derrière un bâtiment ou en chevauchement ;
5/ vue intérieure replacée dans la nef (elle butait sur un mur) ;
6/ arbres plus petits, façades éclairées le soir, couleurs franches du mode « Conservé, créé, démoli », faces de coupe gris foncé.

Corrigé après la seconde passe et sur demande de Mohamed :
1/ béton clair couleur sable, la même teinte sur A1, A2 et B (mesurée sur l'insertion PC6 : entre #D9D3C7 à l'ombre et #EBE6E0 au soleil ; teinte retenue #DDD3C0) ;
2/ vitrages ajoutés côté voies ferrées, là où la maquette de l'architecte laisse des baies ouvertes (rez-de-chaussée de la halle B, travée sud, pignon de A2) ;
3/ « Étage par étage » : libellés en français courant, étiquettes déportées, un étage se voit seul en le touchant ;
4/ calques (périphérique, autoroute A1, quartier, étiquettes, planchers neufs) en style discret, la couleur pleine étant réservée au point de vue et à la variante choisis ;
5/ image recentrée dans l'espace libre quand un panneau est ouvert.

Écarté, et pourquoi :
1/ pivoter les voûtes de A1, vitrer les tympans arrière de la halle B, ajouter des lanterneaux en faîtage : ces demandes viennent des plans du permis, or les volumes de la maquette sont ceux de la maquette numérique de l'architecte (novembre 2025), plus récente ;
2/ cote du premier étage de B à 44,26 NGF (coupe A08) au lieu de 44,00 (maquette de l'architecte) : laissé à 44,00, non tranché.

Reste à parfaire (relevé par Gemini, non bloquant) : terrain coupé net en mode coupe, sol de la vue intérieure sans texture, portique caténaire devant la vue côté voies ferrées, halos sous les candélabres le soir, plateau de la variante padel trop massif.

## Version 4 du 09/12/2026 au soir (retours de Mohamed)

Sources ajoutées : insertions du permis modificatif de juin 2023 (`2 - PC PCM AT DP\PCM1\A10_PC6_INSERTION.pdf` et A10.1 à A10.4), plan du rez-de-chaussée A04 du même dossier, vue aérienne Google Maps du 09/12/2026.

1/ Façade de la halle B sur l'avenue refaite d'après l'insertion A10 : par voûte, trois travées vitrées au rez-de-chaussée et à l'étage, tympan vitré, ossature béton apparente, menuiseries noires. La maquette de l'architecte y portait des panneaux classés « mur », rendus opaques.
2/ Vitrages réfléchissants (reflet du ciel).
3/ Soir : éclairage de façade, dix sources chaudes en pied de façade côté avenue.
4/ Entrée principale au milieu du parvis (plan A04 : « accès principal ») : portique sur la clôture, marquise à la porte de la halle, étiquette.
5/ Toitures de A1 et A2 en couverture sombre (insertions A10.1 et A10.4).
6/ Quartier, d'après la vue aérienne : hôtels au sud-est, bâtiments bas en face, cimetière parisien de La Chapelle à l'est ; voisins en gris pour laisser ressortir le projet.

Non repris : la façade de A1 sur l'avenue (trame de fenêtres régulière sur l'insertion A10.1) reste celle de la maquette de l'architecte ; l'immeuble blanc à toit rouge au nord, la bretelle et le tracé courbe du périphérique visibles sur A10.1 restent approchés.

## Version 5 du 10/12/2026 (audit des façades contre la planche A09 du permis modificatif)

Constat : la maquette numérique de l'architecte porte les menuiseries mais pas les verres. Sur l'avenue, chaque vitrage y est un panneau classé « mur » ; côté voies ferrées, les baies du rez-de-chaussée sont vides. La version 4 avait superposé une seconde grille de menuiseries à celle de l'architecte : retirée.

1/ Halle B sur l'avenue (façade 02, insertion A10) : panneaux opaques retirés, verre posé derrière les menuiseries de l'architecte, sur les deux niveaux et dans le tympan de chaque voûte ; l'ossature béton et les jonctions entre voûtes restent celles de l'architecte.
2/ Bâtiment A1 sur l'avenue (façade 03) : bandeaux vitrés sur deux niveaux et lunettes sous les voûtes, posés au nu du mur derrière les menuiseries.
3/ Côté voies ferrées (façade 01) : rez-de-chaussée vitré avec montants, étage vitré ; les tympans des voûtes de B y restent pleins, comme sur la façade 01 et l'insertion A10.4.

Reste à reprendre : quelques panneaux du rez-de-chaussée de la halle B sur l'avenue encore opaques ; sol de la vue intérieure bleuté ; portes non figurées côté voies ferrées ; pignon ouest de A2 (fenêtres hautes du tympan) simplifié.

## Version 6 du 10/12/2026 (demandes de Mohamed et troisième audit Gemini)

Demandes : toitures en gris foncé hors verrières (sous-face des voûtes laissée claire à l'intérieur) ; le soir, bâtiment éclairé de l'extérieur (lumière chaude rasante sur les murs, plus forte en pied de façade, ciel de nuit).

Audit Gemini (captures comparées à la planche A09, aux insertions A10 et au plan A04). Jugé conforme : toitures, béton sable, volumes, clôture, organisation de l'interface. Corrigé d'après ses remarques :
1/ panneaux opaques restants du rez-de-chaussée de la halle B sur l'avenue retirés ;
2/ soir : menuiseries noires non lumineuses, vitrages moins brûlés, projecteurs du trottoir de A1 réduits, brique du bâtiment C conservée ;
3/ descentes d'eaux pluviales noires avec boîte à eau au droit de chaque file côté avenue ;
4/ tonnelle de la rampe du parking en lames ajourées au lieu d'un toit plein ;
5/ sous-face des voûtes claire dans la vue intérieure.

Écarté : déplacer l'entrée principale (elle est déjà entre les files G et H, comme le plan A04) ; supprimer le bassin (la notice paysagère le prévoit).

Non fait : menuiseries du pignon de A2 côté voies ferrées (un essai a été retiré, les montants dépassaient de la voûte) ; portes à l'arrière de la halle B ; sol de la vue intérieure encore bleuté ; verrières striées ; arbres en volumes simples ; terrain non figuré en coupe ; étiquettes parfois visibles à travers un bâtiment.

## Version 7 du 10/12/2026 (retours de Mohamed)

1/ Bâtiment C dans la même teinte sable que les autres (il était en brique rouge) ; ses baies sur le parvis sont vitrées derrière les menuiseries de l'architecte.
2/ Mode « Conservé, créé, démoli » retiré de l'interface (jugé sans intérêt).
3/ Toitures : le dessus des voûtes en béton est gris foncé comme la couverture (les voûtes de A1 apparaissaient rayées clair et foncé) ; la sous-face n'est claire que vue de l'intérieur.
4/ Arbres en bouquets de plusieurs volumes, plus légers ; ciel de jour plus bleu ; sol intérieur neutre ; étiquettes masquées aussi derrière les vitrages ; toit de tuiles de l'immeuble de logements au nord.

Non fait : façades sud et ouest du bâtiment C, pignon de A2 côté voies ferrées et portes arrière de la halle B (menuiseries sans verre ou non figurées) ; verrières striées ; terrain absent en coupe.

## Version 8 du 10/12/2026 (avoisinants d'après la vue aérienne)

Source : vue aérienne Google Maps du 10/12/2026, centrée sur le site, à l'échelle de 2,5 pixels par mètre ; positions reportées dans le repère de la maquette (précision de quelques mètres), hauteurs estimées.

1/ À l'ouest : la halle ne borde pas directement les voies. Une friche de chantier d'environ 100 m la sépare du faisceau ferroviaire, avec une voie de service courbe et un hangar à toit bleu au nord-ouest ; voies, caténaires et trains reculés d'autant.
2/ À l'est de l'avenue : long bâtiment à toit sombre et rangée à toits rouges le long de l'avenue du Cimetière, bâtiments d'activité, hôtel au sud-est, deux bâtiments au nord-est ; volumes orientés au nord vrai.
3/ Au nord : bâtiments bas accolés au site.
4/ Arbres d'alignement et bosquets aux emplacements relevés.

Non relevé : hauteurs réelles des voisins, détail des façades, tracé exact du périphérique et de la bretelle (repris de la maquette Libeskind de 2019).

## Version 9 du 10/12/2026 (plan de masse conforme au permis, plans des niveaux)

Plan de masse refait d'après les planches A01 (reçue le 06/02/2024) et A04 du permis modificatif, reportées par la trame des files (précision de l'ordre de 0,5 m) :
1/ limite de propriété et clôture en deux pans (elle était droite) ; trottoir à 0,7 m sous le parvis au lieu de 1,1 m ;
2/ rampe du parking le long de la clôture, sous pergola, entre les files K et J, desservie par une voie depuis le portail véhicule (elle était perpendiculaire à la façade) ;
3/ accès principal entre les files H et G : portail véhicule et portail piéton côte à côte, passerelle en bois en pente de 4 % jusqu'au dallage ;
4/ jardin de pluie en creux de part et d'autre de la passerelle (fond à 38,40 NGF), deux mares, terrasses en bois ;
5/ cinq abris à vélos en pergola de bois, accès secondaire au sud, accès technique, accès du quai de livraison contre le bâtiment A1 ;
6/ dallage en pied de façade avec îlots plantés et miroirs d'eau, pelouse boisée au sud, arbres aux emplacements du plan.

Plans des niveaux : bouton « Plans des niveaux » (plan de masse, sous-sol, rez-de-chaussée, 1er, 2e, 3e et 4e étages, toitures), avec zoom et déplacement. Planches A01 à A07 du permis modificatif de juin 2023, et A06 de juillet 2024 pour le 2e étage, recadrées sur le dessin, sans cartouche ni signature. En vue « Étage par étage », l'étage touché se présente vu de dessus avec son plan posé dessus (sous-sol, rez-de-chaussée, 1er étage, toitures).

## Version 10 du 10/12/2026 (voisin mitoyen, périphérique et bretelle, menuiseries, réalisme, audit Gemini)

Avoisinants, d'après la vue aérienne Google Maps et l'insertion A10.1 :
1/ immeuble mitoyen au nord, accolé au pignon du bâtiment A1 : R+3 enduit clair, fenêtres sur l'avenue, commerces au rez-de-chaussée, pignon nord aveugle, commerce bas attenant, toit de tuiles à croupes (hauteur et percements estimés) ;
2/ périphérique recalé : biais de 7,5° par rapport à l'axe de la halle, bord nord à 48 m de la file M, tablier de 41 m ;
3/ bretelle de l'A1 retracée en courbe continue (45 tronçons) : elle quitte l’autoroute à hauteur de l’accès principal, franchit l'avenue au sud du bâtiment C et rejoint le bord nord du périphérique ; aucun arbre sous son tablier.

Bâtiment :
4/ montants et traverses dans les baies du pignon de A2 côté voies ferrées ; franges irrégulières au sommet des voûtes supprimées ; trous aux angles des lunettes de A1 rebouchés ;
5/ verrières de toiture : la trame très serrée des menuiseries, qui scintillait de loin, est dessinée dans le verre (pannes tous les 0,98 m, chevrons tous les 2,40 m) ;
6/ béton nuancé et légèrement sali en pied, joints debout sur les couvertures, vitrages de teinte variable par travée, bureaux allumés ou éteints le soir, voûtes lisibles le soir ;
7/ descentes d'eaux pluviales affinées ; façade ventilée du local transformateur (lot C1, rez-de-chaussée de la première travée) rendue en lames d'aluminium : la face vitrée de la maquette de l'architecte, posée dans le plan du mur, scintillait.

Parvis :
8/ portique de l'entrée retiré (absent des plans), portail véhicule coulissant figuré ouvert ; fond minéral dans le jardin de pluie à la place des mares bleues ; abris à vélos couverts, treillage de bois et grimpantes ; couverture vitrée sur la pergola de la rampe ; feuillage des arbres ajouré.

Interface :
9/ vue « Depuis l'avenue » replacée devant l'accès principal, au nord de la bretelle ;
10/ « Étage par étage » : sélecteur d'étage dans la légende ; le plan du permis se superpose en transparence aux volumes d'occupation, avoisinants masqués ;
11/ visionneuse des plans : fond gris clair, taux de zoom affiché ; coupe : terrain coupé figuré sous le bâtiment.

Audit Gemini de la version 10 (10/12/2026, 18 captures comparées aux planches A01, A04, A09 et aux insertions A10) : 6 points bloquants, 7 utiles, 4 mineurs. Traités : vue de l'avenue, bretelle tronquée et brisée, étage par étage, trous de A1, mares bleues, abris, portique, pergola, moiré des verrières, soir trop noir, grille du local transformateur, voisin nord, visionneuse, arbres, coupe, descentes. Non traités : menuiseries manquantes dans la maquette de l'architecte au rez-de-chaussée central de A1 (non redessinées, par règle) ; reflets de ciel nuageux sur les vitrages ; halos au sol des candélabres ; phares des voitures ; teinte brique de l'immeuble R+6 à l'est.

## Version 11 du 10/12/2026 (plus aucun vitrage couleur du mur, rendu « insertion »)

Vitrages :
1/ toute baie fermée par des menuiseries et restée sans verre est vitrée automatiquement (pignon est de A2, bâtiment C, pignon sud de la halle, cour entre B et A2) ; les panneaux de mur que la maquette de l'architecte posait dans ces baies sont retirés ;
2/ nez de dalle visibles en façade habillés d'un bandeau d'aluminium sombre (ils barraient les vitrages du premier étage d'une bande claire) ;
3/ verre sombre et réfléchissant, qui reprend le ciel et les nuages, comme sur l'insertion A10 du permis ; verrières de toiture assombries ; menuiseries gris anthracite ;
4/ côté voies ferrées, montants ajoutés à l'étage là où la maquette de l'architecte n'en porte pas ;
5/ le soir : bureaux éclairés en dégradé (plafonds plus clairs), une partie des travées éteintes, verrières moins lumineuses.

Rendu « insertion » :
6/ ciel bleu dégradé avec cumulus, brume à l'horizon, crépuscule bleu et pêche le soir ; soleil du matin sur la façade de l'avenue ;
7/ arbres au feuillage ajouré et silhouettes de passants, dessinés par programme et toujours tournés vers la caméra (aucune photographie) ; passants ajoutés sur le trottoir ;
8/ voitures à silhouette de voiture (capot, pare-brise, roues) ;
9/ point de vue « Insertion du permis », cadré comme la planche A10 ; les vues à hauteur d'œil s'affichent sans étiquettes ;
10/ teintes adoucies : pelouse, bois, enrobé, immeuble voisin ; léger vignettage.

Audit Gemini de la version 11 en cours de travail (18 captures comparées aux insertions A10 du permis) : 5 points bloquants, 7 utiles, 4 mineurs. Traités : baies beiges de A2, vitrages du soir, verrières, arbres et personnages flottant en coupe, cadrage de l'insertion, ciel, végétation, personnages, voitures, voisin nord. Non traités : tympans pleins de A1 (conformes à la façade 03 du permis, où seules les lunettes basses sont vitrées), petits retours de mur visibles dans quelques baies de A1, une baie très étroite du pignon est de A2, halos des candélabres et phares, texture du sol de la friche, portes sombres de la vue intérieure.

## Version 12 du 10/12/2026 (retours de Mohamed sur téléphone : vitres noires le soir, menuiseries de A1, bac acier noir)

1/ Le soir, toutes les travées sont éclairées (plus aucune vitre noire, côté avenue comme côté voies ferrées), avec une intensité variable d'une travée à l'autre.
2/ Façade de A1 sur l'avenue : les verres droits qui passaient devant les menuiseries sont supprimés (la façade est en biais, elle garde son vitrage par travée, posé derrière les menuiseries) ; le bandeau de plancher qui barrait les baies du premier étage est habillé d'une traverse d'aluminium ; des montants au pas de 0,56 m complètent les parties de travée où la maquette de l'architecte n'en porte pas.
3/ Toitures : bac acier noir de part et d'autre des verrières ; le soir, plus de lumière rasante orangée sur les couvertures.
4/ Verrières : une nappe de verre lisse recouvre les lames dessinées par l'architecte, qui zébraient de loin ; sa trame reprend les pannes et chevrons ; elle laisse passer la lumière des halles le soir.
5/ Portes dessinées en aluminium plein : vitrées. Baies étroites du pignon est de A2 : vitrées.
6/ Soir : halo et nappe de lumière au sol sous chaque candélabre, phares et feux arrière des voitures.
7/ Voitures espacées (plus de collision), personnages du toit padel en silhouettes, sol de la friche nuancé, vue « Étage par étage » recadrée au-dessus de la légende.

Reste : la dernière travée nord de A1 (contre l'immeuble voisin) n'a que son cadre ; tympans de A1 laissés pleins, conformément à la façade 03 du permis.

## Version 13 du 10/12/2026 (corrections après l'audit de la version 12 par Gemini, seize captures)

1/ Façade de A1 sur l'avenue : la dernière travée nord (contre l'immeuble voisin) a ses menuiseries aux deux niveaux, comme les neuf autres.
2/ Étiquettes : masquées aussitôt qu'un bâtiment du projet les cache (carte des hauteurs, plus de retard d'une à deux secondes) et quand elles touchent le bord de l'écran.
3/ Verrières : nappe de verre plus fine (maille de 0,30 m) et élargie d'une maille, plus de dents claires sur les bords.
4/ Quartier : cinq arbres relevés qui se retrouvaient sur les toits des immeubles voisins sont retirés ; le sol est prolongé aux deux bouts de la friche, le long des voies (le ciel se voyait au travers).
5/ Avenue : les passants sont tous sur le trottoir ; plus de voiture dans l'emprise de la bretelle.

Points vérifiés et laissés tels quels : la travée pleine à grilles de la façade côté voies, à droite de la file K, est conforme à la façade ouest du permis (local technique) ; les poteaux doubles de A1 aux noues des voûtes viennent de la maquette de l'architecte ; le candélabre du parvis est à 0,5 m de l'abri à vélos, il ne le traverse pas ; les arceaux en toiture du bâtiment C et la costière en segments de la première voûte sont ceux de la maquette de l'architecte.

## Version 14 du 10/12/2026 (retour de Mohamed : « les verrières sur le toit étaient mieux faites dans les versions d'avant »)

1/ Verrières : retour aux lames de la maquette de l'architecte, comme en version 11. La nappe de verre lisse posée par-dessus en versions 12 et 13 est retirée ; elle ne sert plus que de fond de verre sombre, 0,20 m sous les lames, pour que les vides entre lames ne laissent plus voir le mur ou le ciel. Le soir, les lames éclairées de l'intérieur redonnent les rayures dorées ; le bac acier reste noir.
2/ Candélabres de l'avenue décalés de 12 m : plus de mât au milieu de la vue « Depuis l'avenue ».
3/ Piles du périphérique au droit de l'avenue et de l'autoroute A1 déplacées hors des voies (bord de l'avenue, terre-plein central de l'A1, trottoir).

## Version 15 du 10/12/2026 (retours de Mohamed : alléger la maquette sans dégrader la qualité ; menuiseries de la partie arrondie)

1/ Allègement, sans aucune perte : le fichier passe de 5,9 Mo à 3,9 Mo. La géométrie de l'architecte est la même au centimètre près (contrôle triangle par triangle), elle est seulement rangée autrement avant compression (sommets dans l'ordre d'utilisation, écarts au lieu de valeurs). Les plans du permis ne sont pas recompressés, pour rester lisibles au zoom.
2/ Allègement à l'usage : l'image n'est recalculée que si quelque chose bouge (2 images par seconde au repos au lieu de 60) et l'ombre du soleil n'est recalculée que si autre chose que la caméra change. Moins de chauffe et de batterie sur téléphone, même rendu.
3/ Baies cintrées de la halle (côté parvis, les huit voûtes) : le cadre courbe de l'architecte ne fait que 2 à 10 cm, en segments, et donnait un bord en dents ; il est doublé d'un cintre d'aluminium régulier de 14 cm qui suit l'intrados réel de l'arc. Le verre s'arrête maintenant dans l'épaisseur de l'arc (il dépassait de quelques centimètres au-dessus).
4/ Vitrage automatique des autres baies : bords hauts et bas lissés sous les arcs et les rampants (ils sortaient en marches de 8 cm).

## Version 16 du 10/12/2026 (question de Mohamed : charger plus vite au démarrage)

Mesure sur le laptop, sans affichage : la préparation de la scène avant la première image passe d'environ 21 s à 3,5 s. Même géométrie, vérifiée par une empreinte (nombre de triangles et somme de contrôle par catégorie).
1/ Vitrages par travée : le lancer de rayons de la bibliothèque, qui parcourait toute la maquette à chaque rayon, est remplacé par un calcul direct (7 s → 1,3 s).
2/ Vitrage automatique des baies : calculé une fois à la fabrication du fichier et repris tel quel à l'ouverture (12 s → 0,1 s). Une signature des données d'entrée protège : si elle ne correspond pas, le calcul est refait à l'ouverture.
3/ Bibliothèque three.js en version compacte, demandée dès le début du chargement au lieu d'attendre la fin du fichier.
Non mesuré : la compilation des shaders et la première image sur un vrai téléphone.

## Version 17 du 10/12/2026 (demande de Mohamed : un plan avec les surfaces ; maquette intuitive et commerciale, à remettre à M. Journo pour présenter le projet)

1/ Plans des surfaces : les cinq schémas de repérage des surfaces de plancher construit après curage, établis par l'architecte (`7 - Etudes et intervenants\1 - ARCHI CDP ( AHMAD)\1- PLANS\DOCKS_REPÉRAGE DES SURFACES…pdf`, fichiers d'avril et de mai 2026 : sous-sol, rez-de-chaussée, 1er, 2e, 3e et 4e étages), sont dans la visionneuse (bouton « Plans des surfaces »), avec une légende par bâtiment. Seuls le contraste et la saturation des aplats ont été renforcés pour la lecture à l'écran ; le cartouche et la liste des déductions sont rognés.
2/ Surfaces reprises telles qu'écrites sur ces plans, en m² : sous-sol A1 612,8, A2 771,8, B 1 890,8 ; rez-de-chaussée A1 430,4, A2 658,1, B 2 145,7, C 323,6 ; 1er étage A1 456,7, A2 658,4, B 2 201,3, C 304,6 ; 2e étage A1 456,7, A2 658,4, B 590,8 ; 3e étage A2 468,9 ; 4e étage A2 141,0. Totaux calculés : A 5 313,2, B 6 828,6, C 628,2, ensemble 12 770,0 (9 494,6 hors sous-sol). Sur les plans du rez-de-chaussée et du 1er étage, la légende de la zone violette porte « Surface B » une seconde fois : c'est le bâtiment C (repère C sur le dessin).
3/ Ces surfaces sont des planchers construits, sans déduction ; elles ne sont pas la surface de plancher du permis (10 173 m² après travaux) ni une surface locative. L'onglet « Surfaces » de la fiche le dit. Autres bases existantes, non reprises : tableau « Surface du plancher par bâtiment » de 2024 (`2 - PC PCM AT DP\Surface SDP Locative_ Projet.pdf` : A 5 054, B 4 753,46, C 637,79, total 10 445,25 ; 10 695,83 avec les mezzanines à créer).
4/ Écran d'accueil (titre, trois chiffres, « Lancer la présentation » ou « Explorer librement ») à la place de l'écran de chargement.
5/ Présentation guidée en neuf étapes (bouton du menu, de la barre du bas et de l'accueil ; flèches du clavier, plein écran) : le site, l'adresse, l'avenue, les voûtes, la coupe, les niveaux avec leur surface, le soir, les variantes à l'étude, la conclusion. Textes et chiffres tirés du dossier de présentation 2025 (`11 - Valorisation\Présentations\Dossier Présentation - Dock des Alcools - 2025.pdf` : 10 200 m², 6 500 m² de bureaux divisibles, 1 300 m² de commerces ou de restauration, métro 12 Front Populaire à 500 m, RER B et D, tramways T1 et T8, campus Condorcet 15 000 étudiants, 7 millions de véhicules par mois), de la notice paysagère (37 arbres) et des cotes de la maquette (hauteurs, portées). La desserte est reprise telle qu'écrite dans le dossier, sans vérification.
6/ Fiche : onglet « Surfaces » (tableau par niveau et par bâtiment), rubrique « L'emplacement » dans « L'essentiel ». Étage par étage : surface de chaque niveau sur les boutons. Sur téléphone, les quatre calques sont rangés derrière un bouton « Calques ».
7/ Audit de l'interface par Gemini (douze captures) : corrigés les formulations (« variante à l'étude » au lieu de « non autorisé », « étude RDI » retiré), l'étiquette « Friche de chantier » masquée en présentation, l'explication de l'écart entre plancher construit et surface de plancher du permis, la vue du soir prise depuis les voies, la barre du bas sur une ligne, le menu replié quand la fiche s'ouvre. Signalés et non traités, faute de données : surface locative (SUBL), certifications environnementales, nombre de places à afficher, contact de commercialisation.
Non vérifié à l'écran : l'étape 5 en coupe dans la présentation et les dernières corrections de l'audit (capture arrêtée par manque de mémoire vive sur le laptop) ; leur syntaxe est contrôlée, et toutes les autres étapes ont été capturées avant ces corrections.

## Version 18 du 11/12/2026 (demande de Mohamed : audit par Claude, Gemini et Codex, corriger les erreurs, améliorer, rendre la maquette fluide)

Trois audits du code (Claude, Codex, Gemini), un contrôle visuel de 27 captures par Gemini, puis une relecture du nouveau code par Codex. Aucune géométrie, aucune teinte et aucun cadrage validé n'ont été changés, sauf l'étape 2 de la présentation et la coupe en long (voir 6/).

1/ Fluidité, mesurée sur le laptop (carte Intel Iris Xe, fenêtre de 1504 x 1003 points, soit 2256 x 1504 pixels) : 11 images par seconde en rotation et 9 en changement de vue avec la version 17 ; 48 à 54 et 53 avec la version 18, l'image restant en pleine définition à l'arrêt. Sur un écran de 1920 x 1080 : 43 à 51 images par seconde. Causes traitées : le tampon de profondeur logarithmique, qui obligeait la carte graphique à calculer toutes les surfaces cachées (47 ms par image, 19 ms sans lui), est retiré, le plan proche de la caméra suivant la distance de visée ; l'ombre du soleil n'est plus recalculée pendant un simple mouvement de caméra ; la définition baisse d'un cran pendant le mouvement si la cadence l'exige et revient nette à l'arrêt ; les panneaux ne refloutent plus l'image pendant le mouvement.
2/ Arrêts supprimés : l'entrée en coupe figeait la maquette environ 12 s sur ce laptop (recompilation de tous les matériaux), 0,03 s désormais ; l'entrée en vue étage par étage 1,8 s, 0,08 s désormais (les lampes de façade ne changent plus de configuration) ; la première variante 0,6 s, 0,03 s désormais (éléments masqués préparés pendant les temps morts). Les mouvements de caméra durent leur durée prévue même quand la cadence baisse.
3/ Profondeur : seize vues standard et quatorze cadrages difficiles (lointains, rasants, proches) comparés pixel par pixel entre l'ancien et le nouveau réglage, à caméra identique ; aucun défaut introduit, et un scintillement sur l'arc d'une toiture disparaît.
4/ Erreurs corrigées : plantage de la visionneuse en recliquant « Plans du permis » depuis le plan de masse ou les toitures ; lien mal formé qui bloquait le chargement (`plans`, `iso`, `cam`, `presentation`, `vue`) ; niveau isolé affichant l'étiquette d'un autre niveau, et les étiquettes des niveaux masqués ; plan du 1er étage caché par le plateau de la halle ; caméra relancée en boucle en choisissant un niveau pendant l'ouverture de l'éclaté ; niveau resté isolé après « Accueil » ; hôtel non coupé par la coupe et projeté à 49 m en vue par étage ; étiquettes restées éteintes après une vue à hauteur d'œil ; « Planchers neufs » non rétabli depuis la vue par étage ; boussole décalée de 16,6° (signe de l'orientation inversé, le nord vrai est à 8,3° à l'est de l'axe du bâtiment) ; barre d'espace qui reculait après un clic sur « Précédent » ; Échap qui ne fermait ni la fiche ni les calques ; menu et fiche ouverts ensemble entre 1100 et 1600 points de large ; carte de présentation qui débordait sur téléphone à l'étape des niveaux ; légende qui recouvrait le plan sur téléphone ; pincement des plans qui ne suivait pas les doigts ; le paramètre `phasage` d'un ancien lien réactivait le mode retiré.
5/ Robustesse : message et bouton « Réessayer » si le moteur 3D (bibliothèque three.js, chargée depuis Internet) n'arrive pas ; message clair et arrêt net si la maquette embarquée est illisible ; reprise après une perte du contexte graphique ; plans posés sur les étages réduits à 2048 points sur téléphone, un seul en mémoire graphique ; ambiances du jour et du soir calculées une fois chacune.
6/ Ergonomie : le menu tient sans défilement de 720 à 1080 points de haut ; cadrage élargi sur écran étroit (téléphone tenu debout) ; coupe en long cadrée pour montrer les 136 m du bâtiment avec ses cotes de niveau, et bouton « Fermer la coupe » ; étape 2 recadrée pour garder le bâtiment entier au-dessus de la carte (caméra `250, 165, 170` vers `-20, 60, 0`) ; puce « Tous les niveaux » et bouton « Plan de ce niveau » ; ligne « Hors sous-sol » dans le tableau des surfaces ; aide aux gestes adaptée à la souris ou au doigt ; marges des téléphones à encoche ; panneaux fermés retirés de la navigation au clavier.
7/ Textes : « Jusqu'à 6 500 m² de bureaux divisibles » (formule du dossier 2025) ; « 1 300 m² envisagés pour des commerces ou de la restauration » (le permis porte sur des bureaux) ; 127 m de façades le long de l'avenue (trame de la maquette de l'architecte, files M à A : 127,2 m) ; onglet « Sources » débarrassé du mode « Conservé, créé, démoli » retiré ; sous-sol : 1 500 m² au dossier 2025 et 3 275 m² au relevé, les deux cités avec leur source ; « 10 500 m² existants » retiré de la variante Paris Gate (quatrième chiffre, non recoupé) ; étiquette « Hôtel voisin » pour ne pas confondre avec la variante hôtel.
8/ Laissé en l'état, à la décision de Mohamed : les vues « Depuis l'avenue » et « Vue d'insertion du permis » sont prises de 6,4 m et 7,1 m de haut (la caméra est relevée par la limite d'inclinaison), et non de 3,2 m et 1,7 m comme écrit dans le code ; c'est le cadrage vu et validé, il n'est pas changé. Défauts anciens constatés, non traités : bord d'ombre en escalier sur la chaussée à gauche de la vue d'insertion ; petit éclat bleu à la jonction de deux voûtes en vue des toitures ; vue intérieure nue.
9/ Non fait : embarquer la bibliothèque three.js dans le fichier pour un usage sans Internet (demande un téléchargement, à valider). Non vérifié : le comportement sur un vrai téléphone et sur Safari ; les mesures viennent d'un navigateur Chrome sans fenêtre sur le laptop.

## Version 19 du 11/12/2026 (demande de Mohamed : améliorer, fluidifier, raccourcir le chargement du début, mettre en avant le fait qu'on utilise la maquette)

Fichier de 4 477 631 octets (4 377 712 en version 18). Géométrie strictement identique à la version 18 : mêmes empreintes sur les 84 maillages de la maquette de l'architecte (985 563 sommets), les 419 objets et les 4 430 instances. Relue par Codex (code du moteur, 13 remarques) et par Gemini (cinq captures et code de l'interface, 23 remarques) ; les remarques retenues sont corrigées, celles qui ne le sont pas figurent au point 6.

1/ Chargement du début. Cause mesurée en version 18 : à la première image, le navigateur prépare un par un les 47 programmes graphiques de la scène (32,8 s sur un chargement de 40 à 44 s). En version 19 : préparation en parallèle et en arrière-plan (extension KHR_parallel_shader_compile), lancée pendant la construction de la scène à partir d'une liste embarquée de 118 couples matériau et forme ; les dix lampes de façade du soir ne sont plus comptées de jour, leur variante se prépare en arrière-plan après l'ouverture ; lecture de la maquette et dessin des feuillages confiés à des fils de calcul séparés ; résultats des lancers de rayons des vitrages précalculés à la fabrication (170 valeurs, liées à une empreinte du code : un précalcul périmé ou tronqué est écarté et tout est recalculé) ; contrôle des erreurs de programmes coupé hors mode `?debug=1` ; barre de progression réelle.
Mesures (portable Intel Iris Xe, Chrome sans fenêtre, 1504 x 1003 à l'échelle 1,5, les deux versions l'une après l'autre) : sans aucun cache (programmes rendus uniques), 21,6 s et 25,0 s en version 18, 2,8 s et 3,8 s en version 19 ; profil de navigateur neuf, 23,1 s contre 4,1 s ; ouvertures suivantes, 6,4 s et 6,6 s contre 3,7 s et 2,7 s. Plus tôt dans la soirée, machine plus chargée : 40 à 44 s contre 8,4 à 9,1 s. Ces chiffres valent pour ce portable ; non mesuré sur un autre poste.

2/ Fluidité. Pendant un mouvement, la définition réduite ne redimensionne plus la surface de dessin (elle est dessinée dans un coin puis agrandie) : à-coup de départ de 33 à 34 ms au lieu de 83 à 133 ms, 52 à 56 images par seconde dans les deux versions. Scénario complet rejoué sur les deux versions : pire intervalle entre deux images par étape de la présentation, 33 à 83 ms en version 19 contre 50 à 350 ms en version 18 ; coupe 50 ms contre 83 ; étage par étage 18 ms contre 50 ; passage au soir 34 ms contre 83. Aucun programme n'est créé après l'ouverture (ni à la première image, ni au passage au soir). La préparation de fond avance un objet à la fois (aucun arrêt de plus de 161 ms relevé) et ne fait plus baisser durablement la définition.
Passage au soir demandé dans les premières secondes : les vitrages et le ciel passent au soir tout de suite, l'éclairage de façade arrive en fondu dès que sa variante est prête (5,5 s relevées dans le pire cas, juste après l'ouverture). Une ouverture directe de nuit (`?soir=1`) charge les lampes d'emblée (6,7 s).

3/ Mise en avant de l'usage. Écran d'accueil : rubrique « Une maquette 3D à prendre en main » (Tournez autour du site, Approchez-vous des façades, Explorez chaque niveau et son plan) et second bouton « Explorer la maquette ». À l'entrée en visite libre, la maquette arrive d'un léger mouvement tournant, puis une invitation animée s'affiche sous le bâtiment (« Cliquez et glissez pour faire tourner la maquette », sur écran tactile « Glissez un doigt pour faire tourner la maquette ») ; elle s'efface au premier geste, à l'ouverture d'une vue, des plans, de la fiche ou du menu sur téléphone, et ne revient pas si la maquette a déjà été manipulée (simple rappel en bas). En présentation guidée, pastille « Vue libre : glissez pour tourner, molette pour zoomer » dans l'en-tête ; dernière étape : « La maquette est à vous : faites-la tourner, approchez-vous des façades, explorez chaque niveau et son plan. » et bouton « Explorer la maquette ». Curseur en forme de main sur la maquette.

4/ Corrections issues de Codex. Une erreur pendant la préparation de fond n'arrête plus l'affichage (repli sur le fonctionnement de la version 18) ; un fil de calcul sans réponse est abandonné au bout de 20 s et le calcul est refait sur place ; contexte graphique perdu puis restauré : la préparation reprend ; la préparation des éléments masqués ne recalcule plus l'ombre du soleil ; mémoire libérée après lecture de la maquette et des feuillages ; un lien direct vers un plan ne rend plus actives les commandes placées derrière la visionneuse.

5/ Corrections issues de Gemini. L'invitation ne couvre plus le bâtiment ni l'étiquette du bâtiment B (placée en bas, au-dessus de la barre) ; elle n'apparaît plus en même temps que le rappel du bas ni par-dessus un panneau ; la molette dans le menu ne la ferme plus ; quitter la présentation par Échap affiche le rappel ; la présentation rétablit les étiquettes si elles avaient été masquées ; plus de mot isolé dans l'en-tête du menu (« Wilson », « 2029 ») ; les trois arguments de l'accueil tiennent sur une ligne ; accueil compacté et défilable sur téléphone tenu en largeur. Défaut plus ancien trouvé en vérifiant sur écran de téléphone (390 x 844) : en coupe, la barre du bas débordait de l'écran (curseur et bouton « Fermer la coupe » coupés) ; elle passe maintenant sur plusieurs lignes.

6/ Vérifications et limites. Comparaison image par image de seize vues entre les versions 18 et 19 (1440 x 810) : 0,06 à 0,40 % de pixels différents, situés sur le contour des feuillages (désormais dessinés par le processeur) et sur les textes modifiés ; la vue de départ diffère par l'invitation affichée. Captures d'écran de téléphone en portrait et en largeur relues (accueil, visite libre, coupe, étage par étage, étapes 1, 5, 6 et 9). Chemin de repli sans compilation parallèle essayé (`?pgext=0`) : ouverture en 6,7 s, lampes comptées comme en version 18.
Remarques non retenues : mode « Conservé, créé, démoli » (retiré de l'interface) ; navigateur sans DecompressionStream (message d'erreur existant) ; libellé « Accueil » de la barre et symbole de la boussole, laissés tels que validés.
Non vérifié : un vrai téléphone, une tablette, Safari et Firefox (les mesures et les captures viennent de Chrome sans fenêtre sur le portable, en émulation pour le téléphone) ; le gain sur un poste plus puissant.
Toujours à la décision de Mohamed : embarquer la bibliothèque three.js dans le fichier pour un usage sans Internet (demande un téléchargement, environ 0,75 Mo de plus) ; hauteur des vues depuis l'avenue (6,4 m et 7,1 m).
Paramètres d'essai ajoutés à l'adresse : `pg=0` (pas de lancement anticipé), `pgext=0` (sans compilation parallèle), `arv=0` (ancien procédé de définition réduite), `debug=1`.

## Version bis du 12/12/2026 (essai demandé par Mohamed : « rendre la maquette comme une insertion, comme un vrai bâtiment », « dans une version bis sans modifier celle-ci, pour voir »)

Fichier séparé `Maquette 3D - Docks des Alcools - version bis (rendu insertion).html` (4 490 246 octets). La version 19 n'est pas modifiée (contrôle octet par octet). La maquette de l'architecte est identique (mêmes empreintes des 84 maillages). Aucune image ni donnée téléchargée : tout est calculé dans le navigateur.

1/ Ombres de contact (occlusion ambiante) : calculées quand l'image est à l'arrêt, d'après la profondeur et l'orientation des surfaces (passe GTAO de la bibliothèque three.js, chargée après l'ouverture), puis posées en multiplication sur l'image ; rayon de 1,7 m, intensité 0,8. En mouvement, rien n'est calculé ; l'ombre revient en fondu à l'arrêt. Les arbres et silhouettes en images sont inscrits dans la profondeur (sinon l'ombre de la façade située derrière se dessinait sur le feuillage, défaut constaté puis corrigé).
2/ Immeubles voisins (les neuf volumes simples du quartier) : façades à travées et étages réglés sur les dimensions de chaque volume, vitres qui reflètent le ciel, quelques stores, rez-de-chaussée vitré, toiture gravillonnée à acrotère, fenêtres éclairées le soir. **Ces façades sont inventées** (aucun relevé des immeubles réels) : les deux volumes bas voisins du projet restent sans fenêtres.
3/ Sols (terrain, chaussées, trottoirs, ballast, pelouses, viaducs) : variations de teinte à grande échelle.
4/ Lumière du jour plus franche (soleil 3,75 au lieu de 3,2, ambiance du ciel 0,74 au lieu de 0,95) et bords de l'image légèrement assombris.

Mesures (portable, Chrome sans fenêtre, machine chargée ce jour-là, les deux versions en alternance) : ouverture 5,2 à 6,0 s contre 4,3 à 5,2 s pour la version 19, l'écart venant d'un à-coup d'environ 0,8 s une seconde après l'ouverture (préparation des programmes des ombres de contact, pendant l'écran d'accueil) ; rotation 34 à 37 images par seconde contre 36 à 41 ; pire intervalle à l'arrêt 61 à 102 ms contre 54 à 72 ms. Scénario complet (neuf étapes, coupe, niveaux, plans, variantes, soir, fiche) : conforme, aucune erreur.
Constat : le gain est réel mais modeste ; l'image reste celle d'une maquette 3D. Un rendu « vrai bâtiment » demande des images réelles (photographie aérienne sous la maquette, photographies du site pour des insertions fixes), donc des téléchargements ou des prises de vue : à la décision de Mohamed.
Paramètre d'essai : `ao=0` (sans ombres de contact). Fabrication : `BIS=1` (script `mkbis.sh`, correctif `bis.py`, liste de programmes `pgman.bis.json` par `pgbake.bis.sh`).

## Version bis, deuxième étape du 12/12/2026 (photographie aérienne de l'IGN, accord de Mohamed : « ok »)

Même fichier que la version bis précédente, qu'il remplace (5 976 278 octets). La version 19 n'est pas modifiée. La maquette de l'architecte est identique (mêmes empreintes des 84 maillages).

1/ Source : BD ORTHO de l'IGN, service public `data.geopf.fr` (couche ORTHOIMAGERY.ORTHOPHOTOS, Lambert 93), deux emprises téléchargées le 12/12/2026 : 2 300 m de côté (2,0 Mo) et 800 m de côté à 20 cm (2,3 Mo). La mention « Photographie aérienne © IGN » figure à l'écran et dans la fiche : la garder. Date de prise de vue non relevée ; le marquage « 2024 PARIS » est visible sur l'A1 et la halle est en chantier.
2/ Calage sur le bâtiment : file M, file 1 = 652 916,5 ; 6 867 037,8 (Lambert 93) ; axe à 5,47° à l'ouest du nord de la grille. Contrôle par superposition : halle, bâtiment C, bretelle et périphérique se recouvrent. **Écart constaté** : la maquette utilise 8,3° (repère de la maquette Libeskind, jamais contrôlé, voir plus haut) pour la boussole et le soleil, soit environ 3° de trop ; laissé en l'état dans les deux versions.
3/ Sol, voies ferrées, friche, cimetière et toitures voisines : photographie. Les ponts (périphérique, bretelle, A1) sont effacés de la photographie, sinon ils apparaîtraient en double sous les viaducs dessinés.
4/ Voisins : 57 bâtiments dont l'emprise est relevée à la main sur la photographie, à la place des volumes approximatifs (l'Adidas Arena était à environ 75 m de sa place). **Hauteurs estimées** d'après la longueur des ombres, **façades dessinées**, sans relevé. 573 arbres placés sur les masses de végétation de la photographie.
5/ Avenue et A1 : dessinées au droit du projet (de X = -84 à 152 m), la photographie prend le relais au-delà. Rails, caténaires, trains et voie de service dessinés : retirés (position approchée, remplacés par les vrais).
6/ Mesures (portable, Chrome sans fenêtre, en alternance) : ouverture 4,8 à 5,1 s contre 3,8 à 4,1 s pour la version 19 ; rotation 54 à 60 images par seconde contre 50 à 57 ; un à-coup d'environ 0,7 s pendant l'écran d'accueil. Scénario complet (neuf étapes, coupe, niveaux, plans, variantes, soir, fiche) : conforme, aucune erreur.
7/ Limites : sol flou de près (20 à 28 cm par point, visible depuis le côté des voies) ; ombres de la photographie prises l'après-midi, alors que le soleil de la maquette est celui du matin ; au-delà des 57 bâtiments, le quartier est à plat ; vues à hauteur d'avenue peu changées. Non vérifié : vrai téléphone, Safari, Firefox.
Fabrication : `bis2.py` (appelé par `bis.py`), `calage.py`, `redresse.py`, `bati.py`, `photo.py`.

## Version 20 du 12/12/2026 (décision de Mohamed : « c'est très bien, la mets la bis dans la normal »)

La version bis avec la photographie de l'IGN devient la maquette normale (`Maquette 3D - Docks des Alcools.html`, 5 976 247 octets), sans autre changement que le titre de la page. La version 19 est gardée dans `Archives\`. Il n'y a plus de fichier « version bis » ; sur GitHub, l'ancienne adresse `bis.html` renvoie à la page normale.
Insertions de l'architecte (PC6, Architecture Patrick Mauger) : `2 - PC PCM AT DP\PCM1\A10_PC6_INSERTION.pdf` (06/23), A10.1 et A10.2 (02/24), A10.3 et A10.4 (04/24). Elles ne sont pas dans la maquette.

## Version 21 du 12/12/2026 (demandes de Mohamed : ajouter les insertions du permis ; « arrange la bretelle du périph, c'est moche actuellement »)

Fichier de 7 236 640 octets (5 976 247 en version 20, gardée dans `Archives\`). La maquette de l'architecte est identique (mêmes empreintes des 84 maillages).

1/ Échangeur entièrement refait d'après la photographie de l'IGN : bretelle de l'A1 vers le périphérique, bretelle symétrique à l'est (jusque-là à plat), A1 à deux chaussées (elle était dessinée avec 22 m de large, la photographie en montre environ 43), périphérique courbe (il était dessiné droit, son bord nord à une vingtaine de mètres trop près du projet au droit de la halle : 49 m de la file M au lieu de 69 m environ), boucle et descente au sud. Tabliers d'un seul tenant, garde-corps continus, marquages, zébras, piles espacées de 22 à 40 m environ au lieu d'une tous les 4 à 7 m, aucune dans la chaussée de l'avenue. Emprises relevées à la main sur la photographie (`voies.py`).
2/ **Hauteurs non relevées** : le périphérique garde 14,6 m et l'A1 son profil (maquette Libeskind) ; la pente des bretelles, la descente du périphérique vers l'est et la hauteur de la bretelle est (5,45 m) sont estimées. Piles et voitures : position d'illustration. Écrans antibruit du périphérique retirés (aucun visible sur la photographie).
3/ Insertions du permis : bouton « Insertions du permis » dans le menu, onglet dans la visionneuse, bouton à l'étape 3 et à la dernière étape de la présentation. Cinq planches PC6 d'Architecture Patrick Mauger (A10.1, A10, A10.2, A10.3, A10.4), images extraites des PDF de `2 - PC PCM AT DP\PCM1`, sans cartouche, signature ni tampon ; architecte, numéro et date rappelés en légende, mention Google Earth laissée visible sur l'image. Accès direct : `?plans=ins-1` à `ins-5`.
4/ Mesures (portable chargé ce jour-là, en alternance avec la version 20) : ouverture 6,8 à 7,9 s contre 7,6 s ; rotation 35 à 43 images par seconde contre 37 à 41 (rotation mesurée avant la reprise du point 5). Scénario complet conforme, aucune erreur. Non vérifié : vrai téléphone, Safari.
5/ Reprise le même jour après relecture de près : garde-corps de l'A1 continu devant le parvis, musoirs arrondis, piles sorties de l'avenue, boucle sud raccordée en biseau, bord ouest de l'avenue au sud du site recalé sur la photographie, aucun arbre sur la chaussée. Second avis Gemini indisponible (quota épuisé) : version non relue par une autre IA.
Fabrication : `bis3.py`, `voies.py`, `ins.json`.

## Version 22 du 12/12/2026 (demande de Mohamed : « optimisation générale, surtout fluidité, vitesse de chargement et correction des bugs, après on arrête là »)

Fichier de 7 238 134 octets. Maquette de l'architecte inchangée (mêmes empreintes) ; sept vues comparées à la version 21 au pixel : écart de plus de 25 niveaux sur 0,09 % des pixels au plus.

1/ Fluidité : les vitrages étaient dessinés en deux passes, avec recherche du programme graphique à chaque image (plus de 100 fois par image). Une seule passe désormais. En rotation, 54 à 57 images par seconde portable peu chargé ; portable chargé, 41 à 57 contre 37 à 44 pour la version 21.
2/ Ouverture en local : 3,3 à 3,8 s contre 3,9 à 5,7 s (quatre essais alternés). Textures de matières et feuillages calculés par le processeur, carte des étiquettes étalée après l'ouverture.
3/ Ouverture en ligne, débit bridé à 15 Mbit/s : premier affichage 0,5 à 0,9 s contre 2,1 à 3,8 s ; maquette prête en 6,6 à 7,2 s contre 7,7 à 8,8 s. Les plans et les insertions arrivent après le moteur, la visionneuse les attend au besoin.
4/ Corrections : boussole calée sur l'axe mesuré sur la photographie (5,9° à l'ouest du nord vrai au lieu de 8,3° ; le soleil et les ombres n'ont pas bougé) ; sur téléphone, crédit de l'architecte affiché sous les insertions et barre de la visionneuse plus compacte.
5/ Robustesse : 780 clics au hasard sur tous les boutons (trois séries), aucune erreur. Non vérifié : vrai téléphone, Safari, Firefox.
6/ `Archives\Sources de fabrication - version 22 du 12-12-2026.zip` : tout ce qu'il faut pour refabriquer le fichier à l'identique (essai fait), avec un mode d'emploi.
