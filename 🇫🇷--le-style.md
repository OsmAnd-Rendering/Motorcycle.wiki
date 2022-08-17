# fonctionnement
3 modes sont automatiquement appliqués selon le type de profils OsmAnd<br>
ces 3 modes jouent sur les couleurs des chemins et leur représentation. <br>
**[les chemins](https://github.com/OsmAnd-Rendering/Motorcycle/wiki/hi%C3%A9rarchie-des-chemins)**<br>
**[les sentiers](https://github.com/OsmAnd-Rendering/Motorcycle/wiki/difficult%C3%A9-des-sentiers)**

les 3 profils fournis dans le fichier d'installation sont pré-configurés comme ceci
- piéton pour le profil **enduro**
- vélo pour le profil **petit trail**
- default pour le profil **gros trail** et n'importe quel autre

les courbes de niveau et l'ombrage du terrain apparaissent au zoom 200m (si le zoom carte est de 75%), vous pouvez bien sur le modifier par la suite.

## le profil "**enduro**"
- pour **le profil enduro** tous les chemins sont en trait continu vert foncé, les pistes restent en marron, seuls les sentiers sont en pointillés noir.

<img src="https://user-images.githubusercontent.com/83398215/183846520-f4b2280c-8031-4b98-9402-72fd26558cca.jpg" width="400" >

## le profil "**petit trail**"
- pour **le profil petit trail** les chemins sont en vert foncé avec des pointillés selon leur "qualité" et un switch **cacher chemin sans info** permet de basculer les chemins sans précisions dans OSM en trait continu, les pistes sont en marron et les sentiers en noir.

<img src="https://user-images.githubusercontent.com/83398215/183848298-f299a64e-dc08-429d-94c6-53fc06365bbe.jpg" width="400" >

## le profil "**gros trail**" et n'importe quel autre
- pour **le profil gros trail** les chemins en vert sont moins foncés (meilleure différentiation avec les pistes marrons) et les sentiers en gris.

<img src="https://user-images.githubusercontent.com/83398215/183851725-41acaa6f-19a1-4b29-8ac1-cfb78de99138.jpg" width="400" >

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
