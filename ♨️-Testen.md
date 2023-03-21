Ik heb de website getest op performance en accessibility door een Lighthouse check te doen. Hieronder de resultaten. Om de page load te verbeteren kun je beter images gebruiken met next-gen formats zoals WebP. Deze format maakt beter gebruik van compressie en gebruikt dus minder data consumptie. Nog een manier om de performance te verbeteren is om expliciet de width en height van images aan te geven om layout shifts te voorkomen. Voor accessibility heb ik een score van 100. Zo hebben alle images een alt attribuut, heeft Document een <title> element en zijn alle links te bereiken met de tabtoets.

Tijdens de testfase heb ik de website getest op performance en accessibility. Dit heb ik gedaan met behulp van een Lighthouse check. Hieronder vind je de resultaten.

Qua performance valt er nog wat te winnen als de images worden geoptimaliseerd. Zo kan ik de images gebruiken met next-gen formats zoals WebP en AVIF. Deze image formats worden beter gecomprimeerd dan jpeg en png wat ervoor zorgt dat de bestanden kleiner zijn. Verder kan ik expliciet de width en height meegeven aan images voor betere performance. Ook kan ik de `next/image` component gebruiken om de juiste size in te stellen.


## Performance

### Homepage
![afbeelding](https://user-images.githubusercontent.com/26089533/226582945-4e6ff86b-cd24-4f36-af83-42b92feb6829.png)

### Overviewpage
![afbeelding](https://user-images.githubusercontent.com/26089533/226584147-35378867-84cf-4c52-8d12-a885373d6214.png)

### Detailpage
![afbeelding](https://user-images.githubusercontent.com/26089533/226584545-46bb3abe-0af1-4c12-a397-819b37ac300e.png)




## accessibility 

Punten waar ik de accessibility van mijn website kan verbeteren: Aan alle images een alt attribuut meegeven. Ik dacht dat ik dit al had gedaan maar ik had de alt tag niet goed meegegeven. Er ontbreekt nog een `<title>` element aan het document. Title is belangrijk omdat het screenreaders een overzicht van de pagina geeft en als je website een title element heeft kunnen gebruikers zien of je website relevant voor hen is als ze een search engine gebruiken zoals google. Verder had ik in de navbar een <ul> gebruikt zonder <li> elementen. 

### Homepage
![afbeelding](https://user-images.githubusercontent.com/26089533/226590059-afdeb25f-50ec-4410-a821-e6e8d58b841a.png)

### Overviewpage
![afbeelding](https://user-images.githubusercontent.com/26089533/226590370-38b52c7d-a474-4b93-bc2f-448560aa281c.png)

### Detailpage
![afbeelding](https://user-images.githubusercontent.com/26089533/226590617-b5731587-aa61-4d8b-8ed6-a9a3b1fb4f90.png)
