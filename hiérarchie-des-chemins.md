# dans OpenStreetMap
un **chemin** peut être précisé de plusieurs manières
> - la "solidité" ou "**tracktype**" pour osm qui va de 1 à 5 **[voir ici](https://wiki.openstreetmap.org/wiki/FR:Key:tracktype)**<br> ce paramètre donne une idée générale du type de chemin, de la piste en concassé au chemin de champs avec juste le passage sur le terrain

> - son "état de surface" ou "**smoothness**" pour osm qui va de "excellent" à "impassable" pour un véhicule tout terrain dédié **[voir ici](https://wiki.openstreetmap.org/wiki/Key:smoothness)**

> - le matériau de sa surface "**surface**" pour osm qui va du goudron au sol nu en passant par de nombreux autres **[voir ici](https://wiki.openstreetmap.org/wiki/FR:Key:surface)**

## en croisant ces 3 critères j'ai défini 3 catégories de chemins 
qui vont de "**utilisable en moto lourde sans pneus vraiment adaptés**"" à "**uniquement avec une moto relativement légère aux pneus adaptés**", la cinquième est juste les chemins génériques sans renseignements particulier dans OpenStreetMap.

ces catégories sont utilisées pour représenter visuellement les chemins dans le style d'affichage
et dans chacun des 3 routages

## chemins "faciles" en marron
ce sont les tags que le routage "**gros_trail**" va utiliser en priorité pour vous faire passer
- "surface" "unhewn_cobblestone"
- "surface" "paved"
- "surface" "paving_stones"
- "surface" "metal"
- "surface" "chipseal"
- "surface" "wood"
- "surface" "fine_gravel"
- "surface" "asphalt"
- "surface" "concrete"
- "tracktype" "grade2"
- "tracktype" "grade1"

## chemins "faciles mais moins porteur" marrons pointillés 
chemins considérés comme praticables par le routage "**gros_trail**" avec une priorité plus faible
- "surface" "rock"
- "surface" "compacted"
- "surface" "gravel"
- "surface" "pebblestone"
- "surface" "cobblestone"
- "tracktype" "grade3"

## chemins "**selon météo**" en vert continu
chemins qui peuvent être compliqués à rouler avec un "gros_trail" quand les conditions météo sont mauvaises
- "tracktype" "grade4"

## chemins "sol nu"" en vert pointillé
chemins sans apport de matériaux, tracés à même le sol<br>
selon la région et la période de l'année ils peuvent être plus ou moins praticables avec une moto lourde en pneus routiers.
- "ford" v="yes"/>
- "smoothness" v="very_horrible"/>
- "smoothness" v="horrible"/>
- "surface" "mud"
- "surface" "grass"
- "surface" "sand"
- "surface" "dirt"
- "surface" "earth"
- "surface" "unpaved"
- "surface" "ground"
- "tracktype" "grade5"
