je suis parti du fichier routing.xml utilisé par OsmAnd pour tous ses profils par défaut et proposé [ici](https://github.com/osmandapp/OsmAnd-resources/blob/master/routing/routing.xml)

j'ai conservée uniquement la partie concernant l'auto que j'ai adaptée pour 3 usages
* moto lourde (pneus très routier)
* moto légère "trail" (pneus 50/50)
* moto d'enduro

pour suivre les catégories de chemins définies dans le style d'affichage.

parmi les paramètres importants, **` <attribute name="heuristicCoefficient" value="7.0" /> `** joue énormément sur la vitesse de calcul d'un itinéraire d'une part et sur sa "conformité" aux critères exprimés ensuite (bien sur c'est inversement proportionnel !!! plus il est élevé moins les résultats sont "précis" par rapport à un idéal temps/distance entre 2 points.<br>
c'est assez théorique et dans mes essais je n'ai rien trouvé de vraiment "choquant" quand aux choix de chemins (ce qui m'intéresse en premier lieu)<br>
ici la valeur **7.0** présente un bon compromis vitesse de calcul/choix de chemins, vous pouvez expérimenter d'autres valeurs à volonté.

**la partie "calcul" est dans le bloc**

`<routingProfile name="gros_trail" baseProfile="car" restrictionsAware="true" minSpeed="1" defaultSpeed="30.0" maxSpeed="90.0" sharpTurn="" slightTurn="" roundaboutTurn="" followSpeedLimitations="false" onewayAware="true">`<br>
`	.....`<br>
`</routingProfile>`<br>

au début de ce bloc les options dans le menu "guidage" du profil auquel sera affecté ce routage, comme ici "pas de chemins" du routage gros trail

`		<parameter id="avoid_track" name="pas de chemins" description="evite les chemins" type="boolean" default="false"/>`

qui se traduit comme ça à l'utilisation<br>
![no_chemins](https://user-images.githubusercontent.com/83398215/181760799-216d011a-6373-4f8d-8903-1a252acb67b3.png)

