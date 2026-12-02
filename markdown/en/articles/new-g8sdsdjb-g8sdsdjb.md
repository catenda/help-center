# Troubleshoot Office 365 editing in Catenda

> What the error messages mean when a Word, Excel or PowerPoint file in Catenda Hub cannot be edited, and a text to send to the organization's IT team.

Editing a Word, Excel or PowerPoint file in Catenda Hub needs the user's Microsoft 365 account. When editing does not work, the message the user sees says why. Most of these are settled by the organization's IT team, as described in [Allow Office 365 editing in Catenda](https://github.com/catenda/help-center-ops/blob/article/entra-id/content/203-product-features/214-catenda-plugins-and-integrations/219-microsoft-office-365/101-allow-office-365-editing-in/EN_DRAFT_allow-office-365-editing-in-ph4b6g8g.md).

## 1. **Error messages**

### 1.1 **Need admin approval**

Users in the organization may not approve apps themselves. An administrator approves the app as described in [Approve for the whole organization](https://github.com/catenda/help-center-ops/blob/article/entra-id/content/203-product-features/214-catenda-plugins-and-integrations/219-microsoft-office-365/101-allow-office-365-editing-in/EN_DRAFT_allow-office-365-editing-in-ph4b6g8g.md#approve-for-the-whole-organization).

### 1.2 **AADSTS50105**

The app is limited to specific users, and this user is not one of them. An administrator adds the user, or a group they are in, as described in [Limit to specific users or groups](https://github.com/catenda/help-center-ops/blob/article/entra-id/content/203-product-features/214-catenda-plugins-and-integrations/219-microsoft-office-365/101-allow-office-365-editing-in/EN_DRAFT_allow-office-365-editing-in-ph4b6g8g.md#limit-to-specific-users-or-groups).

### 1.3 **The file opens read-only**

The user's Microsoft 365 license does not include editing in the Office apps on the web, or the user can only view the file in Catenda Hub. The licenses that can edit are listed under [Requirements](https://github.com/catenda/help-center-ops/blob/article/entra-id/content/203-product-features/214-catenda-plugins-and-integrations/219-microsoft-office-365/101-allow-office-365-editing-in/EN_DRAFT_allow-office-365-editing-in-ph4b6g8g.md#requirements).

### 1.4 **Blank screen or sign-in loop**

The browser blocks what the editor needs. Allow third-party cookies for `*.office.com`, `*.catenda.com` and `login.microsoftonline.com`, and turn off pop-up and ad blockers for Catenda. A firewall or proxy can also block the editor. The Microsoft domains the editor needs are listed with the [other domains Catenda Hub needs](https://support.catenda.com/en/articles/13927294-network-recommendation#domains).

### 1.5 **AADSTS7000112**

Sign-in is turned off for the app in the organization's Microsoft Entra ID. An administrator turns it back on as described in [Turn sign-in back on](https://github.com/catenda/help-center-ops/blob/article/entra-id/content/206-frequently-asked-questions/203-product-features-faq/205-plugins-and-integrations-faq/103-catenda-and-microsoft-entra/EN_DRAFT_catenda-and-microsoft-entra-1r28rgm2.md#turn-sign-in-back-on).

## 2. **Text to send to the IT team**

A user who cannot edit can copy this text, fill it in and send it to their organization's IT team.

```
Subject: Approval request: Catenda Hub Office Integration

Hi,

I am trying to edit Word, Excel and PowerPoint files inside Catenda Hub, but our Microsoft 365 settings block it. The message I see is:

[ ] "Need admin approval": the app needs to be approved for our organization
[ ] "AADSTS50105": my account needs to be assigned to the app
[ ] "AADSTS7000112": sign-in to the app is turned off for our organization
[ ] The file opens read-only: my license may not include editing in the Office apps on the web

About the app:
- Name: Catenda Hub Office Integration
- Publisher: Catenda AS (Microsoft verified publisher)
- Permissions: User.Read (sign you in and read your profile) and offline_access (maintain access to data you have given it access to), both delegated
- Files stay in Catenda. The app does not access our email, OneDrive or SharePoint.

A Global Administrator or Cloud Application Administrator can approve it for our organization: open a Word, Excel or PowerPoint file for editing in Catenda Hub, check that the publisher is Catenda AS, select "Consent on behalf of your organization" if it is shown, and click Accept.

Or in the Entra admin center: Enterprise applications > Catenda Hub Office Integration > Permissions > Grant admin consent.

Thank you,
[Your name]
```
