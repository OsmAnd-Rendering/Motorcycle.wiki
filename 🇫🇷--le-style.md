# fonctionnement
le style mets en avant les chemins / sentiers tel que défini ci-dessous <br>
**[les chemins](https://github.com/OsmAnd-Rendering/Motorcycle/wiki/hi%C3%A9rarchie-des-chemins)**<br>
**[les sentiers](https://github.com/OsmAnd-Rendering/Motorcycle/wiki/difficult%C3%A9-des-sentiers)**

les 3 profils fournis dans le fichier d'installation sont dérivés du profil **Vélo** standard d' OsmAnd
- leurs options proviennent du fichier de style et du fichier de routage qui leur est affecté
- les options du style sont regroupées à la fin de l'onglet "**Paramétrer la carte**" dans le sous menu "**Autres caractéristiques de la carte**"

![menu1](https://github.com/OsmAnd-Rendering/Motorcycle/assets/83398215/40e07416-9d01-4905-a4c9-b48f3ce072d7)

| menu | option |
| :-----------: | :---------- |
|![menu2](https://github.com/OsmAnd-Rendering/Motorcycle/assets/83398215/a1f51c78-b1eb-49d5-bb36-0f792f85265e)|chacune des lignes est une option offerte par le style, grisée pour inactive, colorée pour active<br><br>. **cacher balisage** > enlève l'affichage des balisages à l'écran (surlignage et icône)<br>. **cacher chemin sans info** > passe les chemins sans précisions OpenStreetMap en trait continu<br>. **moins détaillé** > bascule vers le mode routier<br>. **en cas de carte arrière plan** > ajoute un sous lignage aux chemins pour mieux les voir par dessus des photos<br>. **cacher difficulté** > masque l'affichage des points colorés sur la carte<br>. **comme IGN** > permet d'aligner la représentation des chemins sur celle de l' IGN lorsque les cartes sont en arrière plan<br>. **Accès restreints** > désactive l'affichage des interdictions et reserve/parc national<br>. **niveau de gris** > jeu de couleur alternatif pour la couverture végétale<br>. **cacher commentaire** > masque les commentaires OpenStreetMap des chemins sur la carte |


les courbes de niveau et l'ombrage du terrain apparaissent au zoom 200m (si le zoom carte est de 75%), vous pouvez bien sur le modifier par la suite.

## les profils
- les chemins sont en trait vert continu si carrossable selon la météo, sinon vert pointillés, les pistes sont en marron, les sentiers sont en pointillés noir.

<img src="https://user-images.githubusercontent.com/83398215/183846520-f4b2280c-8031-4b98-9402-72fd26558cca.jpg" width="400" >

- un switch **cacher chemin sans info** permet de basculer les chemins sans précisions dans OSM en trait continu, les pistes restent en marron et les sentiers en noir.

<img src="https://user-images.githubusercontent.com/83398215/183848298-f299a64e-dc08-429d-94c6-53fc06365bbe.jpg" width="400" >

# mode "**comme IGN**"
dans les 3 profils il est possible de basculer l'affichage dans un mode "**comme IGN**" pour
- d'une part ressembler aux cartes IGN 1/25000 bleue (meilleure lisibilité de certains éléments au détriment de précisions sur les chemins)
- d'autre part permettre l'affichage en "sous couche" des cartes IGN fournie en "live" ou préalablement enregistrées sans perturber la lisibilité.

<img src="https://user-images.githubusercontent.com/83398215/183852416-0b86562e-bd08-48c4-9aba-a6ea5226bb12.jpg" width="400" >

lors de l'utilisation du mode "**comme IGN**" avec les cartes en arrière plan les éléments suivants sont désactivés
- ruisseau / rivière
- points au sol sauf **barrières**
- textes
- courbes de niveau

les niveaux d'apparition des éléments sont synchronisés avec celui des cartes.

<img src="https://user-images.githubusercontent.com/83398215/183852745-48b1a5ce-3654-40be-84c3-5beee01c83e2.jpg" width="400" >

# mode "**moins détaillé**"
pour une utilisation "routière" (n'apparait pas pour le profil **enduro**)
- seules les pistes sont représentées en gris vert
- pas de balisages
- moins de points (nature / sol etc)
- courbes de niveau uniquement aux zooms élevés

<img src="https://user-images.githubusercontent.com/83398215/183849081-980d835f-1402-4b7b-a5d8-88f8c18c75ab.jpg" width="400" >

# mode "**en cas de carte arrière plan**"
disponible dans les 3 profils<br>
- ajoute un "sous lignage" sombre aux chemins pour les rendre plus visible sur imagerie satellitaire
- bascule les sentiers en gris clair pour la lisibilité
- couleurs adaptées pour divers éléments

<img src="https://user-images.githubusercontent.com/83398215/183853121-05c0099b-0d71-4eea-86d8-ed5c2b5c5f75.jpg" width="400" ><br>
(la lisibilité est améliorée pour les texte en basculant sur le mode nuit )

# mode "**nuit**"
pour économiser de la batterie avec un écran OLED
- adapte les couleurs de divers éléments
- désactive certains éléments

<img src="https://user-images.githubusercontent.com/83398215/183854484-0e1a4568-ddf1-415a-a307-6a3672db62eb.jpg" width="400" >

# cacher difficulté
accessible en bas menu "**Paramétrer la carte**"
- supprime les points de couleurs sur les sentiers représentant la difficulté.

# cacher balisages
accessible en bas menu "**Paramétrer la carte**"
- supprime les surlignages des itinéraires rando / VTT et leurs icônes.

# ce qui ne fonctionne pas
adresser les profils customs depuis le style, seuls les profils "standards" peuvent être utilisés pour définir des options particulières.<br>
sous **IOS** seuls les profils créés depuis le profil "vélo" standard fonctionnent avec un routage particulier, les 3 profils sont donc des "vélo" pour osmand et il n'est pas possible de les différencier depuis le style, en tout cas je n'ai pas trouvé comment faire ...