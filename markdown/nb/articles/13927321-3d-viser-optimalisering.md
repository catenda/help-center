# 3D Viser-optimalisering

Catenda Hub er optimalisert for å kjøre de fleste modellene jevnt i 3D-viseren. Store prosjekter, svært detaljerte modeller og punktskyer kan fortsatt belaste datamaskinen mye. Strategiene i denne artikkelen holder 3D-viseren rask og responsiv i disse tilfellene.

## 1. **Mange objekter**

Selvsagt betyr det å laste inn færre modeller færre objekter og dermed bedre ytelse. Å slå på [inkrementell rendering](https://intercom.help/bimsync-arena/nb/articles/5784718-3d-viser-innstillinger#:~:text=Incremental%20rendering%3A) gjør det raskere å rotere rundt modeller med mye geometri, ettersom ikke alle objektene må lastes ved rotasjon. Som et siste steg kan du lage et [query](https://intercom.help/bimsync-arena/nb/articles/4854514-sporringer) av seksjonen du jobber i. Vanligvis, når du seksjonerer av en del av modellen, ligger objektene fortsatt i minnet og er bare skjult. Med et query fjernes disse objektene helt, og det blir dermed enklere å jobbe med modellen. Husk at du ikke kan bruke egenskapsbibliotek med query, fordi ikke alle objekter er lastet.

## 2. **Tunge objekter**

Alle flater i en 3D-modell tegnes som trekanter. Et detaljert objekt, som et trappegelender eller en buet fasadeplate, kan inneholde hundretusenvis av dem. Noen få slike objekter kan bremse navigeringen i hele modellen.

To skript for nettleserkonsollen viser hvor trekantene er. Begge leser modellene som er lastet inn i 3D-viseren akkurat da.

### 2.1 **Åpne nettleserkonsollen**

1. Åpne modellene i 3D-viseren.
1. Trykk **F12** (**Cmd+Option+I** på Mac) for å åpne nettleserens utviklerverktøy, og velg fanen **Console**.
1. Lim inn skriptet og trykk **Enter**.

> **Merk:** Konsollen kan avvise et innlimt skript til den er låst opp. For å låse den opp, skriv `allow pasting` i konsollen for hånd, trykk **Enter**, og lim inn skriptet igjen.

### 2.2 **Tell trekantene**

Dette skriptet summerer trekantene til hvert lastede objekt og skriver totalen ut i konsollen. Det teller alle lastede modeller samlet, så for å sammenligne modeller bør du laste inn én modell om gangen og kjøre skriptet for hver.

```
triangles = 0
$('#viewer').viewer("each", function(id) {
$(this).viewer("objectInfo", id, function(info) {
  triangles += info[0].triangleCount
});
})
console.log("Totalt antall trekanter =  "  + triangles);
```

### 2.3 **Finn de tyngste objektene**

Dette skriptet finner objektene med mer enn 80 000 trekanter og viser nøyaktig hvilke objekter det er. Det skriver ut id og antall trekanter for hvert av dem i konsollen. Det skjuler også alle andre objekter og flytter kameraet til dem det fant, slik at bare de tunge objektene er igjen i synsfeltet. For å bruke en annen grense, endre tallet på første linje, `big = 80000`.

```
big = 80000;
biggies = [];
$('#viewer').viewer("each", function(id) {
$(this).viewer("objectInfo", id, function(info) {
  if (info[0].triangleCount >big) {
    console.log("id " + info[0].id + " antall trekanter = " + info[0].triangleCount);
    biggies.push(info[0].id);
  } 
});
})
$('#viewer').viewer('hideAll').viewer('show', biggies);
$('#viewer').viewer('lookAt', biggies);
$('#viewer').viewer('select', bimsync.selection);
```

### 2.4 **Reduser antallet trekanter**

En IFC-modell er vanligvis en utvekslingsmodell. Den viser de andre partene i byggeprosjektet hva som skal bygges. Den trenger ikke mikrometerpresisjonen til en ingeniørmodell. En modell der hver skrue er tegnet ned til gjengene, er svært detaljert, og denne detaljen bremser 3D-viseren for alle som åpner den.

Det detaljnivået kan forbli i modelleringsverktøyet. Mange modelleringsverktøy kan eksportere et objekt med lavere detaljnivå, for eksempel som en enkel boks i IFC-filen. I Revit reduserer et lavere detaljnivå i IFC-eksporten antallet trekanter drastisk, mens modellen ser nesten lik ut. Les mer om [innstillingen for detaljnivå i Revit IFC-eksport](https://support.catenda.com/nb/articles/4670341-revit-ifc-eksportmanual#level-of-detail).

Inntil en lettere revisjon lastes opp, hjelper strategiene under [Mange objekter](#many-objects) med å holde 3D-viseren responsiv.

## 3. **Punktskyer**

Hvis du bruker [fast punktstørrelse](https://intercom.help/bimsync-arena/nb/articles/5606625-punktskyer-i-catenda-hub#:~:text=Adaptive%20(default)%2C%20or-,Fixed%20size,-.%20The%20slider%20below), kan du oppleve lav fps når mange punkter er lastet inn. Du kan også oppleve at punkter tar lengre tid å laste når minnebudsjettet for systemet ditt er nådd. Punkter nærmest kameraet lastes først, så hvis du vil laste punkter på en bestemt plassering, er det bedre å navigere til den posisjonen og deretter slå på punktskyen, slik at den begynner å laste punkter der først. For å unngå at minnegrensen nås og fps synker, kan du senke [punktbudsjettet](https://intercom.help/bimsync-arena/nb/articles/5606625-punktskyer-i-catenda-hub#:~:text=with%20your%20PC.-,Point%20Budget%3A,-Using%20the%20viewer), slik at færre punkter lastes inn.

## 4. **Nettleserzoomskala**

Kontroller at zoomskalaen i nettleseren din er satt riktig, da en stor zoomskala kan gjøre noen menyer så store at andre blir skjult. Mens grafikk definert av bredde og høyde kan skaleres med nettleserzomen, kan grafikk som er definert av piksler bli mer pikslet når zoomskalaen økes. Liten zoomskala kan føre til at grafikk blir så liten at den blir usynlig, og nøyaktig visning av nedskalerte ressurser kan være mer krevende for enheten.
