# Fehlerbehebung bei der SSO-Anmeldung

> Was zu prüfen ist, wenn die Anmeldung über das Single Sign-on (SSO) des Unternehmens mit einem Fehler endet, etwa einem 500-Fehler oder AADSTS700016, sowie ein Text für das IT-Team.

Diese Probleme treten nur bei Personen auf, die sich über das Single Sign-on (SSO) ihres Unternehmens anmelden. Die meisten davon werden vom IT-Team des Unternehmens beim Identity Provider behoben. Probleme mit Catenda-Passwörtern werden in [Anmeldung und Passwörter](https://support.catenda.com/de/articles/10798891-anmelden-und-passworter) beschrieben.

## 1. **Probleme**

### 1.1 **500-Fehler nach der Anmeldung**

Catenda Hub zeigt **Error [500]** direkt nach der Anmeldung über SSO an. Der Identity Provider hat eine E-Mail-Adresse gesendet, die von der E-Mail-Adresse des Catenda-Kontos der Person abweicht. Catenda findet daher kein Konto mit dieser Adresse, sodass die Anmeldung abbricht. Der IT-Administrator des Unternehmens prüft, welche E-Mail-Adresse der Identity Provider für die Person sendet.

![Die Seite Error „500“ mit der Schaltfläche Zurück zur vorherigen Seite, die nach der Anmeldung über SSO angezeigt wird](https://raw.githubusercontent.com/catenda/help-center/main/images/a5qfgccs/01-500-error-after-signing-in.png)

### 1.2 **AADSTS700016**

Nach dem Klick auf die Unternehmensschaltfläche auf der [Anmeldeseite für Add-ons](https://github.com/catenda/help-center-ops/blob/content/content/202-account-management/106-add-on-sign-in-page/EN_add-on-sign-in-page-svy454s3.md) zeigt Microsoft den Fehler `AADSTS700016` mit der Meldung `Application with identifier 'https://auth.catenda.com/realms/hub' was not found in the directory` an. Die Microsoft Entra ID des Unternehmens enthält im Mandanten, mit dem sich die Person anmeldet, keine Unternehmensanwendung mit dieser Kennung. Der Fehler tritt auf, bevor die Anmeldung Catenda erreicht, und ist daher bei jedem Add-on gleich, das diese Seite verwendet.

Die Anmeldeseite für Add-ons verwendet eine eigene Unternehmensanwendung, getrennt von der für Catenda Hub, wie in [Single Sign-on (SSO)](https://support.catenda.com/de/articles/18706830-single-sign-on-sso#setting-up-sso) beschrieben. Der Administrator des Unternehmens prüft diese Anwendung in Microsoft Entra ID:

- Die Kennung (Entity ID) lautet `https://auth.catenda.com/realms/hub`.
- Die Antwort-URL (ACS) ist die vom Catenda Support bereitgestellte.
- Sie befindet sich im Mandanten, über den sich die Personen anmelden. Dieser kann innerhalb einer Unternehmensgruppe abweichen.
- Die Personen, die sich anmelden, sind ihr zugewiesen.

Personen mit einem Catenda-Passwort melden sich in der Zwischenzeit mit Benutzername und Passwort an.

## 2. **Text für das IT-Team**

Ein Benutzer kann diesen Text kopieren, ausfüllen und an das IT-Team seines Unternehmens senden.

```
Betreff: Anfrage: Anmeldung bei Catenda mit unserem Unternehmenskonto

Hallo,

Die Anmeldung bei Catenda mit unserem Unternehmenskonto endet mit einem Fehler. Die Meldung, die ich sehe: [error message]

Je nach Fehler muss Folgendes in unserem Identity Provider geprüft werden:

[ ] Error [500] in Catenda Hub: Die für mein Konto gesendete E-Mail-Adresse ist die E-Mail-Adresse meines Catenda-Kontos: [email address]
[ ] AADSTS700016: Eine Unternehmensanwendung (SAML) für die Anmeldeseite für Add-ons existiert, getrennt von der für Catenda Hub
[ ] AADSTS700016: Deren Kennung (Entity ID) ist https://auth.catenda.com/realms/hub, und deren Antwort-URL (ACS) ist die URL vom Catenda Support
[ ] AADSTS700016: Die Anwendung befindet sich im Mandanten, mit dem wir uns anmelden, und mein Konto oder eine Gruppe, in der ich bin, ist ihr zugewiesen

Anleitung zur Einrichtung von SSO:
https://support.catenda.com/de/articles/18706830-single-sign-on-sso

Vielen Dank,
[Ihr Name]
```
