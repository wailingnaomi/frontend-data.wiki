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
![Schermafbeelding 2020-11-13 om 11 15 11](https://user-images.githubusercontent.com/55541888/99061271-997cfe00-25a1-11eb-8053-367ff873a7ac.png)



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
![Schermafbeelding 2020-11-13 om 11 16 49](https://user-images.githubusercontent.com/55541888/99061392-c3362500-25a1-11eb-9d33-5bfe831ab9d5.png)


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

![Schermafbeelding 2020-11-13 om 11 17 39](https://user-images.githubusercontent.com/55541888/99061479-e95bc500-25a1-11eb-890f-58dd2714e7fd.png)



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

filterData(): <br>
![Schermafbeelding 2020-11-13 om 11 19 55](https://user-images.githubusercontent.com/55541888/99061766-540d0080-25a2-11eb-871b-4cd6f2222482.png)

countUnique():<br>
![Schermafbeelding 2020-11-13 om 11 20 46](https://user-images.githubusercontent.com/55541888/99061805-5bcca500-25a2-11eb-8822-44a1ab5869c6.png)

newArray():<br>
![Schermafbeelding 2020-11-13 om 11 21 47](https://user-images.githubusercontent.com/55541888/99061877-7010a200-25a2-11eb-8696-4f3615d2d816.png)



Ik maak dezelfde stappen ook voor de merken die voorkomen bij personenauto's.

Nu staat de data in aparte arrays goed, die ik kan gebruiken om mijn barchart te maken.