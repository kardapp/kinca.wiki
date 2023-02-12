# Anteckningar delprojektmöte 5 - 2023-02-02
Deltagare: Katarina, Henrik, Joakim, Robert, Martin, Erik, Eva-Lena 
## Projektscope - övergripande


* Del 2: Utveckla arketyper och templates samt granskningsformulär
  * Scope informatik tas fram på separat möte
* Del 2: Hur ska INCA använda data på sin sida – informationsbehov
* Ta fram en lista som K kan se över – för att se vad som kan hanteras. Finns idag en bild av detta hos INCA.
* Del 3: Lagra och hämta ut data i regional CDR hos Region Stockholm
  * Även hämta ut data från cytodos
* Del 2: Uttag av patientgrupper/kohorter & variabellista/informationsbehov - efter vad som efterfrågas.
  * Kohortvillkor för denna studie?
* Del 2: Behandlingsindikation/diagnos/kur – hjälpdata från TakeCare behöver definieras och skickas med till kvalitetsregister för att underlätta tolkning av data
* Del 5: Integration mellan Region Stockholm och INCA med uppsatt felhantering
* Validering av data (regelbaserad+manuell)
  * Formulär m.m. för att kvalitetssäkra (personal kan validera innan de skickar över data till INCA). 
  * Del 5: Ska data skickas direkt eller regelbundet?
  * Ta fram arbetssätt för kvalitetssäkring av modeller och projektarbete i openEHR. 
* Piloten ska produktionssättas – Förvaltningsläggning. 
  * SLA tillgänglighetsgrad, kommunikation- och eskaleringsvägar behöver sättas upp/etableras
  * Generellt/del 3: Juridik, compliance, PDL, … kan ta tid. Täcks detta av befintliga avtal. 
  * Resurser/budget måste säkerställas för detta – ingen plan lagd till årets slut
* Del 4: Tillgängliggöra data i RCL, diagnosregister och i IPÖ

## Scope - delprojekt 5
* Arkitekturbild från K och INCA – ta fram en så snart som möjligt som sedan kan detaljeras vid behov
  * Rita upp informationsflödet
* Ta fram testdata
  * Demotemplate (+ ev. Formulär i Better) – Robert, Martin och Joakim 
  * Lägga template i GitHub
  * K + INCA producerar testinstans av data
  * Test-API sätts upp hos INCA – Joakim, Robert, Martin
* Triggning av överföring av ny och uppdaterad/rättad data till gamla eller nya versioner av template baserat på externt ID från K – till INCA (uppdatering till Ks CDR sker i delprojekt 3)
  * När/hur? Tvåstegsraket: 1)under utveckling och 2) i skarp drift. En patient i taget. 
  * Personnummer måste skickas med då INCA har eget openEHR-ID
* Validering – stora delar hör till delprojekt 3
  * Första validering + rättning sker lokalt hos K (del 3)
  * Validering INCA?
  * Bygga ut funktionaliteten gradvis
* Felhantering/rättning
  * Fel efter sändning (korrigering) INCA måste hanteras i delprojekt 5
  * K pollar fel som upptäcks hos INCA från INCA (enklare ur brandväggsperspektiv)
  * Hur rättar man fel som upptäcks senare? T.ex. Kan man vilja radera data (en patient för * mycket har skickats). 
* Certifikat för TLS / SLL – SITHS
  * Beställa SITHS-funktions cert (både prod och test cert funkar) – Katarina
  * Rutin för hantering av uppdatering av cert (när de löper ut)
  * Autentisering
* Ta emot data och hantera hos INCA
* Arbetssätt:
  * GitHub – Henrik (skicka GitHub ID till Henrik för access till https://github.com/kardapp/kinca)
  * Arbetssätt/ledtider för arbetet i projektet – hur kommunicerar vi?

## Övrigt: 
Katarina tar ett internt möte innan projektmötet för att speca ner vilka punkter K behöver hantera internt

Nästa möte den 22 feb kl 14-15.30

