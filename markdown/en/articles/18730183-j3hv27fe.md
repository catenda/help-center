# Office 365 editing for a company and its project partners

> Industry: Public building projects. Persona: Astrid, a digital lead at a public building owner.

## 1. **The situation**

Astrid is the digital lead at a public building owner that runs its building projects in Catenda Hub. Colleagues turn to her with their questions about Catenda, and she speaks for them when something has to be arranged with the IT department.

### 1.1 **People involved**

Astrid works with Emil, the Microsoft 365 administrator in the company's IT department. Camille is an architect at a design firm that was invited to one of the company's projects.

### 1.2 **Challenge**

Word, Excel and PowerPoint files in Catenda Hub can be edited in the browser, with the Office apps on the web. Each user signs in with their own Microsoft 365 work account the first time they edit. When Astrid's colleagues try it, Microsoft shows them **Need admin approval**. In their organization, an administrator approves an app before people use it. Camille, the architect, sees the same message, although she signs in with the work account of her own firm.

### 1.3 **Goal**

Astrid wants everyone in her company to edit Office files in Catenda Hub without asking for access one by one. She also wants to tell Camille, the architect, and the other invited companies what to ask of their own IT teams.

## 2. **How Astrid works with Office 365 editing**

The app that opens the files for editing is called **Catenda Hub Office Integration**. Each organization decides in Microsoft Entra ID how far it allows the app, for its own people.

### 2.1 **Asking the IT department**

Astrid writes to Emil, the Microsoft 365 administrator. She starts from the [text a user can send to the IT team](https://support.catenda.com/en/articles/18706835-troubleshoot-office-365-editing-in-catenda#text-to-send-to-the-it-team), and asks for all users in the company instead of for herself. Her request names the app, its publisher and the permissions it requests. She also lists the three ways an organization can allow the app:

- An administrator approves the app for everyone in the organization.
- Each user approves the app themselves the first time they edit.
- An administrator allows the app for specific users or security groups only.

### 2.2 **Emil sets the app up for a test group**

Emil, the Microsoft 365 administrator, first checks [what the app can access](https://support.catenda.com/en/articles/18706833-allow-office-365-editing-in-catenda#what-the-app-can-access). The publisher is **Catenda AS**, with Microsoft's verified publisher check mark. The app requests two delegated permissions: `User.Read`, to sign the user in and read their profile, and `offline_access`, to keep the editing session going. It uses the Microsoft sign-in only to confirm who the user is and that they hold a license that can edit. The files stay in Catenda Hub.

Because the app asks for so little, Emil decides that everyone in the company gets it in the end. First he wants to see it work with a few people.

Two settings on the app make that possible. The approval settles the permissions for the whole organization, so that nobody is asked to accept them. The assignment settles who can edit. The approval comes first, because the app is listed in the Microsoft Entra admin center only once it has been approved. Emil does both in one sitting, so the app is limited to the test group from the start. _Access required:_ Global Administrator or Cloud Application Administrator

Signed in to Catenda Hub with his administrator account, he opens a Word file for editing. In the **Permissions requested** dialog he selects **Consent on behalf of your organization** and clicks **Accept**, which [approves the app for the whole organization](https://support.catenda.com/en/articles/18706833-allow-office-365-editing-in-catenda#approve-for-the-whole-organization).

By itself, that approval lets every licensed user in the company edit. So right away he [limits the app to a security group](https://support.catenda.com/en/articles/18706833-allow-office-365-editing-in-catenda#limit-to-specific-users-or-groups). He sets **Assignment required?** to **Yes** on the app and assigns one security group. The group holds Astrid and the team of one project.

### 2.3 **The test group edits**

For two weeks, only that group edits Office files in Catenda Hub. A colleague outside the group sees the error `AADSTS50105`, and Astrid tells them the app is still being tested.

The test brings out one thing to arrange: the licenses. Each user who edits holds a Microsoft 365 business license that [includes editing in the Office apps on the web](https://support.catenda.com/en/articles/18706833-allow-office-365-editing-in-catenda#requirements). With another license, a file opens read-only. Emil, the Microsoft 365 administrator, checks which licenses the company's project staff hold before the next step.

### 2.4 **Emil opens the app to everyone**

After the test, Emil, the Microsoft 365 administrator, sets **Assignment required?** back to **No**. The approval is already in place. From then on, everyone in the company with a license that can edit goes straight to editing. Astrid announces it to her colleagues, with what the test group learned.

### 2.5 **Camille asks what to tell her IT team**

Camille, the architect, still sees **Need admin approval** after the app is open to everyone in Astrid's company. She asks Astrid what her firm has to do.

Astrid explains that each person signs in to Microsoft with the work account of their own organization. So the approval for Camille happens in her own firm's Microsoft Entra ID, as it does for all [people from other organizations](https://support.catenda.com/en/articles/18706834-catenda-and-microsoft-entra-id#people-from-other-organizations). Emil's approval covers Astrid's company only.

Astrid then tells her how her own company set it up, and why. Its IT department approved the app for the whole organization, because the app only asks to sign the user in and read their profile, and nobody has to ask for access afterwards. It tested with one project team first, through a security group, and then opened the app to everyone. Camille's firm can do the same, or choose one of the other two ways.

**Users approve it themselves** Where the firm [lets users approve apps](https://support.catenda.com/en/articles/18706833-allow-office-365-editing-in-catenda#let-users-approve-it-themselves) from verified publishers, each person clicks **Accept** the first time they edit. The firm's administrator can then [see who has approved the app](https://support.catenda.com/en/articles/18706833-allow-office-365-editing-in-catenda#see-who-has-approved-the-app), which shows who uses it and who needs a license that can edit.

**Specific users or groups** The administrator [limits the app to specific users or a security group](https://support.catenda.com/en/articles/18706833-allow-office-365-editing-in-catenda#limit-to-specific-users-or-groups). Only those people edit, and a new person gets access by being added to the group.

Astrid sends Camille the link to [the steps for an IT team](https://support.catenda.com/en/articles/18706833-allow-office-365-editing-in-catenda), to pass on.

### 2.6 **Camille's firm chooses its own setup**

Camille, the architect, forwards the link and Astrid's explanation to her firm's IT team. Only some of the firm's people hold a license that includes editing in the Office apps on the web. Its IT team lets users approve the app themselves. After the first weeks, the **User consent** tab of the app shows which people have approved it. The IT team uses that list to decide who gets a license that can edit.

### 2.7 **The project team edits in Catenda Hub**

Camille, the architect, opens the room schedule, an Excel file, in the project in Catenda Hub and edits it in the browser. Astrid's colleagues update the meeting minutes the same way. The files stay in Catenda Hub, so they no longer have to be downloaded, edited and uploaded again.

## 3. **Why it works with Microsoft Entra ID**

Each organization decides for its own people, in a place its IT team already manages. A company that invites other companies to its projects leaves their accounts to them. The three ways of allowing the app let an IT team choose how much it wants to control: one approval for everyone, an approval per user, or a list of users and groups.

## 4. **The outcome**

Everyone in Astrid's company edits Word, Excel and PowerPoint files in Catenda Hub without asking for access. The test with one project team settled the licenses before the whole company started. Camille's firm has its own setup, chosen by its own IT team, and knows who uses the app. When a new company joins a project, Astrid sends it the same explanation and the same link.
