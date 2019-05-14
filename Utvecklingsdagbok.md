# 2019-05-14

## Vad jag har gjort
* Skrivit om all källkod och databasen till engelska.
* Lagt till pw repetering vid pw byte.
* Tagit bort den sista sessionen i model.

## Problem som jag haft
* Jag har inte haft några problem den här gången.

## Vad jag ska göra nästa gång
* Komplettera mer?

# 2019-05-12

## Vad jag har gjort
* Skrivit dokumentation.

## Problem som jag haft
* Allt har gått bra idag.

## Vad jag ska göra nästa gång
* Få feedback på projektet och förbättra det.

# 2019-05-09

## Vad jag har gjort
* Lagt till en gemfile till projektet.
* Skrivit dokumentation till controller och model.

## Problem som jag haft
* Allt gick bra den här gången.

## Vad jag ska göra nästa gång
* Skriva färdigt dokumentationen.

# 2019-05-03

## Vad jag har gjort
* Filmat genomgång av sidan.
* Fixat några problem med redigering av profil.
* Gjort så att man inte kan ändra någon annans mail, användarnamn eller lösenord om man är inloggad på ett annat konto.

## Problem som jag haft
* Problemet som jag hade med redigering av profil funktionaliteten var att jag i några if satser hade skrivit att ett tomt input fält gav en tom array, när det egentligen ger en tom sträng. När jag ändrat dem till tomma strängar så fungerade allt.

## Projekt färdig för inlämning

# 2019-05-02

## Vad jag har gjort
* Skrivit funktionalitet i projektplanen.
* Ritat sekvensidagram för registrering och hämtning av följda diskussioner.
* Gjort färdigt ER diagrammet.
* Lagt till så att man behöver repetera sitt lösenord vid registrering.

## Problem som jag haft
* Det fanns ett litet syntaxfel i min kod som jag skrev förra gången, på ett ställe hade jag glömt att stänga en parentes. Detta fixade jag dock lätt, sedan fungerade koden normalt.

## Vad jag ska göra nästa gång
* Filma genomgång av sidan.

# 2019-04-28

## Vad jag har gjort
* Skrivit mer på arkitekturen i projektplanen.
* Lagt till möjligheten att ändra användarnamn, lösenord och mailaddress.

## Problem som jag haft
* Allt gick bra idag.

## Vad jag ska göra nästa gång
* Skriva färdigt projektplanen.
* Göra så att man behöver skriva in sitt lösenord två gånger vid registrering.

# 2019-04-19

## Vad jag har gjort
* Lagt till en profilsida där man kan skriva lite om sig själv.
* Gjort så att man kan följa diskussioner för att enkelt kunna hitta dem, en lista av alla följda diskussioner kan man nå genom profilsidan. Härifrån kan man också sluta följa diskussioner.

## Problem som jag haft
* Jag stötte inte på några problem den här gången.

## Vad jag ska göra nästa gång
* Lägga till redigeringsmöjligheter för lösenord, användarnamn och emailaddress från profilsidan.
* Fortsätta skriva på projektplanen.

# 2019-04-11

## Vad jag har gjort
* Skapat möjligheter att redigera inlägg och diskussioner.
* Gjort så att bilder som laddas upp sparas med slumpmässiga namn.
* Skrivit lite mer i projektplanen.

## Problem som jag haft
* Det var lite krångligt att få securerandom modulen att fungera i samband med att spara slumpmässiga namn till bilderna. Detta löste jag genom att först dela upp filnamnet i två delar, separerat efter punkter. ex. "fil.jpg" => ["fil", "jpg"]. Därefter tilldelade jag en slumpmässig sträng det första elementet i arrayen med securerandom. Efter konkatenerade jag de två elementen till en gemensam sträng, som nu blev det nya filnamnet till bilden.

## Vad jag ska göra nästa gång
* Göra en profilsida som respektive användare kan redigera. Denna sida kan också visas av andra användare på sidan, men de kan inte redigera den om sidan inte är deras egna 
* Skapa möjligheten att följa diskussioner så att man lätt kan nå dem utan att behöva navigera genom hela strukturen. Alla diskussioner som en användare följer ska vara samlade på en och samma sida.

# 2019-04-05

## Vad jag har gjort
* Fixat create discussion funktionen.
* Gjort en create funktion för inlägg till diskussioner.
* Gjort delete funktioner för både inlägg och diskussioner, där den för diskussioner också raderar alla tillhörande inlägg.

## Problems som jag haft
* Problemet med createfunktionen var att jag hade missat en kolon, vilket löste sig när jag lade till det.

## Vad jag ska göra nästa gång
* Lägga till möjligheter att redigera inlägg och diskussioner.
* Göra så att uppladdade bilder får slumpmässiga namn för att tillåta användare att ladda upp samma bild flera gånger.

# 2019-04-04

## Vad jag har gjort
* Skrivit en connect funktion som ansluter en funktion i model till databasen för att minska repetering av kod.
* Arbetat med createfunktion som skapar en ny diskussion.
* Lagt till en sida som visar en diskussion och dess inlägg.

## Problem som jag haft
* I createfunktionen har det dykt upp en conflikt med character-encodings som jag inte fixat än, därav blev jag inte färdig med den.

## Vad jag ska göra nästa gång
* Göra färdigt createfunktionen.
* Göra liknande funktioner för att skapa inlägg till diskussioner.
* Göra deletefunktioner för både diskussioner och inlägg.

# 2019-03-28

## Vad jag har gjort
* Preliminärt ER Diagram
* Jobbat med Projektplan.
* Inloggning, registrering samt kategori och börjat med diskussionssidan.

## Problem som jag haft
* Lite svårt att strukturera upp databasen på det sätt som jag vill ha den.

## Vad jag ska göra nästa gång
* Göra diskussionssidan.
* Lägga till möjligheter att skapa egna diskussioner och inlägg.