les symboles visuels par dessus les sentiers pour signifier leur difficulté sont regroupés dans le fichier à partir de la ligne 3714

le premier bloc concerne le VTT

![mtb_scale](https://user-images.githubusercontent.com/83398215/181519798-a132b48f-42f2-4cc5-ba69-1fb2d4e12993.png)

				`<!--difficulté mtb -->	`
				`<case additional="mtb:scale=0" color_2="#00ff00" />`
				`<case additional="mtb:scale:imba=0" color_2="#00ff00" />`
				`<case additional="mtb:scale=1" color_2="#ff9933" />`
				`<case additional="mtb:scale:imba=1" color_2="#ff9933" />`
				`<case additional="mtb:scale=2" color_2="#ff0000" />`
				`<case additional="mtb:scale:imba=2" color_2="#ff0000" />`
				`<case additional="mtb:scale=3" color_2="#ff0000" />`
				`<case additional="mtb:scale:imba=3" color_2="#ff0000" />`
				`<case additional="mtb:scale=4" color_2="#000000" />`
				`<case additional="mtb:scale:imba=4" color_2="#000000" />`
				`<case additional="mtb:scale=5" color_2="#000000" />`
				`<case additional="mtb:scale=6" color_2="#000000" />`

le sentier étant défini en amont, ici il s'agit juste de rajouter les points de couleur selon les critères "mtb:scale" grace à la couleur "color_2" qui vient s'ajouter au sentier.<br>
pour mon usage je n'ai mis que 4 couleurs, libre à vous de segmenter différemment.

le principe est exactement le même pour les "sac_scale" dans le bloc suivant

				`<!-- difficulté alpine	-->`
				`<case additional="sac_scale=hiking" color_2="#ff9933" />`
				`<case additional="sac_scale=mountain_hiking" color_2="#ff0000" />`
				`<case additional="sac_scale=demanding_mountain_hiking" color_2="#000000" />`
				`<case additional="sac_scale=alpine_hiking" color_2="#000000" />`
				`<case additional="sac_scale=demanding_alpine_hiking" color_2="#000000" />`
				`<case additional="sac_scale=difficult_alpine_hiking" color_2="#000000" />`

vous pouvez donc si le rendu vous plait, l'adapter facilement pour voir tous les niveaux de difficulté (ici pour les "sac_scale" je n'en ai mis que 3)