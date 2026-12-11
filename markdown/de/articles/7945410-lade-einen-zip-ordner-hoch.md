# Zip-Datei / Dateistruktur hochladen

> Importieren Sie eine vollständige Ordnerstruktur in einem Schritt, indem Sie eine Zip-Datei hochladen. Eine einmal auf einem Computer vorbereitete oder aus Catenda heruntergeladene Struktur kann in jedem neuen Projekt erneut erstellt werden.

Mit Upload zip wird in einem Schritt eine vollständige Ordnerstruktur aus einer Zip-Datei erstellt. Eine einmal vorbereitete Struktur kann in jedem neuen Projekt oder Ordner erneut erstellt werden. Upload zip befindet sich im Aktionsmenü rechts neben der grünen +-Schaltfläche auf der [Seite „Dokumente“](https://support.catenda.com/de/articles/8204673-dokumentenseite).

![](https://raw.githubusercontent.com/catenda/help-center/main/images/q3fxr4yj/01-intro.png)

Catenda entpackt die Zip-Datei und erstellt deren Ordner, Unterordner und Dokumente im aktuell geöffneten Ordner.

## 1. **Zip-Datei vorbereiten**

Eine Zip-Datei für Upload zip kann auf einem Computer erstellt werden, indem die Ordner mitsamt allen Unterordnern und Dokumenten gezippt werden. Eine Struktur, die bereits in Catenda eingerichtet ist, kann ebenfalls als Zip-Datei heruntergeladen werden, wie unter [Ordnerstruktur kopieren](#copying-a-folder-structure) beschrieben. Dieselbe Zip-Datei kann beliebig oft hochgeladen werden, sodass jedes neue Projekt mit derselben Ordnerstruktur beginnt.

## 2. **Zip-Datei auswählen**

Nach dem Klicken auf das Menüelement "Zip hochladen" wird das folgende Dialogfeld geöffnet:

![](https://raw.githubusercontent.com/catenda/help-center/main/images/q3fxr4yj/02-selecting-a-zip-file.png)

Der Dateibrowser Ihres Systems sollte automatisch geöffnet werden. Wenn der Dateibrowser nicht geöffnet wurde oder ohne Auswahl einer Zip-Datei geschlossen wurde, können Sie ihn durch Klicken auf die Schaltfläche "Zip-Datei auswählen" erneut öffnen.

![](https://raw.githubusercontent.com/catenda/help-center/main/images/q3fxr4yj/03-selecting-a-zip-file.png)

Nach erfolgreicher Auswahl einer Zip-Datei auf Ihrem lokalen System sollten Sie den Namen der Zip-Datei wie unten dargestellt sehen und die Schaltfläche "Zip hochladen" wird dunkelgrün hervorgehoben.

![](https://raw.githubusercontent.com/catenda/help-center/main/images/q3fxr4yj/04-selecting-a-zip-file.png)

Wenn Sie keinen Ordner im Abschnitt "Dokumente" angegeben haben, wird angezeigt, dass der Inhalt in den Root-Ordner extrahiert wird. Dies bedeutet, dass Sie den Inhalt sehen, sobald Sie die Seite "Dokumente" öffnen. Es ist auch möglich, in Catenda zu einem Ordner zu navigieren und Ihre Zip-Datei dort hochzuladen, wenn die Dateistruktur dort angezeigt werden soll.

## 3. **Hochladen konfigurieren**

Die Einstellungen können für Elemente mit Namen in der Zip-Datei konfiguriert werden, die bereits an dem Ort vorhanden sind, an dem die Zip-Extraktion versucht, sie im Catenda-Projekt zu platzieren.

### 3.1 **Ordner**

Neue Ordner werden nur erstellt, wenn an dem Ort, an den die Zip-Datei einen Ordner extrahiert möchte, noch kein Ordner mit diesem Namen vorhanden ist. Alle Elemente in einem Ordner, für den bereits ein Ordner mit dem gleichen Namen vorhanden ist, werden in den vorhandenen Ordner mit dem gleichen Namen im Catenda-Projekt eingefügt.

### 3.2 **Dokumente**

Verschiedene Verhaltensweisen können dafür konfiguriert werden, wie die Extraktion der Zip-Datei funktioniert, wenn ein Dokument mit dem gleichen Namen wie die Datei in der Zip-Datei bereits am gleichen Ort vorhanden ist, an den die Zip-Datei versucht, es im Catenda-Projekt zu extrahieren.

![](https://raw.githubusercontent.com/catenda/help-center/main/images/q3fxr4yj/05-documents.png)

**Neue Revision erstellen - Standard** Wenn ein Dokument mit dem gleichen Namen am gleichen Ort vorhanden ist, an den die Zip-Datei versucht, eine Datei zu extrahieren, wird eine neue Revision in diesem Dokument erstellt.

**Überspringen und fortfahren** Wenn ein Dokument mit dem gleichen Namen am gleichen Ort vorhanden ist, an den die Zip-Datei versucht, eine Datei zu extrahieren, wird die Datei übersprungen und es wird keine neue Revision im Dokument erstellt.

### 3.3 **Status anwenden**

Wenn der Status-Workflow in Ihrem Projekt aktiviert wurde, können Sie konfigurieren, welchen Status neue Dokumente haben werden. Wenn Sie die Option "Neue Revision erstellen" wählen, wird der Status von Dokumenten, die eine neue Revision erhalten, automatisch geändert.

![](https://raw.githubusercontent.com/catenda/help-center/main/images/q3fxr4yj/06-apply-status.png)

Es ist nur möglich, zwischen freigegebenen Revisionsstatus zu wählen. Nach dem Hochladen finden Sie die freigegebenen Revisionen auf der Registerkarte "Arbeitsbereich" und können diese später veröffentlicht werden.

## 4. **Hochladen**

Nach dem Klicken auf "Zip hochladen" wird Ihre Zip-Datei hochgeladen

![](https://raw.githubusercontent.com/catenda/help-center/main/images/q3fxr4yj/07-uploading.png)

Sie können mit Catenda auf einer anderen Registerkarte arbeiten, während Sie auf das Ende des Hochladens warten.

**Erforderlicher Zugriff:** Schreibzugriff auf jeden der Orte, an denen Ordner und Dokumente erstellt werden Schreibzugriff auf Dokumentrevisionen, die hinzugefügt werden.

## 5. **Entpacken**

Nach dem Hochladen Ihrer Zip-Datei beginnt Catenda mit dem Entpacken Ihrer Zip-Datei. Während des Entpackens wird das folgende Menü unten links angezeigt:

![](https://raw.githubusercontent.com/catenda/help-center/main/images/q3fxr4yj/08-extracting.png)

Sie können dieses Menü beim Durchsuchen von Catenda offen lassen oder schließen, wenn Sie möchten. Sie könnten sogar den Browser während des Entpackungsprozesses ganz schließen. Die Zip-Datei wird im Hintergrund weiter entpackt. Wenn Sie Catenda auf einer anderen Registerkarte verwendet haben, während die Zip-Datei entpackt wird, sehen Sie, dass die Ordner, Dokumente und Revisionen an dem Ort, an dem Sie extrahiert haben, durch Aktualisieren der Seite angezeigt werden.

### 5.1 **Extraktion abgeschlossen**

Wenn das Entpacken der Zip-Datei abgeschlossen ist, wird im Dialogfeld "abgeschlossen" angezeigt.

![](https://raw.githubusercontent.com/catenda/help-center/main/images/q3fxr4yj/09-extraction-completed.png)

Klicken Sie auf "Details anzeigen", um zu sehen, welche Dateien extrahiert wurden. Sie können diese Details später unter "Meine Zip-Uploads" wie unten erläutert finden. Aktualisieren Sie die Seite, um alle hochgeladenen Dateien zu sehen.

### 5.2 **Benachrichtigung: Zip-Import abgeschlossen**

Wenn Sie das Dialogfeld, den Browser geschlossen oder die Seite aktualisiert haben, wird das Dialogfeld nicht mehr angezeigt. Sie erhalten auch eine Benachrichtigung, dass das Entpacken Ihrer Zip-Datei abgeschlossen ist. Auf diese Weise wissen Sie, wann Ihr Zip-Upload abgeschlossen ist, auch wenn Sie das Entpackungsdialogfeld nicht mehr sehen.

## 6. **Kopieren einer Ordnerstruktur**

Mit Upload zip können Sie auch eine Ordnerstruktur, die bereits in Catenda vorhanden ist, in einen anderen Ordner oder in ein anderes Projekt kopieren. Laden Sie dazu zunächst [den Ordner herunter](https://support.catenda.com/de/articles/4670258-herunterladen-von-dokumenten-und-ordnern): Er wird als zip-Datei mit allen Unterordnern und Dokumenten bereitgestellt. Öffnen Sie anschließend den Zielordner und laden Sie diese zip-Datei mit Upload zip hoch. Catenda erstellt die Ordner und Dokumente am neuen Speicherort erneut. Falls dort bereits ein Ordner oder Dokument mit demselben Namen vorhanden ist, entscheidet die [Upload-Konfiguration](#upload-configuration), was passiert.

Jedes kopierte Dokument startet am neuen Speicherort eine eigene Revisionshistorie.

## 7. **Das Größenlimit umgehen**

Mit dem Hochladen einer ZIP-Datei können Sie Dateien hochladen, die größer als 7 GB sind, da die ZIP-Datei die Datei komprimiert.

## 8. **Meine Zip-Uploads**

Die Option unter dem Zip-Upload im Aktionsmenü zeigt Ihnen einen Überblick über Ihre vorherigen Zip-Uploads. So können Zip-Importe mit den verschiedenen möglichen Status aussehen:

### 8.1 **Entpacken**

Während die Zip-Datei entpackt wird, erscheinen die extrahierten Dateien als Zeilen in der Dokumenttabelle.

![](https://raw.githubusercontent.com/catenda/help-center/main/images/q3fxr4yj/10-extracting.png)

**Abgeschlossen** Wenn der Zip-Import abgeschlossen ist, werden alle Dateien extrahiert.

![](https://raw.githubusercontent.com/catenda/help-center/main/images/q3fxr4yj/11-extracting.png)

### 8.2 **Zip-Importseite**

Klicken Sie auf einen Zip-Import, um weitere Informationen zum Importprozess anzuzeigen. Dies ist ein Beispiel für die Zip-Importseite eines abgeschlossenen Zip-Imports:

![](https://raw.githubusercontent.com/catenda/help-center/main/images/q3fxr4yj/12-zip-import-page.png)

Dies ist ein Beispiel für das rechte Menü der Zip-Importseite eines abgeschlossenen Zip-Imports:

![](https://raw.githubusercontent.com/catenda/help-center/main/images/q3fxr4yj/13-zip-import-page.png)

## 9. **Desktop Connector**

Mit dem [Catenda Desktop Connector](https://support.catenda.com/de/articles/8358861-catenda-desktop-connector) können Sie die neuesten Versionen von Dokumenten aus Ihrem lokalen System automatisch und regelmäßig in Catenda Hub hochladen. Der Desktop Connector ist dabei schneller als der reguläre Upload-Prozess und minimiert das Fehlerrisiko, da Dokumente Datei für Datei statt in einem großen Drag-and-Drop- oder Zip-Upload-Stapel hochgeladen werden.
