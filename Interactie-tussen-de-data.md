Nu ik de data hebt ingeladen, gefilterd en opgeschoond hebt kan ik nu de barchart maken. Ik heb het voorbeeld van Curran gebruikt om verder te werken. Een aantal stappen die ik heb gemaakt:

## Data meegeven
Eerst geef ik de data mee van 1 array, en deze maak ik zo dat hij helemaal goed staat.
```jsx
d3.json(endpoint).then(data => {
    //hier code ...
    allColors = newArray(amountColors)

    render(allColors)
})
```

## Tweede data meegeven
Om te kunnen switchen tussen de twee arrays, heb ik eerst een input field gemaakt. Ik wist helemaal niet waar ik moest beginnen dus heeft Laurens mij geholpen waar ik kan beginnen. 

### Global scopes
Omdat veel van mijn code in **render** staat moet ik een aantal scopes global maken, namelijk:
```jsx
//array's voor de barchart
let allColors
let allBrands

// settings voor de barchart
const chartContainer = d3.select('#chart-container');
const width = 960;
const height = 600;
const margin = {
    top: 20,
    right: 40,
    bottom: 200,
    left: 100
};
const innerWidth = width - margin.left - margin.right;
const innerHeight = height - margin.top - margin.bottom;

//x en de y schalen
let xScale = d3.scaleBand().padding(0.5); //scaleBand is voor de bars
let yScale = d3.scaleLinear()

//x-as en y-as keys en values meegegeven
const xValue = d => d.key;
const yValue = d => d.value;
```

Nu kan ik deze makkelijk veranderen naar wat het moet worden voor de update. Maar voor dat ik dit doe moet ik kijken of de input field wel is geselecteerd.

## Input field checken
Om de input field te checken moet ik kijken of deze wel is geselecteerd. Ik selecteer eerst de input field met d3 en zet daar een klik functie op, die een update functie uitvoert. In de update() checkt hij eerst of de filter aan staat. Vervolgens geeft hij de data weer wanneer er een selectie is gemaakt. De code hiervoor is als volgt:
```jsx
function setupInput() {
    const input = d3.select('#filter')
        .on("click", update)
}

function update() {
    //check of filter aan staat
    const filterOn = this ? this.checked : false

    //geef de data terug die is geselecteerd
    const dataSelection = filterOn ? allBrands : allColors

}
```

## Mislukt: barchart updaten met update, enter() en exit()
Nu de selectie gecontroleerd kan worden, kan ik de data ook veranderen. Het is mij niet helemaal gelukt om update, enter() en exit() te gebruiken. Dit is wat ik heb gedaan:
```jsx
function update() {
    //check of filter aan staat
    const filterOn = this ? this.checked : false
    console.log(filterOn)

    //geef de data terug die is geselecteerd
    const dataSelection = filterOn ? allBrands.filter(brand => brand.key) : allColors
    console.log(dataSelection)

    //update x domain
    xscale.domain(allBrands.map(brand => brand.key)).padding(0.5)
    // console.log(xscale.domain())

    //update y domain
    yscale.domain([0, d3.max(allColors, yValue)])
    // console.log(yscale.domain())

    //bars maken
    const bars = g.selectAll('rect')
        .data(dataSelection)

    //update
    bars
        .attr('x', d => xscale(xValue(d))) // berekend de x attributes
        .attr('y', d => yscale(yValue(d))) // berekend de y attributes
        .attr('width', xscale.bandwidth())
        .attr('height', d => innerHeight - yscale(yValue(d)))

    //maakt bars voor elke rij
    bars.enter()
        .append('rect')
        .attr('x', d => xscale(xValue(d))) // berekend de x attributes
        .attr('y', d => yscale(yValue(d))) // berekend de y attributes
        .attr('width', xscale.bandwidth())
        .attr('height', d => innerHeight - yscale(yValue(d)))

    bars.exit()
        .remove()

    //update y as
    g.select('axis-y')
        .call(d3.axisLeft(yscale)
            .ticks(10));

    // update x as
    g.select('axis-x').call(d3.axisBottom(xscale))
        .selectAll("text")
        .attr("transform", "rotate(90)")
        .attr("dx", "55")
        .attr("dy", "-1em");
}
```

Wat niet wilde werken:
- Assen wilde niet meeschalen
- De values van de assen veranderde niet
- Bij meerdere keren aanvinken van input kreeg ik niet de initial chart

## Gelukt: barchart interactief maken
Ik heb toen hulp gevraagd aan de vriend van mijn zus (developer) en hij zei toen dat ik mijn render functie opnieuw kan gebruiken. En dat is ook de bedoeling van functional programming, functies zo maken dat deze herbruikbaar is. Wat mijn code nu is en werkt om de barchart interactief te maken is om de hele svg te remove() en dan de array die ik wil hebben wanneer er is geklikt renderen in render():
```jsx
function setupInput() {
    const input = d3.select('#filter')
        .on("click", update)
}

function update() {
    const filterOn = this ? this.checked : false

    const dataSelection = filterOn ? allBrands : allColors

    chartContainer.select('svg').remove();
    render(dataSelection)

}
```
