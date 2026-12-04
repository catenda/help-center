# Netwerkadvisering

De configuratie van het netwerk waarop het systeem is aangesloten, kan de prestaties van Catenda beïnvloeden.

## 1. **Netwerksnelheid**

Controleer de kwaliteit van uw netwerk, zodat de verhouding tussen Download en Upload ongeveer 1:10 of hoger is.

![](https://raw.githubusercontent.com/catenda/help-center/main/images/4f22q5zf/01-network-speed.png)

(deze netwerktest is een voorbeeld, geen werkelijke vereiste)

## 2. **Proxy's en firewall:**

Gebruikers die toegang hebben tot Catenda Hub achter een firewall, proxy of ander intermediair, hebben toegang nodig tot de volgende domeinen en poorten om de toepassing correct te laten functioneren.

### 2.1 **Domeinen:**

(`*` betekent DNS-wildcard en `.` is een domeinniveauscheiding, behandel het onderstaande niet als regex's).

- Catenda-domeinen:
  - `catenda.com`
  - `*.catenda.com`
    - `webviewer.catenda.com`<br>Dit subdomein moet in de firewall worden toegestaan om de preview van documenten op de documentpreviewpagina weer te geven.
    - `apps.catenda.com`<br>Dit subdomein moet in de firewall zijn toegestaan om het [Catenda app-platform](https://github.com/catenda/help-center-ops/blob/article/catenda-app-platform/content/203-product-features/214-catenda-plugins-and-integrations/207-catenda-app-platform-applications/101-catenda-app-platform/EN_DRAFT_catenda-app-platform-4hx8vfem.md) te kunnen gebruiken, dat apps host die naast Catenda Hub werken.
  - `*.*.catenda.com`

We raden u aan deze nieuwe domeinnaam te gebruiken. U zou geen problemen moeten ondervinden met meer subdomeinen zoals `*.*.*.catenda.com`, maar als dat wel het geval is, kan het gemakkelijker zijn om alles van `catenda.com` toe te staan

**Onderhouden domeinen** De volgende domeinen zullen in de nabije toekomst onderhouden worden, maar worden niet genoemd in technische literatuur.

- `bimsync.com`
- `*.bimsync.com`
- `*.*.bimsync.com`

**Services** Catenda Hub maakt gebruik van de volgende services:

- `*.google-analytics.com`
- `*.googletagmanager.com`
- `*.intercom.io`
- `*.intercomcdn.com`
- `*.sentry.io`
- `*.cloudfront.net`

**Office 365-bewerking** Voor het bewerken van Word-, Excel- en PowerPoint-bestanden in Catenda Hub zijn ook de volgende Microsoft-domeinen nodig.

- `login.microsoftonline.com`<br>Aanmelden met het werkaccount van Microsoft 365.
- `*.officeapps.live.com`<br>De editors voor Word, Excel en PowerPoint.
- `*.office.com`
- `*.office.net`

**Plugins** Als u Catenda Hub alleen via een van onze plugins wilt gebruiken, zijn dit de enige domeinen die u door uw firewall hoeft toe te staan.

- Voor authenticatie van plugins en integraties
  - `hub.catenda.com`
  - `api.catenda.com `
  - `bimsync.com`
  - `api.bimsync.com`
- Voor gebruik van plugin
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
- Voor Solibri, dat Topics en Documenten synchroniseert<br>Andere [plug-ins en integraties die Topics of Documenten synchroniseren](https://support.catenda.com/nl/articles/8396532-catenda-invoegtoepassingen-integraties) kunnen deze ook nodig hebben.
  - [`https://api.catenda.com/`](https://api.catenda.com/)<br>Topics via BCF, en Documenten via OpenCDE.
  - [`https://hub.catenda.com/`](https://hub.catenda.com/)<br>Documenten kiezen, waarmee Catenda Hub in de browser wordt geopend.
  - [`https://bcf.bimsync.com/`](https://bcf.bimsync.com/)<br>Topics, voor verbindingen die zijn ingesteld met het oudere adres.
  - [`https://opencde.bimsync.com/`](https://opencde.bimsync.com/)<br>Documenten, voor verbindingen die zijn ingesteld met het oudere adres.

## 3. **Poortconfiguratie**

### 3.1 **Poort 80**

Deze poort is optioneel maar wordt aanbevolen voor de beste gebruikerservaring in de browser. Protocol: TCP (alleen voor hub.catenda.com en [www.hub.catenda.com](http://www.hub.catenda.com)) Clients die een verzoek op poort 80 doen, worden doorgestuurd naar de gelijkwaardige versleutelde aanvraag op poort 443.

### 3.2 **Poort 443**

Protocol: TCP + UDP Al het Catenda Hub-verkeer is versleuteld met TLS op deze poort. UDP is optioneel, maar aanbevolen voor de beste gebruikerservaring, omdat het compatibele browsers en andere clients in staat stelt om voordeel te halen uit vooruitgang in het HTTP-protocol, zoals HTTP/3 (voorheen QUIC) dat we over het gehele platform uitrollen.
