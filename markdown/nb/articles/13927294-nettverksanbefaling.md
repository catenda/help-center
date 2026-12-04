# Nettverksanbefaling

Konfigurasjonen av nettverket som systemet er koblet til, kan påvirke ytelsen du opplever på Catenda.

## 1. **Nettverkshastighet**

Kontroller kvaliteten på nettverket ditt, slik at forholdet mellom nedlasting og opplasting er omkring 1:10 eller høyere.

![](https://raw.githubusercontent.com/catenda/help-center/main/images/4f22q5zf/01-network-speed.png)

(denne nettverkstesten er et eksempel, ikke faktisk krav)

## 2. **Mellommenn og brannmur:**

Brukere som får tilgang til Catenda Hub bak en brannmur, mellomtjeneste eller annen formidler, må ha tilgang til følgende domener og porter for at applikasjonen skal fungere som den skal.

### 2.1 **Domener:**

(`*` betyr DNS-jokertegn og `.` er en domenenivåskiller, ikke behandle det nedenfor som regexer).

- Catenda-domener:
  - `catenda.com`
  - `*.catenda.com`
    - `webviewer.catenda.com`<br>Dette underdomenet må tillates i brannmuren for å se forhåndsvisningen av dokumenter på forhåndsvisningssiden for dokumenter.
    - `apps.catenda.com`<br>Dette underdomenet må tillates i brannmuren for å bruke [Catenda-appplattformen](https://github.com/catenda/help-center-ops/blob/article/catenda-app-platform/content/203-product-features/214-catenda-plugins-and-integrations/207-catenda-app-platform-applications/101-catenda-app-platform/EN_DRAFT_catenda-app-platform-4hx8vfem.md), som er vert for apper som fungerer sammen med Catenda Hub.
  - `*.*.catenda.com`

Vi oppfordrer deg til å bruke dette nye domenenavnet. Du burde ikke få problemer med flere underdomener som `*.*.*.catenda.com`, men hvis du gjør det, kan det være lettere å tillate alt fra `catenda.com`

**Vedlikeholdte domener** Følgende domener vil bli vedlikeholdt i overskuelig framtid, men ikke referert i teknisk litteratur.

- `bimsync.com`
- `*.bimsync.com`
- `*.*.bimsync.com`

**Tjenester** Catenda Hub bruker følgende tjenester:

- `*.google-analytics.com`
- `*.googletagmanager.com`
- `*.intercom.io`
- `*.intercomcdn.com`
- `*.sentry.io`
- `*.cloudfront.net`

**Office 365-redigering** Redigering av Word-, Excel- og PowerPoint-filer i Catenda Hub krever også følgende Microsoft-domener.

- `login.microsoftonline.com`<br>Pålogging med Microsoft 365-jobbkonto.
- `*.officeapps.live.com`<br>Redigeringsprogrammene for Word, Excel og PowerPoint.
- `*.office.com`
- `*.office.net`

**Plugins** Hvis du bare har til hensikt å bruke Catenda Hub gjennom ett av våre plugins, er disse de eneste domenene du trenger å tillate gjennom brannmuren din.

- For autentisering av plugins og integrasjoner
  - `hub.catenda.com`
  - `api.catenda.com`
  - `bimsync.com`
  - `api.bimsync.com`
- For bruk av plugin
  - Revit-plugin
    - [`https://revit.plugins.catenda.com`](https://revit.plugins.catenda.com)
    - [`https://revit.plugins.bimsync.com`](https://revit.plugins.bimsync.com)
  - Archicad-plugin
    - [`https://archicad.plugins.catenda.com`](https://archicad.plugins.catenda.com)
    - [`https://archicad.plugins.bimsync.com`](https://archicad.plugins.bimsync.com)
  - Navisworks-plugin
    - [`https://navisworks.plugins.catenda.com`](https://navisworks.plugins.catenda.com)
    - [`https://navisworks.plugins.bimsync.com`](https://navisworks.plugins.bimsync.com)
  - Tekla-plugin
    - [`https://tekla.plugins.catenda.com`](https://tekla.plugins.catenda.com)
    - [`https://tekla.plugins.bimsync.com`](https://tekla.plugins.bimsync.com)
- For Solibri, som synkroniserer saker og dokumenter<br>Andre [plugins og integrasjoner som synkroniserer saker eller dokumenter](https://support.catenda.com/nb/articles/8396532-catenda-plugins-og-integrasjoner) kan også trenge disse.
  - [`https://api.catenda.com/`](https://api.catenda.com/)<br>Saker via BCF, og dokumenter via OpenCDE.
  - [`https://hub.catenda.com/`](https://hub.catenda.com/)<br>Valg av dokumenter, som åpner Catenda Hub i nettleseren.
  - [`https://bcf.bimsync.com/`](https://bcf.bimsync.com/)<br>Saker, for tilkoblinger satt opp med den eldre adressen.
  - [`https://opencde.bimsync.com/`](https://opencde.bimsync.com/)<br>Dokumenter, for tilkoblinger satt opp med den eldre adressen.

## 3. **Portkonfigurasjon**

### 3.1 **Port 80**

Denne porten er valgfri, men anbefales for best mulig brukeropplevelse i nettleseren. Protokoll: TCP (Kun for hub.catenda.com og [www.hub.catenda.com](http://www.hub.catenda.com)) Klienter som forsøker å sende en forespørsel på port 80, blir omdirigert til å gjøre det tilsvarende krypterte kallet på port 443.

### 3.2 **Port 443**

Protokoll: TCP + UDP All Catenda Hub-trafikk er TLS-kryptert på denne porten. UDP er valgfritt, men anbefalt for best brukeropplevelse, da det tillater kompatible nettlesere og andre klienter å dra fordel av fremskritt i HTTP-protokollen, som HTTP/3 (tidligere QUIC) som vi utrulles på tvers av plattformen.
