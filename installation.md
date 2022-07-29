# Créer soi-même les profils et leurs fichiers
<p>le fichier "<b><a href="https://github.com/OsmAnd-Rendering/Motorcycle/blob/main/enduro.render.xml">enduro.render.xml</a></b>" doit être mis dans le dossier "<b>rendering</b>" en dessous de "<b>osmand</b>"</p><p></p><p><span data-darkreader-inline-color="" style="--darkreader-inline-color: #1affff; color: #01ffff;">pour vous simplifier la vie configurez <b>OSMand </b>comme suit pour mettre tous ses dossiers au premier niveau du stockage de votre périphérique:<br>
- depuis le <b>menu principal</b> (les 3 traits horizontaux), descendez jusqu'à "<b>Paramètres</b>"<br>
- dans "<b>Paramètres OsmAnd</b>" cliquez sur "<b>Dossier de stockage</b>"<br>
- choisissez "<b>Stockage multi-utilisateurs 1</b>", validez la demande de déplacement des données, relancez <b>OsmAnd </b>comme demandé<br>
et magie de l'informatique OsmAnd et ses dossiers se trouve maintenant au premier niveau de votre "<b>Mémoire de stockage interne</b>" pour Android (<b>Android/obb/net.osmand.xxxx</b>) et le dossier "<b>rendering</b>" pour mettre les styles est au niveau en dessous ;) .</span></p><p><span data-darkreader-inline-color="" style="--darkreader-inline-color: #ff1a1a; color: red;"><b>NOTE</b>: si vous mettez le fichier à jour sur une version précédente ... <b>ATTENTION</b> vous devez supprimer l'ancien avant de copier le nouveau et pire si comme moi vous avez un <b>Samsung</b> avec Android 12 vous devrez après avoir supprimé l'ancien fichier repasser en mode USB charge avant de revenir en mode USB partage de fichier ...</span><br></p><h4 style="text-align: left;">
créez 3 profils dans OSMAND <span style="font-size: small;"><span style="font-weight: normal;">(inutile si vous avez pris les sauvegardes proposées au dessus)</span></span></h4><p>
<b><span data-darkreader-inline-color="" style="--darkreader-inline-color: #ffad1a; color: #ffa400;"><span style="">créez le premier en clonant le profil "voiture" standard et nommez le "gros trail"</span></span><br>
<span data-darkreader-inline-color="" style="--darkreader-inline-color: #1dff1a; color: #04ff00;"><span style="">créez le second en clonant le profil "voiture" standard et nommez le "petit trail"</span></span><br>
<span data-darkreader-inline-color="" style="--darkreader-inline-color: #ff1a1a; color: red;">créez le troisième en clonant le profil "voiture" standard et nommez le "enduro"</span></b></p><p><b>&nbsp;</b><br>
copiez les <b>3 fichiers de routage</b> dans le dossier "<b>routing</b>" sous "<b>osmand</b>" de votre téléphone<span data-darkreader-inline-color="" style="--darkreader-inline-color: #ff1a1a; color: red;"><br>(mêmes remarques qu'au dessus quand au remplacement d'anciennes versions déjà existantes ...)<br></span><br>
le lien pour télécharger le routage 
<a href="https://github.com/OsmAnd-Rendering/Motorcycle/blob/routing/gros_trail.xml" >gros_trail</a>
<br>
le lien pour télécharger le routage 
<a href="https://github.com/OsmAnd-Rendering/Motorcycle/blob/routing/petit_trail.xml" >petit_trail</a>
<br>
le lien pour télécharger le routage 
<a href="https://github.com/OsmAnd-Rendering/Motorcycle/blob/routing/enduro.xml" >enduro</a>
<br>
<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-WsTN_IACzgw/YB1tEnebQZI/AAAAAAAAEdY/x0OgV2GC29k6a-CLtU9jx5Z7qtqIN_IfgCLcBGAsYHQ/s463/routing.png" style="display: block; padding: 1em 0px; text-align: left;"><img alt="" data-original-height="353" data-original-width="463" src="https://1.bp.blogspot.com/-WsTN_IACzgw/YB1tEnebQZI/AAAAAAAAEdY/x0OgV2GC29k6a-CLtU9jx5Z7qtqIN_IfgCLcBGAsYHQ/w400-h305/routing.png" width="400" height="305" border="0"></a></div><br>
affectez à chaque profil le routage dédié<br><br>
<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-nwjhq6CkpUw/YB1tiHnPKEI/AAAAAAAAEdg/OYQxEb79QBcmiNdAKwGCRV3b4vwY3AoSQCLcBGAsYHQ/s0/navigation1.png" style="display: block; padding: 1em 0px; text-align: left;"><img alt="" data-original-height="212" data-original-width="342" src="https://1.bp.blogspot.com/-nwjhq6CkpUw/YB1tiHnPKEI/AAAAAAAAEdg/OYQxEb79QBcmiNdAKwGCRV3b4vwY3AoSQCLcBGAsYHQ/w400-h248/navigation1.png" width="400" height="248" border="0"></a></div><div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-QWUbLI80Bi4/YB1tiwf1JII/AAAAAAAAEdk/w0QucdLKOasAtrR-LZDsx9dN75bizyqiQCLcBGAsYHQ/s0/navigation2.png" style="display: block; padding: 1em 0px; text-align: left;">
<br>
 <img alt="" data-original-height="954" data-original-width="356" src="https://1.bp.blogspot.com/-QWUbLI80Bi4/YB1tiwf1JII/AAAAAAAAEdk/w0QucdLKOasAtrR-LZDsx9dN75bizyqiQCLcBGAsYHQ/s16000/navigation2.png" border="0"></a></div><p><br></p></div>
 
configurez pour chacun des 3 profils créés ces options<br>
<br>
aller dans "<b>configurer le profil"</b><br>
puis "<b>parametres de guidage</b>"<br>
"<b>caractéristiques du véhicule</b>"<br>
"<b>vitesse par defaut</b>"<br>
et mettez la vitesse max vers <b>90</b> (ou moins si besoin)<br>sachez que plus vous la baissez, plus le calcul est rapide mais plus il empreinte de routes.<br>(n'interdisez pas les autoroutes ou péages, ils sont déjà désactivés)<br>



plus de détails ici : [osmtopo](https://osmtopo.blogspot.com/2021/02/style-pour-osmand.html)