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
les éléments qui ne figurent pas dans ce paragraphe ne seront pas affichés (utilisez des jokers ou des définitions vides `=""`)<br>
la valeur va de 1 à 200, 1 étant le plus en dessous de la pile lors de l'affichage (les polygons en premier, les lignes ensuite et enfin les points)<br>
il existe quelques subtilités comme obtenir (ou pas) un point depuis un polygon<br>
convertir un polygon en line (pas de remplissage)<br>
voir mes commentaires dans le fichier pour le "text on path"<br>

## text
tout ce qui concerne les textes affichés dans le style, peu importe l'élément<br>
<b>ATTENTION</b> l'ordre est inversé par rapport au paragraphe "order", plus le chiffre est petit plus le texte est prioritaire à l'affichage<br>
il peut même selon les paramètres rester au dessus des autres et les masquer<br>
je n'ai pas réussi à vraiment comprendre l'incidence des ces paramètres <b>intersectionMargin intersectionSizeFactor intersectsWith</b><br>
le <b>textMinDistance</b> permet de gérer le nombre de texte de même type affichés (le long d'une rivière par exemple), plus il est petit (en pixel ?) plus il y à de texte affichés<br>
c'est ici que se gère les icones le long des balisages par exemple ou les ref des routes<br>

## point
<b>ATTENTION</b> l'ordre est inversé par rapport au paragraphe "order", plus le chiffre est petit plus le point (l'icone) est prioritaire à l'affichage<br>
<b>iconVisibleSize</b> ne semble pas fonctionner<br>

## polygon
rien de particulier si vous avez bien gérer vos "order" (polygon en line ou point au centre du polygon)<br>

## line
rien de particulier si vous avez bien gérer vos "order" (polygon en line)<br>