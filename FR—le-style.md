# fonctionnement

### le style d'affichage est appliqué automatiquement aux 3 profils créés lors de l'installation.
ces 3 profils sont identiques à part la couleur et le routage qui leur est affecté par le processus d'installation.<br>
ces 3 profils sont nécessaires pour utiliser les 3 routages différents fournis.
- leurs options proviennent du fichier de style et du fichier de routage qui leur est affecté
- les options du style sont regroupées à la fin de l'onglet "**Paramétrer la carte**" dans le sous menu "**Autres caractéristiques de la carte**"

<img width="347" height="1014" alt="options_enduro" src="https://github.com/user-attachments/assets/8e509a3a-7649-4fb5-b5bd-b2ec9cb9c601" />

|||
| :----------- | :--- |
| **for iOS** | compatibilité avec iOS (réduit certains détails) |
| **cacher chemin sans info** | passe les chemins sans précisions OpenStreetMap en trait continu |
| **cacher balisage** | enlève l'affichage des balisages à l'écran (surlignage et icône) |
| **cacher difficulté** | masque l'affichage des points colorés sur la carte |
| **masque les restrictions d'accès FR** | enlève le calque rouge sur les zones protégées || **moins détaillé** | bascule vers le mode routier |
| **show all protected boundaries** | ajoute un calque rouge sur toutes les zones protégées |
| **cacher commentaire** | masque les commentaires OpenStreetMap des chemins sur la carte |
| **Moins détaillé** | pour un usage routier (réduit détails chemins) |
| **en cas de carte arrière plan** | ajoute un sous lignage aux chemins pour mieux les voir par dessus des photos |
| **comme IGN** | permet d'aligner la représentation des chemins sur celle de l' IGN lorsque les cartes sont en arrière plan |
| **niveau de gris** | jeu de couleur alternatif pour la couverture végétale |
| **couleur piste** | passe les chemins marrons en violet |
| **chemin_zoom** | affiche les chemins/sentiers jusqu'au niveau 11 (si besoin pour grand écran) |

Si les options apparaissent "en vrac" dans le menu, <br>
aller dans "**Configurer le profil**" > "**Personnalisation UI**" > "**Configurer la carte**" et tout en bas "**Rétablir les paramètres par défaut**" vous permettra de retrouver un menu bien rangé dans lequel vous pouvez replier les sous catégories.

### le style mets en avant les chemins / sentiers tel que défini ci-dessous <br>
**[les chemins](https://github.com/OsmAnd-Rendering/Motorcycle/wiki/hi%C3%A9rarchie-des-chemins)**<br>
**[les sentiers](https://github.com/OsmAnd-Rendering/Motorcycle/wiki/difficult%C3%A9-des-sentiers---chemins)**

les **chemins** sont :
- en **trait vert continu** si carrossable selon la météo 
- sinon **vert pointillés** pour les chemins d'exploitation (chemin de champs en langage courant)
- les **pistes** empierrées carrossables sont en **marron** continu ou pointillé selon leur qualité
- les **sentiers** sont en **pointillés noir**

![screen_jour](https://github.com/OsmAnd-Rendering/Motorcycle/assets/83398215/7507a2b3-e8d5-49c4-8c2b-373c0da46604)

- un switch "**cacher chemin sans info**" dans les options du style permet de basculer les chemins sans précisions dans OSM en trait continu, les pistes restent en marron et les sentiers en noir.

# mode "**comme IGN**"
dans les 3 profils il est possible de basculer l'affichage dans un mode "**comme IGN**" depuis les options du style pour
- d'une part ressembler aux cartes IGN 1/25000 bleue (meilleure lisibilité de certains éléments au détriment de précisions sur les chemins)
- d'autre part permettre l'affichage en "sous couche" des cartes IGN fournie en "live" ou préalablement enregistrées sans perturber la lisibilité.

lors de l'utilisation du mode "**comme IGN**" avec les cartes en arrière plan les éléments suivants sont désactivés
- ruisseau / rivière
- points au sol sauf **barrières**
- textes saufs villes/villages
- courbes de niveau

les niveaux d'apparition des éléments sont synchronisés avec celui des cartes.

![screen_IGN](https://github.com/OsmAnd-Rendering/Motorcycle/assets/83398215/e5094550-8435-4cd5-aba1-1096abeb47f8)

# mode "**moins détaillé**"
pour une utilisation "routière" (idéalement en mode "**nuit**")
- seules les pistes sont représentées en gris vert
- pas de balisages
- moins de points (nature / sol etc)

![screen_less](https://github.com/OsmAnd-Rendering/Motorcycle/assets/83398215/75aa3858-2287-4858-932c-bc8b548660a8)

# mode "**en cas de carte arrière plan**"
disponible dans les 3 profils<br>
- ajoute un "sous lignage" sombre aux chemins pour les rendre plus visible sur imagerie satellitaire
- bascule les sentiers en gris clair pour la lisibilité
- couleurs adaptées pour divers éléments

![screen_photo](https://github.com/OsmAnd-Rendering/Motorcycle/assets/83398215/f8162c86-bb8a-4963-bb87-0771620cd0e9)<br>
(la lisibilité est améliorée pour les texte en basculant sur le mode nuit )

# mode "**nuit**"
pour économiser de la batterie avec un écran OLED et obtenir une lecture contrastée simplifiée lors du roulage.
- adapte les couleurs de divers éléments
- désactive certains éléments

![screen_nuit](https://github.com/OsmAnd-Rendering/Motorcycle/assets/83398215/dd83e9cb-81f5-4a31-96dc-eaaaf8738c1e)

# modification des couleurs
vous pouvez modifier relativement facilement le style pour les couleurs de la végétation sur la carte et créer une option dans le menu "**Paramétrer la carte**" pour l'activer selon votre choix<br>
de la même façon vous pouvez modifier les couleurs des chemins (et interdictions)

## modification couleurs chemins
- ouvrez le fichier <i>(chemin variable selon votre installation personnelle)</i> /net.osmand <i>(ou osmand+ ou osmand~ selon votre version)</i>/files/rendering/enduro.render.xml

- aller à la ligne 253 du fichier<br>
<img width="694" height="255" alt="couleur_chemin" src="https://github.com/user-attachments/assets/eba2ad85-fd0d-44b0-b007-4fe72fe2aa4c" />

- changez 

attrColorValue="#996600" qui est exprimée en RVB hexadecimal pour la couleur principale

et changez éventuellement la couleur lorsqu'une option est activée (ici **"arriereplan" "nightmode" "ign"**)

###### <i>la couleur sera mise à jour partout ou elle est utilisée dans le reste du code (principe de la variable)</i>

## modifier la couverture sol et ajouter une option associée
- commencez par créer votre option (comme l'option "**mode gris**") en copiant la ligne 19 du fichier juste en dessous et en renommant les champs **"attr" "name" "description"** comme souhaité

`<renderingProperty attr="gris" name="niveaux de gris" description="niveaux de gris" type="boolean" possibleValues="" category="enduro"/>`

- retournez ligne 296 pour la couleur des forêts
- copiez la ligne <case gris="true" attrColorValue="#cfd6cf"/> et collez là au dessus
- renommez "gris" avec le nom que vous avez défini pour votre option
- modifiez la couleur #RRVVBB
- recommencez l'opération pour les couleurs suivantes.
- sauvegardez votre fichier
- relancez OsmAnd
vous aurez maintenant une nouvelle option (après "**niveau de gris**") que vous pourrez activer pour voir vos couleurs.