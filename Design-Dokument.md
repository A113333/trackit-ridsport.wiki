Appen kommer vara byggd snarlikt en nativapp, där olika knappar visar olika sidor, appen skall vara en spa app.
På grund av detta har jag valt att bryta ner min design till "knapp" nivå. Dvs att varje knapp kommer ha en specifik funktion, eller visa en specifik sida

### Main nav "Home".
När användaren klickar på "home":
1. Gör en get request till user
2. Tar event user objectet och spara den till det lokala user objektet.
3. Läser in calender template, som anropas med userns event array.


| Krav Kalender: Template | Färdigt?  |
|---|---|
|Skall visa veckodagar   |  Ja |
|Ska visa hela veckor   | Ja  |
|Default vald dag skall vara idag    | Ja  |
| Dagen skall visas i olika färger beroende på om dagen har/inte har event   | Ja  |



| Krav: Dagens Info |  Färdigt? |
|---|---|
| Visa alla dagens event  | Ja  |
| Visa knapp för "logga träning"  | Ja  |
| Visa knapp för "Skapa planering"  | Ja  |
|  Om logg finns visa samanfattning | Nej  |



### Main nav "Horses"
När användaren klickar på horses skall systemet:
1. Göra en get request till /user/horses 
2. Hämta all hästar som finns kopplade till användarens email.
3. Svara med ett json objekt bestående av en array med alla userns hästar.
4. Arrayen sparas lokalt för snabbare framtida laddning
5. En template laddas till view, som har markupen för presentatioen av hästar
6. Den färdiga vyn presenteras för användaren.


| Krav  |  Färdigt? |
|---|---|
|Skall visa alla hästar med: Namn, profilbild   |Ja   |
|Om användaren klickar på en av hästarna skall man tas vidare till den hästens view   | Ja  |
|Skall innehålla en add horse knapp   | Ja  |
|Skall innehålla en edit horse knapp   | Nej  |


AddHorse Skall förutom att spara ett nytt hästobjekt med namn, ålder, typ, härstammning osv även spara default bedömingskriterier för alla typer av träning.
Design Kring hur kriterier skall sparas:
Vid skapandet av en ny häst sätter man hur många standard kriterier man vill ha, samt vad dessa krriterier skall vara. Dessa läggs sedan till till alla de olika typer av "ridpass/träningspass" användaren har. Dessa skall senare gå att anpassa när man t-ex lägger till en ny träning, lägger man till en hoppträning med bedömingskriterierna "hoppa högt", "Takt" så skall de bli nya default för hoppning.

Varje häst skall ha en array med objects som innehåller typ av träning och de kriterier ryttaren valt för denna typ.
Denna array se ut som följer
[{type:hoppning, 

crit1: "takt",

crit2: "känstla,

osv: "osv", },

{type:dressyr,

crit1: "takt",

crit2: "känstla,

}]


#### Sub nav AddPlan
beroende på varifrån usern kommer skall addPlan se olika ut.
Variation 1:
Usern klickar på AddPlan ifrån Home calendern:
1. Systemet presenterar addPlan viewn, med datumet valt till det datum som var markerat i kalendern.

Variation 2:
Användaren klickar på addPlan i "singel horse View"
1. Systemet presenterar addPlan viewn med hästen förvald

Funktionen addPlan skall gå att anropa med parametrna häst och date. Båda skall vara strings

Funktionen, addSelects för att visa select inputs till addPlan och addHorse:
Skall gå att anropa med parametrna: 
Antal kriterier:
Hur många kriterier selects som skall visas

PreselectedCritts:
En array med strängar för varje sträng skall en ny select ruta läggas till(standard är 2 ovalda) med det värdet arrayen har som förinvalt.

Alts:
En array med olika alternativen som skall visas. Exemple ["Takt", "Känsla", "Framåtbjudning"]


AddPlan template: 
| Krav  |  Färdigt? |
|---|---|
|Beroende på varitifrån använderen kommer skall visa val vara förvalda   |   |
|Man skall kunna välja typ av träning   |   |
|Man skall kunna välja vilken häst   |   |
| Man skall kunna välja datum  |   |
| Man skall kunna lägga till kommentarer  |   |
| Man skall välja vilka kriterier man vill använda vid loggning  |   |
| Man skall kunna välja längd på passet  |   |
| Man skall kunna välja intensitet på passet  |   |

Funktion Show addPlanBtn:
1. Skall kunna anropas med datum, häst, userObj, HorseArr
2.Skall lägga till en onclick function till ".PostaddPlanBtn"

onClick PostAddPlanBtn
Skall vara en funktion som:
1. Skapar ett nytt event objekt.
1.1 Detta event objekt skall bestå av { date: 2017-06-06(from date addPLanTemplate),
 type:"jump traning" (from typeOfEvent addPLanTemplate)
results: {
intensitet: 70% intenstiet (from nr  #intensiti addPLanTemplate),
lenght: 70(nr in minnutes from #lenght addPLanTemplate)
grade1: critt1grade(from #crit2 addPLanTemplate),
grade3: critt2grade(from #crit3 addPLanTemplate),
osv: osv, }
hur många criteria det är väljs dynamiskt av användaren.



