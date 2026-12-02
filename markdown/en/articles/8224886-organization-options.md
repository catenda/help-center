# Organization options

Organizations are set up by Catenda, and their options are changed by Catenda support. It is possible to request the following options to be set for your organization. These options will apply to all projects owned by the organization.

## 1. **Profile**

Please contact support through the black chat button next to your profile picture on the top right or at [support@catenda.com](mailto:support@catenda.com) if you wish to change the name of your organization.

## 2. **Plan**

Please contact [sales@catenda.com](mailto:sales@catenda.com) for questions regarding your plan. Your plan decides how many projects you can have at any moment in an organization. Your plan also decides when new projects expire.

## 3. **Defaults for new projects**

### 3.1 Document download title option

The document download title option decides which file name a downloaded file gets. You can let the file keep its [revision name](https://support.catenda.com/en/articles/8466850-columns-on-the-documents-page#h_01e7f2d654), or you can use the name of the document in Catenda. This can be useful in combination with the naming convention, and for overwriting documents that have the same name instead of with a different revision number every time.

The option is one of the defaults for new projects. When the organization changes it, the change only applies to projects created afterwards. Existing projects keep the setting they already have.

**Example:** The name of the project is _testproject._ Two files are uploaded with two revisions each: _test01.pdf_ and _test02.pdf_ The names of the documents are then changed to: _changed01.pdf_ and _changed02.pdf_

**Options:** The options below decide what these two files are called when you download them.

**Revision file name** \<Revision name>.\<Extension> _test01.pdf_ and _test02.pdf_

**Document title** \<Document name>.\<Extension> _changed01.pdf_ and _changed02.pdf_

**Document title with revision number** \<Document name>\<Revision number>.\<Extension> _changed01.pdf #2_ and _changed02.pdf #2_

**Project title with Document title and Revision number** \<Project name>\<Document name>\<Revision number>.\<Extension> _testproject changed01.pdf #2_ and _testproject changed02.pdf #2_

### 3.2 Where the option applies

The option applies when you download a single file and when you download several files at once. It applies to documents downloaded from the documents section and to models downloaded from the models section. It also applies when you click **Download collection** on the collections page.

### 3.3 Exceptions to the option

A few downloads ignore the option.

**Public links** If you share a collection with a public link, the person who opens the link downloads from the Catenda Transfer page. The files they download always keep their revision name.

**Annotation toolbar** When you download from the action menu in the annotation toolbar of the document preview, the file always gets the revision name, whatever the option is set to. If you choose **Save As** in the same menu, you can enter the file name you want.

### 3.4 Challenges with the option

Two projects in the same organization can name the same file differently. The option is only a default for new projects, so a project created before the option was changed keeps its old setting.

The same document can also get different names depending on where you download it. The annotation toolbar and public links always use the revision name, while the other downloads follow the option.

If you choose an option that uses the document name, the file name depends on the document name in Catenda. When a new revision is uploaded and the document name is not updated, the downloaded file can be missing information that was in the revision name. This is why some organizations keep the **Revision file name** option.

With the **Revision file name** option, a file that was uploaded with an unclear name keeps that name when it is downloaded.

### 3.5 **Downloading of infected documents**

Quarantine handling for infected files in owned projects. If a document is found to be infected, by default, it can be downloaded. The user will get a warning that this document includes a virus. An option can be set per organization that makes it so no-one, not even administrators will be able to download infected documents.

**Options:** Warn on download - default Block download

## 4. **Members**

Users can be added as members or owners of an organization.

### 4.1 **Owners**

Owners of organizations can see an overview of the organization in the [organization tool](http://hub.catenda.com/orgs). In this tool they will be able to: Move projects to other organizations they own (Archives are often a separate organizations) Create new projects within the organization if your plan allows that. Delete projects owned by the organization. Add organization members to projects without inviting them. Invite users to organization projects without having to be part of the project. It is recommended that this organization owners are kept few as projects do not have to be moved often.

### 4.2 **Members**

Members of organizations can easily be added to the organizations projects by organization owners.

## 5. **Project owner rules**

### 5.1 **Enforce that all users require MFA**

Enterprise customers can request the enforcement of MFA for users participating in their projects. With this option all users are required to have MFA set up to join projects that are owned by your organization. A company with several organizations is best served by enforcing MFA on all of them, because a set of projects is only as secure as its weakest link.

### 5.2 **Internal SSO users do not require MFA**

This option is set together with **Enforce that all users require MFA**. People who sign in through [single sign-on (SSO)](https://github.com/catenda/help-center-ops/blob/article/entra-id/content/202-account-management/202-organizations/111-single-sign-on-sso/EN_DRAFT_single-sign-on-sso-v0v0kkw4.md) on the organization's own domains then skip Catenda MFA and sign in with the organization's own sign-in procedure. Whether that sign-in requires MFA is set in the organization's own identity provider. Everyone else still uses Catenda MFA in the organization's projects.

### 5.3 **Require non SSO users to have MFA**

Everyone who signs in with a Catenda password uses Catenda MFA in the organization's projects. Everyone who signs in through SSO skips Catenda MFA and signs in with their own company's sign-in procedure, whether they are from the organization's own domains or from another company. This option fits an organization whose projects include people from other companies who sign in through their own company's SSO, such as consultants or resellers. By choosing it, the organization trusts every company whose people it invites to its projects to have MFA set up correctly in their own identity provider. Whether those companies require MFA, and how, is their own decision.

Read more about [which MFA option fits which situation](https://github.com/catenda/help-center-ops/blob/article/entra-id/content/202-account-management/202-organizations/111-single-sign-on-sso/EN_DRAFT_single-sign-on-sso-v0v0kkw4.md#sso-and-mfa).

### 5.4 **Disable public sharing feature**

This option lets you disable the public sharing feature for all projects in your organization. If this option is enabled it will no longer be possible to:

- [Enable public URLs for bookmarks](https://support.catenda.com/en/articles/6423215-public-bookmarks-short-video).
- [Enable public URLs for document collections](https://support.catenda.com/en/articles/6344318-collections-page#h_c1e1a2a402).
- [Share document collections via email](https://support.catenda.com/en/articles/6344318-collections-page#h_c1e1a2a402).

### 5.5 **Restricted SharePoint access**

This option lets the [SharePoint libraries](https://github.com/catenda/help-center-ops/blob/article/entra-id/content/203-product-features/206-libraries/201-document-libraries/101-sharepoint-library/EN_DRAFT_sharepoint-library-xt4043w9.md#restricted-sharepoint-access) in the organization's projects connect with restricted access. It is available for enterprise customers. Catenda then only reads the SharePoint sites that the company's Microsoft 365 administrator has granted to it, instead of every site the library creator can read. The library creator pastes the URL of the SharePoint site instead of choosing it from a list. SharePoint libraries that were connected before the option was set are connected again by their library creator.

## 6. **Per-project features**

Some features are turned on for a single project instead of for the whole organization. Catenda support turns them on.

### 6.1 **Reports page**

The [reports page](https://support.catenda.com/en/articles/12303098-reports-page) is an On Demand feature. It is turned on at the request of the organization that owns the project, for any project, construction projects included.

### 6.2 **Site management**

Site management adds the pages for location structures and forms to a project. It is for co-creation partners, who help develop it, and for people who have been given access to try it in a demo project.

## 7. **Domains**

You can request that a domain is added to your organization. If a domain has been registered with your organization the option "add from domain" will appear on the users page of your organization in the [organization tool](http://hub.catenda.com/orgs). This will let you add users from your organization to your projects without having to invite them through [email invitations](https://support.catenda.com/en/articles/4670319-how-can-i-invite-a-member). If you do not find a user from your organization this will most likely be because they have not made a Catenda account yet and we do not have them in our system. Users from your domain that do not have accounts yet will have to be [invited](https://support.catenda.com/en/articles/4670319-how-can-i-invite-a-member) the regular way so they can join the project and make an account. Users from domains that have not been added will still have to be invited with the regular [email invitation](https://support.catenda.com/en/articles/4670319-how-can-i-invite-a-member).
