### Meeting met therapeuten
We hebben eerst weer getest met de therapeuten. Dit is de echte laatste test van dit project. Volgende meeting gaan we het final prototype presenteren.

De feedback die we hebben gekregen deze keer:
* Patiënten moeten een anonieme optie krijgen
* Het hoofd in het midden van het darbord is te mannelijk, iets meer unisex maken
* Het was nog onduidelijk en niet natuurlijk hoe individuele punten verwijderd konden worden op het dartbord
* Timeline is goed, maar het zou goed zijn als de krachten gemapped zijn op de timeline
* Timeline is nog beetje bugged, sommige punten springen boven de assen

Voor mij was het duidelijk wat ik kon gaan doen, verder werken aan de timeline.  
Ik kan de krachten mappen op de timeline en omzetten naar een d3.js scatterplot.

Ik ben eerst begonnen aan de patienten op het dashboard, daar moet een uitklapbare panel komen om trainingen te zien. Dit kwam uit een design gesprek die ik met Vasilis heb gehad.

<img src="https://user-images.githubusercontent.com/58043913/122753330-6797ec80-d292-11eb-8677-2b8c429f4f32.gif" width="500">

```Vue
            <div class="patient-panel" :class="{ open: openPanel && openPanel === patient._id }">
              <div class="buttons">
                <button @click="$router.push(`/patient-details/${patient._id}`)" class="button">
                  <font-awesome-icon class="icon" icon="pencil-alt"/>
                  <p>Edit</p>
                </button>
                <button @click="deletePatient(patient._id)" class="button error">
                  <font-awesome-icon class="icon" icon="trash"/>
                  <p>Delete</p>
                </button>
              </div>
              <section v-if="patient.trainings && patient.trainings.length > 0" class="sessions">
                <div v-for="training in dateTimeSort(patient.trainings)" :key="training._id" class="training-session" @click="$router.push(`/results/${training._id}`)">
                  <p>{{ convertDay(training.endTime) }} at {{ convertTime(training.endTime) }}</p>
                  <font-awesome-icon v-if="patient.trainings && patient.trainings.length > 0" class="icon" icon="caret-right"/>
                </div>
              </section>
            </div>
```

We hebben eerst nog besloten om de styling aan te passen van de app, we hadden namelijk van Joost gehoord dat we wat dingen moesten aanpassen voordat we het gaan presenteren. Toen we deze punten hebben doorgevoerd, zag de app er een beetje gek uit en hebben we ervoor gekozen om de kleuren wat te veranderen. Voor de resultaten pagina hebben we even snel iets gemaakt wat het kan worden:

<img src="https://user-images.githubusercontent.com/58043913/122750875-5c8f8d00-d28f-11eb-9502-5f484b2619b3.jpg" width="400">

Toen heb ik de kleuren ook in de app aangepast en wat tweaks gedaan, de grootste verschillen waren in de achtergrond en in de comparison graphs.  
**Comparison graph**  
<img src="https://user-images.githubusercontent.com/58043913/122751190-b85a1600-d28f-11eb-8b0b-57470e4593f0.png" width="500">


Ik begon aan het omzetten naar een d3.js scatterplot, ik heb al vaker gewerkt met d3 & een scatterplot maken, alleen niet in Vue.js.  
Ik heb hier veel tijd aan besteed, omdat het in Vue op veel verschillende manieren kan.  
Na veel getob en verschillende dingen geprobeerd kwam ik met dit:
<details>
<summary>Code block</summary>
<a href="https://github.com/ofahchouch-gh/gyro-project/blob/b1ea1a2e0a56776ef68cd84d05ab47d42dcb2102/www/src/components/molecules/ResultsTimeline.vue" target="_blank">Browse naar file</a>

```Vue
<template>
	<div>
		<div>
			<svg :width="width" :height="height" class="perturbations-timeline" ref="svg"></svg>
		</div>
	</div>
</template>

<script>
	import * as d3 from 'd3'

	export default {
		props: ['perturbations', 'lastTraining'],
		data() {
			return {
				width: 900,
				height: 400,
				path: ''
			}
		},
		mounted() {
			this.render(this.perturbations)
		},
		methods: {
			render(data) {
				const svg = d3.select("svg.perturbations-timeline")
				this.xValue = obj => {
					let timestamp = obj.timestamp - this.lastTraining.startTime
					let endedTime = this.lastTraining.endTime - this.lastTraining.startTime
					let gemiddelde = (timestamp / endedTime) * 100
					gemiddelde = gemiddelde.toFixed(0)
					return gemiddelde
				}
				this.yValue = obj => {
					const coordinates = obj.coordinates.map(c => (Math.abs(c) * 100))
					const maxNum = Math.max(...coordinates)
					return maxNum
				}

				const margin = {
					top: 50,
					right: 40,
					bottom: 50,
					left: 150
				}
				
				const innerWidth = this.width - margin.left - margin.right;
				const innerHeight = this.height - margin.top - margin.bottom;

				this.xScale = d3.scaleLinear()
					.domain([0, 100])
					.range([0, innerWidth])
					.nice()

				this.yScale = d3.scaleLinear()
					.domain([100, 0])
					.range([0, innerHeight])


				const xAxis = d3.axisBottom(this.xScale)
					.tickFormat(d => {
						const deltaTime = this.lastTraining.endTime - this.lastTraining.startTime
						let timeOnScale = (deltaTime / 100) * d
						let minutes = Math.floor(timeOnScale/60000)
						let seconds = ((timeOnScale % 60000) / 1000).toFixed(0)
						minutes = minutes < 10 ? `0${minutes}` : minutes
		  				seconds = seconds < 10 ? `0${seconds}` : seconds
						return `${minutes}:${seconds}`
					})
					.tickSize(-innerHeight)

				const yAxis = d3.axisLeft(this.yScale)
					.tickFormat(d => `${d}%`)
					.tickSize(-innerWidth)

				const group = svg.append("g")
					.attr("class", "circleGroup")
					.attr("transform", `translate(${margin.left}, ${margin.top})`)

				const yAxisGroup = group.append("g").call(yAxis)
					d3.selectAll(".domain")
					.remove()

				const xAxisGroup = group.append("g").call(xAxis)
					.attr("transform", `translate(0, ${innerHeight + 30})`)

				xAxisGroup
					d3.select(".domain")
					.remove()

				xAxisGroup.selectAll("line")
					.attr("stroke", "white")
					.remove()
				xAxisGroup.selectAll("text")
					.attr("font-size", 14)
					.attr("fill", "white")

				yAxisGroup.selectAll("line")
					.attr("stroke", value => {
						if ((value < 25) || (value >= 50 && value < 75)) {
							return "#cfcecc"
						} else if ((value > 25 && value < 50) || (value > 75)) {
							return "white"
						}
						return "red"
					})
					.attr("stroke-width", 40)

				yAxisGroup.selectAll("text")
					.attr("font-size", 14)
					.attr("x", -10)
					.attr("fill", "white")

				xAxisGroup.append("text")
					.attr("fill", "white")
					.attr("y", 60)
					.attr("x", innerWidth / 2)
					.text("Duration")

				this.updateTimelineData(data)

				group.append("text")
					.attr("y", -30)
					.attr("fill", "white")
					.text("Perturbations")
			},
			updateTimelineData(data) {
				const group = d3.select(".circleGroup")
				
				const svg = d3.select("svg.perturbations-timeline")

				const t = svg.transition()
					.duration(750)

				group.selectAll("circle")
					.data(data)
					.join(
						enter => enter.append("circle")
							.attr("cy", obj => this.yScale(this.yValue(obj)))
							.attr("cx", obj => this.xScale(this.xValue(obj)))
							.attr("fill", obj => obj.success ? "#35C755" : "red")
							.call(enter => enter.transition(t)
								.attr("r", 15)),

						update => update
							.call(update => update.transition(t)
								.attr("r", 10)),

						exit => exit
							.attr("fill", "grey")
							.call(exit => exit.transition(t)
								.attr("opacity", 0)
								.remove())
						)
			}
		},
		watch: {
			perturbations(val) {
				console.log(val);
				this.updateTimelineData(val)
			}
		}
	}
</script>
```

</details>

Dit werkte in principe prima. Alleen de update pattern ging nog niet heel lekker en de krachten heb ik gemapt door middel van de ticks een dikke stroke te geven, dit is nog niet echt een goede manier en de krachten kloppen ook niet 100%. Dus hier moet nog aan gewerkt worden, waarschijnlijk met hulp van Stan.