Om te oefenen en een begin te maken aan D3, ben ik mee gaan coderen met het filmpje van Curran: [https://www.youtube.com/watch?v=NlBt-7PuaLk&list=PL9yYRbwpkykvOXrZumtZWbuaXWHvjD8gi&index=7](https://www.youtube.com/watch?v=NlBt-7PuaLk&list=PL9yYRbwpkykvOXrZumtZWbuaXWHvjD8gi&index=7). Ik vond dit fijn, omdat ik zelf ook gelijk kan wat iets doet en kan spelen ermee.

Stap voor stap gaat Curran de barchart maken, en om dit zelf ook te begrijpen heb ik dit gedocumenteerd op een manier dat ik het begrijp. Stappenplan:

1. Data inladen met JavaScript
2. Bars maken voor elke rij
3. scaleLinear() en scaleBand() gebruiken
4. Margin toevoegen
5. Assen toevoegen

## 1. Data inladen met JavaScript

Om mee te coderen heb ik de csv gekopiëerd en vervolgens de data ingeladen met een promise: `d3.csv('data.csv').then(data => {hier code})`. Een eerste probleem is dat de populatie een string terug geeft. Om de string om te zetten naar een nummer loopen we eerst door de populatie en converteren we de string met de `+` operator:

```jsx
d3.csv('data.csv').then(data => {
    data.forEach(d => {
        d.population = +d.population * 1000;
    });
    console.log(data);
})
```

## 2. Bars maken voor elke rij

Om rechthoeken te maken, maak je met D3 rechthoeken door `enter()` en `append()` te gebruiken. Je ziet niks met alleen deze twee methods, dus ik geef ze een `width` en een `height`.

```jsx
g.selectAll('rect').data(data)
	.enter()
	.append('rect')
		.attr('width', d => xscale(xValue(d)))
		.attr('height', yscale.bandwidth())
};
```

Voor de `width` gebruik ik `xValue` en voor de `height` gebruik ik `bandwidth()`. De `xValue` heb ik bovenaan mijn code gedefinëerd als `d => d.population` zodat het de populatie waardes teruggeeft en voor deze `width` de maximale waarde geeft van populatie (zie xscale functie (regel 14)). `bandwidth()` is de breedte van een "bar", in dit geval de hoogte omdat het een horizontale barchart is. 

Om deze code te gebruiken moet ik eerst `scaleLinear()` en `scaleBand()` gebruiken.

## 3. scaleLinear() en scaleBand() gebruiken

### scaleLinear()

De Linear Scale is voor kwantitatieve attributen. Voor de x-as heb je de `.domain` en `.range` nodig om te x-as te schalen. `.domain` is hoeveel data er is van minimum tot maximum en de `.range` als geschaald op het scherm. 

```jsx
const xscale = d3.scaleLinear()
	.domain([0, d3.max(data, xValue)])
	.range([0, innerWidth]);
```

In mijn code gebruik ik de domain van 0 tot de maximum waarde dat de populatie heeft. De `innerWidth` is min de left en right margins, zodat de bars niet verder gaan dan het scherm. 

### scaleBand()

Hier geldt ook hetzelfde als wat ik heb uitgelegd bij `scalelinear()`, maar net wat anders om dat dit gaat over het schalen van de y-as. De Band Scale is voor ordinale attributen. 

```jsx
const yscale = d3.scaleBand()
        .domain(data.map(yValue))
        .range([0, innerHeight])
        .padding(0.1);
```

Voor de `.domain` loop ik over de `yValue` zodat ik de landnamen terug krijg. De`innerHeight` is dan andersom van de `innerWidth`, min de top en bottom margins.

Nu kunnen we deze regel toevoegen waar we de barchart kunnen zien `.attr('y', d => yscale(yValue(d)))`:

```jsx
g.selectAll('rect').data(data)
	.enter()
	.append('rect')
		.attr('y', d => yscale(yValue(d)))
		.attr('width', d => xscale(xValue(d)))
		.attr('height', yscale.bandwidth())
};	
```

Nu hebben we alleen de barchart zonder de assen.

## 4. Margin toevoegen

Eerder had ik eigenlijk al over de margins. Namelijk `innerWidth` en de `innerHeight`. Zodat het allemaal netjes geschaald is. 

```jsx
const margin = {top: 20, right: 40, bottom: 20, left: 100};
const innerWidth = width - margin.left - margin.right;
const innerHeight = height - margin.top - margin.bottom;
```

Zo kan ik deze variabelen gebruiken om de grafiek een margin te geven door:

```jsx
const g = svg.append('g')
	.attr('transform', `translate(${margin.left}, ${margin.top})`)
```

## 5. Assen toevoegen

Nu we de de schaal hebben gezet voor de assen kunnen we deze nu maken. Dit doen we door dit toe te voegen: `const yAxis = d3.axisLeft(yscale)`. `.axisLeft()` geeft de as links van de grafiek en daarin zet je de schaal zodat die weet welke links (y-as) moet staan.

Om de as te zien kunnen we `.cal()`  gebruiken en daarin de as maken. Dus dit doen we voor de x-as en de y-as door `axisLeft()`te gebruiken en `axisBottom()`. Maar de `axisBottom` zit nu boven in de grafiek wat we niet willen hebben. Door het goed te zetten gebruiken we `transform`. 

```jsx
const g = svg.append('g')
	.attr('transform', `translate(${margin.left}, ${margin.top})`)

	g.append('g').call(d3.axisLeft(yscale));
	g.append('g').call(d3.axisBottom(xscale))
	.attr('transform', `translate(0, ${innerHeight})`)
```

## Review

Het was fijn om zo te coderen en daarna nog te documenteren wat ik eigenlijk allemaal heb gedaan en welke functies er zijn en hoe ik deze moet gebruiken. Ik kan deze documentatie goed gebruiken om mijn eigen data in te laden en het om te bouwen naar wat ik wil hebben. Eerst zal ik deze barchart nog even omwisselen van assen, want dat is wat ik uiteindelijk wil hebben.