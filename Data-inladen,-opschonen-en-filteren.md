Voor de data die ik wil gaan gebruiken voor mijn barchart, moet ik die eerst gaan inladen, filteren en opschonen. Aan de hand van het voorbeeld van Curran ga ik verder mee aan de slag. 

## Data inladen
De manier hoe ik data inlaad met Curran's voorbeeld:
```jsx
d3.csv('data.csv').then(data => {
    console.log(data)
})
```

Hoe ik data nu inlaad met json:

```jsx
const endpoint = 'https://opendata.rdw.nl/resource/m9d7-ebf2.json'

d3.json(endpoint).then(data => {
    console.log("ruwe data", data)
}
```

## Data filteren
Het enige wat ik wil gebruiken van de dataset is de data van de **personenauto** en daarvan de kleuren en het merk. Hier heb ik aantal functies voor geschreven.

### Personenauto filteren
Eerst filter ik de personenauto:
```jsx
const endpoint = 'https://opendata.rdw.nl/resource/m9d7-ebf2.json'

d3.json(endpoint).then(data => {
    const specificCarType = autos(data, "Personenauto")
}

function autos(dataArr, specificValue) {
    return dataArr.filter((item) => item["voertuigsoort"] == specificValue)
}
```

### Personenauto filteren op kleur en merk
Vervolgens wil ik de data zo filteren dat ik alleen van de personenauto's de kleuren en het merk terug krijg:
```jsx
const endpoint = 'https://opendata.rdw.nl/resource/m9d7-ebf2.json'

d3.json(endpoint).then(data => {
    const specificCarType = autos(data, "Personenauto")

		const transform = transformData(specificCarType)
}

function autos(dataArr, specificValue) {
    return dataArr.filter((item) => item["voertuigsoort"] == specificValue)
}

function transformData(dataArr) {
    const leanData = dataArr.map(item => {
        return {
            kleur: item.eerste_kleur,
            merk: item.merk
        }
    })
    return leanData
}
```
## Data opschonen

### Opschonen in aparte arrays
Als laatste wil ik per onderwerp, dus kleur en merk. Een aparte array die ik kan gebruiken voor de barchart. Eerst moet de unieke waardes geteld worden zodat ik deze in een array kan zetten met de goeie keys en values. 

```jsx
const endpoint = 'https://opendata.rdw.nl/resource/m9d7-ebf2.json'
const colorColumn = 'kleur'

let allColors

d3.json(endpoint).then(data => {
    const specificCarType = autos(data, "Personenauto")

		const transform = transformData(specificCarType)

		const colorColumnArray = filterData(transform, colorColumn)

		const amountColors = countUnique(colorColumnArray)
		
		allColors = newArray(amountColors)
}

function autos(dataArr, specificValue) {
    return dataArr.filter((item) => item["voertuigsoort"] == specificValue)
}

function transformData(dataArr) {
    const leanData = dataArr.map(item => {
        return {
            kleur: item.eerste_kleur,
            merk: item.merk
        }
    })
    return leanData
}

function filterData(dataArr, column) {
    return dataArr.map(item => item[column])
}

function countUnique(dataArr) {
    let uniqueArray = [];
    for (var i = 0; i < dataArr.length; i++) {
        uniqueArray[dataArr[i]] = 1 + (uniqueArray[dataArr[i]] || 0)
    }
    return uniqueArray
}

function newArray(dataArr) {
    return Object.entries(dataArr).map(([key, value]) => ({key,value}));
}
```

Ik maak dezelfde stappen ook voor de merken die voorkomen bij personenauto's.

Nu staat de data in aparte arrays goed, die ik kan gebruiken om mijn barchart te maken.