# Limit who can use the Catenda SharePoint app

> How a Microsoft Entra ID administrator limits the Catenda SharePoint app to specific users and groups, and what the error AADSTS50105 on Publish to Catenda means.

The Catenda SharePoint app adds the **Publish to Catenda** button to SharePoint document libraries, and Catenda web parts to SharePoint pages. Turning it on is done in the SharePoint admin center, as described in [Enabling the Catenda SharePoint app](https://support.catenda.com/en/articles/9419749-enabling-the-catenda-sharepoint-app). This article covers the Microsoft Entra ID side: who can use the app once it is on.

## 1. **Showing and using the app**

SharePoint decides where the app is shown. Once the app is turned on, any site owner can add it to their site, and the **Publish to Catenda** button then shows in that site's document libraries. SharePoint has no setting that limits which site owners can add an app that is turned on.

Entra ID decides who can use it. When **Assignment required** is on, only the users and groups assigned to the app can sign in through it. Everyone else is stopped at sign-in with the error `AADSTS50105`, even where the button shows. What to do about that error is described in [Troubleshoot the Catenda SharePoint app](https://github.com/catenda/help-center-ops/blob/article/entra-id/content/208-troubleshooting/201-plugins-and-integrations-troubleshooting/111-troubleshoot-the-catenda-sharepoint-app/EN_DRAFT_troubleshoot-the-catenda-sharepoint-app-7b086gq7.md).

## 2. **Which accounts reach Catenda**

To publish, the app needs the person's Catenda account. It signs the person in with their Microsoft work account and looks up the Catenda account with the same email address. The person then grants the app access to that Catenda account once, and can publish from then on.

The work account only reaches Catenda through that sign-in, and Entra ID decides who may sign in. With **Assignment required** on, Entra ID only signs in the users and groups assigned to the app. For everyone else, no account details are shared with Catenda, and nothing is connected to a Catenda account. This keeps the app to the people who publish, while site owners stay free to add it to their sites.

## 3. **Require assignment**

_Access required:_ Global Administrator or Cloud Application Administrator

1. Sign in to the [Microsoft Entra admin center](https://entra.microsoft.com).
2. Go to **Enterprise applications** > **All applications** and open **Catenda SharePoint**.
3. Go to **Manage** > **Properties**.
4. Set **Assignment required?** to **Yes** and click **Save**.

![Assignment required set to Yes on the Properties page of an enterprise application](https://raw.githubusercontent.com/catenda/help-center/main/images/mvypnmta/01-assignment-required.png)

The screenshot shows the **Catenda Hub Office Integration** app. The **Properties** page of **Catenda SharePoint** has the same setting in the same place.

## 4. **Add users and groups**

_Access required:_ Global Administrator or Cloud Application Administrator

In **Catenda SharePoint**, go to **Manage** > **Users and groups** and click **Add user/group**.

![Add user/group on the Users and groups page of an enterprise application](https://raw.githubusercontent.com/catenda/help-center/main/images/mvypnmta/02-add-user-or-group.png)

The screenshot shows the **Catenda Hub Office Integration** app, and the page is the same for **Catenda SharePoint**.

Under **Users and groups**, click **None Selected**. Select the users or security groups that may use the app, and click **Select**. Click **Assign**.

![Selecting users and groups on the Add Assignment page](https://raw.githubusercontent.com/catenda/help-center/main/images/mvypnmta/03-add-assignment.png)

A security group keeps this list short: people are added to the group, and the group is assigned once. Creating a security group, and the other places a group can be used with Catenda, is described in [Use Entra ID security groups with Catenda](https://github.com/catenda/help-center-ops/blob/article/entra-id/content/206-frequently-asked-questions/203-product-features-faq/205-plugins-and-integrations-faq/104-use-entra-id-security/EN_DRAFT_use-entra-id-security-wrfd8vp6.md).

## 5. **Add the app to a site**

Adding the app to a SharePoint site is done by a site owner, as described in [Adding and removing the CatendaSP app](https://support.catenda.com/en/articles/9453368-adding-and-removing-the-catendasp-app). _Access required:_ Site owner or site collection administrator on the SharePoint site
