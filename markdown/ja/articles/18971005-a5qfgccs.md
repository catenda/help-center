# SSOサインインのトラブルシューティング

> 会社のシングルサインオン（SSO）でサインインした際に、500エラーやAADSTS700016などのエラーが発生した場合の確認事項と、ITチームに送るテキストについて説明します。

これらの問題は、会社のシングルサインオン（SSO）でサインインするユーザーにのみ発生します。ほとんどは、会社のITチームがIDプロバイダーで修正します。Catendaパスワードに関する問題については、[サインインとパスワード](https://support.catenda.com/ja/articles/10798891-サインインとパスワード)で説明しています。

## 1. **問題**

### 1.1 **サインイン後の500エラー**

SSOでサインインした直後に、Catenda Hubに**Error [500]**が表示されます。IDプロバイダーが送信したメールアドレスが、ユーザーのCatendaアカウントのメールアドレスと異なっています。そのため、Catendaは一致するアカウントを見つけられず、サインインが停止します。会社のIT管理者は、IDプロバイダーがそのユーザーに対して送信しているメールアドレスを確認してください。

![SSOでサインインした後に表示される、「前のページに戻る」ボタンのあるError 「500」ページ](https://raw.githubusercontent.com/catenda/help-center/main/images/a5qfgccs/01-500-error-after-signing-in.png)

### 1.2 **AADSTS700016**

[アドオンのサインインページ](https://github.com/catenda/help-center-ops/blob/content/content/202-account-management/106-add-on-sign-in-page/EN_add-on-sign-in-page-svy454s3.md)で会社のボタンをクリックすると、Microsoftが次のメッセージとともにエラー`AADSTS700016`を表示します: `Application with identifier 'https://auth.catenda.com/realms/hub' was not found in the directory`。会社のMicrosoft Entra IDには、ユーザーがサインインするテナントに、この識別子を持つエンタープライズアプリケーションが存在しません。このエラーはCatendaに到達する前に発生するため、このページを使用するすべてのアドオンで同じです。

アドオンのサインインページは、[シングルサインオン（SSO）](https://support.catenda.com/ja/articles/18706830-シングルサインオン-sso#setting-up-sso)で説明されているように、Catenda Hub用とは別の独自のエンタープライズアプリケーションを使用します。会社の管理者は、Microsoft Entra IDで次の点を確認します:

- 識別子（Entity ID）は`https://auth.catenda.com/realms/hub`です。
- 返信URL（ACS）は、Catendaサポートから提供されたものです。
- ユーザーがサインインするテナントに存在する必要があります。これは企業グループ内で異なる場合があります。
- サインインするユーザーが、このアプリケーションの担当者として割り当てられています。

それまでは、Catendaパスワードを持つユーザーは、ユーザー名とパスワードでサインインできます。

## 2. **ITチームに送るテキスト**

ユーザーはこのテキストをコピーし、必要事項を記入して、会社のITチームに送信できます。

```
件名: 依頼: 会社アカウントでのCatendaへのサインイン

お疲れ様です、

会社アカウントでCatendaにサインインするとエラーになります。表示されるメッセージ: [エラーメッセージ]

エラーの内容に応じて、IDプロバイダーで以下を確認する必要があります:

[ ] Catenda HubでのError [500]: 自分のアカウントに送信されたメールアドレスが、自分のCatendaアカウントのメールアドレスと同じである: [メールアドレス]
[ ] AADSTS700016: Catenda Hub用とは別に、アドオンのサインインページ用のエンタープライズアプリケーション（SAML）が存在する
[ ] AADSTS700016: その識別子（Entity ID）がhttps://auth.catenda.com/realms/hubであり、返信URL（ACS）がCatendaサポートから提供されたURLである
[ ] AADSTS700016: このアプリケーションが、私たちがサインインするテナント内にあり、自分のアカウントまたは所属するグループが担当者として割り当てられている

SSOの設定手順:
https://support.catenda.com/ja/articles/18706830-シングルサインオン-sso

よろしくお願いします。
[お名前]
```
