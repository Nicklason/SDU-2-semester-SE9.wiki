# Uge 22

## Tirsdag - Vejledermøde

**Sted**: Discord / Zoom

**Tidspunkt**: 14:15-15:00

**Ordstyrer**: 

**Referent**: Kasper

**Forberedelse**:

**Dagsorden**:

- Testeksamen med Zoom
- Respons på rapport

**Fraværende**: ingen

**Referat**:
Gerne flere illustrationer til afsnittetne f.eks. i unified process så kom med billeder der viser faserne og sådan.

Det samme gælder for design - flere figure der illustrere det (f.eks. til lagdeling).

Meget gerne flere diagrammer så der er noget mere visuelt at se på.

Videoen: Samlet på zoom hvor vi optager det. Snakker hver især ca. lige meget hvor efter vi afleverer 1 samlet video.

eksamen 18/6 eftermiddag

aflever video 11/6

# Uge 21

## Tirsdag - Vejledermøde

**Sted**: Discord

**Tidspunkt**: 14:15-15:00

**Ordstyrer**: Kasper

**Referent**: Nicklas

**Forberedelse**:
 * Se spørgsmålet i dagsordenen

**Dagsorden**:
 * Demo af program
 * Vis lagdeling af kode
 * Spørgsmål om hvordan man håndterer fejl i persistenslaget
   * Da vi implementerede databasen så var vi nød til at ændre alle interfaces og hvor metoderne blev kaldt, fordi metoderne kunne smide SQLException. Hvis man på et tidspunkt beslutter sig for at bruge f.eks. MongoDB som har en anden type fejl, hvordan ville man så undgå at skulle omskrive den type fejl som kan smides? Se https://gyazo.com/c9d0cbfb3e0bc626fd060374a544b705.
 * Spørgsmål til rapport
   * I kravene til rapporten står der at man skal have inceptionsdokumentet med, er det nok hvis vi bare linker til det i Google Drive eller skal det kopieres ind?

**Fraværende**: Ingen

**Referat**:

Mangler at implementerer brugsmønster for at tilføje administrator konti

Gem aldrig adgangskoder som tekst, brug f.eks. MD5 hash

Fiks problem med at man kan tilføje personer

Vis de sidste 10 programmer som er godkendt ved "Se kreditering" siden

Få persistenslaget til at returnerer interfaces som så kan castes til en klasse fra domæne laget

Lav egen fejl som kastes af persistenslaget

Send mail i dag til Ahmad med rapporten som PDF, han vil kigge den igennem.

Til næste uge skal vi lave en test eksamen, webcam skal være klart og det sker igennem zoom.

# Uge 20

## Tirsdag - Vejledermøde

**Sted**: Discord

**Tidspunkt**: 14:15-15:00

**Ordstyrer**: Benjamin

**Referent**: Nicklas

**Forberedelse**:

**Dagsorden**:
 * Snakke om hvad der vil fungerer bedst, klassediagram eller pakkediagram?
 * Vi har forskellige pakker, "presentation", "persistence" og "domain". Der er f.eks. en klasse i præsentationslaget som har direkte adgang til persistenslaget. Er det forkert, eller ok brug af lagdeling? Vi har ikke rigtigt noget "business layer", så på den måde mener vi at det er den rigtige måde vi har gjort det på.

**Fraværende**: Ingen

**Referat**:

design klassediagram har ikke kontrollere, kun domaine objekter med alle metoder og attributter

pakkediagram er komponenter og viser kommunikation mellem dem (kan have kontrollere med)

der kan senere komme forretningslogik, så derfor er det vigtigt at have lagdeling

da projektet ikke har nogen tests lige nu, så hvis man skulle tilføje tests, så ville man fokusere på de mest vitale dele / komplekse dele af koden med og tilføje flere over tid

demo af program næste gang

# Uge 18

## Tirsdag - Vejledermøde

**Sted**: Discord

**Tidspunkt**: 14:15-15:00

**Ordstyrer**:Nicklas

**Referent**: Kasper

**Forberedelse**:

**Dagsorden**:
 * Feedback på rapport
 * Valg af database. PostgresSQL eller MongoDB?
 * Hvornår skal 2. iteration være færdig? Vi tror det er 15/5 i forhold til projekt planen.

**Fraværende**: Ingen

**Referat**:
Rapportfeedback::
Læsevejledning: Beskriv hvordan man bruger figure og bilag / billeder

Forkortelser inden vi introducere dem (igen)

Tage rapportkravene og skrive det ned punkt for punkt. Tage det meget bogstavligt.

Scrum: 
Dagligt scrum handler om at man "tager temparaturen" / høre om hbordan det går med de enkelte medlemmer
Man holder styr på tiden med burndown tracks - der hvor vi skriver tiden ned.
I starten af scrum skal vi beskrive hvordan vi har brugt det - om vi har brugt scrum buts, ceromonier, det daglige scrum.


Planlægning:
Skrive backlog, tidsregistrering og alt der har med planlægningen at gøre. Det skal vises.
Gerne billeder der viser det med tekst til.

Generelt korrekturlæsning: Mange stavefejl og sætningsopbygnigner der roder rundt.

Implementeringsdelen skal også skrives ind. Skriv om både første implementering hvor vi skriver til filer og anden del hvor det handler om databasen. Gerne klip et stykke kode ud og forklar det.

Tages noget direkte fra inceptionsdokumentet skal der refereres til det.

Databasevalg::
Vi skal bruge PostGresSQL database - pga sql koden der skal afleveres.
(MongoDB er nosql - derfor kan vi ikke bruge den)

Afslutningen af 2. iteration::
Deadline - Ingen krav om vi skal aflevere men man ser gerne det er færdigt i uge 20 så man har 2 uger til at skrive rapport.
Ingen mellemaflevering fra nu og til projektaflevering.

# Uge 17

## Tirsdag - Vejledermøde

**Sted**: Discord

**Tidspunkt**: 14:15-15:00

**Ordstyrer**: 

**Referent**: Nicklas

**Forberedelse**:

**Dagsorden**:
 * Aflevering af første iteration (format, krav, formalia mm.)
 * Vise hvad vi har lige nu (programmet) - Feedback 

**Fraværende**: Mathias

**Referat**:

ahmad har 1 time til at lave review af udkast til rapport,
skriv når vi afleverer hvad vi gerne vil have han skal kigge på

læg sekvensdiagrammer ned i bilag og skriv om kun de vigtigste sekvensdiagrammer

hvis ahmad skulle kigge på koden så ville han kigge på tredeling og om klasser deler ansvar

send mail til fisayo om hvor meget designet fylder / hvor meget fokus der er på det

ændre navn på Persistence til FilePersistenceHelper, navngiv den det det er

aflever midnat fredag, vedlæg kode og rapport og skriv til ahmad hvad kan skal kigge på når han laver review af rapport

# Uge 16

## Torsdag - Onlinemøde 

**Sted**: Discord

**Tidspunkt**: 10:00-15:00

**Ordstyrer**: 

**Referent**: Benjamin

**Forberedelse**:

**Dagsorden**:
 *  Færdiggørelse af 1. sprint

**Fraværende**: Mathias

**Referat**:
 * Gruppen fik færdiggjort 1. sprint. Dette medfører tilføjet access control og videreudvikling af designmodellen.

# Uge 16

## Torsdag - Onlinemøde 

**Sted**: Discord

**Tidspunkt**: 12:30-16:30

**Ordstyrer**: 

**Referent**: Benjamin

**Forberedelse**:

**Dagsorden**:
 *  Arbejde videre på CLI i 1. sprint.

**Fraværende**: Mathias

**Referat**:
 * Gruppen har tilføjet kommandoer til CLI-versionen af krediteringssystemet. Klassen ManagementSystem blev implementeret med metoder som tilføjelse af producer, programmer, personer, credits og eksport af credits. 

# Uge 16

## Tirsdag - Vejledermøde

**Sted**: Discord

**Tidspunkt**: 14:15-15:15

**Ordstyrer**: 

**Referent**: Kasper

**Forberedelse**:

**Dagsorden**:
 * Svar på spørgsmål omkring rapporten / projektafleveringen 
 * Brugen af SCRUM

**Fraværende**: Sebastian, Mathias

**Referat**:
 * Skrive tidsestimering ind i product backlog
 * Feature backlog er ikke nødvendig, skal slettes
 * Scrum: Der mangler at blive beskrevet præcist hvordan vi vil bruge det. Det gælder bl.a. hvordan vi bruger rollerne og hvordan rollerne er fordelt. TV2 er product owner, vi skal have valgt en scrum master.
 * Scrum: Kan beskrive virksomhedsmødernes indflydelse på projektforløbet.
 * Hvordan vi har abrejdet sammen på koden: Delt klasserne ud, Niklas har lavet persistenslaget (Under arbejde)
 * Alternativ måde at kode sammen på: Udstille et interface som andre kan bruge.
 * Interfacet funktion skal udskfites når databasen kommer indover
 * Der skal laves rene interfaces som bruger CRUD metoder for hver domæneklasse. 
 * En klasse der kan skrive OG læse fra/til filen, som de andre interfaces kan benytte sig af

- en release backlog for hver sprint
- en product backlog for hele projektet
- feature backlog behøves ikke
- product backlog må gerne indeholde tider ligesom for hver sprint
- skriv mere specifikt om hvordan vi vil bruge scrum, og om hvordan vi allerede har brugt det
- en persistens klasse til hvert domæne
- en klasse som alle persistensklasserne bruger som kan læse og skrive til en fil

# Uge 15

## Tirsdag - Onlinemøde - Arbejde på designmodeller

**Sted**: Discord

**Tidspunkt**: 10:00-12:00

**Ordstyrer**: 

**Referent**: Kasper

**Forberedelse**:

**Dagsorden**:
 * Der skal laves et designklassediagram

**Fraværende**: Mathias, Nicklas

**Referat**:
 * Der er blevet lavet et designklassediagram over systemet
 * SCRUM planen er blevet ændret - Mandag den 13. er rykket til onsdag den 15.
 * Arbejdstiden er skrevet ind i første sprint


# Uge 14

## Fredag - Onlinemøde - Arbejde på analysemodeller

**Sted**: Discord

**Tidspunkt**: 10:00-14:40

**Ordstyrer**: 

**Referent**: Kasper

**Forberedelse**:

**Dagsorden**:
 * Se på SCRUM planen om hvad der skal laves - Det er analysemodeller

**Fraværende**: Mathias (og Benjamin - sygdom - gik efter 1:30 time)

**Referat**:
 * Der er blevet lavet et dokument inde i SCRUM mappen - analysemodeller
 * Der er blevet lavet sekvensdiagrammer
 * Der er blevet lavet kandialiste ud fra en verb / noun analyse
 * Scrumplanen er blevet opdateret så det tid vi brugte i dag er skrevet ind


# Uge 14

## Onsdag - Onlinemøde omkring SCRUM og fremtidig arbejdsgang

**Sted**: Discord

**Tidspunkt**: 14:00-15:00

**Ordstyrer**: Nicklas

**Referent**: Kasper

**Forberedelse**:

**Dagsorden**:
 * Snakke om brugen af scrum og få lavet spreadsheetet færdigt så vi har en plan.
 * Man skal dokumentere i et dokument hver gang man har lavet noget på projektet.

**Fraværende**: Mathias

**Referat**:
 * Der er blevet informeret om brugen af SCRUM
 * Der er blevet lavet en plan over den første sprint, tidsmæssigt og hvad der skal arbejdes på. (Lagt ind i et et SCRUM spreadsheet)
 * Aftale omkring møder - Vi holder opdateringsmøder på de dage vi arbejder (Der er ikke noget fast tidspunkt, det skal aftales men der forventes at man kan holde møde imellem 8-16, inden for normal arbejdstider - Normalt kl 10:00)
 * Fredag mødes vi til det første opdateringsmøde kl 10:00 


# Uge 14

## Tirsdag - Vejledermøde

**Sted**: Discord

**Tidspunkt**: 14:15-17:00

**Ordstyrer**: 

**Referent**: Nicklas

**Forberedelse**:

**Dagsorden**:

* Snak om Mathias
* Karakter på inceptionsdokument

**Fraværende**: Mathias

**Referat**:

Mathias kommer ikke til at være særligt meget med og har problemer, men han kommer tilbage igen senere

Vi skal skrive ned hver gang hvad man hver især har lavet

Husk at bruge scrum og dokumenter hvad der bliver lavet til hvert scrum møde og iteration

Huske at skrive dagsorden for hvert møde ellers bliver der ikke noget møde

Lav product backlog (brugsmønstre i product backlog)

1. Starter et sprint ved at laver planlægningsmøde
2. Tager opgaver fra toppen af backlog (øverst er vigtigst)
3. Laver sprint på 2 uger hvor der er x antal timer tilgængeligt (vi er 5  og bruger vi minimum to dage om ugen, hver dag bruger vi minimum to timer, helst 4 timer om dagen, det giver 40 til 80 timer per sprint)
4. Finder ud af hvor lang tid det vil tage
5. Når sprint er færdigt laver man sprint review og retrospect (review af f.eks. arbejdet og retrospect om hvad der gik godt og hvad der gik mindre godt, evaluering, så man til næste sprint er bedre og mere effektive)

Skriv ned hvordan vi vil bruge scrum (kan bruges i rapporten), løbende dokumentation af scrum (dokumentation af review møder og retrospect møder), behøves ikke at dokumenterer daily scrum møde da vi har gruppelogbogen

Lav opgave 6 https://docs.google.com/document/d/19bw3iOMcfhskI6jL-qoqRvDD7o3ELXO9PvZeo6p3QcY/edit#

Del iterationerne ud i sprint (1-2 sprint hvis det passer)

Handlingsplan for iteration #1 og send på mail til Ahmad en dag i denne uge

Skriv på mail hvis vi ønsker flere møder

# Uge 13

## Torsdag - Projektarbejde

**Sted**: Discord

**Tidspunkt**: 12-14

**Ordstyrer**: 

**Referent**: Kasper

**Forberedelse**:

**Dagsorden**:

**Referat**:
Der er blevet lavet en detaljeret beskrivelse af alle kravene for Inceptionsfasen. De er blevet lagt i en seperat mappe hvor de er let tilgængelige.
Der er tilføjet et enkelt brugsmønster mere "B20". Prioriteringen er en "C".

# Uge 13

## Tirsdag - Vejledermøde

**Sted**: Discord

**Tidspunkt**: 14:15-15:00

**Ordstyrer**: Magnus

**Referent**: Benjamin

**Forberedelse**:

**Dagsorden**:

* Start på elaborationsfasen
* Gennemgå [opgaver](https://docs.google.com/document/d/19bw3iOMcfhskI6jL-qoqRvDD7o3ELXO9PvZeo6p3QcY/edit#heading=h.fi4wnda9cfc2)
  * Gennemgå [powerpoint](https://www.mountaingoatsoftware.com/agile/scrum/resources/a-reusable-scrum-presentation)

**Fraværende**: Sebastian & Mathias

**Referat**: 

Inceptionsdokument:
*	Karakter næste tirsdag
*	Lav sideskift, så det står pænt.

*	Indledning
*	Fortæl hvad en forkortelse står for, før den bruges. (F.eks. OL)
  *	Mangler baggrunden for projektet (krediteringssystem). Hvad er kreditering?
  *	Brug danske ord, når muligt.

* Forretningsanalyse
 *	Mangler begrundelse for valg af krav. Der kunne også refereres tilbage til den senere ved kravanalysen.

*	Faglig vidensgrundlag
 *	Forklaring af UP.
 *	Værktøjer som JavaFX, behøver ikke at stå her. Tekniske ting skal ikke med i dokumentet.

*	Overordnet kravspecifikation
 *	Lidt beskrivelse af hvad afsnittet skal handle om.
 *	Begrundelse af aktører.
 *	TV2 må gerne gemme e-mail, telefon, adresse osv. Producenterne står indhentning af samtykke. 
 *	Beskriv hvad domænemodellen er. ”Gruppen har ikke fået undervisning i…” undgå dette.
 *	Brugsmønsterliste: ekstra kolonne med de krav brugsmønsteret dækker over. 

*	Projektafgrænsning
 *	REST API skal forklares før det nævnes her. Skulle skrives i baggrund for projektet.

*	Kritiske risici
 *	Der skulle stå noget i forhold de identificerede krav. F.eks. mangel af information.

*	Prioritering
 *	Tilføje producenter bør også være et ”must have”. Log in bør også være et ”must have”.

*	Konklusion
 *	Mangler opsummering af resultater. 

Gennemgang af Scrum:
	Brugt af selvorganiserede teams.
*	Læs op på: Agile Manifesto; http://agilemanifesto.org/iso/dk/manifesto.html 

	Product backlog
 *	Alle de opgaver der skal laves i projektet

	Sprint backlog
 *	Opgaver i det gældende sprint
 *	I løbet af et sprint bliver der
   *	Designet,
   *	Testet og
   *	Kodet

	Roller
 *	Product owner: TV2
 *	Scrum Master: gruppen bør skriftes om denne rolle
   *	Teamleder: Sørger for arbejdsro, fjerner hindringer og sørger for at teamet fungerer
 *	Team
   *	Arbejder

	Burndown charts
 *	Bruges til at se hvordan sprintet går
 *	Der er en forventet kurve for tidsplanen og en aktuel, så man kan se hvor godt teamet følger med
	En opgave må max vare 16 timer, ellers skal den deles op.

**Til næste gang**:

Læs https://docs.google.com/document/d/19bw3iOMcfhskI6jL-qoqRvDD7o3ELXO9PvZeo6p3QcY/edit

Kig på powerpoint https://www.mountaingoatsoftware.com/agile/scrum/resources/a-reusable-scrum-presentation

Læs http://agilemanifesto.org/iso/dk/manifesto.html


# Uge 12

## Onsdag - Gruppearbejde (Online)

**Sted**: Discord

**Tidspunkt**: 13:00-14:30

**Referent**: Benjamin

**Fraværende**: Ingen

**Referat**:

Gruppen rettede inceptionsdokumentet ude fra de reviews de har modtaget fra de andre grupper. Inceptionsdokumentet er afleveret.

# Uge 12

## Tirsdag - Gruppearbejde (Online)

**Sted**: Discord

**Tidspunkt**: 14:00-15:30

**Referent**: Nicklas

**Dagsorden**:

Gennemgå reviews af inceptionsdokument.

**Fraværende**: Benjamin og Kasper

**Referat**:

Benjamin og Kasper skulle lave inceptionsdokument og havde fået en besked meget sent om at skrive den, så de lavede den mens vi andre gennemgik de reviews vi havde fået og skrev ned de ting vi skulle ændre.

# Uge 11

## Fredag - Gruppearbejde (Online)

**Sted**: Discord

**Tidspunkt**: 12:30-16:00

**Referent**: Kasper

**Forberedelse**:

**Dagsorden**:

Lave inceptionsdokumentet færdigt, med de rettelser fra mødet i tirsdags.

**Fraværende**: Ingen

**Referat**: 

Inceptionsdokumentet er så godt som færdigt. De afsnit som Ahmed mente der skulle mere kød på, har vi rettet og tilføjet så det lever op til hans forventninger.
Detkan afleveres når Sebastian har indsat sin underskrift. Derefter kan vi få feedback på tirsdag i næste uge. 


# Uge 11

## Tirsdag - Vejledermøde

**Sted**: Ø20-603c-2

**Tidspunkt**: 14:15-15:00 (mødt 10:00)

**Ordstyrer**: Nicklas / Kasper

**Referent**: Kasper

**Forberedelse**:

**Dagsorden**:

Gennemgå vores spørgsmål fra sidst.

Få et checkup om vi er up to date.

*Til vejleder:*

Skal have svar på vores spørgsmål fra sidste gruppemøde, angående gruppekontrakten, mødetider, hvad gør man hvis man vil splitte en gruppe op mm. Vejleder skal også kunne svare på om aktøre/brugsmønstre skal skrives ind i listerne hvis ikke de arbejdet med i projektet.

**Fraværende**: Mathias

**Referat**: 

- Fået svar på aktørene og brugsmønstrene. Alle skal være med i inceptionsfase dokumentet selvom det er ude for vores scope.

- Man kan sende en ansøgning om at splitte gruppen op, efter processen mellem vejleder og Lone når de har haft fat i personen.

- Projektet arebjdet er en obligatorisk aktivitet (eller skal ses på det som det) 

- Mange af svarene på vores spørgsmål kan findes på QandA på BB

- Der skal laves en længere beskrivelse af hver af de detaljerede brugsmønstre

- Mål og formål skal specifiseres

- Der er blevet snakket om forståelsen for checklisten for inceptionsdokumentet. Hvorfor har vi valgt de essentielle brugsmønstre? Argumenter for dette.

- Teksten til vores udvælgelser mm. skal udpensles mere. Det skal være mere tydeligt hvad vi har gjort og hvorfor.

- Supplerende krav:
Vi skal være nøjagtige om at tilføje de rigtige krav her, som TV2 har sat. F.eks. at systemet skal kunne tilgås døgnet rundt. Måske også benytte FURPS+?

# Uge 10

## Fredag - Gruppearbejde

**Sted**: Software studiezone

**Tidspunkt**: 8:00-12:00

**Referent**: Benjamin

**Fraværende**: Magnus 

**Referat**: 

Der blev arbejdet videre på inceptionsdokumentet. Vi følger tidsplanen. Kravspecifikationen er blevet opdateret efter interviewet med TV2. Vi er startet på et Gantt-diagram. Vi har fået lavet en prioteringsliste over de opdaterede krav, så vi ved hvad vores MVP skal indeholde og senere det færdige program.


# Uge 10

## Tirsdag - Virksomhedsmøde

**Sted**: U46

**Tidspunkt**: 14:15-16:00

**Referent**: Nicklas

**Forberedelse**:

* Ingen forberedelse ud over de spørgsmål vi har lavet til mødet som blev sendt til Ahmad.

**Tilstede**: Alle

**Referat**: Alle vores spørgsmål er blevet besvaret, og de andre grupper havde også gode spørgsmål. I gruppen har vi skrevet noter til mødet og de noter vil blive brugt på at forbedre vores brugsmønstre og på prioritering af krav.

Morten fra TV2 kom ind på succeskriterierne for systemet, og hvad der var minimum for systemet som han kaldte MVP (minimum viable product), det vil blive brugt til inceptionsdokumentet hvor vi vil prioriterer det som er minimum for at systemet kan bruges. Han kom også ind på scrum som de også brugere i TV2, hvor at minimum kravene kan deles op i iterationer, hvor man på en effektiv måde kan komme frem til et produkt som fungere.

# Uge 9

## Tirsdag - Gruppearbejde

**Sted**: Software studiezone

**Tidspunkt**: 10:00-12:30

**Referent**: Benjamin

**Fraværende**: ingen

**Referat**:
 
Forretningsanalyse til aflevering søndag d. 1 marts er blevet arbejdet på. Den er snart færdig. mangler gennemlæsning og rettelser. 

# Uge 9

## Fredag - Gruppearbejde

**Sted**: Software studiezone

**Tidspunkt**: 10:00-12:15

**Referent**: Kasper

**Fraværende**: Sebastian (Sygdom), Magnus

**Referat**:
 
Forretningsanalysen er blevet finpudset og gjort klar til aflevering. Der er blevet lavet nogle rettelser og tilføjet lidt ekstra som vi har lært fra undervisningen idag.

Til sidst har vi afleveret opgaven.

# Uge 9

## Tirsdag - Vejledermøde

**Sted**: Ø20-603c-2

**Tidspunkt**: 14:15-15:00

**Ordstyrer**: Kasper

**Referent**: Benjamin

**Dagsorden**:

* Snakke om hvad vi har lavet siden sidst
  * Møde med TV2 i OL
  * Spørgsmål til virksomhedsmøde
  * Problemtræ
  * Inceptionsdokument

**Fraværende**: Magnus

**Referat**:
 
Der blev snakket om:
Virksomhedsmøde d. 21. 
Spørgsmål til d. 3. marts
-	Spørgsmål skal afleveres torsdag formiddag d. 27. i prioriteret rækkefølge. 

o	Herunder findes de 3 vigtigste spørgsmål, som stilles til mødet

o	Og en repræsentant

o	Hjælper os med at få udarbejdet vores inceptionsdokument

-	Ved første møde stilles der overordnede spørgsmål, hvor der stilles specifikke spørgsmål ude fra vores egne krav.

Problemtræ
-	"Den er fin nok" 

Inceptionsdokument
-	Aktørliste og brugsmønsterliste

o	Skal udarbejdes ude fra projektforslaget og ikke hele TV2’s case (TBC)

Gruppekontrakt:

-	Fremmøde til undervisningen:

o	Det er essentielt at møde til tiden og møde op til undervisningen. 

o	Hvis man ikke kan møde op til møder eller undervisning skal man selv komme up to date

-	Opretning af fælles kalender til møder og arbejde osv.

o	Før der bliver tilføjet til kalenderen, skal det godkendes af gruppen 


**Læs**:

* [Inceptionsdokumentet](https://docs.google.com/document/d/1A7H1VMMJSNTTaluXa2OFavxlZd0U4-aKeSejxp0_9XI/edit?usp=sharing)
* [Spørgsmål til virksomhedsmøde](https://docs.google.com/document/d/1uUtQfmbveT1tVkEv3xJpK1vwMl5MOhzrkHtZ6Q0fgGU/edit?usp=sharing)

# Uge 8

## Fredag - Arbejdsmøde

**Sted**: Ø27-507-2a

**Tidspunkt**: mødt 12:30-15:00 

**Referent**: Kasper

**Fraværende**: Benjamin

**Fraværende fra interviewet**: Benjamin, Sebastian, Magnus, Mathias

**Forberedelse**: Interview med Morten fra TV2

**Referat**:
Rettet noter igennem fra interviewet, så det står mere struktureret.
Der er blevet arbejdet med det, så vi kan bruge pointerne i vores forretningsanalyse senere

# Uge 8

## Tirsdag - Vejledermøde

**Sted**: Ø20-603c-2

**Tidspunkt**: mødt 10:00-15:00 (vejledermøde 14:15-15:00)

**Ordstyrer**: Nicklas

**Referent**: Sebastian

**Forberedelse**:

* Sende udkast til problemformulering til vejleder

**Dagsorden**:

* Gennemgå hvad vi har lavet siden sidst
* Snakke om gruppekontrakt og vejlederkontrakt og om der eventuelt skal være nogle ændringer
* Snakke om inceptionsdokument
  * Vores forslag til problemformulering
  * Projektafgrænsning
  * Krav

**Referat**:
 Gennemgang af ønskede programspecifikation og forståelse af hvordan vi vil løse opgaven. Samt opbygning af diagrammer til at kunne påbegynde kravspecifikationer. Samtale omkring projektforslag, mangler og tidsplans opbygning. Dertil kommer samtale vedrørende problemformulering og at det er vigtigt vi sætter egne ord på og opstiller problemstilling med det samlede problem opstillet i casen og bruger et problem ud fra dette og en løsning. Gennemgang af inceptionfasen.

# Uge 7

## Torsdag - Projektarbejde

**Sted**: Ø28-508b-2

**Tidspunkt**: 10:00-14:00

**Referant**: Kasper

**Forberedelse**:

* Læs casen igennem og find ud af eventuelle emner som vi skal arbejde med.

**Referat**:

* Lavet tabel over belbin teamroller og fundet team roller
* Lavet projektforslage:
  * Vi laver et management system. Vi skal lave et system hvor man kan læse, tilføje, redigere, og slette producenter for programmer, deres programmer, og hvem der er involveret i programmerne.
  * Eksporter data (f.eks. XML, CSV eller JSON formateret)
  * Access control (system administrator, producenter skal kunne ændre i egne programmer)
* Forslag til problemformulering:
  * Hvordan kan vi et krediteringssystem med hjælp af en CRUD som skal erstatte kredits som er vist efter programmerne, og samtidigt vise alle kredits?
  * Hvordan kan TV2 sørge for at alle credit kan blivet set uden for visningtiden og derved spare 30 sekunder af sendetiden, og derved sørge for at alles arbejde kan blive repræsenteret og i sidste ende spare TV2 penge?
  * Hvordan kan TV2 øge deres reklameindtægt ved udvikling af et nyt krediteringssystem, der reducerer mængden af tid brugt på kreditering med 30 sekunder teknisk set?
  * Hvilke ændringer til TV2’s nuværende krediteringssystem, gør det muligt at repræsentere alle medvirkende i en specifik udsendelse samt give producenten adgang til at ændre i krediteringen?

## Tirsdag - Vejledermøde

**Sted**: Ø20-603c-2

**Tidspunkt**: 14:15-15:00

**Ordstyrer**: Kasper

**Referant**: Nicklas

**Forberedelse**:

* Opgave 1 og 2 i Takeoff: Gruppekontrakt, vejlederkontrakt og projektforslag (se under assignments) 
(det er nødvendigt, at I mødes inden mødet for at lave opgave 2)
* Læs igen projekthåndbog, projektbeskrivelse og projektrammeplan, så I har det present på mødet (se under course information)

**Dagsorden**:

* Gensidig præsentation af vejleder og gruppe
* Drøftelse af projektet og projektforløbet
* Fremlæg
  * Projektetablering og udarbejdelse af projektforslag, herunder samarbejdsaftale og vejlederaftale
  * Belbin gruppeprofil
* Gruppelogbog
  * Hvordan bruger gruppen Github?
  * Hvordan bruger gruppen Github til skrivning af gruppelogbog, herunder referater
* Vejledningsmøder
  * Hvordnår er fristen for at I udsender mødeindkaldelse med dagsorden til vejleder? Gør IO det med link til Github? Er der faste punkter på dagsordenen? Hvem skal være ordstyrer? referent? Hvornår skal referatet være færdigt?
* Næste møde
  * Forberedelse
  * Punkter der er kendt allerede

**Tilstede**: Alle

**Referat**: Vi har snakket med vejlederen om projektet, gruppekontrakt, vejlederkontrakt, og forventningerne. Gruppekontrakt, vejlederkontrakt og projektforslag skal færdiggøres og sendes til vejlederen i denne uge så den kan godkendes.




 















