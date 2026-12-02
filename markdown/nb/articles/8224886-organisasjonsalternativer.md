# Organisasjonsalternativer

Organisasjoner settes opp av Catenda, og alternativene deres endres av Catenda support. Det er mulig å be om at følgende alternativer settes for organisasjonen din. Disse alternativene gjelder for alle prosjekter som eies av organisasjonen.

## 1. **Profil**

Kontakt support via den svarte chatknappen ved siden av profilbildet ditt øverst til høyre, eller på [support@catenda.com](mailto:support@catenda.com) hvis du ønsker å endre navnet på organisasjonen din.

## 2. **Plan**

Kontakt [sales@catenda.com](mailto:sales@catenda.com) for spørsmål om abonnementet ditt. Planen din bestemmer hvor mange prosjekter du kan ha til enhver tid i en organisasjon. Planen din bestemmer også når nye prosjekter utløper.

## 3. **Standarder for nye prosjekter**

### 3.1 Alternativ for dokumentnedlastingstittel

Alternativet for tittel ved nedlasting av dokument bestemmer hvilket filnavn en nedlastet fil får. Du kan la filen beholde sitt [revisjonsnavn](https://support.catenda.com/nb/articles/8466850-kolonner-pa-dokumentsiden#h_01e7f2d654), eller du kan bruke navnet på dokumentet i Catenda. Dette kan være nyttig sammen med navnekonvensjonen, og for å overskrive dokumenter som har samme navn i stedet for at et nytt revisjonsnummer brukes hver gang.

Alternativet er ett av standardalternativene for nye prosjekter. Når organisasjonen endrer det, gjelder endringen bare for prosjekter som opprettes etterpå. Eksisterende prosjekter beholder innstillingen de allerede har.

_Eksempel:_ Navnet på prosjektet er _testproject._ To filer lastes opp med to revisjoner hver: _test01.pdf_ og _test02.pdf_ Navnene på dokumentene blir deretter endret til: _changed01.pdf_ og _changed02.pdf_

_Alternativer:_ Alternativene nedenfor bestemmer hva disse to filene kalles når du laster dem ned.

_Revisjonsnavn_ \<Revisjonsnavn>.\<Filtype> _test01.pdf_ og _test02.pdf_

_Dokumenttittel_ \<Dokumentnavn>.\<Filtype> _changed01.pdf_ og _changed02.pdf_

_Dokumenttittel med revisjonsnummer_ \<Dokumentnavn>\<Revisjonsnummer>.\<Filtype> _changed01.pdf #2_ og _changed02.pdf #2_

_Prosjekttittel med dokumenttittel og revisjonsnummer_ \<Prosjektnavn>\<Dokumentnavn>\<Revisjonsnummer>.\<Filtype> _testproject changed01.pdf #2_ og _testproject changed02.pdf #2_

### 3.2 Hvor alternativet gjelder

Alternativet gjelder når du laster ned en enkelt fil og når du laster ned flere filer samtidig. Det gjelder for dokumenter som lastes ned fra Dokumenter-delen og for modeller som lastes ned fra Modeller-delen. Det gjelder også når du klikker **Last ned samling** på samlings-siden.

### 3.3 Unntak fra alternativet

Noen få nedlastinger ignorerer alternativet.

_Offentlige lenker_ Hvis du deler en samling med en offentlig lenke, laster personen som åpner lenken ned fra Catenda Transfer-siden. Filene de laster ned beholder alltid revisjonsnavnet sitt.

_Merknadsverktøylinje_ Når du laster ned fra handlingsmenyen i merknadverktøylinjen i forhåndsvisningen av dokumentet, får filen alltid revisjonsnavnet, uavhengig av hva alternativet er satt til. Hvis du velger **Lagre som** i samme meny, kan du skrive inn filnavnet du ønsker.

### 3.4 Utfordringer med alternativet

To prosjekter i samme organisasjon kan navngi samme fil forskjellig. Alternativet er bare en standard for nye prosjekter, så et prosjekt opprettet før alternativet ble endret beholder sin gamle innstilling.

Samme dokument kan også få forskjellige navn avhengig av hvor du laster det ned. Merknadverktøylinjen og offentlige lenker bruker alltid revisjonsnavnet, mens de andre nedlastingene følger alternativet.

Hvis du velger et alternativ som bruker dokumentnavnet, avhenger filnavnet av dokumentnavnet i Catenda. Når en ny revisjon lastes opp og dokumentnavnet ikke oppdateres, kan den nedlastede filen mangle informasjon som var i revisjonsnavnet. Dette er grunnen til at noen organisasjoner beholder alternativet **Revisjonsnavn**.

Med alternativet **Revisjonsnavn** beholder en fil som ble lastet opp med et uklart navn det navnet når den lastes ned.

### 3.5 **Nedlasting av infiserte dokumenter**

Karantenebehandling for infiserte filer i eide prosjekter. Hvis et dokument blir funnet infisert, kan det som standard lastes ned. Brukeren vil få en advarsel om at dette dokumentet inneholder et virus. Et alternativ kan settes per organisasjon som gjør at ingen, ikke engang administratorer, vil være i stand til å laste ned infiserte dokumenter.

_Alternativer:_ Varsle ved nedlasting - standard Blokker nedlasting

## 4. **Medlemmer**

Brukere kan legges til som medlemmer eller eiere av en organisasjon.

### 4.1 **Eiere**

Eiere av organisasjoner kan se en oversikt over organisasjonen i [organisasjonsverktøyet](http://hub.catenda.com/orgs). I dette verktøyet kan de: Flytte prosjekter til andre organisasjoner de eier (arkiver er ofte egne organisasjoner). Opprette nye prosjekter i organisasjonen hvis planen din tillater det. Slette prosjekter som eies av organisasjonen. Legge til organisasjonens medlemmer i prosjekter uten å invitere dem. Invitere brukere til organisasjonens prosjekter uten å måtte være med i prosjektet. Det anbefales at antallet eiere i organisasjonen holdes lavt, ettersom prosjekter ikke trenger å flyttes ofte.

### 4.2 **Medlemmer**

Medlemmer av organisasjoner kan enkelt legges til organisasjonenes prosjekter av organisasjoneiere.

## 5. **Prosjekteierregler**

### 5.1 **Krev at alle brukere bruker MFA**

Bedriftskunder kan be om håndheving av MFA for brukere som deltar i prosjektene deres. Med dette alternativet må alle brukere ha MFA satt opp for å bli med i prosjekter som eies av organisasjonen din. Et selskap med flere organisasjoner er best tjent med å håndheve MFA i alle, fordi et sett med prosjekter bare er like sikkert som det svakeste leddet.

### 5.2 **Interne SSO-brukere trenger ikke MFA**

Dette alternativet settes sammen med **Krev at alle brukere har MFA**. Personer som logger inn via [single sign-on (SSO)](https://support.catenda.com/nb/articles/18706830-single-sign-on-sso) på organisasjonens egne domener hopper da over Catenda MFA og logger inn med organisasjonens egen innloggingsprosedyre. Om innloggingen krever MFA, settes i organisasjonens egen identitetsleverandør. Alle andre bruker fortsatt Catenda MFA i organisasjonens prosjekter.

### 5.3 **Krev MFA for ikke-SSO-brukere**

Alle som logger inn med et Catenda-passord bruker Catenda MFA i organisasjonens prosjekter. Alle som logger inn via SSO hopper over Catenda MFA og logger inn med sitt eget selskaps innloggingsprosedyre, enten de er fra organisasjonens egne domener eller fra et annet selskap. Dette alternativet passer for en organisasjon der prosjektene inkluderer personer fra andre selskaper som logger inn via sitt eget selskaps SSO, for eksempel konsulenter eller videreselgere. Ved å velge det stoler organisasjonen på at hvert selskap hvis personer den inviterer til sine prosjekter har MFA satt opp korrekt i sin egen identitetsleverandør. Om disse selskapene krever MFA, og hvordan, er deres egen avgjørelse.

Les mer om [hvilket MFA-alternativ som passer til hvilken situasjon](https://support.catenda.com/nb/articles/18706830-single-sign-on-sso#sso-and-mfa).

### 5.4 **Deaktiver offentlig delingsfunksjon**

Dette alternativet lar deg deaktivere den offentlige delingsfunksjonen for alle prosjekter i organisasjonen din. Hvis dette alternativet er aktivert, vil det ikke lenger være mulig å:

- [Aktiver offentlige URL-er for bokmerker](https://support.catenda.com/nb/articles/6423215-offentlige-bokmerker-kort-video).
- [Aktiver offentlige URL-er for dokumentsamlinger](https://support.catenda.com/nb/articles/6344318-samlingside#h_c1e1a2a402).
- [Del dokumentsamlinger via e-post](https://support.catenda.com/nb/articles/6344318-samlingside#h_c1e1a2a402).

### 5.5 **Begrenset SharePoint-tilgang**

Dette alternativet lar [SharePoint-biblioteker](https://support.catenda.com/nb/articles/5744548-sharepoint-bibliotek#restricted-sharepoint-access) i organisasjonens prosjekter koble seg til med begrenset tilgang. Det er tilgjengelig for bedriftskunder. Catenda leser da bare de SharePoint-nettstedene som selskapets Microsoft 365-administrator har gitt tilgang til, i stedet for alle nettsteder biblioteksopprettesen kan lese. Biblioteksoppretteren limer inn URL-en til SharePoint-nettstedet i stedet for å velge det fra en liste. SharePoint-biblioteker som ble koblet til før alternativet ble satt, må kobles til på nytt av biblioteksoppretteren.

## 6. **Funksjoner per prosjekt**

Noen funksjoner aktiveres for ett enkelt prosjekt i stedet for for hele organisasjonen. Catenda support aktiverer dem.

### 6.1 **Rapportside**

[Rapportsiden](https://support.catenda.com/nb/articles/12303098-rapportsside) er en funksjon på forespørsel. Den aktiveres når organisasjonen som eier prosjektet ber om det, for alle prosjekter, også byggeprosjekter.

### 6.2 **Stedsadministrasjon**

Stedsadministrasjon legger til sider for stedsstrukturer og skjemaer i et prosjekt. Den er beregnet på samskapingspartnere, som hjelper til med å utvikle den, og på personer som har fått tilgang til å prøve den i et demoprosjekt.

## 7. **Domener**

Du kan be om at et domene legges til organisasjonen din. Hvis et domene har blitt registrert med organisasjonen din, vil alternativet "legg til fra domene" vises på brukersiden i organisasjonen din i [organisasjonsverktøyet](http://hub.catenda.com/orgs). Dette lar deg legge til brukere fra organisasjonen din til prosjektene dine uten å måtte invitere dem gjennom [e-postinvitasjoner](https://support.catenda.com/nb/articles/4670319-hvordan-kan-jeg-invitere-et-medlem). Hvis du ikke finner en bruker fra organisasjonen din, er det mest sannsynlig fordi de ikke har opprettet en Catenda-konto ennå og vi har dem ikke i systemet vårt. Brukere fra domenet ditt som ikke har kontoer ennå, må [inviteres](https://support.catenda.com/nb/articles/4670319-hvordan-kan-jeg-invitere-et-medlem) på vanlig måte slik at de kan bli med i prosjektet og lage en konto. Brukere fra domener som ikke har blitt lagt til, må fortsatt inviteres med den vanlige [e-postinvitasjonen](https://support.catenda.com/nb/articles/4670319-hvordan-kan-jeg-invitere-et-medlem).
