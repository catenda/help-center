# 3D-Viewer-Optimierung

Catenda Hub ist so optimiert, dass die meisten Modelle im 3D-Viewer flüssig laufen. Große Projekte, sehr detaillierte Modelle und Punktwolken können den Computer dennoch stark belasten. Die Strategien in diesem Artikel sorgen in diesen Fällen dafür, dass der 3D-Viewer schnell und reaktionsschnell bleibt.

## 1. **Viele Objekte**

Natürlich bedeutet das Laden weniger Modelle auch weniger Objekte und damit eine bessere Leistung. Das Aktivieren der [inkrementellen Darstellung](https://intercom.help/bimsync-arena/de/articles/5784718-3d-viewer-einstellungen#:~:text=Incremental%20rendering%3A) beschleunigt das Drehen um Modelle mit vielen Geometrien, da beim Drehen nicht alle Objekte geladen sein müssen. Als letzten Schritt können Sie eine [Abfrage](https://intercom.help/bimsync-arena/de/articles/4854514-abfragen) des Abschnitts erstellen, in dem Sie arbeiten. Wenn Sie einen Teil des Modells abschneiden, sind die Objekte normalerweise weiterhin im Speicher und nur ausgeblendet. Mit einer Abfrage werden diese Objekte vollständig entfernt, wodurch sich das Modell leichter bearbeiten lässt. Beachten Sie, dass Sie mit Abfragen keine Eigenschaftsbibliotheken verwenden können, da nicht alle Objekte geladen sind.

## 2. **Schwere Objekte**

Jede Oberfläche in einem 3D-Modell wird als Dreiecke dargestellt. Ein detailliertes Objekt, etwa ein Treppengeländer oder eine gekrümmte Fassadenplatte, kann Hunderttausende davon enthalten. Schon einige wenige solcher Objekte können die Navigation im gesamten Modell verlangsamen.

Zwei Skripte für die Browserkonsole zeigen, wo sich die Dreiecke befinden. Beide lesen die Modelle aus, die gerade im 3D-Viewer geladen sind.

### 2.1 **Browser-Konsole öffnen**

1. Öffnen Sie die Modelle im 3D-Viewer.
1. Drücken Sie **F12** (**Cmd+Option+I** auf einem Mac), um die Entwicklertools des Browsers zu öffnen, und wählen Sie die Registerkarte **Console** aus.
1. Fügen Sie das Skript ein und drücken Sie **Enter**.

> **Hinweis:** Die Konsole akzeptiert ein eingefügtes Skript möglicherweise erst, nachdem sie freigeschaltet wurde. Zum Freischalten geben Sie `allow pasting` manuell in die Konsole ein, drücken **Enter** und fügen das Skript erneut ein.

### 2.2 **Dreiecke zählen**

Dieses Skript summiert die Dreiecke aller geladenen Objekte und gibt die Gesamtzahl in der Konsole aus. Es zählt alle geladenen Modelle zusammen. Um Modelle zu vergleichen, laden Sie daher jeweils ein Modell und führen Sie das Skript für jedes einzeln aus.

```
triangles = 0
$('#viewer').viewer("each", function(id) {
$(this).viewer("objectInfo", id, function(info) {
  triangles += info[0].triangleCount
});
})
console.log("Gesamtzahl der Dreiecke =  "  + triangles);
```

### 2.3 **Die schwersten Objekte finden**

Dieses Skript findet die Objekte mit mehr als 80.000 Dreiecken und zeigt genau an, um welche Objekte es sich handelt. Es gibt die ID und die Dreieckszahl jedes Objekts in der Konsole aus. Außerdem blendet es alle anderen Objekte aus und bewegt die Kamera zu den gefundenen Objekten, sodass nur die schweren Objekte im Blick bleiben. Um einen anderen Grenzwert zu verwenden, ändern Sie die Zahl in der ersten Zeile, `big = 80000`.

```
big = 80000;
biggies = [];
$('#viewer').viewer("each", function(id) {
$(this).viewer("objectInfo", id, function(info) {
  if (info[0].triangleCount >big) {
    console.log("ID " + info[0].id + " Dreieckszahl = " + info[0].triangleCount);
    biggies.push(info[0].id);
  } 
});
})
$('#viewer').viewer('hideAll').viewer('show', biggies);
$('#viewer').viewer('lookAt', biggies);
$('#viewer').viewer('select', bimsync.selection);
```

### 2.4 **Anzahl der Dreiecke reduzieren**

Ein IFC-Modell ist in der Regel ein Austauschmodell. Es zeigt den anderen Beteiligten im Bauprojekt, was gebaut werden muss. Es benötigt nicht die Mikrometergenauigkeit eines Ingenieurmodells. Ein Modell, in dem jede Schraube bis zum Gewinde gezeichnet ist, ist sehr detailliert, und diese Detailtiefe verlangsamt den 3D-Viewer für alle, die es öffnen.

Dieser Detailgrad kann im Autorenwerkzeug bleiben. Viele Autorenwerkzeuge können Objekte mit einem geringeren Detailgrad exportieren, zum Beispiel als einfachen Quader in der IFC-Datei. In Revit verringert ein geringerer Detailgrad beim IFC-Export die Anzahl der Dreiecke drastisch, während das Modell nahezu gleich aussieht. Weitere Informationen finden Sie unter [der Einstellung für den Detailgrad beim Revit-IFC-Export](https://support.catenda.com/de/articles/4670341-revit-ifc-export-handbuch#level-of-detail).

Bis eine schlankere Revision hochgeladen wird, helfen die Strategien unter [Viele Objekte](#many-objects), dass der 3D-Viewer reaktionsschnell bleibt.

## 3. **Punktwolken**

Wenn Sie [feste Punktgröße](https://intercom.help/bimsync-arena/de/articles/5606625-punktwolken-in-catenda-hub#:~:text=Adaptive%20(default)%2C%20or-,Fixed%20size,-.%20The%20slider%20below) verwenden, kann es zu niedrigen fps kommen, sobald viele Punkte geladen wurden. Außerdem kann das Laden von Punkten länger dauern, wenn das Speicherbudget Ihres Systems erreicht ist. Punkte, die der Kamera am nächsten sind, werden zuerst geladen. Wenn Sie Punkte an einer bestimmten Stelle laden möchten, navigieren Sie daher zuerst zu dieser Position und aktivieren Sie dann die Punktwolke, damit dort zuerst Punkte geladen werden. Um das Erreichen des Speicherlimits und niedrigere fps zu vermeiden, können Sie das [Punktbudget](https://intercom.help/bimsync-arena/de/articles/5606625-punktwolken-in-catenda-hub#:~:text=with%20your%20PC.-,Point%20Budget%3A,-Using%20the%20viewer) senken, sodass weniger Punkte geladen werden.

## 4. **Browser-Zoomfaktor**

Stellen Sie sicher, dass der Zoomfaktor Ihres Browsers korrekt eingestellt ist, da ein großer Zoomfaktor einige Menüs so groß machen kann, dass andere verborgen sind. Während Grafiken, die durch Breite und Höhe definiert sind, mit dem Browser-Zoomfaktor skaliert werden können, können Grafiken, die durch Pixel definiert sind, pixeliger werden, wenn der Zoomfaktor erhöht wird. Ein kleiner Zoomfaktor kann dazu führen, dass Grafiken so klein werden, dass sie unsichtbar sind, und das genaue Anzeigen herunterskalierter Ressourcen kann das Gerät stärker beanspruchen.
