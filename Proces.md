## Week 1
Inspiratie opdoen en leren over de SVG tag. Tijdens de eerste lessen gingen we een emoji proberen na te maken met svg. Ook was ik deze week begonnen met het oefenen van code vragen op te lossen in freecodecamp zodat ik beter begrijp wat je kunt doen met d3.
## Week 2
Thema zoeken voor de API. Deze week deed ik onderzoek naar verschillende datasets. Ik dacht na over het concept van mijn eindproduct.
Verder ging ik nog wat oefenen in freecodecamp en het huiswerk maken van week 1 & 2.

## Week 3
Deze week begon ik aan het eindproduct te werken. Eerst werd de datasheet ingeladen als json file en toen kijken of de data met strings" " kon worden vertaald naar nummers zodat we de items kunnen tellen. 

## Week 4
Deze week ging ik uitzoeken hoe je kan filteren in de console op release year en titel.
Ik wil dat je in de array specifiek kan zien hoeveel films er zijn uitgebracht per jaar(groep) en hoe ze heten. Vertoon alleen films 2016>  
Vertoon alle films & series uit het jaar 2020 (=== strict equality sign). 

## Week 5
Bar chart gemaakt met voorbeeld van Vincent z'n codepen voorbeeld.

Om te kunnen tellen hoeveel films/tv shows Disney ieder jaar heeft uitgebracht: 
https://stackoverflow.com/questions/51067921/javascript-count-key-value-pairs 

Met de link hierboven hadden we uitgezocht hoe je alle titels kunt gaan optellen in de console.
Je maakt een lege object en dan maak je een for loop van de variabele film van de datafilter die je eerder hebt gemaakt. Als de film met dat jaartal van de release year in dat lege object zit (regel 92), pak dan de release year die in die lege object zit die matched met dezelfde andere film met dezelfde release year. Dan moet die bij elkaar optellen. Daar is die +1 voor. Als die er maar 1 vindt dan is het gewoon 1(regel 95). Dan telt die het niet meer bij elkaar op. Op regel 98 maakt die dan een lijstje van de release year met het aantal van hoeveel hij heeft geteld. Dat kun je zien in je console.log. Om het netter te maken, maak je output array. Je maakt een lege array aan en daarin doe je object.keys en dan pak je het lege object en dat moet weer in een forEach want hij moet herhalen (1 voor 1 pakken) en dan moet hij het jaar pakken met => en het aantal van hoeveel hij heeft geteld en dat pushen naar output array en dan zie je op een mooie manier de release years met het aantal van hoeveel er allemaal zijn. 


Nu moet ik nog weten hoe je groepjes kan maken van de jaartallen zodat je kunt filteren. Van Robert kreeg ik hulp hoe je 
groepjes kan maken met buttons. Ik heb in html buttons gemaakt van elk jaartalknopje en die verbonden met const groepjes in script door de button een waarde te geven. In die const zitten allemaal groepjes die weer verbonden zijn met function filterfilms. Je pakt de data mee van wat je hebt gefetched en anders werkt het niet. Dit is allemaal verbonden met elkaar zodat wanneer je op een knop drukt bv. 1930, alleen data verschijnen tussen 1929 en 1940. Met de && operator. Alleen die data wordt gepusht als opdracht. Dit gebeurd allemaal nog in de console.

## Week 6
Deze week wil ik dat wanneer je op een knop drukt, de bars verschijnen met de bijbehorende data. Hiervoor is function update aangemaakt.
update(groepjes);
        d3.selectAll("button")

        .on("click", e => {

            update(groepjes, true, e.target.value);

        });
Je zegt true want btn pressed is ja, als hij ingedrukt is dan wil je dat de actie uitgevoerd wordt. Daarom zeg je true en niet false. En bij e.target.value pakt die de value van de groepjes uit de html.

Verder heb ik in deze laatste week ook wat meer styling toegevoegd zoals de animatie achtergrond. 




