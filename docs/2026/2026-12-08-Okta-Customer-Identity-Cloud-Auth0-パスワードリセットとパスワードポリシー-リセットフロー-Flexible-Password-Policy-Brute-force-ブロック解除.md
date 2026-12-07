---
title: "【勉強】Okta Customer Identity Cloud (Auth0) — パスワードリセットとパスワードポリシー（リセットフロー・Flexible Password Policy・Brute-force ブロック解除）（2026-12-08）"
date: 2026-12-08
product: Okta Customer Identity Cloud (Auth0)
notion_url: https://app.notion.com/p/42f3617f2dbe817f81edee77ff90dafe
---

# 【勉強】Okta Customer Identity Cloud (Auth0) — パスワードリセットとパスワードポリシー（リセットフロー・Flexible Password Policy・Brute-force ブロック解除）（2026-12-08）

> 前提：15 周目のテーマ「**パスワードリセットとアカウント回復**」の 4 本目です。12/2 の Entra ID 編、12/3 の Okta Workforce Identity Cloud 編、12/7 の Ping Identity 編に続き、今日は Auth0（Okta Customer Identity Cloud）を扱います。11/9 の Attack Protection 編、8/31 の認証ポリシーと MFA 編と関係の深い回です。

## 今日のテーマ

Auth0 のデータベース接続で「パスワードを忘れた」「ブロックされた」ユーザーを復旧させる仕組みを学びます。中心は 3 つです。**パスワードリセットの方法**（メールのリンクか、直接設定か）、**パスワードポリシー**（何を禁止するか）、**Brute-force ブロックの解除**です。

## 概要

Auth0 でパスワードを持つのは、Auth0 自身がユーザーを保存する**データベース接続**（Database Connection）のユーザーだけです。Google などのソーシャル接続や、SAML などのエンタープライズ接続のユーザーは、パスワードを外部の IdP（ID プロバイダー＝本人確認をする側のサービス）が持っています。そのため、リセットもその IdP 側で行います。Auth0 のパスワードポリシーも、これらの接続には効きません。

これまでの 3 製品は社員向け（Workforce）でした。Auth0 は顧客向け（CIAM）なので、ユーザーは数が多く、ヘルプデスクに電話してくれるとは限りません。**メールで自分でリセットしてもらう**のが基本になります。

## 押さえる要点

- **リセットの方法は大きく 2 つ**
  - **対話的なリセットフロー**：ユーザーのメールにリセット用リンクを送り、ユーザー自身が新しいパスワードを決める。
  - **直接設定**：管理者が Dashboard（User Management → Users → 対象ユーザー → Danger Zone の Change Password で「Change」）か、Management API の「Update a User」（`PATCH /api/v2/users/{id}`）で新しいパスワードを設定する。Management API の場合も Dashboard で設定した強度ポリシーが適用されると公式に明記されている（Dashboard から設定した場合の扱いは記載がなく要確認）。**ユーザーには通知が届かない**。
- **対話的フローの入口は 3 つ**
  - Universal Login のサインイン画面の「パスワードを忘れた」リンク。
  - Authentication API の `POST /dbconnections/change_password`（`email` と `connection` が必須）。データベース接続専用で、成功すると「メールを送った」という文字列が返る。
  - Management API の**パスワード変更チケット**（Create a Password Change Ticket）。リセット用 URL を発行するだけで、メールは送らない。URL の有効期間 `ttl_sec` は未指定なら 432000 秒（5 日）。必要なスコープは `create:user_tickets`。公式ドキュメントは「本人確認はアプリ側で別途行う責任がある」と注意している。
- **リンクの性質**：メールのリンクは 1 回しか使えない。複数回メールを送った場合、有効なのは**最新のメールのリンクだけ**。
- **リセットするとセッションが切れる**：公式ドキュメントに「パスワードをリセットするとユーザーのセッションは期限切れになる」とある。他の端末でログインしたままの状態を断ち切れる、ということ。リフレッシュトークンまで失効するかは今回の調査範囲の公式ドキュメントに記述がなく、**要確認**。
- **リセットに 2 要素目を足せる**：Actions の **Password Reset / Post Challenge** トリガーは「最初のチャレンジ（ふつうはメールのリンク）を完了した後、新しいパスワードを設定する前」に動く。ここで `api.authentication.challengeWith()` を呼ぶと、OTP や WebAuthn などの MFA を追加で求められる。`api.access.deny()` でリセット自体を拒否することもできる。Universal Login が前提で、Classic Login では動かない。AD/LDAP 接続も対象外。
- **パスワードポリシーは新旧 2 系統**
  - 従来型：強度（Strength）を None / Low / Fair / Good / Excellent の 5 段階から選ぶ。Fair は小文字・大文字・数字を各 1 文字以上、Good は小文字・大文字・数字・記号のうち 3 種類以上、Excellent はさらに「同じ文字の 3 連続以上を禁止」。日本語版の公式ドキュメントでは最小文字数が Low 6・Fair 8・Good 8・Excellent 10 文字とされている（英語版には文字数の表がない）。
  - 加えて、**パスワード履歴**（直近の何世代かを再利用禁止。最大 24 世代）、**辞書チェック**（よくある 1 万語を禁止＋独自の禁止語）、**個人情報の禁止**（name、username、メールアドレスの @ より前などを含むパスワードを禁止）を個別にオンにできる。
  - 新しい **Flexible Password Policy**：文字種の条件を 1 つずつ選べるほか、連続文字（abc など 3 文字以上）の禁止、辞書を 1 万語／10 万語から選択、ブロック対象の個人情報フィールドを最大 12 個まで指定、といった細かい設定ができる。72 バイトを超えるパスワードを「切り詰める」か「エラーにする」かも選べる。
- **Brute-force Protection によるブロック**：同じ IP アドレスから同じユーザー識別子へのログイン失敗が閾値に達すると、その**ユーザー×IP の組み合わせ**でログインをブロックする。閾値の既定は 10 回で、カスタムなら 1〜100 回。別オプションの **Account Lockout**（既定はオフ）を有効にすると、IP に関係なくそのユーザーへの全ログインをブロックする。
- **ブロックが解ける条件**（公式ドキュメントの列挙）
  - 最後の失敗から 30 日が経過する。
  - 管理者が Management API でブロックを削除する（`DELETE /api/v2/user-blocks/{id}`、または識別子を指定して `DELETE /api/v2/user-blocks`）。
  - 管理者が閾値を上げる。
  - ユーザーが通知メールのブロック解除リンクを押す（設定している場合）。
  - **ユーザーがパスワードを変更する**。
- **ブロックは 2 種類ある**：Brute-force によるブロック（user-blocks）と、管理者がユーザーに付けるブロック（tenant administrator block、ユーザーの `blocked` 属性）は別の仕組み。`DELETE /api/v2/user-blocks` で消えるのは前者だけ。後者については「Management API でパスワードをリセットすると管理者ブロックも解除される」と公式に書かれている（ユーザー自身のリセットで解除されるかは記載がない）。

## 手順や設定のイメージ

ユーザー視点のリセットの流れを図にしました。メールのリンクを開く場面も含めて、画面のやり取りはすべてユーザーのブラウザ上で起きます。

```mermaid
sequenceDiagram
  participant B as ユーザーのブラウザ
  participant App as アプリ
  participant A as Auth0（Universal Login）
  participant M as ユーザーのメールボックス
  B->>App: アプリにアクセス
  App->>B: Auth0 へリダイレクト（/authorize）
  B->>A: サインイン画面を表示
  B->>A: パスワードを忘れたを選びメールアドレスを入力
  A->>M: リセット用リンクをメールで送信
  M-->>B: ユーザーがメールのリンクを開く
  B->>A: リセット画面を表示
  opt Post Challenge Action を設定した場合
    A->>B: 追加の MFA を要求
    B->>A: MFA に応答
  end
  B->>A: 新しいパスワードを入力
  A->>A: パスワードポリシーで検証して更新
  A->>B: 成功表示（既定のログインルートへ）
```

最後の部分について、公式ドキュメントは「Universal Login は成功時にユーザーを既定のログインルートへリダイレクトする」「メールテンプレートの Redirect URL は無視する」と説明しています。

### 1. パスワードポリシーを確認する

Dashboard の「Authentication → Database」で対象の接続を開き、「Authentication Methods」タブの Password の「Configure」から設定します。Flexible Password Policy に切り替えるにはバナーの「Activate」を押します。**この切り替えは Dashboard からは元に戻せません**（戻すには Management API を使う）。前提条件は、Auth0 自身のユーザーストアを使う接続（strategy が `auth0`）であること、Universal Login を使っていること、カスタムのパスワードリセット画面を使っていないことです。

Flexible Password Policy では、接続の `options.password_options` に設定が入ります（値は例）。

```json
{
  "options": {
    "password_options": {
      "history": { "active": true, "size": 5 },
      "dictionary": { "active": true, "default": "en_10k" }
    }
  }
}
```

### 2. アプリからリセットメールを送る

```bash
curl -X POST "https://YOUR_DOMAIN/dbconnections/change_password" \
  -H "Content-Type: application/json" \
  -d '{"client_id":"YOUR_CLIENT_ID","email":"user@example.com","connection":"Username-Password-Authentication"}'
```

`client_id` は通常は任意ですが、Post Challenge トリガーに Action を設定している場合は必須です。

### 3. ブロックされたユーザーを解除する

```bash
# ユーザーID（auth0|123456 の | を %7C にURLエンコード）を指定して Brute-force ブロックを解除
# トークンには update:users スコープが必要
curl -X DELETE "https://YOUR_DOMAIN/api/v2/user-blocks/auth0%7C123456" \
  -H "Authorization: Bearer MGMT_API_TOKEN"
```

ユーザー自身にパスワードをリセットしてもらうことでも解除できます。

## つまずきやすいところ・注意点

- **ソーシャル／エンタープライズ接続のユーザーには効かない**：Google アカウントでログインする人に「パスワードを忘れた」は使えません。リセットはその IdP 側で行います。
- **チケット URL は本人確認を飛ばせてしまう**：チケットの URL を知っている人なら誰でもパスワードを設定できます。メール以外の経路で渡すなら、アプリ側で本人確認を済ませてから発行します。
- **直接設定は通知されない**：管理者が設定しても本人には届きません。新しいパスワードの伝え方を運用で決めておく必要があります。
- **Brute-force の「30 日」は長い**：既定ではブロックは時間で自然に解けるまで 30 日かかります。問い合わせ対応では、パスワードリセットか API による解除が現実的です。
- **アカウントがリンクされている場合**：複数の接続のアカウントをリンクしているユーザーは、パスワード変更でブロックを解除するとき、リンクされた全アカウントのパスワードを変える必要があります。
- **ポリシーは既存のパスワードを遡って検査しない（と思われる）**：ポリシーは新規登録や変更のときに効く説明になっています。既存パスワードを強制的に変えさせる機能は今回の調査範囲の公式ドキュメントに記述がなく、**要確認**です。

## 今日のまとめ

### ミニ辞書

- **データベース接続**：Auth0 自身がユーザーとパスワードを保存する接続。パスワードリセットとパスワードポリシーの対象はここだけ。
- **パスワード変更チケット**：Management API で発行するリセット用 URL。メールは送られず、有効期間の既定は 5 日。
- **Post Challenge トリガー**：メールのリンクで本人確認した後、新しいパスワードを設定する前に動く Actions のトリガー。追加 MFA や拒否ができる。
- **Flexible Password Policy**：従来の 5 段階の強度設定に代わる、条件を個別に選べる新しいパスワードポリシー。
- **user-blocks**：Brute-force Protection が作るブロック。ユーザー識別子と IP の組み合わせ単位。

### 理解度チェック

1. Google アカウントでサインインしているユーザーから「パスワードをリセットしたい」と問い合わせがありました。Auth0 の管理者として何と答えますか。
2. Brute-force Protection でブロックされたユーザーが、管理者の手を借りずに自力でブロックを解除する方法を 2 つ挙げてください。
3. 管理者が Management API でパスワードを直接設定する方法と、チケット URL を発行する方法には、それぞれどんな注意点がありますか。

## 参考リンク

- [Change Users' Passwords（Auth0 Docs）](https://auth0.com/docs/authenticate/database-connections/password-change)
- [Change Password — Authentication API（Auth0 Docs）](https://auth0.com/docs/api/authentication/change-password/change-password)
- [Create a password change ticket — Management API（Auth0 Docs）](https://auth0.com/docs/api/management/v2/tickets/post-password-change)
- [About the Password Reset Post Challenge Trigger（Auth0 Docs）](https://auth0.com/docs/customize/actions/explore-triggers/password-reset-post-challenge)
- [Post Challenge API Object（Auth0 Docs）](https://auth0.com/docs/customize/actions/explore-triggers/password-reset-triggers/post-challenge-trigger/post-challenge-api-object)
- [Configure Password Policies in Auth0 Database Connections（Auth0 Docs）](https://auth0.com/docs/authenticate/database-connections/password-options)
- [Configure the Flexible Password Policy（Auth0 Docs）](https://auth0.com/docs/authenticate/database-connections/flexible-password-policy)
- [Auth0 データベース接続のパスワード強度（Auth0 Docs 日本語版）](https://auth0.com/docs/ja-jp/authenticate/database-connections/password-strength)
- [Brute-Force Protection（Auth0 Docs）](https://auth0.com/docs/secure/attack-protection/brute-force-protection)
- [Unblock a user by user ID — Management API（Auth0 Docs）](https://auth0.com/docs/api/management/v2/user-blocks/delete-user-blocks-by-id)
- [Block and Unblock Users（Auth0 Docs）](https://auth0.com/docs/manage-users/user-accounts/block-and-unblock-users)
