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