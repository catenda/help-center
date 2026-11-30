# 3D Viewer-optimalisatie

Catenda Hub is geoptimaliseerd om de meeste modellen soepel in de 3D Viewer uit te voeren. Grote projecten, zeer gedetailleerde modellen en puntenwolken kunnen de computer echter nog steeds zwaar belasten. De strategieën in dit artikel houden de 3D Viewer in die gevallen snel en responsief.

## 1. **Veel objecten**

Het laden van minder modellen betekent natuurlijk minder objecten en dus betere prestaties. Het inschakelen van [incrementele weergave](https://intercom.help/bimsync-arena/nl/articles/5784718-3d-viewer-instellingen#:~:text=Incremental%20rendering%3A) versnelt het draaien rond modellen met veel geometrie, omdat niet alle objecten geladen hoeven te worden tijdens het draaien. Als laatste stap kunt u een [query](https://intercom.help/bimsync-arena/nl/articles/4854514-query-s) maken van de sectie waaraan u werkt. Wanneer u een deel van het model afsnijdt, blijven de objecten meestal in het geheugen en worden ze alleen verborgen. Met een query worden deze objecten volledig verwijderd, waardoor het eenvoudiger wordt om met het model te werken. Houd er rekening mee dat u geen eigenschappenbibliotheken kunt gebruiken met query's, omdat niet alle objecten zijn geladen.

## 2. **Zware objecten**

Elk oppervlak in een 3D-model wordt getekend als driehoeken. Een gedetailleerd object, zoals een trapleuning of een gebogen gevelpaneel, kan er honderdduizenden bevatten. Enkele van dergelijke objecten kunnen de navigatie door het hele model vertragen.

Twee scripts voor de browserconsole tonen waar de driehoeken zich bevinden. Beide lezen de modellen die op dat moment in de 3D Viewer zijn geladen.

### 2.1 **De browserconsole openen**

1. Open de modellen in de 3D Viewer.
1. Druk op **F12** (**Cmd+Option+I** op een Mac) om de ontwikkelaarstools van de browser te openen en selecteer het tabblad **Console**.
1. Plak het script en druk op **Enter**.

> **Opmerking:** De console weigert mogelijk een geplakt script totdat deze is ontgrendeld. Om hem te ontgrendelen, typt u `allow pasting` handmatig in de console, drukt u op **Enter** en plakt u het script opnieuw.

### 2.2 **Driehoeken tellen**

Dit script telt de driehoeken van elk geladen object op en toont het totaal in de console. Alle geladen modellen worden samen geteld. Om modellen te vergelijken, laadt u één model tegelijk en voert u het script voor elk model uit.

```
triangles = 0
$('#viewer').viewer("each", function(id) {
$(this).viewer("objectInfo", id, function(info) {
  triangles += info[0].triangleCount
});
})
console.log("Totaal aantal driehoeken =  "  + triangles);
```

### 2.3 **Zoek de zwaarste objecten**

Dit script zoekt de objecten met meer dan 80.000 driehoeken en toont precies welke objecten dat zijn. Het toont de id en het aantal driehoeken van elk object in de console. Het verbergt ook alle andere objecten en verplaatst de camera naar de gevonden objecten, zodat alleen de zware objecten in beeld blijven. Om een andere limiet te gebruiken, wijzigt u het getal op de eerste regel, `big = 80000`.

```
big = 80000;
biggies = [];
$('#viewer').viewer("each", function(id) {
$(this).viewer("objectInfo", id, function(info) {
  if (info[0].triangleCount >big) {
    console.log("id " + info[0].id + " aantal driehoeken = " + info[0].triangleCount);
    biggies.push(info[0].id);
  } 
});
})
$('#viewer').viewer('hideAll').viewer('show', biggies);
$('#viewer').viewer('lookAt', biggies);
$('#viewer').viewer('select', bimsync.selection);
```

### 2.4 **Verklein het aantal driehoeken**

Een IFC-model is meestal een uitwisselingsmodel. Het laat de andere partijen in het bouwproject zien wat er gebouwd moet worden. Het hoeft niet de micrometerprecisie van een engineeringmodel te hebben. Een model waarin elke schroef tot op de schroefdraad is getekend, is zeer gedetailleerd, en die detaillering vertraagt de 3D-viewer voor iedereen die het opent.

Dat detailniveau kan in de authoringtool blijven. Veel authoringtools kunnen een object exporteren met een lager detailniveau, bijvoorbeeld als eenvoudige doos in het IFC-bestand. In Revit verlaagt een lager detailniveau in de IFC-export het aantal driehoeken drastisch, terwijl het model vrijwel hetzelfde eruitziet. Lees meer over [de instelling voor het detailniveau in de Revit IFC-export](https://support.catenda.com/nl/articles/4670341-revit-ifc-export-handleiding#level-of-detail).

Totdat een lichtere revisie is geüpload, helpen de strategieën onder [Veel objecten](#many-objects) om de 3D-viewer responsief te houden.

## 3. **Puntenwolken**

Als je [vaste puntgrootte](https://intercom.help/bimsync-arena/nl/articles/5606625-puntenwolken-in-catenda-hub#:~:text=Adaptive%20(default)%2C%20or-,Fixed%20size,-.%20The%20slider%20below) gebruikt, kan de fps laag worden wanneer er veel punten zijn geladen. Het kan ook zijn dat punten langer nodig hebben om te laden wanneer het geheugenbudget van je systeem is bereikt. Punten die het dichtst bij de camera staan, worden als eerste geladen. Als je punten op een specifieke locatie wilt laden, navigeer je dus het beste naar die positie en schakel je daarna de puntenwolk in, zodat die punten daar eerst beginnen te laden. Om te voorkomen dat je de geheugenlimiet bereikt en de fps lager wordt, kun je het [puntenbudget](https://intercom.help/bimsync-arena/nl/articles/5606625-puntenwolken-in-catenda-hub#:~:text=with%20your%20PC.-,Point%20Budget%3A,-Using%20the%20viewer) verlagen, zodat er minder punten worden geladen.

## 4. **Browserzoomschaal**

Zorg ervoor dat de zoomschaal van uw browser correct is ingesteld, omdat een grote zoomschaal sommige menu's zo groot kan maken dat anderen verborgen zijn. Terwijl afbeeldingen die zijn gedefinieerd op basis van breedte en hoogte mogelijk schalen met de browserschaal, kunnen afbeeldingen die per pixel zijn gedefinieerd, gepixeleerd worden wanneer de zoomschaal wordt vergroot. Een kleine zoomschaal kan ertoe leiden dat afbeeldingen zo klein worden dat ze onzichtbaar zijn, en het nauwkeurig weergeven van verkleinde resources kan meer eisen stellen aan het apparaat.
