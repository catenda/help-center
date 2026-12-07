# topic board内のテーブルビュー

[トピックページ](https://support.catenda.com/ja/articles/4670271-トピックページ)のトピックテーブル右上にある「テーブルビュー」(**4**)をクリックします。リストビューやカンバンビューと並ぶ、トピックテーブルのビューのひとつです。デフォルトでは、テーブルにはリストビューが表示されます。トピックテーブルのビュー設定はグローバル設定です。好みのビューを選択すると、そのユーザーにとって、どのプロジェクトのどのトピックリストのトピックテーブルも、そのビューで表示されます。

## 1. **Topics table**

テーブルビューが設定されている場合、topics tableは次のようなものになります。

![](https://raw.githubusercontent.com/catenda/help-center/main/images/a4h2jb40/01-topics-table.png)

[ここをクリック](https://support.catenda.com/ja/articles/11748020-catendaのテーブル)してCatendaのテーブルの操作方法を詳しく確認してください。topicが作成されてtableが読み込まれるとすぐに、そのtopicはtopics tableの行として表示されます。デフォルトでオープンフィルターが有効になっており、クローズドtopicはフィルターされるまで非表示になる場合があることに注意してください。

### 1.1 **表示中に行われた変更**

表示されているtopicのいずれかに変更が加えられると、変更が加えられたことを示す通知がtableの下部に表示される場合があります。この通知の「fetch changes」をクリックして、表示中のtopicに対して加えられた変更を読み込みます。変更を取得すると、新しいtopicの行がtableにスライドして入り、削除されたtopicの行がtableからスライドして出るアニメーションが再生されます。

### 1.2 **選択されたアイテムアクション**

topicの行を選択すると、topics tableの上部に選択されたアイテムアクションメニューが表示されます。以下は、選択されたアイテムアクションメニューの一例です:

![](https://raw.githubusercontent.com/catenda/help-center/main/images/a4h2jb40/02-selected-item-actions.png)

[ここをクリック](https://support.catenda.com/ja/articles/4670284-トピックテーブルのアクション)して、選択されたアイテムアクションメニューについて詳しく確認してください。

### 1.3 **行の内容**

tableが最初に読み込まれるとき、最大100行が表示されます。tableに100行以上ある場合は、下にスクロールして次の100行を読み込みます。

**Topic行** topicの行の内容を開くと、tableがtopicsページにそのtopicの内容を表示するように変更されます。

### 1.4 **列**

topics tableの一部の列はデフォルトで有効になっていますが、他の列は非表示にすることができ、有効にする必要があります。設定された列の順序に基づいて、最初の列が表示され、tableの他の有効な列を表示するために横方向にスクロールが必要な場合があります。documentsページの列のデフォルトの順序と表示設定は次のとおりです:

<div class="intercom-interblocks-table-container"><table role="presentation" style="border: 1px solid #c6c9c0; border-radius: 6px; border-collapse: separate; border-spacing: 0;"><tbody><tr><td style="background-color: #e3e7fa80; padding: 8px;"><h3 id="h_c1e113234b">Topics table列</h3></td></tr><tr><td style="background-color: #e8e8e880; border-top: 1px solid #c6c9c0; padding: 8px;"><p>チェックボックス - <i>デフォルト</i> </p></td></tr><tr><td style="border-top: 1px solid #c6c9c0; padding: 8px;"><p>この列のチェックボックスをクリックして、topicsを選択に追加します。</p><p><a class="intercom-content-link" href="#h_e2ba9177de">選択オプション</a>を参照してください。</p></td></tr><tr><td style="background-color: #e8e8e880; border-top: 1px solid #c6c9c0; padding: 8px;"><p># - <i>デフォルト</i> </p></td></tr><tr><td style="border-top: 1px solid #c6c9c0; padding: 8px;"><p>Topic インデックス </p></td></tr><tr><td style="background-color: #e8e8e880; border-top: 1px solid #c6c9c0; padding: 8px;"><p>タイトル - <i>デフォルト</i></p></td></tr><tr><td style="border-top: 1px solid #c6c9c0; padding: 8px;"><p>topicのタイトル </p></td></tr><tr><td style="background-color: #e8e8e880; border-top: 1px solid #c6c9c0; padding: 8px;"><p>担当者 - <i>デフォルト</i></p></td></tr><tr><td style="border-top: 1px solid #c6c9c0; padding: 8px;"><p>topicの担当者 </p></td></tr><tr><td style="background-color: #e8e8e880; border-top: 1px solid #c6c9c0; padding: 8px;"><p>ステータス - <i>デフォルト</i></p></td></tr><tr><td style="border-top: 1px solid #c6c9c0; padding: 8px;"><p>topicのステータス </p></td></tr><tr><td style="background-color: #e8e8e880; border-top: 1px solid #c6c9c0; padding: 8px;"><p>Topic board - <i>デフォルト</i></p></td></tr><tr><td style="border-top: 1px solid #c6c9c0; padding: 8px;"><p>topicが存在するtopic board。 </p></td></tr><tr><td style="background-color: #feedaf80; border-top: 1px solid #c6c9c0; padding: 8px;"><p><b>注:</b> 単一のtopic boardが表示されている場合、この列の内容は常に同じboardになります。複数のboardからのtopicが表示されている場合、この列を表示できます。</p></td></tr><tr><td style="background-color: #e8e8e880; border-top: 1px solid #c6c9c0; padding: 8px;"><p>期日 - <i>デフォルト</i></p></td></tr><tr><td style="border-top: 1px solid #c6c9c0; padding: 8px;"><p>topicの期日</p></td></tr><tr><td style="background-color: #e8e8e880; border-top: 1px solid #c6c9c0; padding: 8px;"><p>依頼者 - <i>デフォルト</i> </p></td></tr><tr><td style="border-top: 1px solid #c6c9c0; padding: 8px;"><p>topicの依頼者 </p></td></tr><tr><td style="background-color: #e8e8e880; border-top: 1px solid #c6c9c0; padding: 8px;"><p>ラベル - デフォルト</p></td></tr><tr><td style="border-top: 1px solid #c6c9c0; padding: 8px;"><p>topicsに設定されたラベル</p></td></tr><tr><td style="background-color: #feedaf80; border-top: 1px solid #c6c9c0; padding: 8px;"><p><b>注:</b> topicラベルが列に合わない場合は、3つのドットが付いたボタンをクリックして、topicにどのラベルが付いているかを確認できます。 </p></td></tr><tr><td style="background-color: #e8e8e880; border-top: 1px solid #c6c9c0; padding: 8px;"><p>タイプ - <i>デフォルト</i> </p></td></tr><tr><td style="border-top: 1px solid #c6c9c0; padding: 8px;"><p>topicのタイプ </p></td></tr><tr><td style="background-color: #e8e8e880; border-top: 1px solid #c6c9c0; padding: 8px;"><p>作成者 - <i>デフォルト</i></p></td></tr><tr><td style="border-top: 1px solid #c6c9c0; padding: 8px;"><p>topicを作成したメンバー </p></td></tr><tr><td style="background-color: #e8e8e880; border-top: 1px solid #c6c9c0; padding: 8px;"><p>作成 - <i>デフォルト</i> </p></td></tr><tr><td style="border-top: 1px solid #c6c9c0; padding: 8px;"><p>topicが作成された日時 </p></td></tr><tr><td style="background-color: #e8e8e880; border-top: 1px solid #c6c9c0; padding: 8px;"><p>Milestone - <i>デフォルト</i></p></td></tr><tr><td style="border-top: 1px solid #c6c9c0; padding: 8px;"><p>topicに設定されたmilestone </p></td></tr><tr><td style="background-color: #e8e8e880; border-top: 1px solid #c6c9c0; padding: 8px;"><p>更新 - <i>デフォルト</i></p></td></tr><tr><td style="border-top: 1px solid #c6c9c0; padding: 8px;"><p>topicが最後に更新された日時 </p></td></tr><tr><td style="background-color: #e8e8e880; border-top: 1px solid #c6c9c0; padding: 8px;"><p>コメント数</p></td></tr><tr><td style="border-top: 1px solid #c6c9c0; padding: 8px;"><p>topicのコメント数 </p></td></tr><tr><td style="background-color: #e8e8e880; border-top: 1px solid #c6c9c0; padding: 8px;"><p>ドキュメント数</p></td></tr><tr><td style="border-top: 1px solid #c6c9c0; padding: 8px;"><p>topicにリンクされているドキュメント数 </p></td></tr><tr><td style="background-color: #e8e8e880; border-top: 1px solid #c6c9c0; padding: 8px;"><p>カスタムフィールド</p></td></tr><tr><td style="border-top: 1px solid #c6c9c0; padding: 8px;"><p>topic boardの設定で設定されたカスタムフィールドごとに1列。</p></td></tr></tbody></table></div>

## 2. **Topic選択**

### 2.1 **1. 選択ボックスでtopicsを選択**

チェックボックスをクリックしてリストからtopicを選択します。リンクがない行のtopic内の任意の場所をクリックして選択することもできます。

![](https://raw.githubusercontent.com/catenda/help-center/main/images/a4h2jb40/03-1-selecting-topics-with-selection-box.png)

**行選択** topicを選択した後、`shift + click`で間にあるすべてのtopicsを選択できます。

**選択の編集** `ctrl + click`でtopicを選択に追加/削除することもできます

### 2.2 **2. すべてを選択**

topic board(s)内のすべてのtopicsを選択します。topic boardを開くと100個のtopicsが読み込まれます。100個のtopics以下にスクロールするとさらに多くのtopicsが読み込まれます。このボックスを初めてチェックすると、読み込んだすべてのtopicsが選択されます。boardに多くのtopicsがあり、すべてを読み込むためにスクロールしたくない場合は、フィルターの「すべてを選択」をクリックすると、選択ボックスをチェックしたときに「topicsが選択されました」の直後に表示されます。

![](https://raw.githubusercontent.com/catenda/help-center/main/images/a4h2jb40/04-2-select-all.png)

## 3. **6. 列ドロップダウン**

topics tableの右上に「Columns」ドロップダウンがあります。

![](https://raw.githubusercontent.com/catenda/help-center/main/images/a4h2jb40/05-6-columns-dropdown.png)

このドロップダウンでは、tableの列の並べ替えと切り替えができます。列の並べ替えと切り替えの設定は、topic boardとプロジェクト全体で記憶され、アカウントに保存されます。これは、ブラウザーを閉じて再度開いても、その順序が保持されることを意味します。列をtableの外にドラッグして誤って非表示にした場合は、ここで再度オンにできます。デフォルトではすべての列がオンで、この順序です:

## 4. **3. ヘッダー行**

### 4.1 **ソート**

列のヘッダーをクリックすると、その列でソートできます。もう一度クリックすると、別の方法でソートされます。デフォルトでは、「Created」列がソートされます。ソート設定を変更した場合、次回topic boardを開くまで記憶されます。

### 4.2 **列ヘッダーのドラッグ**

列ヘッダーは左右にドラッグして並べ替えられます。列ヘッダーをtableの外にドラッグして列を無効にできます。右上の[列ドロップダウン](#h_9e88dec7ef)で列を再度有効にできます。

![](https://raw.githubusercontent.com/catenda/help-center/main/images/a4h2jb40/06-dragging-column-headers.png)

### 4.3 **列幅**

2つの列の間の線の上にマウスを移動すると、ドラッグして列の幅を変更できます。列の幅の設定は、topic boardとプロジェクト全体で記憶され、アカウントに保存されます。2つの列の間の領域をダブルクリックして、列内のテキストに自動フィットさせることができます。

_カーソルの変更_ 適切な場所の上に移動するとカーソルがリサイズポインターに変わります

![](https://raw.githubusercontent.com/catenda/help-center/main/images/a4h2jb40/07-column-width.png)

## 5. **4. ビューボタン**

[リストビュー](https://support.catenda.com/ja/articles/6941232-トピックリストのリストビュー)、テーブルビュー、カンバンビューを切り替えます。ビューボタンが並んでおり、現在アクティブなものはハイライト表示されます。カンバンビューでは、トピックが幅の狭い複数の列にカードとして表示され、各列は個別にスクロールします。[カンバンビューの詳細](https://support.catenda.com/ja/articles/18776382-トピックリストのカンバン表示)をご覧ください。

<img alt="リストビューがアクティブな状態のビューボタン" src="https://raw.githubusercontent.com/catenda/help-center/main/images/a4h2jb40/inline-1d47aee9e199.png" width="207"/> <img alt="テーブルビューがアクティブな状態のビューボタン" src="https://raw.githubusercontent.com/catenda/help-center/main/images/a4h2jb40/inline-12b43ca04dc7.png" width="175"/> <img alt="カンバンビューがアクティブな状態のビューボタン" src="https://raw.githubusercontent.com/catenda/help-center/main/images/a4h2jb40/inline-ca646c8834fa.png" width="228"/>

## 6. **5. コンパクトビュー**

コンパクトビューは、テーブルビューとカンバンビューで利用できます。解像度の低い画面で便利です

![](https://raw.githubusercontent.com/catenda/help-center/main/images/a4h2jb40/09-5-compact-view.png)

## 7. **スクロールバー**

### 7.1 **7. 垂直スクロールバー**

このバーをドラッグしてtopic boardを水平方向にスクロールします

### 7.2 **8. 水平スクロールバーと合計行**

カスタムフィールド列内のすべての値の合計を表示します。このバーをドラッグしてtopic boardを垂直方向にスクロールします

## 8. **サブページ**

topicsページのサブページとして見つけることができるページは以下の通りです。topicsページのサブページは左側のナビゲーションメニューにあります。

### 8.1 **Boards**

[ボード](https://support.catenda.com/ja/articles/9413644-ボードページ) - すべてのトピックリストの概要

### 8.2 **Milestones**

[マイルストーン](https://support.catenda.com/ja/articles/4670266-マイルストーンページ) - プロジェクトの重要な日付

### 8.3 **Statistics**

[統計](https://support.catenda.com/ja/articles/7575491-統計ページ) - 現在のトピックリストの統計を表示

### 8.4 **Settings**

[設定ページ](https://support.catenda.com/ja/articles/4670277-トピックリスト設定ページ)をクリックすると、現在のトピックリストの設定ページが開きます。_必要なアクセス権:_ トピックリストへのフルアクセス権限
