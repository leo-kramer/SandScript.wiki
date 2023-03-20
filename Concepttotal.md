# Table of Contents
[Concept](#concept)

[Job Stories](#job-stories)

[Requirement List](#requirement-list)

[Technical Research](#technical-research)

[Design](#design)

[Interface](#interface)

# Concept
Bij de les van Project Tech heb ik de volgende brainstorm gedaan om op mijn concept te komen:

<img src="img/Brainstorm.jpg" width="300px" alt="Een brainstorm naar een concept toe">

Het idee van een brief in de fles doen leek me heel aantrekkelijk. Het is niet alleen een idee die ik zelf niet vaak ben tegengekomen, maar ik denk dat een applicatie die personen matched op basis van een willekeurig proces ook heel interessant kan werken.

Nadat ik een idee wat voor soort concept ik wou gaan vormen heb ik wat onderzoek gedaan achter het idee en de doelgroep waarvoor ik het zou maken. Hieruit heb ik nog wat schetsen gemaakt om het totaalconcept te illustreren:

<img src="img/Totaalconcept.jpg" width="450px" alt="Illustraties die het totaalconcept uit beelden">

Deze illustraties heb ik daarna concreter gemaakt d.m.v. wireframes:

<img src="img/Wireframes.jpg" width="300px" alt="Wireframes van één functie in het totaalconcept">


# Job Stories
Bij de job stories besloot ik te focussen op de functie waarbij je brieven, foto’s, en andere voorwerpen in een fles kan doen. Uiteindelijk gaat deze fles de oceaan in gegooid worden, dus dat gedeelte van het concept heb ik in gedachten gehouden voor de job stories. 

1.	Wanneer ik een fles in de oceaan wil gooien, wil ik het kunnen vullen met een brief, zodat ik een bericht kan versturen naar een onbekend persoon.
2.	Wanneer ik een brief schrijf, wil ik zelf kunnen beslissen of die anoniem is of niet, zodat ik vrij kan zijn in mijn expressie in de brief.
3.	Wanneer ik een brief schrijf, wil ik geen limiet hebben op de aantal karakters die ik moet schrijven, zodat ik vrij kan zijn in mijn expressie in de brief.
4.	Wanneer ik een brief schrijf, wil ik de tekst kunnen aanpassen zoals ik dat zou willen, zodat ik meer mogelijkheden heb om mijn woorden duidelijker over te laten komen.
5.	Wanneer ik zelf vind dat ik een hele goede brief heb geschreven, wil ik die graag publiek kunnen delen, zodat meerdere mensen de brief kunnen lezen.
6.	Wanneer ik tijdens het schrijven van mijn brief weg moet gaan, wil ik daar later weer aan kunnen werken, zodat ik mijn brief niet helemaal opnieuw hoef te schrijven.
7.	Wanneer ik mijn fles vul, wil ik ook foto’s relevant aan de brief erbij kunnen toevoegen, zodat ik bepaalde punten of herinneringen visueel kan omschrijven.
8.	Wanneer ik een fles gevuld heb, wil ik zelf beslissen wanneer ik die ga weggooien, zodat ik me echt klaar voel om de brief te delen met iemand.
9.	Wanneer ik een fles gevuld heb, wil ik zelf beslissen in welke regio ik die weg wil gooien, zodat ik mensen kan ontmoeten die minstens dezelfde taal als die van mij spreken.
10.	Wanneer ik op iemands fles antwoord, wil ik dat de andere persoon moet wachten voordat hij de brief kan lezen, zodat het echt voelt dat de brief meerwaarde heeft waardoor ik juist meer wil gaan schrijven wanneer ik een brief verstuur.

De inspiratie voor bepaalde functies vanuit mijn [market onderzoek](#market) lopen als volgt:
-	_Bottled:_ Brieven delen op een publiek platform.
-	_Slowly:_ Brieven bewaren om later verder te gaan schrijven.
-	_Slowly:_ Geen limit op de aantal karakters die je kan schrijven in je brief.
-	_Slowly:_ Wachttijden voordat je een brief kan lezen.
-	_Bottled, Slowly, Daily Postcard:_ Parameters neerzetten voor waar je de fles wilt weggooien.

Uit al deze job stories heb ik besloten te gaan focussen op de volgende:

> 4.	Wanneer ik een brief schrijf, wil ik de tekst kunnen aanpassen zoals ik dat zou willen, zodat ik meer mogelijkheden heb om mijn woorden duidelijker over te laten komen.

Een groot onderdeel van de functie is dat je de content moet maken die in de fles komt te zitten. Aangezien het concept zelf is gebaseerd op het idee van een brief in fles, zullen waarschijnlijk brieven de grote focus hierbij zijn. Voor die reden kies ik om dus vooral te focussen aan het schrijven van deze content. Ook denk ik dat het mooie uitdaging zou zijn om een soort tekst editor werkende te maken voor gebruikers.



# Requirement List
| Requirements | MoSCoW |
| ------------- |:-------------:|
| De gebruiker moet een brief kunnen schrijven. | M |
| De gebruiker moet de tekst van hun brief kunnen stijlen. | C |
| De gebruiker moet geen karakterlimiet hebben in hun brief. | M |
| De gebruiker moet de optie krijgen of de brief anoniem of publiek verstuurd kan worden. | M |
| De gebruiker moet zelf kunnen beslissen wat voor naam ze onder de brief zetten als ze die niet anoniem willen delen. | S |
| De gebruiker moet hun eigen foto’s kunnen toevoegen aan de fles. | C |
| De gebruiker moet zijn voortgang van de brief kunnen opslaan zodat die het later kan voortzetten. | M |
| De gebruiker moet kunnen werken aan verschillende brieven tegelijkertijd. | M |
| De gebruiker moet kunnen kiezen welke regio die hun brief naartoe zou willen sturen. | S |
| De gebruiker moet wachten voordat ze een brief kunnen lezen of beantwoorden. | M |
| De gebruiker moet de mogelijkheid kunnen hebben om hun brief publiek te posten. | C |
| De gebruiker moet kunnen zien wie allemaal hun brief heeft gelezen en hun reacties daarop als ze die publiek gedeeld hebben. | C |

# Technical Research

## Target Audience
### Reviews 
Om al een beetje idee te krijgen van wat voor soort doelgroep relevant is aan het concept heb ik de reviews gepakt van drie verschillende apps: _Bottled, Slowly,_ en _Daily Postcard_. Hier zijn mijn vondsten:
-	De doelgroep zoekt nieuwe mensen te leren kennen. Ze zoeken specifiek voor andere culturen (en daar variatie in).
-	De doelgroep is vrij introvert, ze willen dus het liefst indirect het eerste bericht sturen en daarna het contact beginnen (je schrijft je bericht naar een onbekend persoon en gooit je gedachten eruit, vandaar kunnen mensen die dat lezen anderen vinden die ze leuk lijken om mee te praten).
-	De doelgroep is dol op schrijven en wilt niet gelimiteerd zijn daarin. Foto’s en lange tekst vinden ze juist leuk.
-	De doelgroep heeft veel geduld, ze vinden het belangrijker dat een correspondentie meerwaarde heeft dan dat het snel gaat.
-	De doelgroep wil gaat praten met personen met dezelfde soort interesses als hun. Ze zijn open voor nieuwe ideeën.
-	De doelgroep houdt van een duidelijk thema en een mooie en simpele UI.

### Interviews
Om echt direct van de doelgroep af te weten besloot ik een app te zoeken die soortgelijk is aan mijn concept en direct aan mensen te vragen voor een kort interview. Ik heb de vragen expres vrij informeel gehouden zodat ik hopelijk de interview lang door kon houden.
De _Bottled_ app heb ik gekozen om te gebruiken voor de interviews. De app heeft ook de brief in de fles concept en aangezien de app vrij populair kan je heel snel met heel veel mensen praten (kwantiteit is heel erg nodig aangezien interviews via het internet niet zo snel gebeuren en ook snel stil kunnen vallen). Meer over de app is [hier](#bottled) te vinden.

#### Interviewplan
| Introductie |  |
| ------------- |:-------------:|
| Hello there! My name is Leo and I study Communication and Multimedia Design. Right now, I’m doing research for a school assignment that includes the app Bottled. Right now I’m in the part of my research where I need to find out more about the audience of Bottled, so I thought I would just directly use the app to ask! If you’re interested in a super small interview and maybe just chat afterwards! Keep the bottle :) | |
| **Vragen** | **Antwoorden** |
| Naam, land, gender, leeftijd	|  |
| What made you wanna download this app? |  |
| How long have you been using the app for? |  |
| Have you met any cool people that you’ve connected with? |  |
| What do you like about the app? Are there certain features that you personally enjoy? If so, why do you like them? |  |
| Is there any parts of the app you don’t enjoy? |  |
| What you like to see anything about the app changed or added or removed? |  |

#### Resultaten
Ik heb twee interviews gekregen na het versturen van mijn brief. De interviews waren voor een moment allebei tegelijkertijd gedaan. Hierdoor was het af en toe lastig voor mij om te volgen wat er aan de hand was. De reden waarom het zo was gedaan is omdat het internet vaak snel loopt, daardoor was ik bang dat de hele interview kwijt zou raken als ik niet het gesprek telkens probeerde voort te zetten.

| Interview #1 |  |
| ------------- |:-------------:|
| **Vragen** | **Antwoorden** |
| Naam, land, gender, leeftijd	| Zaylaa, Indonesië, Man, 22 jaar |
| What made you wanna download this app? | I just want to be friends with people from different countries. |
| How long have you been using the app for? | Not for long. |
| Have you met any cool people that you’ve connected with? | Ya, so far it looks like the people here are cool! |
| What do you like about the app? Are there certain features that you personally enjoy? If so, why do you like them? | I like the people in this app. The messages in the bottles are fun to read. |
| Is there any parts of the app you don’t enjoy? | The chatrooms don’t look pretty. I prefer the chatrooms to be style similar to WhatsApp. |
| What you like to see anything about the app changed or added or removed? | No! |

| Interview #2 |  |
| ------------- |:-------------:|
| **Vragen** | **Antwoorden** |
| Naam, land, gender, leeftijd	| Ringa, Nepal, Man, 25 jaar |
| What made you wanna download this app? | Just trying to make some friends, to chat when I am alone. And try to find out some like minded people for sharing ideas and become friends for life long. |
| How long have you been using the app for? | I installed Bottled and Slowly together 3 days ago. I have used both apps a few years ago as well, there is not much to say on that to be honest. |
| Have you met any cool people that you’ve connected with? | On that subject, chatting apps like these are pretty useless because you meet such random people. Pen pal apps like Slowly works a little better in that regard. I did meet a writer friend from Indonesia. Since I was also interested in advanced creative writing we chatted a lot on Bottled. Unfortunately we weren’t able to make the friendship last longer. |
| What do you like about the app? Are there certain features that you personally enjoy? If so, why do you like them? | The concept of a message in a bottle is fantastic. There was also an app back in the day with a similar concept (but in that case planes) called Ablo, that one had a great concept too. It may now have been closed though. Slowly is a better app than Bottled because in letters you unintentionally cover many real backgrounds of each other. It makes people feel attached. The more you know about someone the more you will attached. Here in Bottled you and me chatted this long and we have chatted mostly technically, not as general people. It feels more like chatting with robots. |
| Is there any parts of the app you don’t enjoy? | Constant chatting, access to too many people, and no categorization of users makes this type of random chatting app so dumb. No one talks about interests, no one shares their childhood memory, no one plans to do something in chatting apps. Apps like Slowly really compensates on these problems. The longer text and patience needed to see the reply may help to solve these problems. For Slowly it’s mainly the monetisation. Achievements and stamps and such are just not useful at all. These things also just kind of work as a sort of show-off. How much that person has used the app, it creates class between old users and new users. People with more stamps, people with less stamps, people who have many achievements, those who have little. The app should unite people, not divide them. |
| What you like to see anything about the app changed or added or removed? | I would want to remove the Stamp and Achievements mechanic on the Slowly app. |

### Empathy map
Voor de empathy map heb ik data gebruikt van de interviews, en ook van de recencies uit de geselecteerde apps.
 
<img src="img/Empathy-Map.png" width="700px" alt="Een empathy map van de doelgroep">

## Market
### Bottled
De _Bottled_ app heeft eigenlijk hetzelfde concept als die van mij. Hieruit kan ik dus sterke inspiratie nemen naar hun functies en hoe zij het concept hebben toegepast. De app bevat de volgende functies:
-	Je schrijft een brief (waarbij het lettertype en het papier zelf erbij kan aanpassen, je kan alleen niet bepaalde stukken van je tekst dikker maken).
-	Deze brief doe je in een fles en gooi in de oceaan en een willekeurig iemand (of iemand in de parameters die je hebt geselecteerd) krijgt je fles op hun strand.
-	Zodra de gebruiker een fles heeft gekregen heeft die 24 uur om die te houden of lost te laten.
-	Als ze de fles behouden, dan opent een chatroom tussen de twee personen.
-	Je kan ook elke dag publiek iets posten, dit zijn eilanden en deze eilanden kunnen of helemaal publiek zijn, of je kan een privé eiland maken met vrienden binnen de app.
-	De app limiteert hoeveel brieven je kan versturen: ze kunnen gevonden in schatkisten die elk uur open gemaakt kunnen worden.

<img src="img/Bottled.jpg" width="700px" alt="Screenshots van de Bottled app">


### Slowly
De _Slowly_ app is meer gefocust op het concept van pen pal, oftewel brieven heen en weer sturen naar elkaar om daaruit een vriendschap te vormen. De app bevat de volgende functionaliteiten:
-	Je schrijft een brief en _Slowly_ gaat automatisch je met iemand matchen op basis van parameters dat je vooraf aangeeft.
-	Je kan de brief als draft opslaan om deze later weer verder te gaan schrijven.
-	Brieven komen binnen in een postbus. Als een brief in jouw postbus binnenkomt moet je wachten voordat je brief kan lezen. De wachttijd is afhankelijk van de afstand tussen de twee personen die een correspondentie hebben. Dit doen ze om te zorgen dat het brief contact van een pen pal dezelfde waarde heeft als dat het vroeger was (je moest echt wel iets schrijven in die brief, want daarna was het gewoon wachten voor een antwoord).
-	Zodra je een brief hebt verstuurd naar iemand of eentje hebt binnengekregen word je vrienden met deze persoon. Daarna heb je dus de optie om meer brieven te sturen.

<img src="img/Slowly.jpg" width="700px" alt="Screenshots van de Slowly app">


### Daily Postcard
De _Daily Postcard_ app is een soort combinatie tussen _Bottled_ en _Slowly_. Deze app gebruikt het idee van ansichtkaarten, kleine brieven die een duif stuurt naar meerdere personen (hoe precies het selectie gedaan wordt en hoeveel mensen de brief tegenkomen is niet duidelijk). De app gebruikt ook de eiland setting net zoals bij _Bottled_. De app heeft de volgende functies:
-	Je schrijft een ansichtkaart, je kan de kaart zelf aanpassen.
-	Deze kaart wordt verstuurd naar meerdere mensen door de duif (of je parameters kan aangeven hierbij is onduidelijk, het lijkt dat dat niet kan).
-	In je brievenbus krijg je antwoorden binnen van je ansichtkaart of ansichtkaarten die zij zelf hebben verstuurd. Hierop kan je antwoorden met een ansichtkaart (als vervanging van gewoon een bericht sturen naar de persoon).
-	Er is ook een publieke plek om te posten, alleen in plaats van ansichtkaarten zijn dit foto’s.

<img src="img/Daily-Postcard.jpg" width="700px" alt="Screenshots van de Daily Postcard app">

### Conclusion
Vooral de apps waar ik de meeste inspiratie uit krijg is _Bottled_ en _Slowly_. Wat ik fijn vind aan _Slowly_ is het dat het meer gefocust op om lange term vrienden te kunnen vinden. Ook doordat het brief concept door de hele communicatie tussen matches doorgaat moedigt het gebruikers aan om echt zinvolle berichten naar elkaar te gaan sturen. Wat wel een nadeel is van _Slowly_ is dat het voor nieuwe gebruikers net wat te sloom gaat (in tegendeel met _Bottled_ waarbij je al heel snel te veel brieven in één keer krijgt waardoor het iets meer als een _Tinder_ begint aan te voelen).

_Bottled_ heeft ook een meer publiekere plek om brieven te posten (met hun eilanden). Dit had ik al soort van in gedachten, maar het thema van verschillende eilanden hebben is een hele goede toepassingen daarbij. Zo kan de gebruiker ook kiezen wie allemaal hun brieven mogen lezen (ook omdat de gebruiker elke 24uur pas iets kan plaatsen werkt het ook een soort publieke dagboek).

Allebei de apps gebruiken verschillende instellingen die de gebruiker kan invoeren om voor hun een betere selectie te maken naar wie ze precies zoeken voor contact. Hierbij verhoog je de kans dat een match goed is. Dit ga ik zelf ook meenemen in mijn concept.

Het idee van de postduif uit _Daily Postcard_ lijkt me ook heel goed passen bij de esthetiek van het concept.

Al deze informatie ga ik meenemen in mijn totaalconcept zoals al te zien was bij het hoofdstuk [Concept](#concept).

# Design

Omdat de thema gaat over een brief in een fles (en deze flessen op een strand gevonden worden) was dat een grote inspiratie om strand als thema aan te houden voor de webapp.

Qua kleuren zocht ik vooral voor avontuurlijke kleuren en die ook een beetje donker waren (dark mode is een heel populair thema en geeft ook iets meer “rust” dan een heldere light mode. Op zich is ook een switch tussen de twee te coderen, maar afhankelijk van de tijd nemen we _dark mode first_ aan).

<img src="img/Design.png" width="700px" alt="Een style tile van de design van het concept">

# Interface

De wireframes besloot ik met lo-fi aan te geven aangezien [design](#design) de stijl van het product vrij duidelijk aangeeft.

<img src="img/Wireflow.png" width="700px" alt="Een lo-fi wireflow van het concept">
