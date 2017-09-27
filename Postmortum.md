Av: Alexander Nilsson 2017-09-17


* **1.0 Abstrakt**
* **2.0 Inledning** 
* **2.1 Bakgrund**
* **3.0 Erfarenheter**
* **3.1 Posetiv Erfarenheter**
* **3.2 Negativa Erfarenheter**
* **4.0 Samanfattning**

## 1.0 Abstrakt
Detta är post morum rapport tillhörande projektet trackit-ridsport. Trackit-ridsport är en planerings och log applikation som skall hjälpa dig i ditt träningsupplägg.
Projektet har varit oerhört lärorikt för mig, och passade perfekt för att "knyta ihop" säcken med dem arbetarna vi har gjort under året. Det som har givit mig mest är nog själva processen att själv sätta upp alla byggverktyg, produktionsserver, samt den allmänna fördjupning i javascript, samt det självförtroendet det har gett att se att jag faktiskt kan publicera en fungerande app online,
Rapporten redogör för vad som bör bli bättre till nästa projekt, samt vad som har fungerat bra.




























## 2.0 Inledning:
Att planera och logga sin träning skall vara enkelt. Alla har hört att ett bra träningsupplägg och en bra träningsplanering ökar dina prestationer möjligheter. Men varför är det så få som faktiskt planerar och loggar sin träningspass? Jag tror att det har mycket att göra med att vi lever i en hektiskt tid. Det är väldigt få som tar sig de 10min per häst detta hade tagit.
Men detta skall trackit hjälpa dig med. Att planera och logga ett pass tar endast ett par sekunder.
Detta tack vara att du inte behöver skriva något, du väljer en dag, en häst, en typ av planering samt vilka punkter du vill logga den dagen sen är det klart!
![planera](https://lh6.googleusercontent.com/koknNoeP1g-_4Srer3f6VcHsDZ4pH7YhkTPl7DIQsVAUM5i5NWEWZyDySUUtPhZzTU-3soxV1NqPj-zOYToeg_SfHW_fN-mJ9duXHPjFFdDNerjdcFMBJBVt_ZELYS-o9m8GSbFU)


Att logga en planering är lika enkelt, välj den planeringen du vill logga och betygsätt dagens bedömningskrriterium: ![logga](https://lh6.googleusercontent.com/ojDkFmsOUopOsEHtcHZfPxGD8t8JIKfy5sShKYxc6yUgdpHcML-3LSD6W6LiMQNtuIL_ks4eJ_eugHNOsfPVdMK2FKKFtcV_PYACmkNjFTMH_0jSgJdZ-PNP0ehOAwW33A5ufUcM)

Applikationen är byggd som en webbapp. Det betyder att du aldrig behöver ladda hem något till din mobil, logga bara in på hemsidan så kan du använda appen fullt ut. 
Jag ville dock bygga en webbapp med känslan av en native (framförallt till mobila enheter). Därför är appen byggde på det sättet att när du väl loggat in, så har du hämtat de flesta nödvändiga filerna. 
Inloggningen tar därmed lite tid, men när du väl är inloggad är appen blixsnabb! Det enda du behöver vänta på är när du skall göra uppdateringar i databasen!
För att stärka känslan av en native app ännu mer har jag valt att ha en navigation bar som nog är lite annorlunda i webbapp sammanhang. 

Applikationen är en fullstack javascript applikation, detta betyder att både frontend och backend är skriven i javascript.
De verktyg som har använts för backend är därmed node.js.
För all markup används handlebars, för att förbättra prestationen av appen används även precompiled

 
Här beskriver du kort och sakligt slutprodukten och projekts syfte/mål, arbetssätt, genomförande/teknik och annat som kan vara av intresse att veta kring vad som gjorts och hur det gjorts i projektet. Viktigt är att hålla sig till fakta och inte blanda in egna åsikter. Tänk också på att läsaren av rapporten kan ha en väldigt annorlunda bakgrund och t.ex. inte ha någon vidare erfarenhet av mjukvaruutveckling samtidigt som du inte kan beskriva allt från grunden, referera därför gärna till allmänt tillgängliga källor. Här passar det också med en eller flera bilder som visar på viktiga delar i produkten.

## 2.1 Bakgrund: 
Jag håller själv på med ridsport, och har vid flertalet tillfällen försökt komma igång att ordentligt planera och logga min pass, men aldrig lyckats.
Jag har försökt använda: whiteboards, kalendrar, riddagbok, block och penna och så vidare.
Men samtliga av dessa sätt har fallerat för mig, det är bökigt att skriva, man glömmer boken, glömmer logga medans man är i stallet och så vidare.

Men då detta är något som kan ge dig så mycket mervärde och är ett oerhört viktigt vertyg i för att fortsätta utvecklas inom ridningen så har jag inte gett upp hoppet om att börja planera och logga mina ridpass.

Speciellt inte nu, trackit gör det så enkelt och smidigt att logga och planera mina pass att jag kan göra det på 20sec medans jag skrittar av min häst. Och även om jag glömmer det så kan jag när som helst fylla i den saknade informationen då jag alltid har min mobil på mig.

Ytterligare en anledning till varför det är så viktigt och hjälpsamt att planera och logga sinna pass är för att det hjälper dig att se din egna utveckling. När man har hållit på med ridsport ( eller vilken sport som helst för den delen) ett tag så brukar man få svårt att se att man faktiskt utvecklas.
Trackit har som mål att tydliggöra detta för dig, även om det inte hanns med i denna versionen är tanken att du skall ha möjligheten att se alla dina/dina hästars bedömningspunkter som ett diagram, för att enkelt se vad som är bra och vad som behöver bli bättre, samt att det hjälper dig att se vad du faktiskt har blivit bättre på! 


## 3.0 Erfarenheter Inledning
Detta projekt har varit väldigt lärorikt för mig.
Den största erfarenheten jag tar med mig är att inte underskatta värdet av bra dokumentation / planering när man göra ett projekt av den här typen.
Jag har ett naturligt motstånd mot allt som har med pappersarbete att göra, så att motivera mig till att hålla dokumentationen i fas har inte alltid varit enkelt. Jag har dock försökt, jag valde dock att, för att förenkla för mig, köpa mig en bok där jag har rita / skissat / planerat osv och alltid haft denna vid datorn, det har varit mycket enklare för mig än att använda wikin i github.
Detta var väldigt bra på så sätt att jag hade bra kontroll på min dokumentation och hade alla designdokument samlade. Nackdel är ju dock den samma, JAG hade bra kontroll, ingen annan hade någon som helst möjlighet att följa med i dokumentationen kring utvecklingen,
något som hade blivit ett stort problem om det var mer än en utvecklar bakom projektet.
 
## 3.1 Positiv Erfarenheter: 
Ett av det mest positiva under detta projekt är att jag har haft tid att  verkligen befästa kunskapen jag har försökt ta till mig genom året.
Jag känner mig efter detta arbete väldigt bekväm med att programmen i javascript, jag känner att jag har full kontroll och förståelse för alla delar i min app. Jag har också lärt mig att arbeta med ett flertal tekniker och verktyg, däribland:
Jquery
Browserify / watchify
Grunt
Node.js
Express
Canvasjs
Några av dessa har jag dock använt förut, men har nu en djupare förståelse för hur / till vad dem skall användas.

Något annat jag är positivt överraskade över är mitt UI, jag är väldigt nöjd med det och tycker att det är tydligt och förklarades.
Detta tror jag är mycket för att jag har försökt testa det på så “lite insatta som möjligt”. Om en människa som inte håller på med hästar och är allmänt oteknisk testar appen ser du snabbt vad som är otydligt.

Jag har dock några “otydligheter” kvar, t-ex när man skall lägga till nya punkter till träningstyp, hästcritt eller selfcritt.

Men UI:t kring lägg till / logga planering är huvudpunkten i denna applikation, jag har därför valt att lägga extra tid på att få just dessa “färdiga”, och den är jag väldigt nöjd med!



## 3.2 Negativa Erfarenheter: 
Planering / design: Detta är det största misstaget, och det som kostat mig mest tid.
Jag har många gånger svårt att visualisera vad som är möjligt att göra samt hur man gör det när det kommer till webbutveckling, detta leder till att jag ofta arbetar efter principen “vi testar att implementera det här och ser hur det blir”. Vilket ju naturligtvis är ett big NO NO.
Jag MÅSTE bli bättre på att i ett tidigt stadium skaffa mig en klarare blid av vad det är jag vill göra och hur jag vill att det skall göras.
Till detta hör också att jag måste bli bättre på att designa mina moduler / funktioner / ui osv.

Jag har under flertalet tillfällen under detta projektets gång skrotat funktionalitet som jag har lagt mycket arbete på att implementera, vilket snabbt blir en stor “timesink”.
Hade jag gjort rätt från början tror jag att jag hade hunnit med betydligt mycket mer.

En annan negativa erfarenheten är att allt tar längre tid än jag tror, ALLT.
Att bli bättre på att skatta tidsåtgång är något jag tror jag skulle ha mycket nytta av, då det hade hjälpt mig att bli bättre på att planera och strukturera mitt projekt.

Jag har även märkt en hel del stora luckor i mina kunskaper, och det är en hel del av mina designbeslut som jag har funderat mycket över, och som jag tror kan leda till problem framöver.

En sådan sak är att jag valde att endast ha en modell i min databas, all information kring användaren sparas i detta objektet. Detta leder till att det är mycket enklare att hålla usern i synk mellan den lokal användaren och databasen.
Men i ett senare skede med en användare med flertalet hästar som har använt appen länge kommer detta object att bli stort, och jag känner att detta kanske kan bli en flaskhals i appens prestation.

En annan sak som ställt till det är att jag ibland valt moduler/tekniker/verktyg och lagt mycket tid för på att implementera dom, för att senare hitta ett mycket bättre alternativ och lägga tid på att implementera det.
Detta ska jag försöka undvika i framtiden genom att lägga mer tid till “researcher” innan jag implementerar något. 

 Här beskriver du vad du anser gått dåligt i ditt projekt samt din analys av varför det gick dåligt och hur du ska undvika detta i framtida projekt.


## 4.0 Sammanfattning: 
I stora drag är jag väldigt nöjd med projektarbetet, jag har sprungit in i många hinder, en del har tagit tid att ta sig över, andra har varit plätt lätta.
 Men jag är väldigt stolt över min färdig produkt, även om mycket funktionalitet saknas finns de grundläggande mest väsentliga redan i produkten. Det finns dock mängder av funktionalitet jag önskar att implementera i framtiden.
Bland annat:
Diagram
Avståndstabeller hoppning
Möjlighet att lägga till övningar till planering
Möjlighet att lägga till banskisser
Möjlighet att skapa banskisser
Möjlighet att lägga till “en veckas planering för en häst”

Och så vidare, ide listan är väldigt lång.
 Appen har redan hjälpt mig väldigt mycket i min träning, och jag hoppas att den i framtiden även skall kunna hjälpa andra!

Även om frustrations nivån vid många tillfällen varit hög. Så har jag njutit av detta projekt, velat lägga tid, jag har försökt skapa något användbart, snyggt och lättviktigt.
Jag tycker själv att jag lyckats relativt bra.
Och även om appen egentligen är rätt simpel, den består av lite template, lite forms och annat som är sådant jag har arbetat med innan, så är den oerhört mycket mer komplicerade mot vad jag  trodde jag skulle vara kapabel till efter ett års studier. 
