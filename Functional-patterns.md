Om functioneel te programmeren heb ik voor elke stap die ik wil maken een functie gemaakt. Dit is niet voor alles gelukt, zoals het maken van de barchart omdat ik hier niet meer zoveel tijd voor had. Maar voor het opschonen en filteren is het wel gelukt. Hier op een rijtje alle functies die ik kan hergebruiken:

## Personenauto filteren
```jsx
function autos(dataArr, specificValue) {
    return dataArr.filter((item) => item["voertuigsoort"] == specificValue)
}
```

## Personenauto transformeren
```jsx
function transformData(dataArr) {
    const leanData = dataArr.map(item => {
        return {
            kleur: item.eerste_kleur.toLowerCase(),
            merk: item.merk.toLowerCase()
        }
    })
    console.log("data transformeren part 1", leanData)
    return leanData
}
```

## Filter geselecteerde kolom
```jsx
function filterData(dataArr, column) {
    return dataArr.map(item => item[column])
}
```

## Tel de unieke waardes van de geselecteerde kolom
```jsx
function countUnique(dataArr) {
    let uniqueArray = [];
    for (var i = 0; i < dataArr.length; i++) {
        uniqueArray[dataArr[i]] = 1 + (uniqueArray[dataArr[i]] || 0)
    }
    return uniqueArray
}
```

## Maak van de unieke waardes een array
```jsx
function newArray(dataArr) {
    return Object.entries(dataArr).map(([key, value]) => ({key,value}));
}
```

## Opzet van input field
```jsx
function setupInput() {
    const input = d3.select('#filter')
        .on("click", update)
}
```

## Data updaten
```jsx
function update() {
    const filterOn = this ? this.checked : false
    const dataSelection = filterOn ? allBrands : allColors
    chartContainer.select('svg').remove(); 
    render(dataSelection) 
}
```