<head>
	<meta http-equiv="Content-Type" content="text/html; charset=utf-8"/>
<style>
// resets
s { text-decoration: none } 
s{ color: rgb(255,180,75) } //strike-through
em { font-style: normal; font-weight: normal }
em { color: rgb(97,158,218)} //italic emphasis
h1 {  
color: rgb(97,158,218);  
}  
</style>
</head>

##### A propos des Zones Humides

- FB a Reçu carte du SAGE
- AC lui indique que c'est la carte de la DRIEAT qu'il convient d'intégrer
- FB demande où trouver la source carte de départ au format  qgis
- AC écrit un Email à la DDT pour que la source lui soit envoyée

##### Présentation de la carte de départ avec ses différentes couches

- Base : cadastre au format EDIGEO
- Recopie des zones
- et des différents éléments
- questions sur la lisière
- questions des trames
- 


##### Couches cadastrale

- dans le cadastre manque l'Etang du Moulin
	- AC demande de l'ajouter en tant qu'habillage, comme cela était fait dans la carte d'arrêt du PLU

- Concernant la Rabette
	- son contour apparaissait comme habillage dans le PDF
	- or le contour du cadastre Edigeo est pratiquement identique
	- décision de supprimer l'habillage de la Rabette à supprimer puisque la donnée cadastrale la contient

- Nom de rues, très peu lisible dans le PDF
	- blanc avec des traits noirs dedans
	- même en tout blanc, çà se voit pas bien
	- en noir est-ce que çà se verrait mieux

	- Edigeo norme de présentation du cadastre, préconise le noir
	- On préfère ne pas trop changer lors de la présentation du graphique
	- AC valide le nom des rues en noir

- forme des parcelles avec trait noir, bâtiments en rouge, piscines en bleu avec le même bleu que le PDF
	- OK

- Concernant les terrains de sport : 
	- dans le PDF trait blancs, 
	- et donc, parfois on ne voit pas totalement le contour, 
	- comme dans l'image sci-contre
![Capture d’écran 2024-10-18 à 11 26 04](https://github.com/user-attachments/assets/0a1f4f2b-1490-4d38-9a3f-7c5e91b2b63a)
	- FB propose de reprendre la convention EDIGEO : pointillés en gris
	- ce qui corrige l'absence de marquage en zone N
	- AC valide ce choix, ce qui donne le résultat suivant : 
![Capture d’écran 2024-10-18 à 11 26 19](https://github.com/user-attachments/assets/8c222287-8010-4661-b460-c4aae31cdfcc)

	

- À propos des connecteurs 
	- Ce sont des éléments graphiques techniques 
	- représentés en blanc dans la catégorie Autres
	- Comme dans la figure ci-contre ![Capture d’écran 2024-10-18 à 11 27 14](https://github.com/user-attachments/assets/74972db3-a171-4311-b7cc-3caab9c459ce)
	- On décide de ne plus afficher les connecteurs
	- mais de laisser les autres éléments blancs de la source EDIGEO qui peuvent être des chemins et des haies
	- résultat : 
	![Capture d’écran 2024-10-18 à 11 30 01](https://github.com/user-attachments/assets/17666591-b35b-49a3-bfb2-f341e010922b)

	- En blanc : chemins et haies
	- Au-dessus du UV : trait blanc : catégorie autres
	- On affiche tout hormis les connecteurs
	- Chemin affiché est en pointillé

- À propos des trottoirs 
	- ils ne sont pas dans notre PDF
	- Ils ne sont pas tous recensé dans le cadastre EDIGEO, il y en a seulement 18, et à vrai dire, on ne les voit pas dans cette copie d'écran ci-contre ![Capture d’écran 2024-10-18 à 11 31 31](https://github.com/user-attachments/assets/f8cb1903-1ae0-496d-af23-60f0c5744c87)
	- décision donc de ne pas prendre en compte cette donnée du Cadastre

##### À propos du zonage.
- Zonage remis
- Au niveau des étiquettes : taille un peu grosse
	- On décide cependant de conserver la même taille pour la conformité
	
- Zonage : il y a des éléments de zonage qui n'étaient pas parfaitement topologiques, calés sur le cadastre
	- il peut y avoir des éléments de zonage avec erreur marginale
	- Numérisation sur ce qui est pixélisé
	- Comme dans l'exemple ci-contre
	![Capture d’écran 2024-10-18 à 11 35 56](https://github.com/user-attachments/assets/ef6c2811-123a-4c8c-a021-ed7e02bc5c27)


- PRESCRIPTIONS : très difficile à reprendre

- Pas mal d'erreur sur le repérage des bâtiments patrimoniaux, 
	- certains sont sur la carte comme des bâtiments patrimoniaux, 
	- et certains repris dans l'habillage
	- **A VERIFIER** : qu'il y en a bien 33 (*à priori c'est bon après une première vérification*)

- Cones de vue ont été repris comme dans la figure ci-après

![Capture d’écran 2024-10-18 à 11 44 05](https://github.com/user-attachments/assets/931b30d1-ca12-4ec3-b1a2-1d55dba0c16b)

- Symbole sur l'église rajouté
	- C'est la norme du cadastre, 
	- AC propose de le laisser comme tel
	- rendu ci-contre
	![Capture d’écran 2024-10-18 à 11 43 23](https://github.com/user-attachments/assets/a01779c7-7532-4beb-a2e5-cc569b9b9ecc)

- Trame de la forêt de protection (même taille de rond et gris)
	- Un peu différente : Arnold demande de *Modifier le symbole des EBC*
	- taille
	- couleur
	- trait
	- Première modif en séance avec ce rendu (voir si le trait gras de la trame peut être dégraissé)
	![Capture d’écran 2024-10-18 à 12 10 29](https://github.com/user-attachments/assets/29bc368f-786c-415b-8c63-2e7ffa935c1b)

	- *REMARQUE POSTERIEURE* sur la copie d'écran qui précède :

	- La lisière à la droite de la croix noire semble avoir un double tracé
		- cf. vignette ci-contre ![Capture d’écran 2024-10-21 à 11 08 52](https://github.com/user-attachments/assets/b6615fc5-0ff0-4d71-9aa0-a0c451609594)

	
- Les lisières des EBC
	- fait unn buffer de 50 mètres calculé officiel
	- FB a tracé la Lisière à la limite de de la forêt de protection
	- AC lui indique que c'est la carte des lisières V4 qui fait foi

	-  au niveau juridique du PLU c'est se rendre en conformité avec les demandes de l'ETAT
	- le travail qu'on fait : on reprend les données de l'arrêt en prenant en compte les remarques des PPA,

	- lisière en noire quand elle rencontre la zone urbaine

###### Questions sur Petites zones de bâti dans la forêt de protection

AC rapelle que ces pastilles sont des zones qui ne font pas partie du classement de la Forêt de Protection, Forêt dans laquelle toute nouvelle urbanisation est interdite. d'après l'Etat Il serait plus correct de reprendre la légende des enclaves comme suit **«enclavesconstructibles hors forêt de protection».**

![Capture d’écran 2024-10-18 à 11 54 57](https://github.com/user-attachments/assets/30019802-6f23-4250-b758-878a2d8ecfd4)

- Ce découpage de pastille sera situé dans la couche information
	- ces informations ont une conséquence sur l'EBC, c'est plus la forêt de protection qui est découpée
	- 5X5X

Pour finir, 

- refaire les lisières selon la v4
- Arnold écrit à la DDT pour demander la carte de la DRIEAT

VUE d'ENSEMBLE :

![Capture d’écran 2024-10-18 à 12 11 09](https://github.com/user-attachments/assets/a023171b-f709-415e-a152-1dece4111a6c)

- *REMARQUE POSTERIEURE* sur le zonage : 
   - la parcelle A580 de l'OAP de la rue de ROCHEFORT (c'est à dire la parcelle de droite dans la copie d'écran ci-contre) doit repasser en zone N (demande de l'Etat et du Commissaire Enquêteur) 
![Capture d’écran 2024-10-21 à 11 20 43](https://github.com/user-attachments/assets/6632e575-d8d9-44da-9cf6-c1e15533a090)




