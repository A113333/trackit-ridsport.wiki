# Visondocument
### Created by: A113



## Problembeskrivning
Alla som nån gång har haft en, eller för den delen flera, hästar i träning, vet hur mycket det kan bli att hålla reda på. Man skall komma ihåg vad hästen har gjort föregående vecka,hur det kändes, vad den behövde träna mer på, vad som var bra / dåligt osv, detta för att kunna lägga upp kommande veckas planering.
Detta gör ridsport svårt att utföra strukturerat, många väljer att istället gå mer efter "dagskänsla" och ha kortare planer / upplägg för hästarna, istället för större mer generella planeringar. Man kan lösa det genom att ha veckoplaneringar och ha en "riddagbok" där man skriver ner hur hästen har gått men det är en osmid lösning. Det blir svårt att få en överblick och att plannera rätt. Denna app skall erbjuda ett stöd i denna plannering, genom att spara korta formulär, som användare fyller i, där man betygsätter  olika kriterier på en skala 1-5.


## Målgrupp och marknad
Målgruppen är stor och tydlig. Det är människor som håller på med ridsport. Detta är en väldigt stor målgrupp, uppskattningsvis 500 000 människor håller på med ridsport i Sverige.
Jag är själv väldigt aktiv inom ridsporten, och kommer från en bakgrund med en mor som ridlärare / ridsports journalist och en familj där många aktivt tävlar inom hästsporten. Detta ger mig en väldig insyn i målgruppen och då jag har ett stort kontaktnät inom målgruppen kan jag lätt få den testad och utvärderad, något jag tror kan vara mycket värt i ett senare utvecklingskede. 

Målgruppen är teknikvan och spendera relativt mycket tid online,. Generellt sett tror jag att de flesta har bra möjlighet till internet, men vet att det ofta kan vara dålig mottagning i stallar och ridhus, vilket är ställen där appen behövs, målet är därför att senare komplettera med ett rätt stort offline stöd.
 
Marknaden är rätt god, då det är en stor målgrupp där det inte finns så mycket konkurerande applikation. Hästmänniskor är dessutom väldigt vana vid att lägga ner mycket pengar på sin sport, så möjligheten att erbjuda permium tjänster, där man t-ex skulle kunna visa dynamiska diagram m.m skulle nog kunna fungera bra.

**Uppdatering** 2017-06-20

Det har kommit en konkurerande app. Den heter Ztable och är en app (native) med mycket samma ide som denna.
Den appen består av tre delar, en social nätverksbit, en planeringsbit och en insperationsbit.
Detta gör att visonen har smalnat av och målgruppen har blivit smalare. Appen är väldigt välgjord, och kunden(i detta fall jag) tror den kommer bli populär.
Tränings och planeringsbiten är huvuddelen av denna applikation, detta är något vi dock tror denna appen kommer göra bättre.
Men målgruppen för den nya appen är rätt bred, den riktar sig till hästfolk generellt. Denna app kommer därför framförallt att rikta sig mot tävlingsryttare inom ridsport. Funktioner som har hamnat rätt högt upp på listan, om det finns tid när huvudfunktionalliteten är på plats och finslipad, är att kunna länka sina tävlingar i planeringen gentemot equipes API. För att kunna titta på t-ex startlistor till helgens kommande tävling.




## Konkurrerande och liknande system
Utbudet här i Sverige när det kommer till appar som har med hästar att göra överhuvudtaget är väldigt litet. 

Det finns väldigt få, om något, konkurrerande system på svenska i app väg. Det finns dock  mycket fysiska "riddagböcker" och liknande. Behovet är också stort, de flesta som tränar hästar, för någon typ av loggning alternativ har någon träningsplan nerskriven, om man inte har det aspirerar man till att ta sig i kragen och fixa det, det är en sådan nödvändig del i det långsiktiga arbetet att det inte kan försummas.
Man löser det ofta nu förtiden via antingen withboards eller anteckningsböcker.

Det finns ett snarlikt system, men som inte är lika mycket inne på det sportsliga. Det är en app som heter Equilab
där kan man logga sina ridpass, och dem sparas via hastighet, en rätt avancerad app men utan särskilt mycket funktion för någon som rider. då man inte kan planera något eller logga veckans ridning mer än att man ser hur mycket tid man tillbringat i de olika gångarterna, vilket kan vara intressent men har lite syfte.

Ett annat system man nästan måste ta upp är  equipe online, som har blivit jättestor inom ridsporten. 
Alla som tävlar har den, då man kan se aktuella startlistor vid olika tävlingsplatser, man kan dessutom följa tävlingar live, via klocka och antal hinderfel.

Denna app har dessutom ett relativt utbyggt api, vid senare utveckling av appen skulle det kunna bli aktuellt att föra in ett system för att te-x kunna se din plats i startlistan till helgens tävling.



## Baskrav.

Appen skall möjliggöra det för ryttare att efter sitt ridpass snabbt och effektivt kunna bedöma dagens ridpass utefter flera olika kriterier. Dessa ridpass skall sedan sparas, och man skall ha möjlighet att kunna se dem som statistik istället. Ett framtida feature skulle kunna vara att få se en vecka/månad/år presenterad för sig upprita som ett diagram, med möjlighet att välja vilken typ av grafer man vill visa.
I ett första stadie är baskravet dock att man skall kunna se sina tidigare bedömningar.

Man skall även ha möjlighet att lägga in en planering, detta skall också lösas på ett enkelt och tydligt sätt. **Uppdatering 2017-06-20** Planneringen skall vara enkel och tydlig, man skall kunna lägga in "events av olika typ, t-ex "hoppninh, hovslagare, tävling, träning osv.. 

Men först och främst skall den hjälpa dig att faktiskt komma ihåg vad du har gjort med din häst, och hur det gick.
Det är lätt att inte se sina framsteg och tycka allt går dåligt när man rider, alla har sådana perioder.
Men kan man successivt logga vad man har gjort med sin häst, samt dessutom ha möjligheten att lägga till olika kriterier, t-ex "Hästens framåtbjudning", som man kan betygsätta 1-5 så har du möjlighet att se hur du successivt utvecklas i din träning. 
Målet är också att betydligt förenkla processen av att kontinuerlig uppdatera och följa sin planering / logg inom ridsporten, detta då man alltid har sin mobil på sig, glömde du fylla i vad hästen gjorde idag och anteckningsboken ligger i stallet? inga problem, ta upp mobilen, lägg 10 sec, och har en väl dokumenterat ridpass.


## Teknik
Jag har bestämt mig för keep it simple stuipied.
Appen är något som jag har som ambition att driva vidare efter projektarbetet. På grund av min bristfälliga erfarenhet som programmerare faller valet av teknik på det jag känner mig mest erfaren inom.
Det blir javascript frontend och backend.

Tanken är att bygga appen som en väldigt enkel website, med ett mobile-first tänk.
De tekniker som kommer användas: Node js, mongodb, handlebars, express, 

Själva sidan i sig är inte så avancerad, en MEAN stack (utan angular) med CRUD funktionalitet det svåraste, och kanske det viktiga är dock att få ett enkelt och tydligt gränssnitt, som är lätt att använda och som ser trevligt ut på en mobil.
När det kommer till inloggningar tänkte jag försöka använda mig av Oauth, alternativt bygga en egen med passport.



Målet med appen är less is more och keep it simple stupid, appen gränssnitt skall i första hand bestå av stora tydliga formulär samt knappar för val. 

**Uppdatering 2017-06-20** Det har funderats mycket på tekniker de senaste veckorna. Tanken på ett frontend ramverk har varit väldigt lockande. Har funderat på både reace och angular, då de båda känns väldigt lockande.
Men har dock beslutat mig för att hålla mig till javascript och försöka göra ett eget, enklar "ramverk".
Det är nu också beslutat att stora delar av appen skall vara en spa app, detta för att göra att den känns så snabb och responsiv som möjligt. Tankar finns även på att, om tid finns, att spara den nödvädiga datan i localstorage för att på så sätt göra att man skulle kunna t-ex se planneringen offline..








 




