Tijdens de testfase heb ik de website getest op performance en accessibility. Dit heb ik gedaan met behulp van een Lighthouse check. Hieronder vind je de resultaten.

Qua performance valt er nog wat te winnen als de images worden geoptimaliseerd. Zo kan ik de images gebruiken met next-gen formats zoals WebP en AVIF. Deze image formats worden beter gecomprimeerd dan jpeg en png wat ervoor zorgt dat de bestanden kleiner zijn. Verder kan ik expliciet de width en height meegeven aan images voor betere performance. Ook kan ik de `next/image` component van Next gebruiken om de juiste size in te stellen. Voordelen hiervan zijn kleinere bestanden en dat ze pas worden geladen zodra ze in de viewport verschijnen `(Lazy Loading)`. Nadat ik next/images heb gebruikt voor mijn images is mijn performance verbetert.


## Performance

### Homepage
![afbeelding](https://user-images.githubusercontent.com/26089533/226582945-4e6ff86b-cd24-4f36-af83-42b92feb6829.png)

### Overviewpage
![afbeelding](https://user-images.githubusercontent.com/26089533/226584147-35378867-84cf-4c52-8d12-a885373d6214.png)

### Detailpage
![afbeelding](https://user-images.githubusercontent.com/26089533/226584545-46bb3abe-0af1-4c12-a397-819b37ac300e.png)




## accessibility 

Punten waar ik de accessibility van mijn website kan verbeteren: Aan alle images een alt attribuut meegeven. Ik dacht dat ik dit al had gedaan maar ik had de alt tag niet goed meegegeven. Er ontbreekt nog een `<title>` element aan het document. Title is belangrijk omdat het screenreaders een overzicht van de pagina geeft en als je website een title element heeft kunnen gebruikers zien of je website relevant voor hen is als ze een search engine gebruiken zoals google. Verder had ik in de navbar een ul gebruikt zonder li elementen. Ook heb ik gekeken of alle links en inputvelden bereikbaar zijn met de tab-toets. Na deze punten te hebben aangepast kreeg ik een accessibility score van 100.

### Homepage
![afbeelding](https://user-images.githubusercontent.com/26089533/226590059-afdeb25f-50ec-4410-a821-e6e8d58b841a.png)

### Overviewpage
![afbeelding](https://user-images.githubusercontent.com/26089533/226590370-38b52c7d-a474-4b93-bc2f-448560aa281c.png)

### Detailpage
![afbeelding](https://user-images.githubusercontent.com/26089533/226590617-b5731587-aa61-4d8b-8ed6-a9a3b1fb4f90.png)


## User Testing

Bij de OBA heb ik een aantal stagiairs gevraagd of ze mijn website wilden testen. Door met gebruikers te testen kan je tot bepaalde inzichten komen die je website kan verbeteren. Voor de user tests heb ik een aantal scenario's bedacht die de gebruiker moet gaan uitvoeren. Ik heb de scenario's voorgelegd aan de gebruiker en vervolgens geobserveerd hoe de gebruiker het uitvoert. 

### Scenario's

- Je wilt een stekje kunnen inruilen voor een nieuw stekje en wilt weten waar en hoe dit moet. 
- Je wilt een stekje kunnen doneren aan de OBA en wilt weten hoe je dat moet doen en wat je moet doen.
- Je wilt je in kunnen schrijven voor een workshop zodat je meer relevante informatie krijgt over bijvoorbeeld hoe je moet stekken.
- Je wilt meer inzicht krijgen in een bepaald stekje door meer informatie  erover te kunnen lezen.
- Je wilt weten hoe je in contact kan komen met de OBA en wilt weten waar je moet zijn om een stekje te kunnen inruilen.

### Bevindingen

- Bij het doneren van een stekje moet je gegevens invullen die je als gebruiker mogelijk niet weet over het stekje dat je wilt doneren zoals naam en of het stekje giftig is. Een oplossing die ik hiervoor heb bedacht is om aan te geven dat je met behulp van Pl@ntNet kunt achterhalen wat voor plant je in huis hebt. Met Pl@ntNet kun je een foto van je stekje uploaden en dan geeft die aan hoe de plant heet. Verder is het subjectief of een stekje moeilijk of gemakkelijk is om te onderhouden. Dat verschilt per persoon. Over het algemeen waren de scenario's duidelijk en gemakkelijk om uit te voeren. 

- Bij het inschrijven van een workshop is het handig om als gebruiker ook een email te ontvangen met informatie over die workshop zoals de tijd en locatie zodat diegene het niet kan vergeten.



