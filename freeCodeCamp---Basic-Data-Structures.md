# Basic Data Structures
Voordat ik ben begonnen met het opschonen van de data heb ik eerst de _Basis Data Structures_ course gedaan om te oefenen met arrays. Ik heb tijdens de course bijgehouden wat ik niet begreep en vertaald naar het Nederlands zodat ik het beter kan begrijpen, deze documentatie vind je hieronder. Dit is voor mij ook een soort _cheat sheet_ zodat wanneer ik ga coderen.

<br>

`arr.push()` voegt elementen toe aan het **einde** van een array 
`arr.unshift()` voegt elementen toe aan het **begin** van een array

<br>

`arr.pop()` haalt elementen weg van het **einde** van een array
`arr.unshift()` haalt elementen weg van het **begin** van een array

<br>

`arr.splice()` haalt opeenvolgende elementen van waar dan ook weg in een array
* **1e parameter** geeft de index aan om aan te geven vanaf waar er elementen weggehaald moet worden
* **2e parameter** geeft aan hoevaak elementen verwijderd moeten worden
* **3e parameter** kun je elementen toevoegen aan de array

<br>

`arr.slice()` kopieert elementen van een array naar een nieuwe array
* **1e parameter** geeft de index aan om ergens te beginnen
* **2e parameter** geeft de index aan om ergens te eindigen

<br>

`[...oldArray]` copies the whole array into a new array

<br>

`indexOf()` is nuttig voor wanneer je snel wil zien waar een element in de array zit

<br>

#### Controleren of een object een *property* heeft, dit kan met twee methodes:

`hasOwnProperty()`

```jsx
let users = {
	Naomi: {
		age: 20,
		online: true
	},
	Sam: {
		age: 23,
		online: false
	}
}

function isEveryoneWorking(obj){
	if (obj.hasOwnProperty('Naomi') && obj.hasOwnProperty('Sam')){
		return true
	}
	return false
}
```

`in` een loop door een object en *return* het nummer van hoeveel mensen er online zijn

```jsx
function countOnline(usersObj){
	let result = 0;

	for (let user in usersObj){
		if(usersObj[user].online === true){
			result++
		}	
		return result
	}
}
```

`Object.keys()` genereert alle *keys* die zijn opgeslagen in *object* in een array