# Use Entra ID security groups with Catenda

> How Microsoft Entra ID security groups decide, in one place, who can use Catenda's Microsoft integrations and who holds the administrator roles that manage them.

A security group in Microsoft Entra ID gathers people under one name. A group is used in two ways with Catenda. It can be assigned to a Catenda app, so its members can use that app. It can also hold an administrator role, so its members can manage the apps. From then on, giving a person access means adding them to the group. This article is written for the organization's Microsoft 365 administrator.

## 1. **Create a security group**

_Access required:_ Groups Administrator, User Administrator or Global Administrator

Sign in to the [Microsoft Entra admin center](https://entra.microsoft.com). Go to **Groups** > **All groups** and click **New group**.

![](https://raw.githubusercontent.com/catenda/help-center/main/images/wrfd8vp6/01-a-group-for-an-app.png)

Set **Group type** to **Security**. Enter a **Group name** and a **Group description**, such as `Catenda SharePoint users`. Under **Members**, add the users.

![](https://raw.githubusercontent.com/catenda/help-center/main/images/wrfd8vp6/02-a-group-for-an-app.png)

Click **Create**.

A group can hold its members by hand, or update them automatically from a rule with **Membership type** set to **Dynamic User**. Dynamic groups need a Microsoft Entra ID P1 license.

## 2. **Groups for Catenda apps**

A group assigned to a Catenda app decides who can use that app. It is a regular security group, created as described in [Create a security group](#create-a-security-group).

### 2.1 **Catenda SharePoint**

The **Catenda SharePoint** app adds the **Publish to Catenda** button and the Catenda web parts to SharePoint. A site owner adds it to their site, and the button then shows for everyone on that site. To publish, a person signs in with their work account, and the app finds their Catenda account through the same email address.

With **Assignment required** on, only people assigned to the app can sign in, directly or through a group they are in. Everyone else sees the error `AADSTS50105` when they click **Publish to Catenda**, and their work account is not shared with Catenda. A security group assigned to the app keeps this to one step: people who need to publish are added to the group. The steps are in [Limit who can use the Catenda SharePoint app](https://github.com/catenda/help-center-ops/blob/article/entra-id/content/203-product-features/214-catenda-plugins-and-integrations/212-microsoft-sharepoint/105-limit-who-can-use-the-catenda/EN_DRAFT_limit-who-can-use-the-catenda-mvypnmta.md#require-assignment).

### 2.2 **SharePoint library**

A [SharePoint library](https://github.com/catenda/help-center-ops/blob/article/entra-id/content/203-product-features/206-libraries/201-document-libraries/101-sharepoint-library/EN_DRAFT_sharepoint-library-xt4043w9.md) shows a SharePoint folder in a Catenda Hub project. It connects through the **Bimsync Sharepoint Library** app, or **Bimsync Sharepoint Library (Restricted access)** with [restricted SharePoint access](https://github.com/catenda/help-center-ops/blob/article/entra-id/content/203-product-features/206-libraries/201-document-libraries/101-sharepoint-library/EN_DRAFT_sharepoint-library-xt4043w9.md#restricted-sharepoint-access), which is available for enterprise customers. A group assigned to that app decides who can grant Catenda access when they add a SharePoint library. The steps are the same as for [Catenda SharePoint](https://github.com/catenda/help-center-ops/blob/article/entra-id/content/203-product-features/214-catenda-plugins-and-integrations/212-microsoft-sharepoint/105-limit-who-can-use-the-catenda/EN_DRAFT_limit-who-can-use-the-catenda-mvypnmta.md#require-assignment), in the library app instead.

### 2.3 **Office 365 editing**

A group assigned to the **Catenda Hub Office Integration** app decides who can edit Word, Excel and PowerPoint files in Catenda Hub. The steps are in [Limit to specific users or groups](https://github.com/catenda/help-center-ops/blob/article/entra-id/content/203-product-features/214-catenda-plugins-and-integrations/219-microsoft-office-365/101-allow-office-365-editing-in/EN_DRAFT_allow-office-365-editing-in-ph4b6g8g.md#limit-to-specific-users-or-groups).

### 2.4 **Catenda agent in Copilot**

Groups decide who can build agents in Copilot Studio, who can try the agent before it is in the company store, and who can install it once it is. Where each group is chosen is described in [Where the groups are used](https://github.com/catenda/help-center-ops/blob/article/entra-id/content/203-product-features/214-catenda-plugins-and-integrations/210-microsoft-copilot/107-roles-and-groups-for-a-catenda/EN_DRAFT_roles-and-groups-for-a-catenda-vcn0z0va.md#where-the-groups-are-used).

## 3. **Groups for administrator roles**

An administrator role, such as SharePoint Administrator or AI Administrator, can be given to a group instead of to each person. Every member of the group then holds the role. _Access required:_ Privileged Role Administrator or Global Administrator

### 3.1 **Assign a role to a group**

A group that holds a role is made role-assignable when it is created:

1. Create the group as described in [Create a security group](#create-a-security-group).
2. Before clicking **Create**, set **Microsoft Entra roles can be assigned to the group** to **Yes**.

Then the role is assigned to the group:

1. Go to **Roles & admins** > **Microsoft Entra ID roles**, search for the role and open it.
2. Click **Add assignments**, select the group and click **Add**.

![](https://raw.githubusercontent.com/catenda/help-center/main/images/wrfd8vp6/03-a-group-for-an-administrator-role.png)

The setting is chosen when the group is created and stays with the group. Members of a role-assignable group are added by hand. Role-assignable groups need a Microsoft Entra ID P1 license.

### 3.2 **SharePoint Administrator**

Members of a group that holds the **SharePoint Administrator** role can turn on the Catenda SharePoint app and approve its API access. Turning on the app is described in [Enabling the Catenda SharePoint app](https://support.catenda.com/en/articles/9419749-enabling-the-catenda-sharepoint-app).

### 3.3 **Cloud Application Administrator**

Members of a group that holds the **Cloud Application Administrator** role can approve apps from verified publishers, such as Catenda, and choose who can use them. This covers both the Catenda Hub Office Integration and the Catenda SharePoint app in Entra ID. Approving the Office Integration is described in [Approve for the whole organization](https://github.com/catenda/help-center-ops/blob/article/entra-id/content/203-product-features/214-catenda-plugins-and-integrations/219-microsoft-office-365/101-allow-office-365-editing-in/EN_DRAFT_allow-office-365-editing-in-ph4b6g8g.md#approve-for-the-whole-organization).

### 3.4 **AI Administrator**

Members of a group that holds the **AI Administrator** role can publish a Catenda agent to the company store and approve its updates. The role is described in [Publish to the company store](https://github.com/catenda/help-center-ops/blob/article/entra-id/content/203-product-features/214-catenda-plugins-and-integrations/210-microsoft-copilot/107-roles-and-groups-for-a-catenda/EN_DRAFT_roles-and-groups-for-a-catenda-vcn0z0va.md#publish-to-the-company-store).
