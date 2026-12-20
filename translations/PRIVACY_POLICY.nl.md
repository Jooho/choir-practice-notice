# Privacybeleid

Versie 11 — geldig vanaf 15 december 2026

> Dit document is door de ontwikkelaar geschreven met behulp van openlijk gelicentieerde beleidsteksten. Het is niet door een jurist gecontroleerd.

> Dit document is een vertaling van het Engelse privacybeleid. Het is bedoeld om je te helpen. Als deze vertaling afwijkt van de Engelse tekst, geldt de Engelse tekst.

## 1. Korte versie

ChoirNote heeft geen accounts en verzamelt geen persoonlijk profiel. Je partituren blijven op je apparaat. Een foto, of een pagina van een pdf, verlaat je apparaat alleen om te worden gelezen of gecontroleerd door de herkenningsserver, die hem verwijdert zodra hij heeft geantwoord. Om te controleren of er twee liederen door elkaar op één foto staan, wordt de foto direct nadat je hem hebt toegevoegd naar de server gestuurd. Foto's worden niet bewaard. De herkenningsserver wordt beheerd door de ontwikkelaar. De app toont advertenties die door Google worden geleverd, en Google verzamelt daarvoor enige informatie van je apparaat (artikel 7). Als de app tegen een fout aanloopt, wordt via Google een kort foutrapport naar de ontwikkelaar gestuurd, zonder je partituren of foto's (artikel 5). De ontwikkelaar voert zelf geen analyses uit en verkoopt je gegevens niet.

## 2. Wie verantwoordelijk is

ChoirNote wordt gemaakt en beheerd door één persoon, een individuele ontwikkelaar, niet door een bedrijf. De ontwikkelaar is verantwoordelijk voor de gegevens die hier worden beschreven.

Contact: jay.lee.public@gmail.com

## 3. Wat er op je apparaat wordt opgeslagen

- De liederen die van je foto's zijn gemaakt, en je correcties.
- De originele foto's, zodat je ze kunt vergelijken tijdens het corrigeren.
- Liederen uit de bibliotheek die je naar je eigen partituren hebt gekopieerd, en je wijzigingen daarin.
- Een getal dat de app willekeurig heeft gemaakt en waarmee de server je foto's telt (zie paragraaf 5).
- Je instellingen (taal, kleuren, geluid, verzamelingen, trillen bij aanraken, vergrendeling van schermdraaiing).
- Je keuzes per lied, zoals het tempo.
- Geluids- en videobestanden die je zelf opslaat, in de map Download van je apparaat.
- Het feit, de datum en de versie van je instemming met de voorwaarden.

Deze gegevens blijven in de privéopslag van de app, behalve de bestanden die je in de map Download opslaat. De ontwikkelaar kan er niets van zien. De app kopieert ze niet naar de ontwikkelaar of naar een clouddienst.

Back-upbestanden worden alleen gemaakt als je erom vraagt en gaan alleen naar de plek waar je ze naartoe stuurt. Een back-upbestand bevat je liederen en foto's.

## 4. Wat er naar de herkenningsserver wordt gestuurd, en waarom

Als je een partituur toevoegt, wordt elke foto, of elke pagina van een pdf die in een afbeelding is omgezet, via een versleutelde verbinding naar de herkenningsserver gestuurd. Het doel is om er noten en tekst voor je van te maken, en om te controleren of er een tweede lied op een foto staat (zie hieronder). Grote afbeeldingen worden eerst verkleind. Een afbeelding die al klein is, wordt verstuurd zoals ze is. Daardoor gaan gegevens die je telefoon of camera in het bestand heeft opgeslagen mee, zoals de datum, het apparaatmodel of, als je camera die vastlegt, de plaats; de server leest en bewaart die niet.

Om te controleren of er twee liederen door elkaar op één foto staan, wordt elke foto direct nadat je hem hebt toegevoegd (een paar seconden later) naar de server gestuurd, voordat je vraagt om hem te lezen, en ook als je dat daarna niet doet. De server zoekt alleen waar op de pagina de koppen van liederen staan, zoals een liednummer en een titel, antwoordt en verwijdert de foto meteen. Foto's worden niet bewaard.

Bij een pdf wordt ook de tekst die op de pagina's is gedrukt verstuurd, zoals de titel, de liedtekst en de namen van de componist en de tekstschrijver, omdat die de server helpt de tekst juist te lezen.

Behalve dit en de eigen toegangscode van de app wordt er niets verstuurd: geen naam, geen account en geen contactgegevens. De server:

- bewaart de foto alleen zolang hij wordt gelezen of gecontroleerd en verwijdert hem daarna,
- stuurt de herkende noten en liedteksten terug naar de app,
- bewaart geen kopie van de foto of van het resultaat,
- gebruikt je foto's niet om AI-systemen te trainen.

Foto's worden alleen door software gelezen; niemand bekijkt ze.

Een foto van bladmuziek bevat normaal gesproken geen persoonlijke informatie. Stuur alsjeblieft geen foto's waarop mensen te zien zijn, of pagina's met persoonlijke handgeschreven aantekeningen die je apparaat niet zouden mogen verlaten.

De bibliotheek zit in de app zelf. Het openen, afspelen, kopiëren of bewerken van liederen uit de bibliotheek stuurt niets naar de server.

Bij het openen leest de app ook een korte openbare mededeling van GitHub, een dienst voor het hosten van bestanden. De mededeling noemt liederen die uit de bibliotheek zijn gehaald en de oudste versie van de app die nog mag worden gebruikt. Om de mededeling te lezen wordt niets over jou of je liederen verstuurd; zoals bij elke download ziet GitHub het IP-adres van het verzoek.

## 5. Technische gegevens van verzoeken

Zoals bij elke internetdienst zien de server en het netwerk ervoor de technische gegevens van elk verzoek, zoals het tijdstip en het IP-adres. De server schrijft die niet op. Hij onthoudt alleen, gedurende ongeveer een uur en in zijn werkgeheugen, hoeveel foto's er van een adres zijn gekomen, zodat niemand hem kan overbelasten. De aantekeningen die hij maakt om fouten op te sporen, bevatten geen adres en geen enkel deel van je foto. Bij elke foto stuurt de app ook een getal mee dat ze willekeurig op je apparaat heeft gemaakt. Het getal zegt niets over jou of je apparaat. De server gebruikt het alleen om de foto's van elk apparaat apart te tellen, zodat mensen die één internetverbinding delen elkaars deel niet opgebruiken, en vergeet ook dit getal na ongeveer een uur.

De verbinding bereikt de server via Cloudflare, een netwerkbedrijf dat de server beschermt tegen aanvallen en overbelasting. De versleutelde verbinding vanaf je apparaat eindigt bij Cloudflare, dat elk verzoek, inclusief de foto, doorgeeft aan de server. De systemen van Cloudflare verwerken de foto dus terwijl die onderweg is en zien de technische gegevens van het verzoek. Cloudflare doet dit volgens zijn eigen privacybeleid: https://www.cloudflare.com/privacypolicy/

Dit wordt alleen gebruikt om de dienst draaiende te houden en misbruik te voorkomen. Het wordt niet gebruikt om je te identificeren, niet gecombineerd met andere gegevens en niet verkocht. De internetbedrijven die de verbinding verzorgen, kunnen volgens hun eigen regels hun eigen gegevens bijhouden.

### Foutrapporten

Als er in de app iets misgaat, stuurt de app via Firebase Crashlytics, een dienst van Google, een kort foutrapport naar de ontwikkelaar, zodat de fout kan worden gevonden en verholpen. Een rapport vermeldt wat er misging en waar in de eigen code van de app, de versie van de app en het scherm dat open was. Het vermeldt ook een aantal dingen over het apparaat: het model, de systeemversie, de taal, het vrije geheugen en de vrije opslagruimte, en hoe het apparaat gedraaid was. Crashlytics geeft elke installatie van de app een willekeurig nummer, zodat rapporten van dezelfde telefoon samen kunnen worden geteld; het is niet je naam en niet je advertentie-ID.

Een rapport bevat nooit je partituren, foto's, liedtitels, liedteksten, bestandsnamen of de antwoorden van de server. Tekst die in een foutmelding wordt aangehaald, wordt eruit gehaald voordat het rapport wordt verstuurd.

Rapporten worden pas verstuurd nadat je met deze voorwaarden hebt ingestemd. Je kunt ze op elk moment uitzetten in de instellingen van de app, onder Foutrapporten; rapporten die nog niet zijn verstuurd, worden dan verwijderd. Google bewaart de rapporten 90 dagen en behandelt ze volgens zijn eigen privacybeleid: https://policies.google.com/privacy  Hoe Firebase met gegevens omgaat: https://firebase.google.com/support/privacy

## 6. E-mail die je stuurt

Als je de ontwikkelaar schrijft, bijvoorbeeld met een vraag of een auteursrechtmelding, ontvangt de ontwikkelaar je e-mailadres en wat je ook schrijft. Dit wordt alleen gebruikt om je te antwoorden en je verzoek af te handelen. Auteursrechtmeldingen worden bewaard zolang ze nodig kunnen zijn om te laten zien wat er is gemeld en wat er is gedaan. Andere berichten worden verwijderd als ze niet meer nodig zijn. Je kunt vragen om je berichten te verwijderen.

De inhoud van een auteursrechtmelding kan worden doorgegeven aan de bron van het materiaal, zoals het Auteursrechtbeleid uitlegt. Je contactgegevens worden alleen doorgegeven als je daarmee instemt.

## 7. Advertenties

De app toont advertenties die worden geleverd door Google AdMob, een dienst van Google. Een advertentie over het hele scherm kan verschijnen wanneer je de app opent en af en toe wanneer je terugkomt bij je lijst met partituren, niet terwijl de app een partituur leest en niet op het scherm waar je een partituur leest en afspeelt. Als je meer gratis pagina's wilt, kun je ervoor kiezen één advertentie tot het einde te bekijken; daarvoor leest de app gratis meer pagina's voor je en verschijnen sommige advertenties enkele uren niet. De app telt alleen op je eigen apparaat hoeveel pagina's hij vandaag voor je heeft gelezen, hoeveel hij er gratis zal lezen en wanneer er voor het laatst een advertentie is getoond; deze tellingen worden nergens naartoe gestuurd. Je partituren, foto's en liedtitels worden nooit aan Google gegeven.

Om advertenties te tonen en te tellen, en om fraude te voorkomen, kan de software van Google in de app het volgende verzamelen:

- de advertentie-ID van je apparaat,
- je IP-adres, waaruit een globale locatie (land of stad) kan worden afgeleid,
- informatie over je apparaat, zoals model, systeemversie, taal en schermgrootte,
- welke advertenties zijn getoond en of je erop hebt getikt,
- technische informatie over hoe de advertentiesoftware werkt, inclusief crashes.

Google ontvangt dit rechtstreeks; de ontwikkelaar ziet het niet en ontvangt alleen totalen, zoals hoeveel advertenties er zijn getoond en wat ze hebben opgeleverd. Google gebruikt het volgens zijn eigen privacybeleid: https://policies.google.com/privacy  Hoe Google informatie gebruikt van apps die zijn advertenties tonen: https://policies.google.com/technologies/partner-sites

Je keuzes:

- Waar de wet dat vereist, vraagt de app om je keuze voordat er advertenties worden getoond, en je kunt die later wijzigen in de instellingen van de app.
- In de instellingen van je apparaat (Google, dan Advertenties) kun je je advertentie-ID opnieuw instellen of verwijderen. Zonder die ID zijn advertenties niet gebaseerd op je interesses.
- Afhankelijk van je keuze en je regio kunnen advertenties gebaseerd zijn op je interesses of alleen op algemene zaken, zoals de app die je gebruikt en je globale locatie.

Sommige wetten noemen het doorgeven van gegevens aan een advertentiedienst "verkopen" of "delen". De ontwikkelaar ontvangt geen geld voor je gegevens als zodanig, alleen voor getoonde advertenties. Als jouw wet je het recht geeft om zulk delen te weigeren, gebruik dan de keuzes hierboven of schrijf de ontwikkelaar.

## 8. Wie er verder bij betrokken is

- **Hosting en netwerk.** De herkenningsserver draait op de eigen computer van de ontwikkelaar, niet bij een hostingbedrijf. De internetbedrijven die hem verbinden, waaronder Cloudflare, vervoeren de verzoeken en zien de technische gegevens die in artikel 5 zijn beschreven.
- **E-mail.** Het contactadres is een Gmail-adres, dus berichten die je stuurt, worden door Google als e-mailaanbieder verwerkt.
- **App store.** De store waaruit je de app hebt geïnstalleerd, houdt volgens zijn eigen privacybeleid zijn eigen gegevens bij over installaties en updates. De ontwikkelaar kan totalen uit de store zien, zoals het aantal installaties en crashrapporten, maar niet wie je bent.
- **Overheidsinstanties.** Informatie wordt alleen aan instanties gegeven als de wet dat vereist. De ontwikkelaar heeft heel weinig dat zou kunnen worden gegeven.

- **Advertenties.** Google, zoals beschreven in artikel 7.
- **Foutrapporten.** Google, via Firebase Crashlytics, zoals beschreven in artikel 5.
- **De mededeling.** GitHub, dat de korte openbare mededeling host die in artikel 4 is beschreven.

Verder verkoopt, verhuurt of deelt de ontwikkelaar geen gegevens met wie dan ook.

## 9. Waar de server staat

De herkenningsserver kan in een ander land staan dan het jouwe. Je kunt de ontwikkelaar vragen waar hij op dit moment staat.

ChoirNote wordt over de hele wereld gebruikt. Als je een partituur toevoegt, gaat je foto naar de server om te worden gecontroleerd en gelezen en wordt hij daar elke keer direct daarna verwijderd. Het land waar de server staat, kan andere regels voor gegevensbescherming hebben dan het jouwe. Omdat de foto niet wordt bewaard en er geen persoonlijk profiel wordt gemaakt, vindt de ontwikkelaar het risico klein. Als je niet wilt dat een foto je land verlaat, voeg dan geen partituren toe via een foto; de bibliotheek en liederen die al op je apparaat staan, werken zonder de server.

## 10. Wat er niet wordt verzameld

De app vraagt niet om je naam, e-mailadres, contacten of locatie. De ontwikkelaar voert zelf geen analyses uit. De enige software van buiten die informatie verzamelt, zijn de advertentiesoftware die in artikel 7 is beschreven en de foutrapporten die in artikel 5 zijn beschreven.

## 11. Toestemmingen en functies van het apparaat

- **Camera en foto's:** de app gebruikt de eigen camera of fotokiezer van je apparaat. Ze ontvangt alleen de afbeeldingen van een partituur die je kiest.
- **Netwerk:** om de herkenningsserver te bereiken, de mededeling te lezen en advertenties te laden.
- **Advertentie-ID:** gebruikt door de advertentiesoftware, zoals artikel 7 uitlegt.
- **Trillen:** voor het korte trillen bij aanraken. Je kunt het uitzetten in de instellingen. Er worden geen gegevens verzameld.
- **Op de achtergrond doorwerken:** zodat het lezen van je foto's niet wordt afgebroken als je het scherm verlaat. Er worden geen gegevens verzameld.
- **Vergrendeling van schermdraaiing:** voorkomt dat het scherm draait terwijl je oefent. Er worden geen gegevens verzameld.

## 12. Bestanden die je deelt

Liedbestanden, geluidsbestanden, video's en back-upbestanden verlaten de app alleen als je ze exporteert of deelt, via de deelfunctie van je apparaat, naar de bestemming die je kiest. Wat daar met ze gebeurt, wordt bepaald door die dienst en door de persoon die ze ontvangt. Een liedbestand dat je deelt, bevat alleen de noten en de tekst; je foto's worden er niet in opgenomen. Een back-upbestand bevat je liederen en je foto's.

## 13. Hoe lang gegevens worden bewaard

- **Op je apparaat:** totdat je het lied verwijdert, de gegevens van de app wist of de app verwijdert. Bestanden in de map Download en back-upbestanden blijven bestaan totdat je ze zelf verwijdert.
- **Foto's op de server:** alleen zolang ze worden gelezen of gecontroleerd.
- **Technische gegevens van een verzoek:** ongeveer een uur, alleen in het werkgeheugen; zie artikel 5.
- **E-mail:** zie artikel 6.
- **Foutrapporten:** 90 dagen bewaard door Google; zie artikel 5.
- **Advertentie-informatie:** bewaard door Google volgens zijn eigen regels; zie artikel 7.

## 14. Beveiliging

- Foto's gaan via een versleutelde verbinding naar Cloudflare, dat ze doorgeeft aan de server (artikel 5).
- De server bewaart geen foto's of resultaten, dus er is geen verzameling partituren van gebruikers die zou kunnen uitlekken.
- Gegevens op je apparaat staan in de privéopslag van de app en worden beschermd door je apparaat. Gebruik een schermvergrendeling om ze te beschermen.
- Back-upbestanden en geëxporteerde bestanden worden niet door de app versleuteld. Bewaar ze op een veilige plek.

Geen enkel systeem is volkomen veilig. Als de ontwikkelaar hoort van een probleem dat gevolgen heeft voor de gegevens van gebruikers, zal de ontwikkelaar het oplossen en gebruikers op een passende manier informeren, bijvoorbeeld in de app of op de pagina met de broncode.

## 15. Je keuzes en je rechten

De meeste van je gegevens heb je zelf in handen:

- **Bekijken en wijzigen:** je liederen, foto's en instellingen staan in de app, waar je ze kunt bekijken en bewerken.
- **Meenemen:** maak een back-upbestand of deel een liedbestand.
- **Verwijderen:** verwijder een lied in de app, of verwijder de app om alles te wissen wat erin is opgeslagen.

Voor het weinige dat de ontwikkelaar mogelijk heeft (e-mails die je hebt gestuurd, en foutrapporten), kun je de ontwikkelaar om het volgende vragen. Voor informatie die Google voor advertenties bewaart, gebruik je de keuzes in artikel 7 of de eigen hulpmiddelen van Google.

- welke gegevens er over je worden bewaard,
- een kopie daarvan,
- om ze te corrigeren,
- om ze te verwijderen,
- om het gebruik ervan te stoppen of te beperken.

Schrijf naar jay.lee.public@gmail.com. De ontwikkelaar antwoordt zo snel mogelijk, meestal binnen een paar dagen en in elk geval binnen een maand. De server houdt geen gegevens over verzoeken bij, dus er is normaal gesproken niets over je gebruik van de app dat de ontwikkelaar zou kunnen opzoeken.

Het gebruik van deze rechten kost niets, en je wordt niet anders behandeld omdat je ze gebruikt. Afhankelijk van waar je woont, heb je mogelijk ook het recht om een klacht in te dienen bij je plaatselijke toezichthouder voor gegevensbescherming.

## 16. Kinderen

De app is gemaakt voor volwassenen en is niet gericht op kinderen. Advertenties zijn beperkt tot inhoud die geschikt is voor een algemeen publiek. De ontwikkelaar vraagt niemand om persoonsgegevens. Kinderen moeten de app gebruiken met toestemming van een ouder of voogd, zoals de Gebruiksvoorwaarden zeggen. Als je denkt dat een kind per e-mail persoonlijke informatie naar de ontwikkelaar heeft gestuurd, schrijf dan de ontwikkelaar en die informatie wordt verwijderd.

## 17. Wijzigingen

Dit beleid kan worden bijgewerkt. Het versienummer en de datum bovenaan laten zien welke versie geldt. Als er analyses, accounts, online back-ups, een server die gegevens bewaart of een andere advertentiedienst worden toegevoegd, wordt dit beleid bijgewerkt voordat die versies worden uitgebracht, en vraagt de app opnieuw om instemming als de wijziging belangrijk is.

## 18. Contact

Vragen, verzoeken en klachten over privacy: jay.lee.public@gmail.com

Gedeeltelijk overgenomen uit de opensourcebeleidsteksten van Basecamp (https://github.com/basecamp/policies) / CC BY 4.0
