# Get the Catenda SharePoint app through a security review

> Industry: Public building projects. Persona: Maren, a digital advisor at a municipal building company.

## 1. **The situation**

Maren is a digital advisor at a municipal building company. The company is one of several owned by the municipality. Each of them has its own Microsoft 365 environment, with its own SharePoint and its own Microsoft Entra ID. The municipality's IT organization manages all of these environments, and holds each to the same security standard.

### 1.1 **People involved**

Sverre is a project manager at Maren's company. He owns the SharePoint site of his school project, and he administers that project in Catenda Hub together with Maren. Samira is an IT specialist at Maren's company. Olav is a security specialist at the municipality's IT organization. Linh works there too, as the SharePoint administrator of the environment of Maren's company.

### 1.2 **Challenge**

Sverre's team writes its documents in SharePoint and shares them with the contractors in Catenda Hub. The Catenda SharePoint app adds a **Publish to Catenda** button to the document libraries of a SharePoint site, and Catenda web parts to its pages. The app is turned on for the company's whole Microsoft 365 environment, not for one site. The company does not decide that itself: the municipality's IT organization runs a security analysis before it turns on an app in any of the environments it manages. That takes time, and it starts with a request from the company. Its first question is who gets to do what once the app is on.

### 1.3 **Goal**

Maren wants a request that answers that question, so the security analysis can start. The request has to show who can turn the app on, who can add it to a site and who can use it.

## 2. **How Maren works with the Catenda SharePoint app**

Three separate controls decide what happens with the app, and each has its own owner.

### 2.1 **Sverre asks Maren**

Sverre, the project manager, wants the **Publish to Catenda** button on his project's site. As the site owner he adds apps to his site himself, but the Catenda SharePoint app is not offered there yet. Maren handles what the company arranges around Catenda, so he asks her.

### 2.2 **Maren maps the three controls**

Maren reads how the app is [turned on for a SharePoint environment](https://support.catenda.com/en/articles/9419749-enabling-the-catenda-sharepoint-app) and how an administrator [limits who can use it](https://support.catenda.com/en/articles/18706832-limit-who-can-use-the-catenda-sharepoint-app). She writes down the three controls for the request.

**Turning the app on** The app is turned on in the SharePoint admin center, for the company's environment. Its [API access](https://support.catenda.com/en/articles/9419749-enabling-the-catenda-sharepoint-app#api-access) is approved there as well, by an Application Administrator or Global Administrator. The SharePoint Administrator role can be [held by a security group](https://support.catenda.com/en/articles/18706836-use-entra-id-security-groups-with-catenda#sharepoint-administrator), so the IT organization decides exactly who turns apps on. _Access required:_ SharePoint Administrator or Global Administrator

**Adding the app to a site** Once the app is on, a site owner adds it to their own site. The **Publish to Catenda** button then shows in that site's document libraries. Every site owner in the company's environment can do this. _Access required:_ Site owner or site collection administrator on the SharePoint site

**Using the app** Microsoft Entra ID decides who can use the app. With **Assignment required** on, only the users and groups assigned to the **Catenda SharePoint** app sign in through it. This holds for the button and for the web parts, on every site the app was added to. Everyone else is stopped at sign-in with the error `AADSTS50105`, even where the button shows. For them, no account details are shared with Catenda, and nothing is connected to a Catenda account. _Access required:_ Global Administrator or Cloud Application Administrator

The third control matters most to Maren. Any site owner in the company can add the app to a site, and the people on that site use it only once the IT organization has assigned them.

### 2.3 **Samira makes the request**

A request to the municipality's IT organization comes from the company's own IT team, so Maren takes her notes to Samira, the IT specialist. Samira turns them into a request with four parts:

- Turn on the Catenda SharePoint app with **Only enable this app**, so that it reaches a site only when the site's owner adds it.
- Approve the app's API access.
- Set **Assignment required** on the **Catenda SharePoint** app in Microsoft Entra ID.
- Assign one security group, which starts with a small test group from Sverre's project.

The request also says how the group grows: a few people test first, then the rest of Sverre's project team is added, and other projects follow. She adds the links to the articles Maren used, and asks for the security analysis to start.

### 2.4 **Olav assesses the request**

Olav, the security specialist, goes through the request for the security analysis. He notes [which accounts reach Catenda](https://support.catenda.com/en/articles/18706832-limit-who-can-use-the-catenda-sharepoint-app#which-accounts-reach-catenda), and what is sent:

- The app works with the identity of the person using it.
- To publish, it signs the person in with their Microsoft work account and looks up the Catenda account with the same email address.
- The person grants the app access to their own Catenda account once.
- A published file goes from SharePoint to Catenda in a one-way transaction.

He also sees that each control has one owner. The SharePoint administrator turns the app on, a site owner adds it to a site, and Microsoft Entra ID holds the list of people who use it. Olav, the security specialist, approves the request on the condition that **Assignment required** stays on.

### 2.5 **Linh configures the app**

Linh, the SharePoint administrator, turns on the app in the SharePoint admin center with **Only enable this app**. _Access required:_ SharePoint Administrator or Global Administrator

The app's [API access](https://support.catenda.com/en/articles/9419749-enabling-the-catenda-sharepoint-app#api-access) is approved in the same admin center. _Access required:_ Application Administrator or Global Administrator

She then opens the **Catenda SharePoint** app in Microsoft Entra ID and [requires assignment](https://support.catenda.com/en/articles/18706832-limit-who-can-use-the-catenda-sharepoint-app#require-assignment): she sets **Assignment required?** to **Yes** and assigns the security group for Sverre's project. _Access required:_ Global Administrator or Cloud Application Administrator

Sverre, the project manager, Maren and one document controller are the group's first members.

### 2.6 **Sverre adds the app and publishes**

Sverre, the project manager, [adds the app to his project's site](https://support.catenda.com/en/articles/9453368-adding-and-removing-the-catendasp-app). The **Publish to Catenda** button now shows in the site's document libraries.

He selects a file, clicks **Publish to Catenda** and signs in with his work account. The first time, he grants the app access to his Catenda account. He then selects the project, the library and the folder in Catenda Hub, and [publishes the file](https://support.catenda.com/en/articles/8396496-catenda-sharepoint-application#publishing-the-file).

### 2.7 **A small group tests first**

For the first weeks, the three people in the security group are the only ones who publish. They publish to the folders they use every day, and check that each file arrives in Catenda Hub as a new document or a new revision.

The other people on the site see the button too. For them, clicking it ends in the error `AADSTS50105`, and Sverre, the project manager, tells them the app is still being tested.

### 2.8 **The group grows**

After the test, Samira, the IT specialist, asks Linh, the SharePoint administrator, to [add the rest of Sverre's project team](https://support.catenda.com/en/articles/18706832-limit-who-can-use-the-catenda-sharepoint-app#add-users-and-groups) to the group. Nothing else changes: the app is already on, and it is already on the site. When another project wants the button, its people are added the same way and its site owner adds the app.

## 3. **Why it works with separate controls**

Each control answers one question of the security analysis, and each has one owner. The SharePoint Administrator role decides who turns the app on for the environment. Site owners decide where the button shows. The assignment in Microsoft Entra ID decides who uses the app, and whose account is connected to Catenda.

The last control sits with the IT organization. So turning the app on for the company's environment gives access to exactly the people the IT organization has assigned.

## 4. **The outcome**

The municipality's IT organization turned the app on in the company's environment with one security group, tested it with three people and then opened it to Sverre's whole project team. Sverre's team publishes from SharePoint to Catenda Hub with the **Publish to Catenda** button. The next project that wants the button asks for its people to be added to the group, and its site owner adds the app.
