### Meeting met therapeuten
We begonnen de sprint weer met een meeting met de therapeuten.  
Dit was de feedback die we uit de meeting hebben gekregen:  
* De automation bar was moeilijk te vinden & de interval moet ook random kunnen
* De cijfers van de twist functie waren onduidelijk, we kwamen met het idee om pijlen te gebruiken
* De poppetjes bij de dartbord zijn onduidelijk, welke kant wijzen ze nou op?
* Het tekenen van gebieden en verplaatsen van punten voelt nog niet natuurlijk genoeg
* Kracht aanwijzingen toevoegen aan het dartbord
* Styling moet aangepast worden naar meer de kleuren en uitstraling van Erasmus MC & TU Delft
* Er moet een resultaten pagina komen

Ik heb niet echt feedback gekregen om mijn gemaakte elementen, maar dat is niet erg, want we werken als een team aan de app waardoor we overal onze skills kunnen toepassen.

We hebben hierna de taken verdeelt, ik kreeg de taak om aan de resultaten pagina te werken.
Ik heb eerst in Figma een paar ontwerpen opgeklopt:
<img src="https://user-images.githubusercontent.com/58043913/122746995-d83b0b00-d28a-11eb-9b61-8a4ee709297c.jpg" width="400">
<img src="https://user-images.githubusercontent.com/58043913/122746999-da04ce80-d28a-11eb-896a-dbe49ed84b69.jpg" width="400">
<img src="https://user-images.githubusercontent.com/58043913/122747004-db35fb80-d28a-11eb-96c5-1bf448ed98a3.jpg" width="400">

Hier kwamen de ideeën voor het dartbord met een timeline te gebruiken.  
Na wat sparren en iteraties met elkaar kwamen we met dit:  
<img src="https://user-images.githubusercontent.com/58043913/122747296-2fd97680-d28b-11eb-8895-d4cb7b95138e.jpg" width="300">

Hierna gingen Oussama en ik deze pagina uitwerken en bouwen.  
Ik heb de training details en de timeline opgepakt.  
De training details is opgemaakt met een simpele html `<table>`.  

De timeline heb ik in het begin zo gemaakt, hier gebruik ik gewoon div'jes voor de circles. Later wil ik dit omzetten naar een d3.js scatterplot:
```vue
<template>
	<div>
		<div class="timeline-container">
			<div v-for="(push, i) in perturbations" :key="i" class="push-dot" :style="{background: push.success ? '#35C755' : 'red', left: getDurationPercentage(push.timestamp)+'%', top: getForceHeight(push.coordinates)+'%'}">
			</div>
		<div class="bottom-label-text">
			<p>00:00</p>
			<p>Duration -></p>
			<p>{{ calcDuration() }}</p>
		</div>
		</div>
	</div>
</template>
```