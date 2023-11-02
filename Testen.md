# WCAG Audit test

Ik heb een WCAG audit test gedaan op de website van Chasse Dance studios. Ik heb hiervoor gekozen omdat dit 1 van de initiatieven is van de opdracht van de Hallen.

De bedoeling van de Chasse Dance studios site is dat mensen informatie krijgen over de dansstudio. Ook moet het gemakkelijk te vinden zijn hoe je je aanmeld voor dans lessen.

![chasse](https://github.com/latoyaln/all-human-accessible-website/assets/76912011/749a0928-0420-4f0c-96cc-50b9e5b3e8f7)

## Lighthouse Test

Uit de lighthouse test is gekomen dat de site 73% toegankelijk is. 

![toegankelijk](https://github.com/latoyaln/all-human-accessible-website/assets/76912011/e71df41f-fc20-4eec-a1ca-57c4e26edbdc)


Dit komt omdat de afbeeldingen op de site geen alt attributen hebben. 

![imgimg](https://github.com/latoyaln/all-human-accessible-website/assets/76912011/a17e64ea-d059-4516-9337-c455d9360d4b)

De links op de site hebben geen waarneembare naam. Het zijn buttons met een icon/img maar verder geen informatie over wat deze doen.

![links](https://github.com/latoyaln/all-human-accessible-website/assets/76912011/c2f08e49-46bd-4c67-ac0c-a7e067d8a836)

Ze hebben er ook voor gezorgd dat je niet/ niet genoeg kan inzoomen op de site. Dit kan lastig zijn voor mensen die niet heel goed kunnen zien en moeten inzoomen

![inzoomen](https://github.com/latoyaln/all-human-accessible-website/assets/76912011/6752359c-bb95-4c45-a46d-810ab1d1eb3c)

Wat chasse wel goed doet is het gebruik van diverse juiste elementen en attributen. Zo gebruiken zij een 'title' element in het document. De lijsten bevatten alleen maar 'li' elementen. Aria attributen hebben goede waardes/inhoud.

## Handmatige Test

Om de handmatige test uit te voeren heb ik gebruik gemaakt van https://www.a11yproject.com/checklist/ 

Toen ik de HTML ging valideren zag ik dat er een paar <p> zijn geplaatst in een h2. Dit kan niet in deze context. Ook kwam er een paar keer weer uit dat de img geen alt hebben. Dit is belangrijk zodat mensen op een screenreader ook weten wat er te zien is. 

Ik zag dat er ergens een paar img zijn geplaatst zonder content erin: <img src="" /> 

De contrast van de site is overal goed.


### Keyboard test

Voor gebruikers die geen muis kunnen/ willen gebruiken is een toetsenbord navigatie essentieel. 

De tab werkt goed om omlaag te gaan op de website

Tab - shift om door interactieve elementen te scrollen werkt niet helemaal soepel. Zo blijft het bijvoorbeeld bij het instagram gedeelte soms vast lopen/ gaat het niet verder omhoog.

Als je vervolgens op enter drukt op een interactief element wordt je wel gestuurd naar de juiste site.

### Screen reader

De screen reader ging goed door de pagina heen. Zoals eerder vermeld zijn de afbeeldingen wel onduidelijk omdat deze geen alt tekst hebben. Bij het social media gedeelte was het soms ook best onduidelijk omdat het hier door elkaar heen ging.

![Schermafbeelding 2023-10-20 om 9 54 43 AM](https://github.com/latoyaln/all-human-accessible-website/assets/76912011/ac7a0139-9d31-4fe9-b4a0-d5883856bd14)

## Presentatie

Op vrijdag 20 oktober heb ik de resultaten gepresenteerd en ik heb ook gekeken naar andere presentaties. Hier kwam uit dat er veel overeen komende problemen zijn bij verschillende sites. Zo hebben meerdere slecht presenterende sites geen alt tekst bij images.

Tijdens het presenteren kwam ik ook achter meerdere problemen waar ik bij vast liep op de site. Zo heb ik gezien dat sommige links navigeren naar een lege pagina:

![Schermafbeelding 2023-10-20 om 11 20 16 AM](https://github.com/latoyaln/all-human-accessible-website/assets/76912011/e270b85b-06ab-492e-8bab-a5683382e378)

Ik heb dit laten zien tijdens de presentatie. Ik werd toen gewezen erop dat dit alleen bij links met sub links is

![Schermafbeelding 2023-10-20 om 11 22 11 AM](https://github.com/latoyaln/all-human-accessible-website/assets/76912011/f4668dfe-df05-4f29-9ce1-e67a40c5296e)

Ik vond dit interessant om te zien en ga proberen dit onderzoek door te sturen naar Chasse zodat zij hier op kunnen verbeteren.
Verder kreeg ik goede reacties op mijn presentatie. Ik heb geleerd van andere presentaties dat het onderzoek uitgebreider kan. 

Ik hoop dit te kunnen doen in een volgend onderzoek. Ik kijk zelf positief terug op het onderzoek omdat het mij heeft geleerd hoe ik een site toegankelijker maak.
