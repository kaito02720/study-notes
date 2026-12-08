---
title: "【勉強】IGA（アイデンティティガバナンス＆管理）— パスワード管理（SailPoint ISC：パスワードポリシー・同期グループ・セルフサービスリセット）（2026-12-09）"
date: 2026-12-09
product: IGA（アイデンティティガバナンス＆管理）
notion_url: https://app.notion.com/p/4303617f2dbe81e0a9adf9703bab6207
---

# 【勉強】IGA（アイデンティティガバナンス＆管理）— パスワード管理（SailPoint ISC：パスワードポリシー・同期グループ・セルフサービスリセット）（2026-12-09）

> 前提：15 周目のテーマ「**パスワードリセットとアカウント回復**」の 5 本目です。12/2 の Entra ID 編、12/3 の Okta Workforce Identity Cloud 編、12/7 の Ping Identity 編、12/8 の Auth0 編に続き、今日は IGA 版です。これまでの IGA 編は Entra ID Governance を中心にしてきましたが、Microsoft Learn を見る限り、Entra には「複数システムのパスワードをまとめて管理する」機能は見当たりません（オンプレ AD へのパスワードライトバックは SSPR の機能で、Entra ID P1 の範囲です）。そこで今回は、IGA 製品の古典的な機能である **パスワード管理** を、SailPoint Identity Security Cloud（以下 ISC）を例に見ます。

## 今日のテーマ
社内に AD、SaaS、業務システムが並んでいると、パスワードは「システムの数だけ」存在します。IGA 製品はそれを **パスワードポリシー** と **パスワード同期グループ** で束ね、ヘルプデスクを通さずに利用者自身がリセットできるようにします。その仕組みと、つまずきやすい点を学びます。

## 概要
これまでの 4 本は、IdP（Entra ID、Okta、PingOne、Auth0）の **自分のパスワード** をリセットする話でした。IdP のパスワードは 1 つなので、SSO できるアプリならそれで十分です。

しかし現実には、SSO に乗らないシステムが残ります。オンプレの業務システム、SAML/OIDC に対応しない古いアプリ、AD とは別に管理されている LDAP などです。インフラの感覚でいえば、各サーバーにローカルアカウントが散らばっていて、パスワード変更のたびに全台を回る状態に近いでしょう。

ISC の Password Management は、IGA 製品がすでに接続している **ソース**（管理対象システム。AD や各種アプリのコネクター接続先）に対して、次のことを行います。

- ソースごとに守るべきパスワード要件（**パスワードポリシー**）を定義する
- 複数ソースのパスワードを同じ値にそろえる（**パスワード同期グループ**）
- 利用者が本人確認のうえ、自分でリセット・ロック解除する

## 押さえる要点

- **ソースとアクセスアプリケーション**：ソースは IGA が接続しているシステム、アクセスアプリケーションは利用者から見える「アプリ」です。パスワード管理を使うには、対象システムにアクセスアプリケーションを用意しておくことが前提です。
- **パスワードポリシー**：最小文字数（既定 8）、最小英字数（既定 1）、最小数字数（既定 1）、アカウント属性や表示名の断片を含めない、パスワード辞書に載った単語を禁止する、などを設定します。パスワード管理を有効にしたソースは、明示的に別ポリシーを割り当てない限り **既定ポリシー** を使います。
- **パスワード履歴は ISC 自身では強制しない**：公式ドキュメントに、パスワード履歴をネイティブには強制しないと明記されています。履歴チェックが必要なら、AD のように履歴を確認できるソースを同期グループに含めて、そちら側でチェックさせます。
- **パスワード同期グループ**：複数のダイレクトコネクトソース（コネクターで直接つながっているソース）のパスワードを同じ値にそろえる仕組みです。作成には「2 つ以上のソース」「各ソースに 1 つ以上のアクセスアプリケーション」「グループ内の全ソースに適用できるパスワードポリシー」が必要です。
- **ポリシーはソース側の要件と矛盾させない**：ISC のポリシーを通っても、ソース側（AD のパスワードポリシーなど）で弾かれれば失敗します。ISC のポリシーは、ソースの要件と同等以上に厳しくしておくのが安全です。
- **本人確認の方法**：既定の選択肢は、電話（音声通話またはコード）、メールへのコード送信、秘密の質問です。Duo や RSA SecurID などの MFA 連携も追加できます。2 要素認証を有効にすると、利用者は設定された方法のうち **2 つ** をこなす必要があります。
- **パスワード有効期限は AD のみ**：ポリシーで有効期限を設定できるのは AD ソースだけで、期限前に毎日リマインダーメールを送れます。
- **無効化されたアカウントはリセットできない**：先にアカウントを再有効化する必要があります。

次の図は、ポリシー・同期グループ・ソース・アクセスアプリケーションの関係を表したものです。同期グループに入ったソースは、グループに割り当てたポリシーに従います。

```mermaid
graph TD
  POL["パスワードポリシー<br>（同期グループ用）"] --> SG["パスワード同期グループ"]
  SG --> AD["ソース：Active Directory"]
  SG --> LDAP["ソース：LDAP"]
  AD --> APP1["アクセスアプリケーション<br>（AD に紐づくアプリ）"]
  LDAP --> APP2["アクセスアプリケーション<br>（LDAP に紐づくアプリ）"]
  DEF["既定ポリシー"] --> SA["同期グループ外のソース"]
  SA --> APP3["アクセスアプリケーション"]
```

## 手順や設定のイメージ

### 1. パスワードポリシーを作る
1. **Admin > Password Mgmt > Policies > Create New** を開く。
2. パスワード要件（文字数・文字種・属性の使用禁止など）を設定する。必要ならパスワード辞書の利用にチェックを入れる。
3. AD 向けなら有効期限とリマインダー開始日を設定する。
4. パスワード変更時に追加の MFA を求める条件（全ユーザー、社外ネットワークからの利用者など）を選ぶ。空のままにすると、追加の認証なしでリセットできてしまう点に注意します。

### 2. 同期グループを作る
1. **Admin > Password Mgmt > Sync Groups > Create New** で、グループ名とポリシーを指定する。
2. 同期させるソースを 2 つ以上選ぶ。

### 3. 本人確認の方法を決める
**Admin > Identity Management > Identity Profiles > Settings** の「Password Reset and User Unlock Settings」で、リセットとロック解除に使う方法を選び、2 要素認証を有効にします。電話番号のマスキングも有効にしておくことが推奨されています。

利用者は画面右上の **ユーザーアイコン** からドロップダウンで **Password Manager** を選び、パスワードを変更します。サインインできない場合は、リセット用の URL（DPR の公式手順の例では `https://<テナント名>.identitynow.com/passwordreset`）から手続きします。リセット・ロック解除それぞれの個別 URL のパスは、調査した資料のあいだで記述が食い違ったため要確認とします。

次の図は、同期グループに入ったソースのパスワードを利用者が変更するときの流れです。ISC はまず自分のポリシーで検査し、次に **認証ソース**（ISC へのサインインに使っているソース。ここでは AD）へ送ります。そこで受け付けられた場合にだけ、残りのソースへ同期します。

```mermaid
sequenceDiagram
  participant U as 利用者のブラウザ
  participant ISC as SailPoint ISC
  participant AD as 認証ソース（AD）
  participant L as 他のソース（LDAP など）
  U->>ISC: Password Manager で新しいパスワードを入力
  ISC->>ISC: パスワードポリシーで検査
  ISC->>AD: 新しいパスワードを設定
  AD-->>ISC: 成功（AD 側の要件も満たした）
  ISC->>L: 同じパスワードを設定
  L-->>ISC: 結果を返す
  ISC-->>U: 変更結果を表示（失敗時はメールと監査イベントにも記録）
```

### 4. Windows のログオン画面から使う（任意）
**Desktop Password Reset（DPR）** を端末に入れると、Windows のログオン画面に「Forgot Password」リンクが出ます。そこから制限付きブラウザで ISC のリセット画面が開き、リセットに成功するとアカウントのロックも解除されます。PC にサインインできない状態でも自分で復旧できるのが利点です。（DPR を使う場合にアイデンティティプロファイルを AD のパススルー認証にする必要があるかは、公式ページ間で記述が一致せず要確認です。）

## つまずきやすいところ・注意点

- **一部のソースだけ変わる「半端な状態」**：パススルー認証（ISC へのサインインを AD などに委ねる方式）を使っていない場合、あるソースは成功し、別のソースは失敗することがあります。失敗は「User Password Changed」メールと監査イベントで確認できます。エラーが再試行可能な種類なら、同期は 90 分間に最大 6 回まで再試行されます。
- **ポリシーの不一致**：同期グループのポリシーが、グループ内のどれかのソースの要件より緩いと、そのソースで失敗します。グループ内で **一番厳しいソース** に合わせてポリシーを作ります。
- **同期グループのソースに例外ポリシーは使えない**：特定の人だけ別ポリシーにする「例外」は、同期グループに入ったソースでは使えません。
- **AD 側で直接変えたパスワード**：ISC を通さずに AD のパスワードが変わった場合、そのままでは他のソースに広がりません。そのために **Password Interceptor** があり、AD で行われたパスワード変更を捕捉して、同期グループ内の AD 以外のソースへ反映します。導入先は通常ドメインコントローラーとされますが、公式ページには明記がなく要確認です。
- **履歴チェックを ISC に期待しない**：上で述べたとおり、履歴は ISC ではなくソース側で効かせます。
- **製品名の表記**：調べた時点の SailPoint 公式ドキュメントでは、製品名が「SailPoint Human Fabric」と表記されているページがあります。名称変更の扱いは要確認です。本記事では従来の Identity Security Cloud（ISC）で表記しています。

## 今日のまとめ

IdP のパスワードリセットは「1 つのパスワード」の話でした。IGA のパスワード管理は、**SSO に乗らないシステムを含めた複数のパスワード** を、ポリシーと同期グループで束ねる仕組みです。ポリシーはソース側の要件と矛盾させないこと、同期は認証ソースから順に進むこと、履歴はソース側で効かせること、の 3 点を押さえておきましょう。

### 重要用語のミニ辞書
- **ソース**：IGA が接続している管理対象システム（AD、LDAP、各種アプリ）。
- **アクセスアプリケーション**：利用者に見せるアプリの単位。パスワード管理の対象を決める前提になる。
- **パスワードポリシー**：ソースに適用するパスワード要件。割り当てなければ既定ポリシーが使われる。
- **パスワード同期グループ**：複数ソースのパスワードを同じ値にそろえる仕組み。
- **Password Interceptor**：AD で行われたパスワード変更を捕捉し、同期グループ内の他のソースへ広げる仕組み。
- **Desktop Password Reset（DPR）**：Windows ログオン画面から ISC のリセット画面を開くユーティリティ。

### 理解度チェック
1. 同期グループに AD と LDAP を入れた。同期グループのポリシーは最小 8 文字、AD のドメインポリシーは最小 12 文字。利用者が 10 文字のパスワードを設定しようとすると、どこで何が起きるか。
2. ISC のパスワードポリシーに「過去 5 世代の再利用禁止」を入れたい。どう実現するか。
3. 利用者が PC のロック画面でパスワードを忘れた。ヘルプデスクに電話せずに復旧するには、何を導入しておく必要があるか。

## 参考リンク
- [Password Management Overview（SailPoint）](https://documentation.sailpoint.com/saas/help/pwd/index.html)
- [Managing Password Sync Groups（SailPoint）](https://documentation.sailpoint.com/saas/help/pwd/sync_grps.html)
- [Managing Password Policies（SailPoint）](https://documentation.sailpoint.com/saas/help/pwd/pwd_policies/pwd_policies.html)
- [Password Requirements（SailPoint）](https://documentation.sailpoint.com/saas/help/pwd/pwd_policies/pwd_reqs.html)
- [Configuring User Authentication for Password Resets（SailPoint）](https://documentation.sailpoint.com/saas/help/pwd/pwd_reset.html)
- [Configuring Advanced Password Management Options（SailPoint）](https://documentation.sailpoint.com/saas/help/pwd/adv_config.html)
- [Desktop Password Reset（SailPoint）](https://documentation.sailpoint.com/connectors/dpr/ISC/help/desktop_password_reset/introduction.html)
- [Using Password Manager（SailPoint）](https://documentation.sailpoint.com/saas/user-help/password_manager.html)
- [SSPR パスワードライトバックの仕組み（Microsoft Learn）](https://learn.microsoft.com/entra/identity/authentication/concept-sspr-writeback)
