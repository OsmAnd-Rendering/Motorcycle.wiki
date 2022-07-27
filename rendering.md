# rendering

## le style commence par la définition de propriété "générique"<br>
les menus optionnels, par exemple :<br>
<br>
	`<!-- ajout cricri enlève balisages -->`<br>
	`<renderingProperty attr="balisage" name="cacher balisages" description="cacher balisages" type="boolean" possibleValues="" category="hide"/>`<br>
<br>
ou "balisage" devra être appelé à chaque fois que l'on voudra que le(s) éléments qui suivent soient masqués<br>
ce "switch" apparaitra dans le menu "hide" des options du style.<br>
<br>
<br>
## ensuite la définition des "variables" qui pourront être réutilisées à volonté pour remplacer une valeur à condition de mettre $avant_leur_nom, <br>
par exemple la couleur des chemins<br>
<br>
	`<renderingAttribute name="trackColor">`<br>
		`<case attrColorValue="#996600"/>`<br>
	`</renderingAttribute>`<br>
<br>
chaque fois que l'on voudra utiliser cette variable (ici une couleur en hexadecimal RVB) on mettra $trackcolor à la place de #RVB<br>
l'intérêt étant de n'avoir à modifier que la variable pour que ce soit mis à jour dans tout le reste du style.

## cas de 	`<renderingAttribute name="routeInfo_roadClass"> `
il défini le contenu du bloc "Type de route" dans les "Détails" du calcul d'itinéraire<br>
<b>ATTENTION</b> il peut faire planter iOS avec des `attrStringValue` différents de ceux utilisés par défaut (précisions à venir après tests)<br>

## 	`<renderingAttribute name="routeInfo_tracktype">`
défini le contenu du bloc "Dureté de la surface" dans les "Détails" du calcul d'itinéraire<br>
pas de limitations, vous pouvez l'organiser/nommer comme vous voulez<br>
<br>
## order

## text

## point

## polygon

## line