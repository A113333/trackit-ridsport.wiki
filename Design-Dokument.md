Appen kommer vara byggd snarlikt en nativapp, där olika knappar visar olika sidor, appen skall vara en spa app.
På grund av detta har jag valt att bryta ner min design till "knapp" nivå. Dvs att varje knapp kommer ha en specifik funktion, eller visa en specifik sida

Main nav "Home".
När användaren klickar på "home":
1. Gör en get request till user
2. Tar event user objectet och spara den till det lokala user objektet.
3. Läser in calender template, som anropas med userns event array.


| Krav Kalender: Template | Färdigt?  |
|---|---|
|Skall visa veckodagar   |  Ja |
|Ska visa hela veckor   | Ja  |
|Default vald dag skall vara idag    | Ja  |
| Skall visa "dagens info" för vald dag   | Nej  |



| Krav: Dagens Info |  Färdigt? |
|---|---|
| Visa alla dagens event  |   |
| Visa knapp för "logga träning"  |   |
|  Om logg finns visa samanfattning |   |



Main nav "Horses"
När användaren klickar på horses skall systemet:
1.Göra en get request till /user/horses 
2.Hämta all hästar som finns kopplade till användarens email.
3. Svara med ett json objekt bestående av en array med alla userns hästar.
4. Arrayen sparas lokalt för snabbare framtida laddning
5. En template laddas till view, som har markupen för presentatioen av hästar
6. Den färdiga vyn presenteras för användaren.











| Krav  |  Färdigt? |
|---|---|
|   |   |
|   |   |
|   |   |