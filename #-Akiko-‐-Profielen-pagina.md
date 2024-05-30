# Akiko - Profielen pagina

### Analyse: 

Eerst hebben wij genoteerd wat we hadden en toen hebben wij gekeken naar wat de opdrachtgever wilt dus bijvoorbeeld wat andere pagina's erbij toegevoegd. Door dit te doen zijn wij ook onze eigen ideeën verder aan het uitwerken en hebben wij ook nieuwe ideeën opgedaan.

![Geselecteerde foto (1)](https://github.com/Akikosophia/pleasurable-ui/assets/144008500/3d855af0-3144-4b29-87e4-695bde118a5d)

![Geselecteerde foto](https://github.com/Akikosophia/pleasurable-ui/assets/144008500/ee9aee4a-dd6f-4986-9598-a4ceedf7aa50)
 
In deze sprint werken we samen aan het project voor Oba hier hebben we besloten dat we allemaal 1 pagina gaan maken voor de opdrachtgever.
Eerst wilde ik mij focussen op de profiel pagina en daarna ben ik toch voor het uitwerken van de profielen pagina gegaan.

### Ontwerp: Schets

Hier heb ik een schets gemaakt van wat ik wilde gaan maken voor de profielen pagina. 

De gebruiker wil in een opslag wat informatie kunnen zien van de leden.
- Boetes, Abonnement type, Gegevens. 
- Beschikbaarheid van het boek.
- De informatie moet ook in en uitgeklapt kunnen worden

In deze schets heb ik verder uitgewerkt hoe ik dat voor mij zie en ook met verschillende mobiele layout's liggend of staand.

![Geselecteerde foto](https://github.com/Akikosophia/pleasurable-ui/assets/144008863/d9296a02-507a-4d48-b7a5-a91f32df4b7c)

### Ontwerp: Breakdown schets

![20240529_124137](https://github.com/Akikosophia/pleasurable-ui/assets/144008863/98714a77-d582-4eb3-b437-a049666b9725)

### Bouwen: Details summary
[Profielen: EJS](https://github.com/Akikosophia/pleasurable-ui/blob/9ab65b9fcfa4a5548a2fee53c0ebcd3e50446c7f/views/profielen.ejs#L21-L37)

[CSS: Details bell](https://github.com/Akikosophia/pleasurable-ui/blob/9ab65b9fcfa4a5548a2fee53c0ebcd3e50446c7f/public/style.css#L276-L282)

* Hier geef ik details position absolute omdat ik wil dat de informatie boven op het kaartje word geplaatst.

[CSS: Details](https://github.com/Akikosophia/pleasurable-ui/blob/9ab65b9fcfa4a5548a2fee53c0ebcd3e50446c7f/public/style.css#L296-L315)

* Hier is details open en geef ik dit een width en een height met een achtergrond en een box shadow.
* Hier zet ik de summary list-style op none. Omdat ik het vervang met het svg icoon (custom-bell)
* Hier positioneer ik het svg icoon op dezelfde plaatst als wanneer je het nog niet geopend is.

Hier heb ik een class aangemaakt en hier display flex aan meegegeven zodat de items die erin staan naast elkaar worden geplaatst.

### Bouwen: Pleasurable animaties

Deze animatie zorgt ervoor dat het belletje gaat shaken. Ik heb dit in de hover & active state toegepast
Hier heb ik ook keyframes voor gebruikt

[CSS: SVG animatie](https://github.com/Akikosophia/pleasurable-ui/blob/9ab65b9fcfa4a5548a2fee53c0ebcd3e50446c7f/public/style.css#L151-L169)

Hier heb ik het bel icoon hover en active state gegeven waarbij als je er overheen gaat de kleur aangepast word en het ook gaat bewegen (shake).  

[CSS: Keyframes animatie (shake)](https://github.com/Akikosophia/pleasurable-ui/blob/9ab65b9fcfa4a5548a2fee53c0ebcd3e50446c7f/public/style.css#L171-L202)

* Eerst er gaat hij op verschillende momenten naar links
* En dan gaat het icoon naar rechts op de overige momenten rechts 
* Waardoor het heen en weer beweegt
* Eerst beweegt het bel icoon een beetje naar links en uiteindelijk staat het stil

[CSS: Keyframes ](https://github.com/Akikosophia/pleasurable-ui/blob/9ab65b9fcfa4a5548a2fee53c0ebcd3e50446c7f/public/style.css#L237-L266)
Hier heb ik ook keyframes gebruikt zoals bij de bel shake alleen hier gaat het belletje springen.

[Javascript animatie](https://github.com/Akikosophia/pleasurable-ui/blob/86a5410a2c302744a51964c14b49d722b0553ab3/public/script.js#L1-L8)
Eerst selecteer ik een mijn element met documentqueryselector (bel icoon) en dan voeg ik daar een addeventlistener aan met daarop een click en animationed events en daarna voeg ik de functie toe waardoor de class jump word toegepast.


### Screenshots

### Zero state:
<img width="373" alt="Scherm­afbeelding 2024-05-29 om 15 34 14" src="https://github.com/Akikosophia/pleasurable-ui/assets/144008863/b4d0f7ba-7185-489e-a531-7b28cde079af">

### Hover state button (profiel)
<img width="373" alt="Scherm­afbeelding 2024-05-29 om 15 40 28" src="https://github.com/Akikosophia/pleasurable-ui/assets/144008863/8e5542f9-fd7e-494e-97f4-2625c41a95d3">

### Hover state notificatie bel (hij beweegt ook bij de hover state)
<img width="378" alt="Scherm­afbeelding 2024-05-29 om 14 48 27" src="https://github.com/Akikosophia/pleasurable-ui/assets/144008863/b16dcd37-a810-4b27-9ddc-8641cdd353b8">

### Wanneer je op de notificatie button klikt krijg je een pop over van de beschikbare boeken
<img width="378" alt="Scherm­afbeelding 2024-05-29 om 14 49 21" src="https://github.com/Akikosophia/pleasurable-ui/assets/144008863/a5868817-20ae-447c-8406-57c39b951cad">

<img width="375" alt="Scherm­afbeelding 2024-05-29 om 14 49 21" src="https://github.com/Akikosophia/pleasurable-ui/assets/144008863/6189360e-4de6-447b-912d-445be5f4b812">

### Wanneer je op het notificatie bel button klikt springt hij naar boven met javascript + css
<img width="378" alt="Scherm­afbeelding 2024-05-29 om 15 37 47" src="https://github.com/Akikosophia/pleasurable-ui/assets/144008863/d0e0ec95-d2ae-4ce7-aefa-c51bb3d793d5">

Filmpje:
https://github.com/Akikosophia/pleasurable-ui/assets/144008863/27cf9f28-1694-4e8a-87bd-b118a4cef0ff

### Testen: Lighthouse Performance test

### Mobile:

74% 

Er kan nog wat worden verbeterd de afbeeldingen zijn nog grote bestanden als dit opgelost word dan word de snelheid verbeterd
<img width="1436" alt="Scherm­afbeelding 2024-05-29 om 16 43 27" src="https://github.com/Akikosophia/pleasurable-ui/assets/144008863/9387c27d-63bb-43df-89c2-4067f441c672">

<img width="1432" alt="Scherm­afbeelding 2024-05-29 om 16 43 37" src="https://github.com/Akikosophia/pleasurable-ui/assets/144008863/8dbfa220-98c4-482f-875d-87712091ba66">

### Desktop:

83%

Er kan nog wat worden verbeterd de afbeeldingen zijn nog grote bestanden als dit opgelost word dan word de snelheid verbeterd.

<img width="1440" alt="Scherm­afbeelding 2024-05-29 om 17 01 39" src="https://github.com/Akikosophia/pleasurable-ui/assets/144008863/cd585709-c3a2-425a-a5a7-764e0e9429d3">

<img width="1440" alt="Scherm­afbeelding 2024-05-29 om 17 02 00" src="https://github.com/Akikosophia/pleasurable-ui/assets/144008863/ff281e1c-8dc3-40bd-801a-5c54c04ab493">

### Testen: Lighthouse toegankelijkheid

Toegankelijkheid is 83%

Contrast kan wat verbeterd worden
Links hebben geen naam

![Scherm­afbeelding 2024-05-30 om 14 21 52](https://github.com/Akikosophia/pleasurable-ui/assets/144008863/51d23b56-0385-48b6-ad58-e6c695b421d7)

### Testen: Can I use

Details summary word het ondersteund maar niet bij alle browsers.
![Scherm­afbeelding 2024-05-30 om 09 50 42](https://github.com/Akikosophia/pleasurable-ui/assets/144008863/11c6d09e-c46c-4a58-876d-93b2c0b4c812)



