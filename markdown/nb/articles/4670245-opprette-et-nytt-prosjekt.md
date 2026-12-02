# Opprette et nytt prosjekt

Hvis din gjeldende plan og tilgang tillater det, kan du opprette et nytt prosjekt ved å logge inn og på [prosjektsiden](https://support.catenda.com/nb/articles/4670260-kontoknapper), klikke på "Nytt prosjekt"-knappen eller gå til [siden for nytt prosjekt](https://hub.catenda.com/new-project).

Ellers, for å opprette et nytt prosjekt, kontakt Catenda-støtten på [support@catenda.com](mailto:support@catenda.com) eller via chat-knappen. Den sorte chat-knappen finnes øverst til høyre inne i Catenda Hub eller nederst til høyre på hjelpe-/hjemmesidene våre for å oppgradere planen din. Vi vil veilede deg gjennom opprettingen.

Dette er hvordan den nye prosjektsiden kan se ut:

![](https://raw.githubusercontent.com/catenda/help-center/main/images/bwrskh2q/01-intro.png)

## 1. **Velg eier**

Brukere med tilgang til enterprise-organisasjoner vil kunne opprette antallet prosjekter som planen deres tillater.

## 2. **Navn**

Navnet på prosjektet. Her er noen forslag til hva som kan legges til i prosjektnavnet:

### 2.1 **Tall**

Ofte brukes prosjektnummeret i begynnelsen av navnet. Tall foran navnet anbefales fordi prosjektene er sortert alfabetisk på prosjektsiden.

### 2.2 **Plassering**

Plassering er ofte nevnt i prosjektnavnet.

### 2.3 **Prosjekttype**

For eksempel en kontorbygg eller en skole.

### 2.4 **Prosjektfase**

Hvis det er flere faser for dette prosjektet, kan fasen legges til i prosjektnavnet.

## 3. **Tittel for dokumentnedlasting**

Hver organisasjon har en innstilling for dokumentnedlasting.

### 3.1 **Standard**

Innstillingen for dokumentnedlasting som et opprettet prosjekt mottar, er basert på innstillingen for dokumentnedlasting for nye prosjekter i organisasjonen den opprettes i. Nye organisasjoner har alternativet "Revisjonfilnavn" aktivert som standard. Dokumenter som lastes ned i prosjekter som opprettes i nye organisasjoner, får derfor revisjonsnavnet på den nedlastede revisjonen i filtittelen. Klikk [her](https://support.catenda.com/nb/articles/8224886-organisasjonsalternativer#h_5564d6602f) for å se andre alternativer som er tilgjengelige for organisasjoner.

### 3.2 **Nye prosjekter i konfigurerte organisasjoner**

Når innstillingen for dokumentnedlasting for nye prosjekter i en organisasjon endres, brukes denne innstillingen bare på nye prosjekter som opprettes i organisasjonen, og ikke for de eksisterende prosjektene. Det er derfor mulig at det finnes prosjekter i samme organisasjon med ulike innstillinger for dokumentnedlasting.

### 3.3 **Prosjekter opprettet fra et malprosjekt**

Dokumentnedlastingsinnstillingen for et nytt prosjekt er basert på organisasjonen det er opprettet i, ikke på malprosjektet. Den kopieres aldri fra malprosjektet, så det er ikke ett av alternativene når et malprosjekt brukes.

## 4. **On-demand-funksjoner**

Når et nytt prosjekt opprettes, er valgfrie funksjoner ikke aktivert som standard. Det er mulig å be om at følgende funksjon blir aktivert etter opprettelse av prosjekt:

[Rapporter-side](https://support.catenda.com/nb/articles/12303098-rapportsside)

## 5. **Velg et prosjekt for å bruke som mal**

Merk av for «Bruk et annet prosjekt som mal»-boksen for å arve innstillinger fra et annet prosjekt når du oppretter et nytt prosjekt. _Tilgang påkrevd:_ Prosjektmedlem

Dette er hvordan det kan se ut når et malprosjekt brukes:

![](https://raw.githubusercontent.com/catenda/help-center/main/images/bwrskh2q/02-select-a-project-to-use-as-template.png)

Elementer med en lysegrønn avmerkingsboks kopieres alltid og kan ikke fjernes. Merkelapper, milepæler, Teams og sakslister kopieres alltid fra malprosjektet. Elementer med en mørkegrønn avmerkingsboks er valgfrie og kan fjernes.

Noen elementer blir påkrevd når et annet element er merket av, som notatet over listen sier: «Elementer som kreves av ditt utvalg inkluderes automatisk og kan ikke fjernes.» For øyeblikket er den eneste avhengigheten på Gjennomgangsarbeidsflyten. Når Gjennomgangsarbeidsflyten er merket av, blir Dokumentstatuskonfigurasjonen og Saksmaler inkludert automatisk og vises i lysegrønt. Når Gjennomgangsarbeidsflyten er uavmerket, blir Dokumentstatuskonfigurasjonen og Saksmaler valgfrie og vises i mørkegrønt.

### 5.1 **Modeller (uten revisjoner)**

Modellene i malprosjektet kopieres uten revisjonene, slik at de er tomme og klare til å motta nye revisjoner. Dokumenter uten revisjoner som er koblet til disse modellene, kopieres sammen med dem. _Valg:_ Valgfritt

### 5.2 **Merkelapper**

Merkelappene fra malprosjektet kopieres, klare til å kobles til saker, modeller og dokumenter. Det er nyttig å ha de samme merkelappene i flere prosjekter for analyse med verktøy som Power BI. _Valg:_ Obligatorisk

### 5.3 **Milepæler (uten datoer)**

Milepælene fra malprosjektet kopieres uten datiene. Dette er nyttig når du oppretter et nytt prosjekt ved en faseskiftning som har de samme milepælene som den forrige. _Valg:_ Obligatorisk

### 5.4 **Teams (ingen medlemmer)**

Teams fra malprosjektet kopieres uten medlemmene, klare til å motta medlemmer. Tilgang i dokumentstrukturen distribueres også gjennom Teams. _Valg:_ Obligatorisk

### 5.5 **Sakslister (inkludert statuser og typer, men ingen saker)**

Sakslistene fra malprosjektet kopieres med statusene og typene, men uten saker, så de er satt opp og klare til å brukes for kommunikasjon. Lister kan ligge arkivert til de er klare til å brukes. _Valg:_ Obligatorisk

### 5.6 **Mappestruktur**

Navnene og strukturen til mappene i malprosjektet kopieres uten dokumentene. [Tomme dokumenter](https://support.catenda.com/nb/articles/18666755-handlinger-for-nye-elementer#h_9315fd3ce5) som ikke er koblet til en modell, kopieres heller ikke. Tomme dokumenter som er koblet til en modell, kopieres bare når **Modeller (uten revisjoner)** er valgt. _Tilgang kreves:_ Full tilgang til malprosjektet _Valg:_ Valgfritt

### 5.7 **Dokumentstatuskonfigurasjon**

Dokumentstatusene fra malprosjektet kopieres. Offentlige dokumentstatuser kan brukes til å følge fremdriften av et dokument. Utkast-dokumentstatuser kan brukes til gjennomganger. _Valg:_ Obligatorisk når Gjennomgangsarbeidsflyten er merket av, ellers valgfritt

### 5.8 **Tilgangstyring på sakslister og dokumenter**

Tilgangskontroll for mappestrukturen og sakslistene kopieres, for de av de to som er valgt.

Følgende er inkludert:

- Definert tilgang for «Teams"
- Andre tilgangsinnstillinger, for eksempel «Alle brukere» og «Eiere»

Følgende er ikke inkludert:

- Definert tilgang for "Brukere"

Når dette alternativet er uavmerket, får det nye prosjektet standardtilgangen i stedet. Det er standardtilgangen for roten av dokumentene, som finnes i dokumentinnstillingene, og standardtilgangen for standardsakslisten. _Tilgang påkrevd:_ Administrator eller eier av malprosjektet _Valg:_ Valgfritt

### 5.9 **Egendefinerte felt, navnekonvensjoner og QR-kode**

[Mappekonfigurasjonen](https://support.catenda.com/nb/articles/12302595-mappekonfigurasjon-dokumentinnstillinger) i malprosjektet kopieres: egendefinerte felt, navnekonvensjoner og innstillinger for QR-kodestempling. Egendefinerte felt kan vises i saker og brukes i navnekonvensjoner. _Valg:_ Valgfritt

### 5.10 **Saksmaler**

Saksmalene fra malprosjektet kopieres, slik at saker kan opprettes fra de samme malene i det nye prosjektet. _Valg:_ Obligatorisk når Gjennomgangsarbeidsflyten er merket av, ellers valgfritt

### 5.11 **Gjennomgangsflyter**

Gjennomgangsarbeidsflytene fra malprosjektet kopieres, slik at medlemmer kan begynne å sende inn gjennomgangsforespørsler uten at en arbeidsflyt blir opprettet først. Teams, dokumentstatuser og saksmaler som en arbeidsflyt bruker, kopieres sammen med den, slik at hver referanse i arbeidsflyten fortsatt fungerer i det nye prosjektet. Dette er grunnen til at det å merke av for Gjennomgangsarbeidsflyten gjør Dokumentstatuskonfigurasjonen og Saksmalene obligatoriske. _Valg:_ Valgfritt
