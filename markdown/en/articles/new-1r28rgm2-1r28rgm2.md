# Catenda and Microsoft Entra ID

> The Catenda apps, roles and security groups an administrator finds in Microsoft Entra ID, and how single sign-on and SCIM work for enterprise customers that set them up.

Microsoft Entra ID is the new name of Azure Active Directory (Azure AD), and many IT departments still call it that. Microsoft Entra ID holds the settings that decide who can use Catenda's Microsoft integrations. The integrations are editing Office files in Catenda Hub, the Catenda SharePoint app and a Catenda agent in Copilot. These settings matter to every organization whose people use Microsoft 365 work accounts. For enterprise customers that have set up single sign-on with Entra ID as their identity provider, it is also where their people sign in to Catenda. This article describes both, for the organization's Microsoft 365 administrator.

## 1. **Users in Catenda**

Catenda keeps its own list of the users in an organization, and people sign in with their own Catenda account. For enterprise customers that have set up single sign-on with Entra ID as their identity provider, Entra ID decides who can sign in. Where the IT department has also set up SCIM, Entra ID creates and removes the accounts in Catenda as well.

### 1.1 **Single sign-on**

Single sign-on (SSO) is available for enterprise customers, and only applies to the people it has been [set up for](https://github.com/catenda/help-center-ops/blob/article/entra-id/content/202-account-management/202-organizations/111-single-sign-on-sso/EN_DRAFT_single-sign-on-sso-v0v0kkw4.md#setting-up-sso). SSO works with different identity providers, and Entra ID is one of them. With Entra ID as the provider, the company's people sign in to Catenda with their Microsoft work account, on their company's Microsoft sign-in page. Only people in the security group the IT department has given access to Catenda can sign in. Without SCIM, a person creates their Catenda account the usual way the first time, and signs in through SSO from then on. Entra ID handles their password and multi-factor authentication.

A person signs in once per browser session. Once they have signed in with their Microsoft work account, even in another application, Catenda opens right away without asking for their password again. After the browser has been closed and opened again, they sign in once more.

SSO is set up per email domain, so people from other companies in the same projects sign in through their own company's SSO, or with their Catenda password. Read more about [how SSO and MFA work together](https://github.com/catenda/help-center-ops/blob/article/entra-id/content/202-account-management/202-organizations/111-single-sign-on-sso/EN_DRAFT_single-sign-on-sso-v0v0kkw4.md#sso-and-mfa).

### 1.2 **Organization users with SCIM**

SCIM is set up separately from SSO, and an organization with SSO does not have to use it. Without SCIM, a person creates their Catenda account the first time, as described under [Single sign-on](#single-sign-on).

SCIM is the standard that identity systems such as Entra ID use to add, update and remove users in other services. With Catenda's SCIM API, an IT department can set up an automation that adds people to the Catenda organization when they join, and removes them when they leave. Combined with SSO, the organization's users are then managed from one place.

The SCIM API is described for developers at [developers.catenda.com](https://developers.catenda.com/).

### 1.3 **Users added in Catenda**

Organization owners add users in Catenda itself, one at a time or everyone from the organization's email domain. Organizations without SSO or SCIM manage their users this way. The steps are in [Users page - Organization tool](https://support.catenda.com/en/articles/8508311-users-page-organization-tool).

## 2. **Catenda apps in Entra ID**

Catenda apps are listed in the Microsoft Entra admin center under **Enterprise applications**. An app appears there once someone in the organization has approved it, or once an administrator has added it.

![](https://raw.githubusercontent.com/catenda/help-center/main/images/1r28rgm2/01-catenda-apps-in-entra-id.png)

### 2.1 **Catenda Hub Office Integration**

Lets users edit Word, Excel and PowerPoint files in the browser, inside Catenda Hub. The files stay in Catenda Hub and are not stored in SharePoint or OneDrive.

The setup is described in [Allow Office 365 editing in Catenda](https://github.com/catenda/help-center-ops/blob/article/entra-id/content/203-product-features/214-catenda-plugins-and-integrations/219-microsoft-office-365/101-allow-office-365-editing-in/EN_DRAFT_allow-office-365-editing-in-ph4b6g8g.md).

### 2.2 **Catenda SharePoint**

Adds the **Publish to Catenda** button to SharePoint document libraries, and Catenda web parts to SharePoint pages. The app is turned on in the SharePoint admin center, and Entra ID decides who can use it.

Choosing who can use it is described in [Limit who can use the Catenda SharePoint app](https://github.com/catenda/help-center-ops/blob/article/entra-id/content/203-product-features/214-catenda-plugins-and-integrations/212-microsoft-sharepoint/105-limit-who-can-use-the-catenda/EN_DRAFT_limit-who-can-use-the-catenda-mvypnmta.md).

### 2.3 **Bimsync Sharepoint Library**

Connects a [SharePoint library](https://github.com/catenda/help-center-ops/blob/article/entra-id/content/203-product-features/206-libraries/201-document-libraries/101-sharepoint-library/EN_DRAFT_sharepoint-library-xt4043w9.md) in a Catenda Hub project to a folder in SharePoint. With [restricted SharePoint access](https://github.com/catenda/help-center-ops/blob/article/entra-id/content/203-product-features/206-libraries/201-document-libraries/101-sharepoint-library/EN_DRAFT_sharepoint-library-xt4043w9.md#restricted-sharepoint-access), the library connects through **Bimsync Sharepoint Library (Restricted access)** instead. Restricted SharePoint access is available for enterprise customers. The app appears once someone has granted access while adding a library.

### 2.4 **Catenda agent in Copilot**

An agent built in Copilot Studio connects Microsoft 365 Copilot and Teams to Catenda Hub. Entra ID holds the administrator role that publishes the agent, and the security groups that decide who gets it.

The roles and groups are described in [Roles and groups for a Catenda agent in Copilot](https://github.com/catenda/help-center-ops/blob/article/entra-id/content/203-product-features/214-catenda-plugins-and-integrations/210-microsoft-copilot/107-roles-and-groups-for-a-catenda/EN_DRAFT_roles-and-groups-for-a-catenda-vcn0z0va.md).

## 3. **People from other organizations**

Catenda projects often include people from other companies. Each person signs in to Microsoft with the work account of their own organization. So the approval and the assignment for that person happen in their own organization's Entra ID, not in the Entra ID of the company that invited them to the project.

An organization that invites people from another company can send that company's IT team a link to this article.

## 4. **Administrator roles**

These are the Microsoft roles that manage the Catenda apps:

**Global Administrator** Every step in this article.

**Cloud Application Administrator** Approves the Catenda Hub Office Integration and Catenda SharePoint apps, and chooses who can use them.

**SharePoint Administrator** Turns on the Catenda SharePoint app in the SharePoint admin center.

**AI Administrator** Publishes a Catenda agent to the company store.

**Power Platform Administrator** Gives agent builders a role in a Power Platform environment.

## 5. **Security groups**

A security group gives a whole team access to a Catenda app, or an administrator role, in one step. Every place a group can be used with Catenda is described in [Use Entra ID security groups with Catenda](https://github.com/catenda/help-center-ops/blob/article/entra-id/content/206-frequently-asked-questions/203-product-features-faq/205-plugins-and-integrations-faq/104-use-entra-id-security/EN_DRAFT_use-entra-id-security-wrfd8vp6.md).

## 6. **Check who has access**

Open the Microsoft Entra admin center and go to **Enterprise applications** > **All applications**, then open the Catenda app. _Access required:_ Global Administrator, Cloud Application Administrator or Global Reader

![](https://raw.githubusercontent.com/catenda/help-center/main/images/1r28rgm2/02-check-who-has-access.png)

**Permissions** Under **Security** > **Permissions**, the **Admin consent** tab shows an approval for the whole organization, and the **User consent** tab the users who approved the app themselves.

![](https://raw.githubusercontent.com/catenda/help-center/main/images/1r28rgm2/03-check-who-has-access.png)

**Users and groups** Under **Manage** > **Users and groups**, the users and groups assigned to the app are listed.

## 7. **Turn sign-in back on**

When sign-in is turned off for a Catenda app, nobody in the organization can sign in to it. Users then see the error `AADSTS7000112`. _Access required:_ Global Administrator or Cloud Application Administrator

1. Open the Catenda app in **Enterprise applications**.
2. Go to **Manage** > **Properties**.
3. Set **Enabled for users to sign-in?** to **Yes**.
4. Click **Save**.

![](https://raw.githubusercontent.com/catenda/help-center/main/images/1r28rgm2/04-turn-sign-in-back-on.png)

## 8. **Approve the permissions again**

When the approvals for a Catenda app have been removed, users see the permissions prompt again. Where users may not approve apps themselves, they see **Need admin approval** instead. _Access required:_ Global Administrator or Cloud Application Administrator

**Catenda Hub Office Integration** Approved again as described in [Approve for the whole organization](https://github.com/catenda/help-center-ops/blob/article/entra-id/content/203-product-features/214-catenda-plugins-and-integrations/219-microsoft-office-365/101-allow-office-365-editing-in/EN_DRAFT_allow-office-365-editing-in-ph4b6g8g.md#approve-for-the-whole-organization).

**Catenda SharePoint** The SharePoint administrator approves its API access again, as described in [API access](https://support.catenda.com/en/articles/9419749-enabling-the-catenda-sharepoint-app#api-access).

**Users and groups** Where an app requires assignment and users were removed from it, they are added again as described in [Add users and groups](https://github.com/catenda/help-center-ops/blob/article/entra-id/content/203-product-features/214-catenda-plugins-and-integrations/212-microsoft-sharepoint/105-limit-who-can-use-the-catenda/EN_DRAFT_limit-who-can-use-the-catenda-mvypnmta.md#add-users-and-groups).
