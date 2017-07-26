# User Cases: **Horse id = 1**

### Visa Häst: id : 1.0 Prioritet 5

1. Användare skickar en get request till horses/:name
2. Om det finns en häst som stämmer på sökningen skall den retuneras, annars retueras "no horse found"
3. Användaren får representationen av den agivna hästen visad för sig, inkl den hästens senaste 5 Träningsresultat


### Visa alla hästar: id: 1.1 Prioritet 5
1. Användaren skickar en get request till horses/all
2. Om användaren har en eller flera hästar, skall den eller dessa retuneras. Annars skall det retuneras "no horse found"
3. Användaren får en representation av alla sin hästar visade för sig.

### Lägg till häst: id: 1.2 Prioritet 5
1. Användaren gör en get request till horses/add
2. Systemet retunera ett formulär som innehåller de nödvändiga fält för att skapa en representation av en text.
3. Användaren fyller i forumuläret och trycker ok. Då skre en post request till horses/add
4. Systemet skall då spara den nya hästen, samt lägga till hästens namn (och mer?) till user.horses arrayn.

### Ta bort häst: id 1.3 Prioritet 5
1. Användaren gör en delete request till horse/:name
2. Om hästen hittas, skall den tas bort. Annars skall det retuneras "horse not found"


# User Cases : **User id = 2**

### Add user id : 2.0
1. Användaren klickar på "sign up"
2. Systemet presenterar sign up formuläret
3. Användaren fyller i och postar formuläret till /user
4. Systemet svarar med "sucess" eller "fail"


# User Cases : **Plannering id = 3**

### Add plan id 3.1
1. Användaren begär att lägga till en ny händelse
2. Systemet presenterar ett formulär(addPlanTemplate) där användaren kan fylla i den nödvändiga information
3. Användaren fyller i och postar formuläret till plans/add
4. Systemet sparar det nya eventet

### show addPlan Template
1 Skall kunna anropas med 3 parametrar: user, datum och häst,
1.1 Om addPlan anropas utan datum, skall en datePicker visas
1.1:1 Om addPlan anropas med datum skall denna ej visas
1.1:2 Om Addplan anropas utan häst skall man kunna välja häst
1.1:2 Im addplan andropas med häst skall denna ej visas

### Show plans
1. Användaren gör en get request till /plans 
2. Systemet presenterar en kalender view, där man tydligt kan se vilka dagar som har något inplanerat(även vad?)
3. Användaren klickar på en dag med ett event
4. Systemet svarar med att presentera den givna dagen, med alla dess inplanerade events.

### Delete Plan
1. Användaren gör en delete request till /plans/:id
2. Systemet skall, om det angivna eventet hittas, ta bort det.
3. Användaren får en "sucess" flash presenterad