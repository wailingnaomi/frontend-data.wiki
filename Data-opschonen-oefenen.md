Laurens ging live coden tijdens het college, dit was erg fijn omdat ik ook gelijk mee kon doen. Na het college ging ik zelf aan de slag.

## Leukste CMD vak

### Stap 1. Data inladen

Laurens liet via een college zien hoe je data kan inladen zonder een server te gebruiken. Eerst zet je het json bestand om naar een js bestand en zet je de data in een variabele. Die variabele haal je weer op in index.js.

```jsx
const surveyAnswers = data;
console.log("dit is alle data:", surveyAnswers)
```
<br>

### Stap 2. Kolom selecteren

Nu wil ik een kolom selecteren van de data, dit doe ik door de kolom (die ik in een variabele heb gezet) in een lege array te *pushen*. Ik heb gekozen voor de kolom leuksteCMDVak:

```jsx
let column = "leuksteCMDVak"
let classesData = []

for (answer of surveyAnswers){
    vakkenData.push(answer[column])
}
console.log("leukste cmd vak antwoorden:", classesData)
```
<br>

De code kan korter geschreven worden:

```jsx
let classesData = surveyAnswers.map(answers => answers[column])
```
<br>

### Stap 3. Antwoorden opschonen

Er worden op verschillende manieren antwoorden gegeven:

- Hoofdletters en kleine letters
- Gebruik van woorden of tekens die geen waarde toevoegen
- Afkortingen

De hoofdletters kan ik converten naar kleine letters door `.toLowerCase()` toe te voegen aan de code. 

```jsx
let classesData = surveyAnswers.map(answers => answers[column].toLowerCase())
```
<br>

Verder zijn er ook antwoorden gegeven als *x* of *idk* en *kan niet kiezen*, zulke antwoorden wil ik weghalen uit de data set en vervolgens invullen met niks:

```jsx
const deleteTrash = ["x", "kan niet kiezen", "idk",  ". daar waren geen losse vakken", "(jaar 1)", ":"]
deleteTrash.forEach(trash => {
    classesData = classesData.map(answers => answers.replace(trash, ""))
})
```
<br>

Nu wil ik alle afkortingen die als antwoord zijn gegeven converten naar hele vak namen:

```jsx
const deleteNPD = ["npd"]
deleteNPD.forEach(woord => {
    classesData = classesData.map(answers => answers.replace(woord, "new product development"))
})

const deleteHCI = ["hci"]
deleteHCI.forEach(woord => {
    classesData = classesData.map(answers => answers.replace(woord, "human computer interaction"))
})

const deleteMI = ["m&i"]
deleteMI.forEach(woord => {
    classesData = classesData.map(answers => answers.replace(woord, "maatschappij en interactie"))
})

const deleteVID = ["vid"]
deleteVID.forEach(woord => {
    classesData = classesData.map(answers => answers.replace(woord, "visual interface design"))
})
```
<br>

Ik had in Teams gegooid of de code die ik had geschreven makkelijker kon, volgens Sjors kon dat op deze manier:

```jsx
const replaceWordsList = {
  "npd": "new product development",
  "hci": "human computer interaction",
  "m&i": "maatschappij en interactie",
  "vid": "visual interface design",
}
classesData = classesData.map(answers => replaceWords(answers))
function replaceWords(answer) {
  let newAnswer = answer;
  // Loop over alle keys (bijv "npd") in vakCodes
  for (word of Object.keys(replaceWordsList)) {
    // Replace het woord met de bijbehorende waarde van het woord in het vervangWoordenLijst object
    // Dus bijv "npd" wordt "new product development"
    newAnswer = newAnswer.replace(word, replaceWordsList[word])
  }
  return newAnswer;
}
```
<br>

Nu loop ik tegen een probleem aan, namelijk de afkorting *vid**.*** Het vak project indi**vid**ueel heeft de letters vid. Waardoor tussen het woord project individueel, visual interface design komt te staan. Dit probeerde ik toen op te lossen door dit te doen:

```jsx
const replaceWordsList = {
    "npd": "new product development",
    "hci": "human computer interaction",
    "m&i": "maatschappij en interactie",
    "vid": "visual interface design",
    "front-end 1": "frontend development",
    "project (web)": "project web",
    "project: team 2": "project team 2",
    "front-end development": "frontend development",
    "(jaar 1)": "",
    "front-end 2": "frontend development 2",
    "front-end": "frontend development",
    "profileren": "",
    "(visual design)": "project visual",
    "visual": "project visual",
    ". daar waren geen losse vakken": "",
    "front end": "frontend development",
    "frontend": "frontend development"
  }
```
<br>

Het probleem is nog steeds niet opgelost omdat het nu ook bij *visual* en bij *frontend* voorkomt. Ik heb eerst geprobeerd het bij *vid* te doen met behulp van regEx:

```jsx
//capturing group
const deleteVID = [/(vid)+/g];
deleteVID.forEach(woord => {
    classesData = classesData.map(answers => answers.replace(woord, "visual interface design"))
})

//non-capturing group
const deleteVID = [/(?:vid)/g];
deleteVID.forEach(woord => {
    classesData = classesData.map(answers => answers.replace(woord, "visual interface design"))
})

//word boundary
const deleteVID = [/vid\b/g];
deleteVID.forEach(woord => {
    classesData = classesData.map(answers => answers.replace(woord, "visual interface design"))
})
```
<br>

Na een tijdje zoeken op [https://regexr.com/](https://regexr.com/) kwam ik bij *Anchors*, *word boundary* tegen. Word boundary matcht de letters die zijn gegeven met de letters of positie van de data. Deze kijkt naar de letters op het einde van een string. Deze regEx kan ik nu ook voor de andere gebruiken:

```jsx
const deleteFE = [/front\Dend\b/g];
deleteFE.forEach(woord => {
    classesData = classesData.map(answers => answers.replace(woord, "frontend development"))
})

const deletePV = [/visual\B/g,  "profileren (visual design)"];
deletePV.forEach(woord => {
    classesData = classesData.map(answers => answers.replace(woord, "project visual"))
})
```
<br>

De uiteindelijke code ziet er zo uit:

```jsx
const surveyAnswers = data

let column = "leuksteCMDVak"
let classesData = surveyAnswers.map(answers => answers[column].toLowerCase())

const deleteTrash = ["x", "kan niet kiezen", "idk",  ". daar waren geen losse vakken", "(jaar 1)", ":"]
deleteTrash.forEach(trash => {
    classesData = classesData.map(answers => answers.replace(trash, ""))
})

const deleteVID = [/vid\b/g];
deleteVID.forEach(woord => {
    classesData = classesData.map(answers => answers.replace(woord, "visual interface design"))
})

const deleteFE = [/front\Dend\b/g];
deleteFE.forEach(woord => {
    classesData = classesData.map(answers => answers.replace(woord, "frontend development"))
})

const deletePV = [/visual\B/g,  "profileren (visual design)"];
deletePV.forEach(woord => {
    classesData = classesData.map(answers => answers.replace(woord, "project visual"))
})

const replaceWordsList = {
    "npd": "new product development",
    "hci": "human computer interaction",
    "m&i": "maatschappij en interactie",
    "project (web)": "project web",
    "&": "en",
    "of": ",",
    "/": ",",
  }

  classesData = classesData.map(answers => replaceWords(answers))

  function replaceWords(answer) {
    let newAnswer = answer;
    // Loop over alle keys (bijv "npd") in vakCodes
    for (word of Object.keys(replaceWordsList)) {
      // Replace het woord met de bijbehorende waarde van het woord in het vervangWoordenLijst object
      // Dus bijv "npd" wordt "new product development"
      newAnswer = newAnswer.replace(word, replaceWordsList[word])
    }
    return newAnswer;
}

console.log("leukste cmd vak antwoorden:", classesData)
```
<br>

## Opgeschoonde data
Niet opgeschoond | Wel opgeschoond
--- | ---
![Schermafbeelding 2020-10-23 om 15 32 24](https://user-images.githubusercontent.com/55541888/97010110-4933f280-1545-11eb-9fd9-212bc7b0da04.png) | ![Schermafbeelding 2020-10-23 om 15 44 22](https://user-images.githubusercontent.com/55541888/97011192-a7150a00-1546-11eb-9a63-5736c0d1884c.png)







