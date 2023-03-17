Anteckningar projektmöte del 5
Datum: 2023-03-17
Deltagare:
K - Henrik, Katarina, Erik
INCA: Robert, Martin, Joakim, Eva-Lena

Vi beslutar att vi skapar ett Teams då även andra delprojekt haft detta önskemål. Här kan vi lagra känslig data samt office-dokument osv. Inbjudan kommer!

Beslut:
-Data pushas från K till INCA
-Över intenet
-Compositions skickas en och en - vilket innebär det kan bli flera för samma patient (senare kan vi ta ställning till om detta behöver justeras, men detta kan vara enklast avseende felhanering om t.ex. en sändning blir avbruten)
-K hämtar compositions från sin CDR mha AQL-anrop
-------------------
-Frekvens sändning blir sannolikt dagligen, iaf om behov finns att informationsförsörja IPÖ. Dock ej schemalagt då det kunde skapa problem (?)
-Troligen några tusen anrop per dag

ToDo:
-Swagger för API:er fårn INCA och dokumentation för kuvertering delas av INCA via Teams.
-Katarina meddelar när de får SITHS-cert
-INCA sätter upp "login"/autentisering
-Katarina meddelar HSA-ID för de enheter som är aktuella att skicka data (till IPÖ och/eller kvalitetsregister?)
-INCA tar ställning till struktur
-K skapar testprogram för att testa kuvertering
-INCA sätter upp så att kuvert kan routas till dev/null på QA för att K ska kunna testa
-Joakim tar fram en arkitekturskiss för INCA

En rapport finns med en juridisk utredning kring överföring till kvalitetsregister. Katarina kollar om vi kan ta del av den i projektet.
Opt-out kommer med i kohorthanteringen. Hur hanteras dokumentation av samtycke? INCA är master? Torbjörn beskriver och vi tar ställning till på vilket sätt vi behöver hantera detta i projektet.

Triggers:
En manuell handpåläggning kan behövas i många fall. När är något redo att skickas/komplett för att skickas?

INCA visar upp arkitekturskisser den 22/3, det var intressant att se K:s beskrivning idag.
Vi behöver kunna skilja på felkorrigeringar av sänd data. openEHR har ett tillstång för detta med inbyggd versionering. Erik kan visa på projektmötet 22/3.

Nästa möte to 4:e maj kl 9. Katarina bjuder med utvecklarna.