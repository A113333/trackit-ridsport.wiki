**Sprint backlog Analys av föregående iteration:**
Förra veckan var en uppstart, det finns ingen plannering för denna vecka men det som gjordes var att jag:
* skapade ett visonsdokument (1tim) 
* Skapade en basstruktur för appen, som innehåller en del grundlägan views och routes (10tim)
* Skapade en productions instans, via digitalocean, jag konfiguerade även denna så att jag kan använda git för att pusha kod (2tim)
* Påbörjade att lista baskraven (1tim)
* Påbörjade design av CRUD funktionalliteten, dvs, skapde routes för att lägga till, ta bort och ändra "hästar" och "users" (10tim)
* Skapat och designat mongoose models för user och horses



## Plannering
Denna vecka kommer jag fortsätta att implementera grundläggande funktionallitet, detta då jag ser själva kodningen som den största risken, detta då jag vet med mig att jag ofta kör fast och för lägga många timmar för att lösa små problem



| Krav  |  Uppgift | Skattad tid  |Verklig tid   | Status  |
|---|---|---|---|---|
|1.0 |Göra det möjligt att "hämta en häst" med namn som parameter   | 2  |  3 | klart  |
|1.1|Gör det möjligt att hämta en lista med userns alla hästar   | 0.5  |  1 | klart  |
|1.2|Göra det möjligt att spara en häst   | 1  |  1 | klart  |
|Påbörja ett login/auth system   | Göra det möjligt för användaren att skapa konto eller logga in med facebook  | 10  | 8  | klart   |
|Påbörja hbs views för addHorse showHorses osv     |Skapa några grundläggande views med hbs helpers   | 10  | 15  | klart| 
|    | Totalt denna itteration:|28tim|Projekttotal: |52tim|  



Kraven finns mer utförligt beskrivna under [Productbacklog](https://github.com/A113333/pt/wiki/Productbacklog)

**Kommentarer till planeringen:**
Kommentar efter produktionsättning : Behovet att hämta hästar och hästlistor försvann när jag började spara userobjectet localt, och valde att ha hästarna som en array i usern! Därav finns kraven inte kvar