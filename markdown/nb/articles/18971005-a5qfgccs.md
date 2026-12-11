# Feilsøk SSO-pålogging

> Hva du bør sjekke når pålogging med bedriftens single sign-on (SSO) ender med en feil, for eksempel en 500-feil eller AADSTS700016, samt en tekst til IT-teamet.

Disse problemene oppstår bare for personer som logger på med bedriftens single sign-on (SSO). De fleste løses i bedriftens identitetsleverandør, av IT-teamet. Problemer med Catenda-passord beskrives i [Pålogging og passord](https://support.catenda.com/nb/articles/10798891-palogging-og-passord).

## 1. **Problemer**

### 1.1 **500-feil etter pålogging**

Catenda Hub viser **Error [500]** like etter at en person logger på med SSO. Identitetsleverandøren sendte en e-postadresse som avviker fra e-postadressen til personens Catenda-konto. Catenda finner derfor ingen konto med den adressen, og påloggingen stopper. Bedriftens IT-administrator kontrollerer hvilken e-postadresse identitetsleverandøren sender for personen.

![Feilsiden Error «500» med Tilbake til forrige side, vist etter pålogging med SSO](https://raw.githubusercontent.com/catenda/help-center/main/images/a5qfgccs/01-500-error-after-signing-in.png)

### 1.2 **AADSTS700016**

Etter å ha klikket på bedriftsknappen på [påloggingssiden for tilleggsprogrammer](https://github.com/catenda/help-center-ops/blob/content/content/202-account-management/106-add-on-sign-in-page/EN_add-on-sign-in-page-svy454s3.md), viser Microsoft feilen `AADSTS700016` med meldingen `Application with identifier 'https://auth.catenda.com/realms/hub' was not found in the directory`. Bedriftens Microsoft Entra ID har ingen bedriftsapplikasjon med den identifikatoren i tenanten som personen logger på med. Feilen oppstår før påloggingen når Catenda, så den er lik for alle tilleggsprogrammer som bruker denne siden.

Påloggingssiden for tilleggsprogrammer bruker sin egen bedriftsapplikasjon, atskilt fra den for Catenda Hub, som beskrevet i [Single sign-on (SSO)](https://support.catenda.com/nb/articles/18706830-single-sign-on-sso#setting-up-sso). Bedriftens administrator kontrollerer denne applikasjonen i Microsoft Entra ID:

- Identifikatoren (Entity ID) er `https://auth.catenda.com/realms/hub`.
- Svar-URL-en (ACS) er den som er gitt av Catenda support.
- Den finnes i tenanten som personene logger på med, og den kan variere innenfor en gruppe av selskaper.
- Personene som logger på, er tildelt den.

Inntil videre kan personer som har et Catenda-passord logge på med brukernavn og passord.

## 2. **Tekst til IT-teamet**

En bruker kan kopiere denne teksten, fylle den ut og sende den til bedriftens IT-team.

```
Subject: Forespørsel: pålogging til Catenda med bedriftskontoen vår

Hei,

Pålogging til Catenda med bedriftskontoen vår ender med en feil. Meldingen jeg ser: [error message]

Avhengig av feilen må følgende kontrolleres i identitetsleverandøren vår:

[ ] Error [500] i Catenda Hub: e-postadressen som sendes for kontoen min, er e-postadressen til Catenda-kontoen min: [email address]
[ ] AADSTS700016: en bedriftsapplikasjon (SAML) for påloggingssiden for tilleggsprogrammer finnes, atskilt fra den for Catenda Hub
[ ] AADSTS700016: identifikatoren (Entity ID) er https://auth.catenda.com/realms/hub, og svar-URL-en (ACS) er URL-en fra Catenda support
[ ] AADSTS700016: applikasjonen finnes i tenanten vi logger på med, og kontoen min, eller en gruppe jeg er i, er tildelt den

Instruksjoner for oppsett av SSO:
https://support.catenda.com/nb/articles/18706830-single-sign-on-sso

Takk,
[Your name]
```
