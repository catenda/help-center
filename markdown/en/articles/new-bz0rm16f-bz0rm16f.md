# Document download title option

The document download title option decides which file name a downloaded file gets. You can let the file keep its [revision name](https://support.catenda.com/en/articles/8466850-columns-on-the-documents-page#h_01e7f2d654), or you can use the name of the document in Catenda. This can be useful in combination with the naming convention, and for overwriting documents that have the same name instead of with a different revision number every time.

The option is one of the defaults for new projects. When the organization changes it, the change only applies to projects created afterwards. Existing projects keep the setting they already have.

## 1. **Options**

**Example:** The name of the project is _testproject._ Two files are uploaded with two revisions each: _test01.pdf_ and _test02.pdf_ The names of the documents are then changed to: _changed01.pdf_ and _changed02.pdf_

**Options:** The options below decide what these two files are called when you download them.

**Revision file name** \<Revision name>.\<Extension> _test01.pdf_ and _test02.pdf_

**Document title** \<Document name>.\<Extension> _changed01.pdf_ and _changed02.pdf_

**Document title with revision number** \<Document name>\<Revision number>.\<Extension> _changed01.pdf #2_ and _changed02.pdf #2_

**Project title with Document title and Revision number** \<Project name>\<Document name>\<Revision number>.\<Extension> _testproject changed01.pdf #2_ and _testproject changed02.pdf #2_

## 2. **Where the option applies**

The option applies when you download a single file and when you download several files at once. It applies to documents downloaded from the documents section and to models downloaded from the models section. It also applies when you click **Download collection** on the collections page.

## 3. **Exceptions to the option**

A few downloads ignore the option.

**Public links** If you share a collection with a public link, the person who opens the link downloads from the Catenda Transfer page. The files they download always keep their revision name.

**Annotation toolbar** When you download from the action menu in the annotation toolbar of the document preview, the file always gets the revision name, whatever the option is set to. If you choose **Save As** in the same menu, you can enter the file name you want.

## 4. **Challenges with the option**

Two projects in the same organization can name the same file differently. The option is only a default for new projects, so a project created before the option was changed keeps its old setting.

The same document can also get different names depending on where you download it. The annotation toolbar and public links always use the revision name, while the other downloads follow the option.

If you choose an option that uses the document name, the file name depends on the document name in Catenda. When a new revision is uploaded and the document name is not updated, the downloaded file can be missing information that was in the revision name. This is why some organizations keep the **Revision file name** option.

With the **Revision file name** option, a file that was uploaded with an unclear name keeps that name when it is downloaded.
