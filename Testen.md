Nu ik alle HTML, CSS en content van mijn statische visitekaartje heb vertaald naar dit nieuwe project, gebruik ik `npm start` om het resultaat te bekijken.

<img src="https://user-images.githubusercontent.com/112861614/216963536-c257e98d-bab1-4a44-b7eb-acc9b8d43424.png" width="550">

Voor het tweede onderdeel van deze taak heb ik een nieuw visitekaartje gemaakt.
Via de link kan ik testen of het deployen goed is gegaan. En of alle gegevens vanuit de API hoed in de browser getoond worden. 
Lokaal kwam ik er al achter dat mijn bio sectie niet goed werd getoond. Er stond namelijk object Object. Hieraan begreep ik dat er wel iets werd opgehaald, maar niet bij de inhoud kon komen. Ik heb dit even nagevraagd bij Dorien. Door er even samen naar te kijken, zag Dorien dat de "bio" waarde nog een "html" waarde bevatte, waar de tekst in stond. Door in de code member.bio.html aan te roepen, werkte het wel.
Daarnaast heb ik de url door de w3c valulidator gehaald.

<img src="https://user-images.githubusercontent.com/112861614/218463442-ac622dc5-f3ec-48e1-b7b6-d4fe85ac637b.png" width="600">

Samen met Chrome Lighthouse heb ik wat aanpassingen gemaakt.
Ook wilde ik dat het visitekaartje op zowel desktop als mobiel te bezoeken was. Hier had ik rekening mee gehouden door het visitekaartje verticaal te maken.

<img src="https://user-images.githubusercontent.com/112861614/218460126-ad56ebb5-75d8-4423-8149-0312a6f1244f.png" width="450">