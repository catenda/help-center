# Problemen met SSO-aanmelding oplossen

> Wat u moet controleren wanneer het aanmelden met de single sign-on (SSO) van een bedrijf eindigt in een fout, zoals een 500-fout of AADSTS700016, en een tekst voor het IT-team.

Deze problemen doen zich alleen voor bij personen die zich aanmelden met de single sign-on (SSO) van hun bedrijf. De meeste worden opgelost in de identity provider van het bedrijf, door het IT-team. Problemen met Catenda-wachtwoorden worden beschreven in [Aanmelden en wachtwoorden](https://support.catenda.com/nl/articles/10798891-inloggen-en-wachtwoorden).

## 1. **Problemen**

### 1.1 **500-fout na aanmelden**

Catenda Hub toont **Error [500]** direct nadat iemand zich met SSO heeft aangemeld. De identity provider heeft een e-mailadres verstuurd dat afwijkt van het e-mailadres van het Catenda-account van de persoon. Catenda vindt dan geen account met dat adres, waardoor de aanmelding stopt. De IT-beheerder van het bedrijf controleert welk e-mailadres de identity provider voor de persoon verstuurt.

![De pagina Error “500” met Terug naar vorige pagina, weergegeven na het aanmelden met SSO](https://raw.githubusercontent.com/catenda/help-center/main/images/a5qfgccs/01-500-error-after-signing-in.png)

### 1.2 **AADSTS700016**

Na de bedrijfsknop op de [aanmeldpagina van de add-on](https://github.com/catenda/help-center-ops/blob/content/content/202-account-management/106-add-on-sign-in-page/EN_add-on-sign-in-page-svy454s3.md) toont Microsoft de fout `AADSTS700016` met het bericht `Application with identifier 'https://auth.catenda.com/realms/hub' was not found in the directory`. Het Microsoft Entra ID van het bedrijf heeft geen enterprise application met die identifier in de tenant waarmee de persoon zich aanmeldt. De fout verschijnt voordat de aanmelding Catenda bereikt, dus deze is hetzelfde bij elke add-on die deze pagina gebruikt.

De aanmeldpagina van de add-on gebruikt een eigen enterprise application, los van die voor Catenda Hub, zoals beschreven in [Single sign-on (SSO)](https://support.catenda.com/nl/articles/18706830-single-sign-on-sso#setting-up-sso). De beheerder van het bedrijf controleert deze applicatie in Microsoft Entra ID:

- De identifier (Entity ID) is `https://auth.catenda.com/realms/hub`.
- De reply URL (ACS) is de URL van Catenda support.
- Deze staat in de tenant waarmee de personen zich aanmelden, wat per groep van bedrijven kan verschillen.
- De personen die zich aanmelden zijn toegewezen aan deze applicatie.

Totdat dit is opgelost, kunnen personen met een Catenda-wachtwoord zich aanmelden met hun gebruikersnaam en wachtwoord.

## 2. **Tekst om naar het IT-team te sturen**

Een gebruiker kan deze tekst kopiëren, invullen en naar het IT-team van het bedrijf sturen.

```
Onderwerp: Verzoek: aanmelden bij Catenda met ons bedrijfsaccount

Hallo,

Aanmelden bij Catenda met ons bedrijfsaccount eindigt in een fout. De melding die ik zie: [error message]

Afhankelijk van de fout moet het volgende in onze identity provider worden gecontroleerd:

[ ] Error [500] in Catenda Hub: het e-mailadres dat voor mijn account wordt verstuurd is het e-mailadres van mijn Catenda-account: [email address]
[ ] AADSTS700016: er bestaat een enterprise application (SAML) voor de aanmeldpagina van de add-on, los van die voor Catenda Hub
[ ] AADSTS700016: de identifier (Entity ID) is https://auth.catenda.com/realms/hub, en de reply URL (ACS) is de URL van Catenda support
[ ] AADSTS700016: de applicatie staat in de tenant waarmee wij ons aanmelden, en mijn account, of een groep waarin ik zit, is eraan toegewezen

Instructies voor het instellen van SSO:
https://support.catenda.com/nl/articles/18706830-single-sign-on-sso

Bedankt,
[Uw naam]
```
