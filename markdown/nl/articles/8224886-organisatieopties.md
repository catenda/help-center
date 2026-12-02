# Organisatieopties

Organisaties worden ingesteld door Catenda en hun opties worden gewijzigd door de Catenda-support. U kunt de volgende opties voor uw organisatie laten instellen. Deze opties gelden voor alle projecten die eigendom zijn van de organisatie.

## 1. **Profiel**

Neem contact op met de support via de zwarte chatknop naast uw profielfoto rechtsboven of via [support@catenda.com](mailto:support@catenda.com) als u de naam van uw organisatie wilt wijzigen.

## 2. **Plan**

Neem contact op met [sales@catenda.com](mailto:sales@catenda.com) voor vragen over uw abonnement. Uw abonnement bepaalt hoeveel projecten u tegelijkertijd binnen een organisatie kunt hebben. Uw abonnement bepaalt ook wanneer nieuwe projecten verlopen.

## 3. **Standaardinstellingen voor nieuwe projecten**

### 3.1 Optie voor documentdownload-titel

De optie voor de downloadtitel van documenten bepaalt welke bestandsnaam een gedownload bestand krijgt. U kunt het bestand zijn [revisienaam](https://support.catenda.com/nl/articles/8466850-kolommen-op-de-documentenpagina#h_01e7f2d654) laten behouden, of u kunt de naam van het document in Catenda gebruiken. Dit kan nuttig zijn in combinatie met de naamgevingsafspraak en om documenten met dezelfde naam te overschrijven, in plaats van elke keer een ander revisienummer te gebruiken.

De optie is een van de standaardwaarden voor nieuwe projecten. Wanneer de organisatie deze wijzigt, geldt de wijziging alleen voor projecten die daarna worden gemaakt. Bestaande projecten behouden de instelling die ze al hebben.

**Voorbeeld:** De naam van het project is _testproject._ Twee bestanden worden geüpload met elk twee revisies: _test01.pdf_ en _test02.pdf_ De namen van de documenten worden vervolgens gewijzigd in: _changed01.pdf_ en _changed02.pdf_

**Opties:** De onderstaande opties bepalen hoe deze twee bestanden worden genoemd wanneer u ze downloadt.

**Revision bestandsnaam** \<Revisienaam>.\<Extensie> _test01.pdf_ en _test02.pdf_

**Documenttitel** \<Documentnaam>.\<Extensie> _changed01.pdf_ en _changed02.pdf_

**Documenttitel met revisienummer** \<Documentnaam>\<Revisienummer>.\<Extensie> _changed01.pdf #2_ en _changed02.pdf #2_

**Projecttitel met Documenttitel en Revisienummer** \<Projectnaam>\<Documentnaam>\<Revisienummer>.\<Extensie> _testproject changed01.pdf #2_ en _testproject changed02.pdf #2_

### 3.2 Waar de optie van toepassing is

De optie is van toepassing wanneer u één bestand downloadt en wanneer u meerdere bestanden tegelijk downloadt. Het is van toepassing op Documenten die van de Documenten-sectie worden gedownload en op modellen die van de modellen-sectie worden gedownload. Het is ook van toepassing wanneer u op **Download collection** op de verzamelingenpagina klikt.

### 3.3 Uitzonderingen op de optie

Bij een paar downloads wordt de optie genegeerd.

**Openbare Koppelingen** Als u een verzameling met een openbare Koppeling deelt, downloadt de persoon die de Koppeling opent vanuit de Catenda Transfer-pagina. De bestanden die zij downloaden behouden altijd hun revisienaam.

**Annotatiebalk** Wanneer u downloadt vanuit het actiemenu in de annotatiebalk van de documentvoorvertoning, krijgt het bestand altijd de revisienaam, ongeacht de optie die is ingesteld. Als u **Opslaan als** in hetzelfde menu kiest, kunt u de bestandsnaam invoeren die u wilt.

### 3.4 Uitdagingen met de optie

Twee projecten in dezelfde organisatie kunnen hetzelfde bestand anders noemen. De optie is alleen een standaardwaarde voor nieuwe projecten, dus een project dat is gemaakt voordat de optie werd gewijzigd, behoudt zijn oude instelling.

Hetzelfde document kan ook verschillende namen krijgen, afhankelijk van waar u het downloadt. De annotatiebalk en openbare Koppelingen gebruiken altijd de revisienaam, terwijl de andere downloads de optie volgen.

Als u een optie kiest die de documentnaam gebruikt, is de bestandsnaam afhankelijk van de documentnaam in Catenda. Wanneer een nieuwe revisie wordt geüpload en de documentnaam niet wordt bijgewerkt, kan het gedownloade bestand informatie missen die in de revisienaam stond. Dit is de reden waarom sommige organisaties de **Revisiebestandsnaam**-optie behouden.

Met de optie **Revisiebestandsnaam** behoudt een bestand dat met een onduidelijke naam is geüpload die naam wanneer het wordt gedownload.

### 3.5 **Downloaden van geïnfecteerde Documenten**

Quarantaineafhandeling voor geïnfecteerde bestanden in eigendomprojjecten. Als een document als geïnfecteerd wordt gedetecteerd, kan het standaard worden gedownload. De gebruiker ontvangt een waarschuwing dat dit document een virus bevat. Er kan een optie per organisatie worden ingesteld zodat niemand, zelfs niet beheerders, geïnfecteerde documenten kan downloaden.

**Opties:** Waarschuwen bij downloaden - standaard downloaden blokkeren

## 4. **Leden**

Gebruikers kunnen als leden of eigenaren van een organisatie worden toegevoegd.

### 4.1 **Eigenaren**

Eigenaren van organisaties kunnen een overzicht van de organisatie zien in de [organisatietool](http://hub.catenda.com/orgs). In deze tool kunnen zij: projecten verplaatsen naar andere organisaties die zij beheren (archieven zijn vaak aparte organisaties); nieuwe projecten binnen de organisatie aanmaken als uw abonnement dit toestaat; projecten die eigendom zijn van de organisatie verwijderen; leden van de organisatie aan projecten toevoegen zonder ze uit te nodigen; gebruikers uitnodigen voor projecten van de organisatie zonder dat ze deel hoeven uit te maken van het project. Het wordt aanbevolen om het aantal organisatie-eigenaren beperkt te houden, omdat projecten niet vaak verplaatst hoeven te worden.

### 4.2 **Leden**

Leden van organisaties kunnen eenvoudig door organisatie-eigenaren aan de projecten van de organisatie worden toegevoegd.

## 5. **Projecteigenaar regels**

### 5.1 **Afdwingen dat alle gebruikers MFA vereisen**

Bedrijfsklanten kunnen het afdwingen van MFA aanvragen voor gebruikers die deelnemen aan hun projecten. Met deze optie moeten alle gebruikers MFA hebben ingesteld om deel te nemen aan projecten die eigendom zijn van uw organisatie. Een bedrijf met meerdere organisaties is het best af met het afdwingen van MFA voor al die organisaties, omdat een reeks projecten maar zo veilig is als de zwakste schakel.

### 5.2 **Interne SSO-gebruikers vereisen geen MFA**

Deze optie wordt samen met **Afdwingen dat alle gebruikers MFA vereisen** ingesteld. Personen die inloggen via [single sign-on (SSO)](https://support.catenda.com/nl/articles/18706830-single-sign-on-sso) op de eigen domeinen van de organisatie slaan dan Catenda MFA over en loggen in met de eigen inlogprocedure van de organisatie. Of voor die inlog MFA vereist is, wordt ingesteld in de eigen identity provider van de organisatie. Alle anderen gebruiken nog steeds Catenda MFA in de projecten van de organisatie.

### 5.3 **Vereisen dat niet-SSO-gebruikers MFA hebben**

Iedereen die inlogt met een Catenda-wachtwoord gebruikt Catenda MFA in de projecten van de organisatie. Iedereen die inlogt via SSO slaat Catenda MFA over en logt in met de eigen inlogprocedure van het bedrijf, of ze nu van de eigen domeinen van de organisatie komen of van een ander bedrijf. Deze optie past bij een organisatie waarvan de projecten personen van andere bedrijven bevatten die via de eigen SSO van hun bedrijf inloggen, zoals consultants of wederverkopers. Door deze optie te kiezen vertrouwt de organisatie erop dat elk bedrijf waarvan personen voor haar projecten worden uitgenodigd, MFA correct heeft ingesteld in de eigen identity provider. Of die bedrijven MFA vereisen, en hoe, is hun eigen beslissing.

Lees meer over [welke MFA-optie bij welke situatie past](https://support.catenda.com/nl/articles/18706830-single-sign-on-sso#sso-and-mfa).

### 5.4 **Functie voor openbaar delen uitschakelen**

Met deze optie kunt u de functie voor openbaar delen voor alle projecten in uw organisatie uitschakelen. Als deze optie is ingeschakeld, is het niet langer mogelijk om:

- [Openbare URL's voor opgeslagen views inschakelen](https://support.catenda.com/nl/articles/6423215-opgeslagen-views-korte-video).
- [Openbare URL's voor documentverzamelingen inschakelen](https://support.catenda.com/nl/articles/6344318-collectiespagina#h_c1e1a2a402).
- [Documentverzamelingen delen via e-mail](https://support.catenda.com/nl/articles/6344318-collectiespagina#h_c1e1a2a402).

### 5.5 **Beperkte SharePoint-toegang**

Met deze optie kunnen de [SharePoint-bibliotheken](https://support.catenda.com/nl/articles/5744548-sharepoint-bibliotheek#restricted-sharepoint-access) in de projecten van de organisatie met beperkte toegang worden verbonden. Deze optie is beschikbaar voor bedrijfsklanten. Catenda leest dan alleen de SharePoint-sites die de Microsoft 365-beheerder van het bedrijf aan Catenda heeft toegekend, in plaats van elke site die de maker van de bibliotheek kan lezen. De maker van de bibliotheek plakt de URL van de SharePoint-site in plaats van deze uit een lijst te kiezen. SharePoint-bibliotheken die waren verbonden voordat de optie werd ingesteld, worden door hun maker opnieuw verbonden.

## 6. **Functies per project**

Sommige functies worden voor één project ingeschakeld in plaats van voor de hele organisatie. Catenda-support schakelt ze in.

### 6.1 **Rapportpagina**

De [rapportpagina](https://support.catenda.com/nl/articles/12303098-rapportenpagina) is een On Demand-functie. Deze wordt ingeschakeld op verzoek van de organisatie die het project bezit, voor elk project, inclusief bouwprojecten.

### 6.2 **Sitebeheer**

Met sitebeheer voeg je de pagina's voor locatiestructuren en formulieren toe aan een project. Het is bedoeld voor co-creatiepartners, die helpen het te ontwikkelen, en voor personen die toegang hebben gekregen om het uit te proberen in een demoproject.

## 7. **Domeinen**

U kunt aanvragen dat een domein aan uw organisatie wordt toegevoegd. Als een domein bij uw organisatie is geregistreerd, wordt de optie "toevoegen van domein" weergegeven op de gebruikerspagina van uw organisatie in het [organisatiegebruikersvenster](http://hub.catenda.com/orgs). Hiermee kunt u gebruikers van uw organisatie aan uw projecten toevoegen zonder hen via [e-mailuitnodigingen](https://support.catenda.com/nl/articles/4670319-hoe-kan-ik-een-lid-uitnodigen) uit te nodigen. Als u een gebruiker van uw organisatie niet kunt vinden, is dit waarschijnlijk omdat ze nog geen Catenda-account hebben gemaakt en we ze niet in ons systeem hebben. Gebruikers van uw domein die nog geen account hebben, zullen op de [normale manier](https://support.catenda.com/nl/articles/4670319-hoe-kan-ik-een-lid-uitnodigen) moeten worden uitgenodigd, zodat zij het project kunnen verlaten en een account kunnen maken. Gebruikers van domeinen die niet zijn toegevoegd, moeten nog steeds met de reguliere [e-mailuitnodiging](https://support.catenda.com/nl/articles/4670319-hoe-kan-ik-een-lid-uitnodigen) worden uitgenodigd.
