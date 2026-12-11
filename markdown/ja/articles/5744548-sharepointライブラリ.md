# SharePointライブラリ

> この記事では、SharePointへの接続を設定する方法について説明します

SharePointライブラリを作成するには、[ライブラリページ](https://support.catenda.com/ja/articles/8065645-ライブラリページ)の右上にある[新しいライブラリボタン](https://support.catenda.com/ja/articles/8065645-ライブラリページ#h_c6d56f227c)をクリックします。このライブラリは、ユーザーのSharePointのドキュメントをCatendaプロジェクトの他のメンバーと共有するために使用できます。SharePointライブラリが有効化されると、次のように表示されます：

![](https://raw.githubusercontent.com/catenda/help-center/main/images/xt4043w9/01-intro.png)

[ここ](https://support.catenda.com/ja/articles/9800091-sharepoint-ライブラリ-ショート-ビデオ)をクリックして、SharePointライブラリを設定する方法に関する短いビデオをご覧ください。

ライブラリに名前を付けた後、ブラウザーに新しいタブが開き、SharePointアカウントでログインするよう求められます。ログイン後、SharePointライブラリのライブラリ設定ページに移動し、Catendaに表示するSharePointフォルダを設定できます。

## 1. **ヘッダー -** ライブラリ名

ヘッダーの左側に、現在のライブラリの名前が表示されます。ライブラリが同期されている場合は、名前の横にチェックマークが表示されます。ライブラリを同期すると、ライブラリは3ヶ月間同期状態を保ちます。その後、ここに「同期に失敗しました」というツールチップが表示された感嘆符が表示される場合があります。これが発生した場合は、ライブラリ設定に移動して、アクセスを再度付与してください。

## 2. **ヘッダー** - ライブラリ設定

ヘッダーの右側に、次のようなアクションメニューが表示されます：

![](https://raw.githubusercontent.com/catenda/help-center/main/images/xt4043w9/02-header-library-settings.png)

ライブラリ設定では、SharePointライブラリを設定できます。_必要なアクセス:_ ライブラリ作成者

![](https://raw.githubusercontent.com/catenda/help-center/main/images/xt4043w9/03-header-library-settings.png)

### 2.1 **接続**

アカウントを接続している場合は、「アクセスを取り消す」をクリックして、Catendaに付与したSharePointアカウントへのアクセスを取り消すことができます。アクセスを付与していない場合は、ここで「アクセスを許可」をクリックして、Catendaにアカウントへのアクセスを許可するためのアクセスプロセスを実行できます。

### 2.2 **詳細**

鉛筆アイコンをクリックして、このライブラリの名前を変更します。

### 2.3 **共有フォルダ**

このメニューを開き、「編集」をクリックして、このSharePointライブラリに表示するSharePointサイトから共有フォルダを選択します。

> **注:** フォルダがこのリストに表示されるには、SharePointで公開に設定する必要があります

[制限付きSharePointアクセス](#restricted-sharepoint-access)を使用すると、ライブラリの作成者は、一覧から選択する代わりにSharePointサイトのURLを貼り付けます。

### 2.4 **アクセス制御**

ここで、プロジェクト内のこのライブラリにアクセスできるユーザーを決定できます。

### 2.5 **削除**

このメニューを開き、「削除」をクリックして、このSharePointライブラリをCatendaプロジェクトから削除します

## 3. **ヘッダー - ライブラリ設定 -** 新しいライブラリ

「新しいライブラリ」ボタンをクリックして、新しいライブラリを作成します

## 4. **フィルターメニュー**

### 4.1 **保存済みフィルタ**

[こちら](https://support.catenda.com/ja/articles/8551755-フィルター結果の制限)をクリックして、フィルターのセットを保存する方法の詳細をご確認ください

### 4.2 **リンクなし -** `link=unlinked`

このフィルターを使用すると、オブジェクトにリンクされていないすべてのドキュメントをフィルタリングできます。

### 4.3 **選択したオブジェクトにリンク -** `link=backlink`

3Dビューアで選択したSharePointドキュメントに接続されているオブジェクトがある場合は、ここでそれらをフィルタリングできます。

## 5. **SharePointドキュメントリスト**

ここでは、このライブラリに設定されている共有フォルダ内のすべてのドキュメントとフォルダをナビゲートできます。

### 5.1 **アクション**

1つ以上のドキュメントまたはフォルダを選択すると、次のアクションメニューがドキュメントリストの上部に表示されます。既存のアイテムアクションメニューは次のようになります：

![](https://raw.githubusercontent.com/catenda/help-center/main/images/xt4043w9/04-actions.png)

**リンク/リンク解除** 3D内のモデルからオブジェクトを選択すると、選択した要素にリンク/リンク解除することができます。

**プレビュー**ドキュメントをロードせずにドキュメントのプレビューを開きます。これは、多くの画像があるフォルダで特に便利です。単一ドキュメントが選択されている場合にのみ表示されます

**ダウンロード**「ダウンロード」をクリックして、選択したドキュメントをダウンロードします。単一ドキュメントが選択されている場合にのみ表示されます

### 5.2 **名前**

フォルダの名前をクリックして、その内容を表示します。ドキュメントの名前をクリックして、その内容を表示します

### 5.3 **URL**

この列のダウンロードボタンをクリックして、ドキュメントをダウンロードします。

### 5.4 **リンク**

ドキュメントにリンクされたオブジェクトがある場合は、ここにリンクされたオブジェクトの数が表示されます。この数字をクリックすると、以下が可能になります：

**オブジェクトを選択**

**オブジェクトを分離**

**クエリとして読み込む**

## 6. **右側の情報メニュー**

ドキュメントリストでドキュメントを初めて選択するとき、右側のメニューが閉じている場合があります。[ドキュメントバナー](https://support.catenda.com/ja/articles/8461918-ドキュメントバナー-ナビゲーション)の右下にある情報ボタンをクリックすると、このメニューを展開できます。

![](https://raw.githubusercontent.com/catenda/help-center/main/images/xt4043w9/05-right-information-menu.png)

### 6.1 **リンクされたオブジェクト**

ここで、SharePointドキュメントにオブジェクトをリンクできます。

### 6.2 **トピック**

ドキュメントを開くと、トピックメニューが表示されます。ここで、SharePointドキュメントをトピックに添付できます。

### 6.3 **件のドキュメント**

SharePointのドキュメントやフォルダーも、ドキュメントページのドキュメントやフォルダーにリンクできます。これは、ドキュメントページの右側のメニューから行います。詳細は記事 [Linking documents, folders and URLs](https://support.catenda.com/ja/articles/18957197-ドキュメント-フォルダ-urlのリンク) をご覧ください。

## 7. **権限**

SharePointのドキュメントライブラリからCatendaにドキュメントをアップロードする際、SharePoint REST APIが使用されます（[pnpjs](https://pnp.github.io/pnpjs/)ライブラリ経由）。これらの権限はspfx-solutionsに対してOOTBで付与されているため、追加の付与は不要です。Catendaのバックエンドにアクセスするためにアプリに必要な付与は以下のとおりです。以下のスコープで委任された権限のみが使用されます：_[User.Read](https://graphpermissions.merill.net/permission/User.Read) [offline\_access](https://graphpermissions.merill.net/permission/offline_access) [Files.Read](https://graphpermissions.merill.net/permission/Files.Read)_ _[Sites.Read.All](https://graphpermissions.merill.net/permission/Sites.Read.All)_ 上記のアクセスは、ドキュメントをユーザーのCatendaプロジェクトに共有する承認のためにのみ使用されます。[制限付きSharePointアクセス](#restricted-sharepoint-access)を使用する場合、_Sites.Read.All_の代わりに_[Sites.Selected](https://graphpermissions.merill.net/permission/Sites.Selected)_が使用されます。

ユーザーがライブラリを接続すると、Microsoftはこれらのアクセス許可に同意するよう求めます。

![Bimsync Sharepoint Library の「要求されているアクセス許可」ダイアログ](https://raw.githubusercontent.com/catenda/help-center/main/images/xt4043w9/06-permissions.png)

管理者がアプリ **Bimsync Sharepoint Library** を組織に対して承認すると、そのアプリはMicrosoft Entra 管理センターの **Enterprise applications** に表示されます。**Security** の下にある **Permissions** ページには、管理者が **Admin consent** タブで承認したアクセス許可が表示され、各行の **Granted through** には **Admin consent** と表示されます。組織全体に対する承認では _Files.Read.All_ も表示されます。ユーザーがサインインすると、アプリ自体は _Files.Read_ のみを要求し、これは **Read your files** と表示されます。後で承認を取り消すには、行末の三つの点をクリックし、**Revoke permission** をクリックします。_必要な権限:_ グローバル管理者またはクラウド アプリケーション管理者

![Bimsync Sharepoint Library の「Admin consent」タブ](https://raw.githubusercontent.com/catenda/help-center/main/images/xt4043w9/07-permissions.png)

## 8. **制限付きSharePointアクセス**

制限付きSharePointアクセスは、エンタープライズのお客様にご利用いただけます。Catendaの組織は、プロジェクト内のSharePointライブラリに制限付きアクセスを使用するよう要求できます。その場合、Catendaは、会社のMicrosoft 365管理者が付与したSharePointサイトのみを読み取ります。これがない場合、Catendaは、サインインしたライブラリ作成者が読み取れるすべてのサイトを読み取ることができます。制限付きアクセスは、アプリに必要なアクセス権のみを付与するIT部門に適しています。

オプションは、Catenda組織ごとに、その組織が所有するすべてのプロジェクトに対して、[組織オプション](https://support.catenda.com/ja/articles/8224886-組織オプション#restricted-sharepoint-access)として設定されます。複数のCatenda組織を持つ企業は、SharePointライブラリを含むプロジェクトを所有する各組織に対して設定します。

### 8.1 **サイトの付与**

サイトを共有する前に、Microsoft 365 管理者は、制限付きアプリ **Bimsync Sharepoint Library (Restricted access)** に対して、_Sites.Selected_ アクセス許可を使用してそのサイトへのアクセスを許可します。ライブラリ作成者がアクセスを許可すると、Microsoftはこの制限付きアプリを表示します。そのリストは一行だけ異なります。**Read items in all site collections** の代わりに **Access selected Sites, on behalf of the signed-in user** と表示されます。

![Bimsync Sharepoint Library (Restricted access) の「要求されているアクセス許可」ダイアログ](https://raw.githubusercontent.com/catenda/help-center/main/images/xt4043w9/08-granting-a-site.png)

### 8.2 **承認の確認**

制限付きアプリの承認も[同じ方法](#permissions)で、アプリ自身の**Permissions**ページで確認します。その**Admin consent**タブには、_Sites.Read.All_の代わりに_Sites.Selected_が表示されます。

![Bimsync Sharepoint Library (Restricted access) の「Admin consent」タブ](https://raw.githubusercontent.com/catenda/help-center/main/images/xt4043w9/09-checking-the-approval.png)

### 8.3 **サイトの選択**

ライブラリ設定の**共有フォルダー**で、ライブラリ作成者は、サイトを開いたブラウザーからコピーしたSharePointサイトのアドレスを貼り付けます。設定ページには、管理者がまずそのサイトを付与する必要があることが表示されます。サイトが見つかると、通常どおりドキュメントライブラリとフォルダーを選択します。

### 8.4 **既存のライブラリ**

制限付きアクセスが設定される前に接続されたSharePointライブラリは、再度接続する必要があります。ライブラリ作成者は、ライブラリ設定で再度アクセスを付与し、サイトのURLを貼り付けます。制限付きアクセスがオフに戻された場合も同様です。
