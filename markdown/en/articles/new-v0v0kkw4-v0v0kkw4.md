# Single sign-on (SSO)

> How people sign in to Catenda Hub through their company's identity provider, how SSO is set up, and how SSO and MFA work together in a Catenda organization's projects.

With single sign-on (SSO), people sign in to Catenda Hub with their company account instead of a Catenda password. Their company's identity provider, such as Microsoft Entra ID or Google Workspace, checks who they are. SSO is available for enterprise customers.

Two things are easily mixed up in this article. The **company** is the email domain a person signs in with, and its identity provider. The **Catenda organization** is what owns projects in Catenda Hub, and its rules apply to everyone in those projects. SSO belongs to the company, while the MFA rules belong to the Catenda organization.

## 1. **Signing in with SSO**

SSO is set up per email domain, for everyone on it or for [some of the people on it](#test-users-and-who-uses-sso). When such a person enters their email address on the [sign-in page](https://support.catenda.com/en/articles/7891486-sign-in-page), the password field disappears. Catenda Hub shows **This account uses SSO. Click on continue to sign in.** **Continue** opens the company's own sign-in page, and after signing in there the person is back in Catenda Hub.

A person signs in once per browser session. Once they have signed in with their company account, even in another application, Catenda Hub opens right away without asking for their password again. After the browser has been closed and opened again, they sign in once more.

The identity provider sends Catenda Hub the person's email address. That address has to be exactly the email address of their Catenda account. When the company changes a person's email address or domain, their Catenda account has to change with it.

### 1.1 **People from other companies**

Catenda projects often include people from other companies. Each person signs in the way their own company is set up: through their own company's SSO when it has one, and with their Catenda password otherwise. An invitation to a project does not change how a person signs in.

## 2. **User accounts**

Catenda Hub keeps its own list of user accounts, and SSO uses the account that has the same email address.

### 2.1 **Without SCIM**

A person who has no Catenda account yet creates one the usual way, with a username and password, the first time. From the next sign-in on, they sign in through SSO. Organization owners can add the company's users to the organization's projects from the [users page](https://support.catenda.com/en/articles/8508311-users-page-organization-tool).

### 2.2 **With SCIM**

SCIM lets the company's identity provider create, update and remove the Catenda accounts itself, through Catenda's SCIM API. The account then already exists the first time a person signs in, so they go through SSO straight away. When someone leaves the company, removing them in the identity provider also removes their access to Catenda. SCIM is tied to a Catenda organization, and the domains it manages belong to that organization. The SCIM API is described for developers at [developers.catenda.com](https://developers.catenda.com/).

Read more about [signing in and SCIM with Microsoft Entra ID](https://github.com/catenda/help-center-ops/blob/article/entra-id/content/206-frequently-asked-questions/203-product-features-faq/205-plugins-and-integrations-faq/103-catenda-and-microsoft-entra/EN_DRAFT_catenda-and-microsoft-entra-1r28rgm2.md#users-in-catenda).

## 3. **SSO and MFA**

A Catenda organization can require multi-factor authentication (MFA) in the projects it owns. The rule applies to everyone who opens those projects, including people from other companies. People who sign in through SSO use their company's own sign-in procedure. Whether that sign-in requires MFA is decided by their company, in its identity provider.

The three MFA options are [organization options](https://support.catenda.com/en/articles/8224886-organization-options#project-owner-rules) that Catenda support sets on the organization's request.

### 3.1 **Enforce that all users require MFA**

Everyone who opens the organization's projects uses Catenda MFA. This option fits an organization where everyone in its projects signs in with a Catenda password.

### 3.2 **Internal SSO users do not require MFA**

This option is set together with **Enforce that all users require MFA**. People who sign in through SSO on the organization's own domains then skip Catenda MFA and sign in with the organization's own sign-in procedure. Whether that sign-in requires MFA is set in the organization's own identity provider. Everyone else uses Catenda MFA. This option fits an organization with its own SSO, where nobody from another company signs in through SSO in its projects.

### 3.3 **Require non SSO users to have MFA**

Everyone who signs in with a Catenda password uses Catenda MFA. Everyone who signs in through SSO skips Catenda MFA and signs in with their own company's sign-in procedure, whether they are from the organization's own domains or from another company. This option fits an organization whose projects include people from other companies, such as consultants or resellers, who sign in through their own company's SSO. By choosing it, the organization trusts every company whose people it invites to its projects to have MFA set up correctly in their own identity provider. Whether those companies require MFA, and how, is their own decision.

> **Important:** Before MFA is required, check whether the organization's projects include people who sign in through another company's SSO. Those people keep their access to the projects with **Require non SSO users to have MFA**.

## 4. **Setting up SSO**

SSO is set up for enterprise customers on request, by contacting Catenda support. It works with any identity provider that supports SAML, the standard for SSO.

### 4.1 **Microsoft Entra ID**

Microsoft Entra ID is the new name of Azure Active Directory (Azure AD). The company's administrator creates an enterprise application for Catenda in Microsoft Entra ID, with SAML sign-in and these values:

- **Entity ID:** `https://hub.catenda.com/metadata.xml`
- **Assertion Consumer Service (ACS) URL:** `https://hub.catenda.com/sso/saml/v2/attribute`
- **Sign-on URL:** `https://hub.catenda.com/signin`

The ACS URL only accepts the identity provider's sign-in data, so it shows an error when opened in a browser. The administrator then sends Catenda support the **App Federation Metadata URL** and the **Federation Metadata XML** of the new application.

### 4.2 **Google Workspace**

SSO with Google Workspace is set up as described by Google in [Set up SSO with a custom SAML app](https://support.google.com/a/answer/12032922?hl=en).

### 4.3 **Test users and who uses SSO**

SSO is turned on for a list of test users first. Once they have signed in successfully, it is turned on for the rest of the company.

SSO can also be limited, with either of these lists sent along with the metadata:

- **Allow list:** only the people on the list sign in with SSO.
- **Block list:** everyone on the domain signs in with SSO, except the people on the list.
