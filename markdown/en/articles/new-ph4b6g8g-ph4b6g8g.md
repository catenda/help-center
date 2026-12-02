# Allow Office 365 editing in Catenda

> How an IT team approves the Catenda Hub Office Integration in Microsoft Entra ID, so its users can edit Word, Excel and PowerPoint files in Catenda, and how to limit it to some users.

Catenda Hub opens Word, Excel and PowerPoint files for editing in the browser. Each user signs in with their own Microsoft 365 work account the first time they edit. Each organization decides how far it allows this, at one of three levels:

- An administrator approves the app for everyone in the organization.
- Each user approves the app themselves the first time they edit.
- An administrator allows the app for specific users or security groups only.

People from other companies who were invited to a Catenda project are no exception. Their own organization approves the app for them, as described in [People from other organizations](https://github.com/catenda/help-center-ops/blob/article/entra-id/content/206-frequently-asked-questions/203-product-features-faq/205-plugins-and-integrations-faq/103-catenda-and-microsoft-entra/EN_DRAFT_catenda-and-microsoft-entra-1r28rgm2.md#people-from-other-organizations). This article is for that organization's IT team. Error messages, and a text a user can send to the IT team, are in [Troubleshoot Office 365 editing in Catenda](https://github.com/catenda/help-center-ops/blob/article/entra-id/content/208-troubleshooting/201-plugins-and-integrations-troubleshooting/110-troubleshoot-office-365-editing-in/EN_DRAFT_troubleshoot-office-365-editing-in-g8sdsdjb.md).

## 1. **Requirements**

Each user who edits needs a Microsoft 365 business license that includes editing in the Office apps on the web, such as Microsoft 365 Business Standard, Business Premium, or Office 365 E1, E3 or E5. A free, personal or email-only license opens files read-only.

The user also needs permission to edit the file in Catenda Hub.

Where a firewall or proxy filters the organization's traffic, it lets through the Microsoft domains listed with the [other domains Catenda Hub needs](https://support.catenda.com/en/articles/13927294-network-recommendation#domains).

## 2. **When approval is needed**

The first time a user edits a file, Microsoft asks them to accept the permissions the app requests. The publisher is shown as **Catenda AS**, with Microsoft's blue verified publisher check mark.

![](https://raw.githubusercontent.com/catenda/help-center/main/images/ph4b6g8g/01-when-approval-is-needed.png)

Whether the user can accept depends on the organization's user consent settings in Entra ID. Where users may not approve apps themselves, they see **Need admin approval** instead, and an administrator approves the app for the whole organization.

## 3. **Approve for the whole organization**

Approving the app once for the organization means no user sees the permissions prompt or the **Need admin approval** message. _Access required:_ Global Administrator or Cloud Application Administrator

The Cloud Application Administrator role can be given to a security group, so that a team can approve the app and choose who uses it, as described in [Cloud Application Administrator](https://github.com/catenda/help-center-ops/blob/article/entra-id/content/206-frequently-asked-questions/203-product-features-faq/205-plugins-and-integrations-faq/104-use-entra-id-security/EN_DRAFT_use-entra-id-security-wrfd8vp6.md#cloud-application-administrator).

### 3.1 **From the permissions prompt**

The administrator approves the app the same way a user does, by opening a file for editing. Signed in with an administrator account, Microsoft asks for approval on behalf of the whole organization.

1. Sign in to Catenda Hub with the administrator account and open a Word, Excel or PowerPoint file for editing.
2. In the **Permissions requested** dialog, check that the publisher is **Catenda AS** and that the permission is **Sign in and read user profile**.
3. If the dialog shows **Consent on behalf of your organization**, select it.
4. Click **Accept**.

![The Permissions requested dialog for Catenda Hub Office Integration, Review for your organization](https://raw.githubusercontent.com/catenda/help-center/main/images/ph4b6g8g/02-permissions-requested.png)

### 3.2 **In the Entra admin center**

The app is listed under **Enterprise applications** only once one user or administrator has approved it. Until then, it is approved [from the permissions prompt](#from-the-permissions-prompt).

Sign in to the [Microsoft Entra admin center](https://entra.microsoft.com). Go to **Enterprise applications** > **All applications**. Search for **Catenda Hub Office Integration** and open it.

![Catenda Hub Office Integration in Enterprise applications](https://raw.githubusercontent.com/catenda/help-center/main/images/ph4b6g8g/03-find-the-app.png)

Under **Security**, click **Permissions**. Click **Grant admin consent for** followed by the organization's name, and click **Accept**.

![Grant admin consent on the Permissions page of Catenda Hub Office Integration](https://raw.githubusercontent.com/catenda/help-center/main/images/ph4b6g8g/04-grant-admin-consent.png)

## 4. **Let users approve it themselves**

Where the organization allows users to approve apps from verified publishers, no administrator step is needed. Each user clicks **Accept** the first time they edit a file.

The setting is in the Entra admin center under **Enterprise applications** > **Security** > **Consent and permissions** > **User consent settings**. _Access required:_ Global Administrator or Privileged Role Administrator

![Consent and permissions under Security in Enterprise applications](https://raw.githubusercontent.com/catenda/help-center/main/images/ph4b6g8g/05-consent-and-permissions.png)

## 5. **Limit to specific users or groups**

By default, every licensed user can edit once the app is approved. The app can be limited to specific users or security groups instead. _Access required:_ Global Administrator or Cloud Application Administrator

Open **Catenda Hub Office Integration** in **Enterprise applications**. Go to **Manage** > **Properties**, set **Assignment required?** to **Yes** and click **Save**.

![Assignment required set to Yes on the Properties page of Catenda Hub Office Integration](https://raw.githubusercontent.com/catenda/help-center/main/images/ph4b6g8g/06-assignment-required.png)

Go to **Manage** > **Users and groups** and click **Add user/group**.

![Add user/group on the Users and groups page of Catenda Hub Office Integration](https://raw.githubusercontent.com/catenda/help-center/main/images/ph4b6g8g/07-add-user-or-group.png)

Under **Users and groups**, click **None Selected**. Select the users or security groups that may edit, and click **Select**. Click **Assign**.

![Selecting users and groups on the Add Assignment page](https://raw.githubusercontent.com/catenda/help-center/main/images/ph4b6g8g/08-add-assignment.png)

A user who is not assigned sees the error `AADSTS50105` when they try to edit.

A security group keeps this list short: people are added to the group, and the group is assigned once. Creating one is described in [Use Entra ID security groups with Catenda](https://github.com/catenda/help-center-ops/blob/article/entra-id/content/206-frequently-asked-questions/203-product-features-faq/205-plugins-and-integrations-faq/104-use-entra-id-security/EN_DRAFT_use-entra-id-security-wrfd8vp6.md#create-a-security-group).

## 6. **What the app can access**

The app uses Microsoft sign-in only to confirm who the user is and that they hold a license that can edit. It does not read the organization's email, calendars, SharePoint sites, OneDrive files or user directory.

It requests two delegated permissions:

**User.Read** Sign in and read the user's profile, to confirm the user and their license.

**offline_access** Keep the editing session going, so the user is not asked to sign in again every hour.
