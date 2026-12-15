---
title: "【勉強】Okta Customer Identity Cloud (Auth0) — ワークロード ID（M2M アプリ・クライアントグラント・Private Key JWT・credentials-exchange）（2026-12-16）"
date: 2026-12-16
product: Okta Customer Identity Cloud (Auth0)
notion_url: https://app.notion.com/p/4373617f2dbe81338816c73d8aedfa94
---

# 【勉強】Okta Customer Identity Cloud (Auth0) — ワークロード ID（M2M アプリ・クライアントグラント・Private Key JWT・credentials-exchange）（2026-12-16）

## 今日のテーマ

人ではなく「プログラム」が API を呼ぶときの ID、つまり **Auth0 におけるワークロード ID** を学びます。12/11 の Entra ID 編（サービスプリンシパル・マネージド ID）、12/14 の Okta 編（API トークンとサービスアプリ）、12/15 の Ping 編（Worker アプリ）と同じテーマの Auth0 版です。中心は **M2M（Machine-to-Machine）アプリ**、権限の上限を決める **クライアントグラント**、そしてシークレットの代わりに鍵で認証する **Private Key JWT** です。

（9/24 の Terraform 編で M2M アプリを「使う側」として登場させましたが、今日は「トークンを出す側の仕組み」に踏み込みます。）

## 概要

Auth0 では、バッチ処理・CLI・バックエンドサービスのように**ユーザーがいない処理**が API を呼ぶとき、**Machine to Machine Applications** という種類のアプリを作り、OAuth 2.0 の **クライアントクレデンシャルフロー（Client Credentials Flow、RFC 6749 4.4 節）** でアクセストークンを取ります。公式は、このフローが向いているのは「CLI、デーモン、バックエンドサービス」だと説明しています。システムが認証・認可するのがユーザーではなくアプリそのものだからです。

インフラの感覚で言えば、M2M アプリは「API 専用のサービスアカウント」、クライアントグラントは「そのアカウントに付けた権限の上限リスト」です。

- **クライアントクレデンシャル**：アプリ自身の資格情報（Client ID とシークレット、または秘密鍵で署名した JWT）。
- **audience（オーディエンス）**：「どの API 向けのトークンか」を示す識別子。Auth0 では API を登録するときに決める Identifier がこれにあたります。
- **スコープ（scope）**：トークンで許される操作の単位。例：`read:posts`。

## 押さえる要点

**1. 流れは 5 ステップ、ブラウザは出てこない**

公式の説明では、(1) アプリが資格情報を Auth0 に送る → (2) Auth0 が検証 → (3) アクセストークンを返す → (4) アプリが自分自身として API を呼ぶ → (5) API が応答、という流れです。SAML や OIDC のログインと違い、ユーザーもブラウザも登場しません。サーバーが直接 `/oauth/token` を呼びます。

```mermaid
sequenceDiagram
    participant App as バッチ／バックエンド（M2M アプリ）
    participant Auth0 as Auth0 テナント（/oauth/token）
    participant API as 自社 API（audience）
    App->>Auth0: POST /oauth/token<br>grant_type=client_credentials・audience・クライアント認証情報
    Auth0->>Auth0: 資格情報を検証し、クライアントグラントの範囲を確認
    Auth0-->>App: access_token・token_type=Bearer・expires_in
    App->>API: Authorization ヘッダーに Bearer アクセストークンを付けて呼び出し
    API-->>App: 要求したデータ
```

上の図は、クライアントクレデンシャルフローでアプリがトークンを取り、自分自身として API を呼ぶまでの流れです。人が介在しないため、リダイレクトもブラウザもありません。

**2. トークンリクエストの中身**

`POST /oauth/token` に `application/x-www-form-urlencoded` で送ります。シークレットをボディで送る方式（後述の Client Secret（Post））なら、必須は `grant_type=client_credentials`・`client_id`・`client_secret`・`audience` です。Private Key JWT では `client_secret` の代わりに署名済み JWT を送ります（後述）。組織（Organizations）と結びつける場合は任意で `organization` を付けます。レスポンスは `access_token`・`token_type`（通常 `Bearer`）・`expires_in`（秒）で、公式の例では `expires_in` は 86400 です。なお RFC 6749 は、このフローではリフレッシュトークンを含めるべきでない（SHOULD NOT）としています。期限が来たら同じ手順で取り直します。

**3. クライアントグラント＝「このアプリはこの API にこのスコープまで」**

クライアントグラントは、**API（audience）・アプリ（client_id）・許可するスコープ**を結びつける設定です。公式は、これを「アプリがその API に要求できる最大の権限」と説明しています。例えばグラントに `read:posts` と `write:posts` しかなければ、API 側に `delete:posts` が定義されていても、そのアプリは取れません。

- `subject_type: client` がマシン用（クライアントクレデンシャルフロー）、`subject_type: user` がユーザー委任用です。1 つのアプリ・1 つの API に対して、種類ごとに 1 つずつ、最大 2 つ持てます。
- API 側の「アプリケーションアクセスポリシー」を `require_client_grant`（Dashboard では Per-app authorization）にすると、**グラントを持つアプリだけ**がトークンを取れます。公式の推奨設定です。

```mermaid
graph TD
  APP["M2M アプリ<br>（client_id）"] --> CG["クライアントグラント<br>subject_type: client"]
  CG --> AUD["API（audience）<br>例: https://api.example.com"]
  CG --> SC["許可スコープ（上限）<br>read:posts / write:posts"]
  AUD --> POL["API のアクセスポリシー<br>require_client_grant"]
  POL --> RES["グラントのあるアプリだけ<br>トークンを取得できる"]
```

この図は、アプリと API の間に「クライアントグラント」が挟まり、そこに書いたスコープが権限の上限になる関係を表しています。

**4. クライアント認証方式は 3 つ**

アプリの Credentials タブで選べるのは、**Client Secret（Basic）**（HTTP Basic 認証でシークレットを送る）、**Client Secret（Post）**（リクエストボディでシークレットを送る）、**Private Key JWT**（秘密鍵で署名した JWT を送る）の 3 つです。

**5. Private Key JWT ＝シークレットを持ち歩かない方式**

- 自分で RSA 鍵ペアを作り、**公開鍵（PEM 形式または X.509 証明書）だけを Auth0 に登録**します。鍵長は 2048〜4096 ビット、署名アルゴリズムは RS256・RS384・PS256（既定は RS256）です。
- **Enterprise プランで利用できる機能**です。
- トークンリクエストでは `client_secret` の代わりに `client_assertion_type=urn:ietf:params:oauth:client-assertion-type:jwt-bearer` と `client_assertion=<署名済み JWT>` を送ります。
- JWT の `iss` と `sub` はどちらも自分の Client ID、`aud` はテナント（またはカスタムドメイン）の URL で末尾スラッシュ付き（例：`https://{yourTenant}.auth0.com/`）、`jti` は一意な ID（UUID 推奨）、`exp` は有効期限です。寿命は最大 5 分で、公式は 1 分以下を推奨しています。

## 手順や設定のイメージ

**M2M アプリを作って API を呼べるようにする（Dashboard）**

1. 呼び出したい API を先に登録し、スコープを定義しておく（Management API は自分で登録する必要はありません）。
2. Applications > Applications > Create Application で「Machine to Machine Applications」を選んで作成。
3. 呼び出す API を選び、付与するスコープ（Permissions）にチェックして Authorize。ここで作られるのがクライアントグラントです。

**トークン取得（Client Secret の場合）**

```bash
curl --request POST \
  --url "https://YOUR_TENANT.auth0.com/oauth/token" \
  --header "content-type: application/x-www-form-urlencoded" \
  --data "grant_type=client_credentials" \
  --data "client_id=YOUR_CLIENT_ID" \
  --data "client_secret=YOUR_CLIENT_SECRET" \
  --data "audience=https://api.example.com"
```

**トークン取得（Private Key JWT の場合）**

```bash
curl --request POST \
  --url "https://YOUR_TENANT.auth0.com/oauth/token" \
  --header "content-type: application/x-www-form-urlencoded" \
  --data "grant_type=client_credentials" \
  --data "client_assertion_type=urn:ietf:params:oauth:client-assertion-type:jwt-bearer" \
  --data "client_assertion=SIGNED_JWT" \
  --data "audience=https://api.example.com"
```

**鍵のローテーション（Private Key JWT）**

1 つのアプリに登録できる資格情報は**最大 2 つ**です。これを使って切り替えます。

1. 新しい鍵ペアを作り、資格情報として追加する。
2. 新旧両方を Private Key JWT 用に有効化する（この間は、どちらの鍵で署名しても通る）。
3. アプリ側を新しい鍵で署名するよう切り替える。
4. 古い資格情報を無効化し、削除する。

公式は、複数の資格情報が同時に有効な期間をできるだけ短くするよう推奨しています。資格情報には `expires_at` で有効期限を付けることもできます。

**トークン発行時に処理を挟む（Actions）**

`credentials-exchange` トリガーの Action は、クライアントクレデンシャルフローでトークンを返す**直前**に同期的に実行されます。`api.access.deny()` で発行を拒否したり、`api.accessToken.setCustomClaim()` で独自クレーム（URI 形式の名前空間付きが推奨）を足したりできます。スコープを変えたい場合は `addScope` ／ `removeScope` ではなく `api.transaction.setTargetScopes()` を使い、最終的にはクライアントグラントの範囲と突き合わされます。

## つまずきやすいところ・注意点

- **トークンを毎回取り直さない**：M2M トークンの発行数はテナントの月間割り当てに関係します。さらに Early Access の「Fine-grained M2M token quotas」では、アプリ単位・組織単位で 1 時間／1 日あたりの発行上限を設定でき、超えると HTTP 429（`too_many_requests`）になります。`expires_in` を見てキャッシュし、期限が近づいたら取り直すのが基本です。
- **Management API 用の M2M アプリは強い権限になりがち**：特に `create:client_grants`・`update:client_grants` は「他のアプリに権限を配れる権限」です。公式も、高い権限を持つアプリだけに付けるよう警告しています。
- **Private Key JWT に切り替えると client_secret は見えなくなる**：Client Secret 方式に戻すまで値を参照できません。
- **`aud` の書き間違い**：Private Key JWT の `aud` はトークンを受け取る **Auth0 テナントの URL**（末尾スラッシュ付き）です。呼びたい API の audience と混同しないようにしましょう。API の識別子はリクエストの `audience` パラメーターのほうに入れます。
- **Organizations と組み合わせる場合**：組織を使うかどうかは、アプリ全体ではなく **API ごとのクライアントグラント**の設定（Organization Support／`organization_usage`）で決めます。値は None（`deny`、既定）／Optional（`allow`）／Required で、Required の値表記は公式ドキュメント内でも `require` と `required` が混在しています（要確認）。Required の場合は `organization` パラメーターが必要です（アプリに既定の組織 `default_organization` を設定して補うこともできます）。どの組織にアクセスできるかは、クライアントグラントを組織に関連付けて決めます。「すべての組織を許可」（`allow_any_organization`）もありますが、既定はオフで、公式は信頼できる社内アプリに限るよう警告しています。

## 今日のまとめ

**ミニ辞書**

- **M2M アプリ**：ユーザーなしで API を呼ぶプログラム用の Auth0 アプリ。
- **クライアントクレデンシャルフロー**：アプリ自身の資格情報でアクセストークンを取る OAuth 2.0 のフロー。
- **audience**：トークンの宛先となる API の識別子。
- **クライアントグラント**：「このアプリはこの API にこのスコープまで」を定めた権限の上限。
- **require_client_grant**：グラントを持つアプリにだけトークン発行を許す API 側のポリシー。
- **Private Key JWT**：秘密鍵で署名した JWT でクライアント認証する方式。Auth0 には公開鍵だけを登録する。
- **credentials-exchange トリガー**：M2M トークン発行直前に動く Actions のトリガー。

**理解度チェック**

1. API に `read:posts`・`write:posts`・`delete:posts` が定義され、アプリのクライアントグラントには `read:posts` しかありません。アプリが `delete:posts` を要求するとどうなりますか？
2. Private Key JWT のアサーションに入れる `aud` と、トークンリクエストの `audience` パラメーターは、それぞれ何を指しますか？
3. Private Key JWT の鍵を止めずに入れ替えるには、「資格情報は最大 2 つ」という制約をどう使えばよいでしょうか？

## 参考リンク

- [Client Credentials Flow（Auth0 Docs）](https://auth0.com/docs/get-started/authentication-and-authorization-flow/client-credentials-flow)
- [Get Token – Client Credentials Flow（Authentication API）](https://auth0.com/docs/api/authentication/client-credential-flow/get-token)
- [Register Machine-to-Machine Applications](https://auth0.com/docs/get-started/onboarding/self-service-m2m)
- [API へのアプリケーションアクセス（クライアントグラント）](https://auth0.com/docs/ja-jp/get-started/applications/application-access-to-apis-client-grants)
- [Application Credentials](https://auth0.com/docs/get-started/applications/credentials)
- [Configure Private Key JWT Authentication](https://auth0.com/docs/get-started/applications/configure-private-key-jwt)
- [Authenticate with Private Key JWT](https://auth0.com/docs/get-started/authentication-and-authorization-flow/authenticate-with-private-key-jwt)
- [Rotate Credentials](https://auth0.com/docs/get-started/applications/rotate-credentials)
- [Credentials Exchange Trigger（Actions）](https://auth0.com/docs/customize/actions/explore-triggers/credentials-exchange)
- [Fine-Grained M2M Token Quotas](https://auth0.com/docs/fine-grained-m2m-token-quotas)
- [Configure Your Application for M2M Access（Organizations）](https://auth0.com/docs/manage-users/organizations/organizations-for-m2m-applications/configure-your-application-for-m2m-access)
- [RFC 6749 4.4 Client Credentials Grant](https://www.rfc-editor.org/rfc/rfc6749#section-4.4)
