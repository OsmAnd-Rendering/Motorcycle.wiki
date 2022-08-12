Dans l'ordre en partant du début du fichier les paramètres modifiables pour influer sur le calcul
> - `	<attribute name="heuristicCoefficient" value="7.0" />` indice de "pifométrie" <br>*(plus il est bas plus le calcul respecte les instructions du fichier, mais plus le calcul sera lent)*

> - `	<routingProfile name="petit_trail" baseProfile="car" restrictionsAware="true" minSpeed="10" defaultSpeed="50.0" maxSpeed="120.0" sharpTurn="" slightTurn="" roundaboutTurn="" followSpeedLimitations="false" onewayAware="true">`<br> *(testez d'autres valeurs, sachant qu'elles seront écrasées par celle du réglage du profil OsmAnd)

# "access"
**ce qui ne sera pas inclus dans les calculs de routage à cause de value="-1"**
```
		<way attribute="access">
			<select value="-1" t="osmand_change" v="delete"/>
			<select value="-1" t="construction" v="yes"/>
			<select value="-1" t="smoothness" v="impassable"/>
			<select value="-1" t="highway" v="path"/>
			<select value="-1" t="highway" v="footway"/>
			<select value="-1" t="highway" v="cycleway"/>
			<select value="-1" t="mtb:scale" v="2"/>
			<select value="-1" t="mtb:scale" v="3"/>
			<select value="-1" t="mtb:scale" v="4"/>
			<select value="-1" t="mtb:scale" v="5"/>
			<select value="-1" t="mtb:scale" v="6"/>
```
**ce qui est inclus sous condition**
```
			<if param="avoid_ice_roads_fords">
				<select value="-1" t="ice_road" v="yes"/>
				<select value="-1" t="winter_road" v="yes"/>
				<select value="-1" t="ford" v="yes"/>
			</if>
```
et tous les blocs `<if>` suivants à l'intérieur du bloc <access>

**la fin du bloc `<access>`**
qui interdit tout autre way que celles incluses plus haut (pour éviter du routage sur les way type rivière ou téléphérique par exemple)
```
			<select value="-1"/>
		</way>
```
> :memo: **ce qui signifie que**
- les sentiers (single track ou "path" dans Osm) ne seront jamais inclus dans le calcul (à moins d'être mal renseigné dans Osm)
- les footway (sentier pour pédestre) ne sont pas inclus
- les pistes cyclable non plus
- tous ce qui est précisé mtb:scale [échelle difficulté VTT](https://wiki.openstreetmap.org/wiki/FR:Key:mtb:scale) au delà de 1 sera ignoré pour le calcul<br> *même si les mtb:scale sont censées s'appliquer uniquement aux sentiers*

# priority
au début du bloc les routes goudronnées, n'y touchez pas sinon vous prendrez moins de chemins lors des calculs
```
			<select value="0.1" t="highway" v="motorway"/>
			<select value="0.1" t="highway" v="motorway_link"/>
			<select value="0.15" t="highway" v="trunk"/>
			<select value="0.15" t="highway" v="trunk_link"/>
			<select value="0.15" t="highway" v="primary"/>
			<select value="0.15" t="highway" v="primary_link"/>
			<select value="0.2" t="highway" v="secondary"/>
			<select value="0.2" t="highway" v="secondary_link"/>
			<select value="0.25" t="highway" v="tertiary"/>
			<select value="0.25" t="highway" v="tertiary_link"/>
			<select value="0.3" t="highway" v="unclassified"/>
			<select value="0.3" t="highway" v="road"/>
			<select value="0.3" t="highway" v="service"/>
			<select value="0.3" t="highway" v="residential"/>
			<select value="0.3" t="highway" v="living_street"/>
```
ensuite le sous bloc dépendant de l'activation du switch "**trie les chemins**" qui en cas de switch "**actif**" s'applique avant la suite du bloc

c'est ici que sont "hiérarchisés" les chemins
```
			<if param="avoid_grade">
				<select value="0.50" t="ford" v="yes"/>
				<select value="0.35" t="surface" v="mud"/>
				<select value="0.35" t="surface" v="sand"/>
				<select value="0.5" t="surface" v="grass"/>
				<select value="1.5" t="surface" v="dirt"/>
				<select value="1.5" t="surface" v="earth"/>
				<select value="1.5" t="surface" v="unpaved"/>
				<select value="1.5" t="surface" v="ground"/>
				<select value="1.5" t="tracktype" v="grade5"/>
				<select value="2.5" t="tracktype" v="grade4"/>
				<select value="2.8" t="surface" v="compacted"/>
				<select value="2.8" t="surface" v="gravel"/>
				<select value="2.8" t="surface" v="pebblestone"/>
				<select value="2.8" t="surface" v="paved"/>
				<select value="2.8" t="surface" v="paving_stones"/>
				<select value="2.8" t="tracktype" v="grade3"/>
				<select value="3" t="surface" v="fine_gravel"/>
				<select value="3" t="surface" v="asphalt"/>
				<select value="3" t="surface" v="concrete"/>
				<select value="3" t="tracktype" v="grade2"/>
				<select value="3" t="tracktype" v="grade1"/>
				<select value="0.50" t="highway" v="track"/><!--chemins non taggés-->
			</if>
```
lorsque vous résidez(ou séjournez) dans une région dont une grosse partie des chemins sont restés **sans précisions particulières** dans OpenStreetMap<br>