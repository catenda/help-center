# Organisationsoptionen

Organisationen werden von Catenda eingerichtet, und ihre Optionen werden vom Catenda-Support geändert. Sie können die folgenden Optionen für Ihre Organisation anfordern. Diese Optionen gelten für alle Projekte, die der Organisation gehören.

## 1. **Profil**

Bitte wenden Sie sich an den Support über die schwarze Chat-Schaltfläche neben Ihrem Profilbild oben rechts oder unter [support@catenda.com](mailto:support@catenda.com), wenn Sie den Namen Ihrer Organisation ändern möchten.

## 2. **Plan**

Bitte wenden Sie sich bei Fragen zu Ihrem Tarif an [sales@catenda.com](mailto:sales@catenda.com). Ihr Tarif legt fest, wie viele Projekte Sie gleichzeitig in einer Organisation haben können. Ihr Tarif legt außerdem fest, wann neue Projekte ablaufen.

## 3. **Standards für neue Projekte**

### 3.1 Option für Dokumentdownload-Titel

Die Option für den Dokument-Download-Titel legt fest, welchen Dateinamen eine heruntergeladene Datei erhält. Sie können die Datei ihren [Revisionsnamen](https://support.catenda.com/de/articles/8466850-spalten-auf-der-dokumentseite#h_01e7f2d654) behalten lassen oder den Namen des Dokuments in Catenda verwenden. Dies kann in Kombination mit der Namenskonvention nützlich sein und um Dokumente mit demselben Namen zu überschreiben, anstatt jedes Mal mit einer anderen Revisionsnummer.

Die Option ist eine der Standardeinstellungen für neue Projekte. Wenn die Organisation sie ändert, gilt die Änderung nur für später erstellte Projekte. Vorhandene Projekte behalten die Einstellung, die sie bereits haben.

**Beispiel:** Der Name des Projekts ist _testproject._ Zwei Dateien werden mit je zwei Versionen hochgeladen: _test01.pdf_ und _test02.pdf_ Die Namen der Dokumente werden dann geändert in: _changed01.pdf_ und _changed02.pdf_

**Optionen:** Die folgenden Optionen bestimmen, wie diese zwei Dateien beim Download heißen.

**Revisionsdateiname** \<Revisionsname>.\<Erweiterung> _test01.pdf_ und _test02.pdf_

**Dokumenttitel** \<Dokumentname>.\<Erweiterung> _changed01.pdf_ und _changed02.pdf_

**Dokumenttitel mit Revisionsnummer** \<Document name>\<Revision number>.\<Extension> _changed01.pdf #2_ und _changed02.pdf #2_

**Projekttitel mit Dokumenttitel und Revisionsnummer** \<Project name>\<Document name>\<Revision number>.\<Extension> _testproject changed01.pdf #2_ und _testproject changed02.pdf #2_

### 3.2 Wo die Option gilt

Die Option gilt, wenn Sie eine einzelne Datei herunterladen und wenn Sie mehrere Dateien gleichzeitig herunterladen. Sie gilt für Dokumente, die aus dem Dokumentbereich heruntergeladen werden, und für Modelle, die aus dem Modellbereich heruntergeladen werden. Sie gilt auch, wenn Sie auf der Seite Sammlungen auf **Sammlung herunterladen** klicken.

### 3.3 Ausnahmen zur Option

Einige Downloads ignorieren die Option.

**Öffentliche Links** Wenn Sie eine Sammlung mit einem öffentlichen Link freigeben, lädt die Person, die den Link öffnet, von der Catenda-Übertragungsseite herunter. Die Dateien, die sie herunterladen, behalten immer ihren Revisionsnamen.

**Anmerkungssymbolleiste** Wenn Sie aus dem Aktionsmenü in der Anmerkungssymbolleiste der Dokumentvorschau herunterladen, erhält die Datei immer den Revisionsnamen, unabhängig davon, wie die Option eingestellt ist. Wenn Sie im selben Menü **Speichern unter** wählen, können Sie den gewünschten Dateinamen eingeben.

### 3.4 Herausforderungen mit der Option

Zwei Projekte in derselben Organisation können dieselbe Datei unterschiedlich benennen. Die Option ist nur eine Standardeinstellung für neue Projekte, daher behält ein Projekt, das erstellt wurde, bevor die Option geändert wurde, seine alte Einstellung.

Das gleiche Dokument kann je nachdem, wo Sie es herunterladen, unterschiedliche Namen erhalten. Die Anmerkungssymbolleiste und öffentliche Links verwenden immer den Revisionsnamen, während die anderen Downloads der Option folgen.

Wenn Sie eine Option wählen, die den Dokumentnamen verwendet, hängt der Dateiname vom Dokumentnamen in Catenda ab. Wenn eine neue Revision hochgeladen wird und der Dokumentname nicht aktualisiert wird, kann die heruntergeladene Datei Informationen vermissen, die im Revisionsnamen waren. Deshalb behalten einige Organisationen die Option **Revisionsdateiname**.

Mit der Option **Revisionsdateiname** behält eine Datei, die mit einem unklar benannten Namen hochgeladen wurde, diesen Namen beim Herunterladen.

### 3.5 **Download von infizierten Dokumenten**

Quarantäne-Handling für infizierte Dateien in Projekten im Besitz der Organisation. Wenn ein Dokument als infiziert befunden wird, kann es standardmäßig heruntergeladen werden. Der Benutzer erhält eine Warnung, dass dieses Dokument ein Virus enthält. Eine Option kann pro Organisation festgelegt werden, die dazu führt, dass niemand, nicht einmal Administratoren, infizierte Dokumente herunterladen kann.

**Optionen:** Beim Download warnen - Standard: Download blockieren

## 4. **Mitglieder**

Benutzer können als Mitglieder oder Inhaber einer Organisation hinzugefügt werden.

### 4.1 **Inhaber**

Eigentümer einer Organisation können im [Organisationswerkzeug](http://hub.catenda.com/orgs) eine Übersicht über die Organisation sehen. In diesem Werkzeug können sie: Projekte in andere Organisationen verschieben, die ihnen gehören (Archive sind oft eigene Organisationen). Neue Projekte innerhalb der Organisation erstellen, sofern Ihr Tarif das zulässt. Der Organisation gehörende Projekte löschen. Organisationsmitglieder ohne Einladung zu Projekten hinzufügen. Benutzer ohne Projektmitgliedschaft zu Organisationsprojekten einladen. Es wird empfohlen, nur wenige Eigentümer einer Organisation zu haben, da Projekte nicht häufig verschoben werden müssen.

### 4.2 **Mitglieder**

Mitglieder von Organisationen können leicht von Organisationsinhabern zu den Projekten der Organisation hinzugefügt werden.

## 5. **Projektinhaber-Regeln**

### 5.1 **Erzwingen, dass alle Benutzer MFA benötigen**

Unternehmenskunden können die Durchsetzung von MFA für Benutzer anfordern, die an ihren Projekten teilnehmen. Mit dieser Option müssen alle Benutzer MFA eingerichtet haben, um Projekten beizutreten, die Ihrer Organisation gehören. Ein Unternehmen mit mehreren Organisationen profitiert am besten davon, MFA für alle durchzusetzen, da ein Satz von Projekten nur so sicher ist wie sein schwächstes Glied.

### 5.2 **Interne SSO-Benutzer benötigen kein MFA**

Diese Option wird zusammen mit **Erzwingen, dass alle Benutzer MFA benötigen** festgelegt. Personen, die sich über [Single Sign-on (SSO)](https://support.catenda.com/de/articles/18706830-single-sign-on-sso) auf den eigenen Domänen der Organisation anmelden, überspringen dann die Catenda-MFA und melden sich mit dem eigenen Anmeldeverfahren der Organisation an. Ob diese Anmeldung eine MFA erfordert, wird im eigenen Identitätsanbieter der Organisation festgelegt. Alle anderen verwenden in den Projekten der Organisation weiterhin die Catenda-MFA.

### 5.3 **Nicht-SSO-Benutzer benötigen MFA**

Alle, die sich mit einem Catenda-Passwort anmelden, verwenden in den Projekten der Organisation die Catenda-MFA. Alle, die sich über SSO anmelden, überspringen die Catenda-MFA und melden sich mit dem eigenen Anmeldeverfahren ihres Unternehmens an, unabhängig davon, ob sie von den eigenen Domänen der Organisation oder von einem anderen Unternehmen stammen. Diese Option eignet sich für eine Organisation, deren Projekte Personen aus anderen Unternehmen umfassen, die sich über das SSO ihres eigenen Unternehmens anmelden, etwa Berater oder Wiederverkäufer. Mit dieser Auswahl vertraut die Organisation darauf, dass jedes Unternehmen, dessen Personen sie zu ihren Projekten einlädt, MFA in seinem eigenen Identitätsanbieter korrekt eingerichtet hat. Ob diese Unternehmen MFA verlangen und wie, liegt in deren eigener Entscheidung.

Weitere Informationen dazu, [welche MFA-Option zu welcher Situation passt](https://support.catenda.com/de/articles/18706830-single-sign-on-sso#sso-and-mfa).

### 5.4 **Öffentliche Sharing-Funktion deaktivieren**

Mit dieser Option können Sie die öffentliche Sharing-Funktion für alle Projekte in Ihrer Organisation deaktivieren. Wenn diese Option aktiviert ist, ist es nicht mehr möglich:

- [Öffentliche URLs für Lesezeichen aktivieren](https://support.catenda.com/de/articles/6423215-offentliche-lesezeichen-kurzvideo).
- [Öffentliche URLs für Dokumentensammlungen aktivieren](https://support.catenda.com/de/articles/6344318-sammlungsseite#h_c1e1a2a402).
- [Dokumentensammlungen per E-Mail teilen](https://support.catenda.com/de/articles/6344318-sammlungsseite#h_c1e1a2a402).

### 5.5 **Eingeschränkter SharePoint-Zugriff**

Diese Option ermöglicht es, dass [SharePoint-Bibliotheken](https://support.catenda.com/de/articles/5744548-sharepoint-bibliothek#restricted-sharepoint-access) in den Projekten der Organisation mit eingeschränktem Zugriff verbunden werden. Sie ist für Unternehmenskunden verfügbar. Catenda liest dann nur die SharePoint-Sites, die der Microsoft-365-Administrator des Unternehmens freigegeben hat, statt aller Sites, die der Ersteller der Bibliothek lesen kann. Der Ersteller der Bibliothek fügt die URL der SharePoint-Site ein, anstatt sie aus einer Liste auszuwählen. SharePoint-Bibliotheken, die verbunden wurden, bevor die Option festgelegt wurde, müssen von ihrem Ersteller erneut verbunden werden.

## 6. **Funktionen pro Projekt**

Einige Funktionen werden für ein einzelnes Projekt statt für die gesamte Organisation aktiviert. Der Catenda-Support aktiviert sie.

### 6.1 **Berichtsseite**

Die [Berichtsseite](https://support.catenda.com/de/articles/12303098-berichterstattungsseite) ist eine On-Demand-Funktion. Sie wird auf Anfrage der Organisation, der das Projekt gehört, für beliebige Projekte aktiviert, einschließlich Bauprojekte.

### 6.2 **Standortverwaltung**

Die Standortverwaltung fügt einem Projekt die Seiten für Standortstrukturen und Formulare hinzu. Sie ist für Co-Creation-Partner gedacht, die bei deren Entwicklung helfen, sowie für Personen, denen Zugang gewährt wurde, um sie in einem Demoprojekt auszuprobieren.

## 7. **Domänen**

Sie können anfordern, dass eine Domäne zu Ihrer Organisation hinzugefügt wird. Wenn eine Domäne bei Ihrer Organisation registriert wurde, wird die Option "Aus Domäne hinzufügen" auf der Benutzerseite Ihrer Organisation im [Organisations-Tool](http://hub.catenda.com/orgs) angezeigt. Dies ermöglicht es Ihnen, Benutzer aus Ihrer Organisation zu Ihren Projekten hinzuzufügen, ohne sie über [E-Mail-Einladungen](https://support.catenda.com/de/articles/4670319-wie-kann-ich-ein-mitglied-einladen) einladen zu müssen. Wenn Sie einen Benutzer aus Ihrer Organisation nicht finden, liegt dies höchstwahrscheinlich daran, dass diese Person noch kein Catenda-Konto erstellt hat und wir diese Person nicht in unserem System haben. Benutzer aus Ihrer Domäne, die noch keine Konten haben, müssen auf reguläre Weise [eingeladen](https://support.catenda.com/de/articles/4670319-wie-kann-ich-ein-mitglied-einladen) werden, damit sie dem Projekt beitreten und ein Konto erstellen können. Benutzer aus Domänen, die nicht hinzugefügt wurden, müssen immer noch mit der regulären [E-Mail-Einladung](https://support.catenda.com/de/articles/4670319-wie-kann-ich-ein-mitglied-einladen) eingeladen werden.
