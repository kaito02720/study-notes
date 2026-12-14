---
title: "【勉強】Ping Identity — ワークロード ID（Worker アプリ・ロール割り当て・シークレットローテーション・PRIVATE_KEY_JWT）（2026-12-15）"
date: 2026-12-15
product: Ping Identity
notion_url: https://app.notion.com/p/4363617f2dbe81b9ab1ce90dd707066a
---

# 【勉強】Ping Identity — ワークロード ID（Worker アプリ・ロール割り当て・シークレットローテーション・PRIVATE_KEY_JWT）（2026-12-15）

## 今日のテーマ

人ではなく「プログラム」が PingOne の管理 API を呼ぶときの ID、つまり **PingOne におけるワークロード ID** を学びます。12/11 の Entra ID 編（サービスプリンシパル・マネージド ID）、12/14 の Okta 編（API トークンとサービスアプリ）と同じテーマの Ping 版です。中心は **Worker アプリ** と、その権限を決める **ロール割り当て**、そしてクライアントシークレットの **ローテーション** と **PRIVATE_KEY_JWT** です。

（9/18 の Terraform 編でも Worker アプリを使いましたが、今日は「トークンに何が入り、権限はどこで決まるのか」という中身に踏み込みます。）

## 概要

PingOne では、管理 API（ユーザーやアプリの作成・変更など）を呼ぶプログラム用に **Worker アプリ（Worker application）** という種類のアプリを作ります。公式の定義は「プラットフォーム API とやり取りする管理者用アプリ」で、プロトコルは OpenID Connect（OIDC）のみをサポートします。

インフラの感覚で言えば、Worker アプリは「API 専用のサービスアカウント」です。ただし PingOne の特徴は、**権限をトークンのスコープではなく、アプリに付けた「ロール」で決める**点です。Okta が `okta.users.read` のようなスコープで権限を絞るのに対し、PingOne の管理 API では「Identity Data Admin」「Environment Admin」などの管理者ロールをアプリに割り当て、そのロールが API の可否を決めます。

- **ロール（role）**：権限のまとまり。人の管理者に付けるものと同じ管理者ロールを、Worker アプリにも付けられます。
- **アクター（actor）**：API を呼んでいる主体のこと。人（ユーザー）の場合もアプリ（クライアント）の場合もあります。

## 押さえる要点

**1. トークンの取り方で「誰のロールが効くか」が変わる**

- `client_credentials`（クライアントクレデンシャル）グラントでトークンを取ると、**アプリ自身のロール割り当て**が使われます。人が介在しない、バッチや連携ツール向けの使い方です。
- `authorization_code` や `implicit` のような「ユーザーベース」のグラントで取ると、**サインインしたユーザーのロール割り当て**が使われます。この場合、アプリに割り当てられるのは OIDC スコープだけです。

```mermaid
graph TD
  W["Worker アプリ<br>（OIDC のみ）"] --> CC["client_credentials グラント"]
  W --> UG["ユーザーベースのグラント<br>authorization_code / implicit"]
  CC --> AR["アプリ自身のロール割り当てで<br>API の可否を判定"]
  UG --> UR["サインインしたユーザーの<br>ロール割り当てで判定"]
  AR --> API["PingOne 管理 API"]
  UR --> API
```

上の図は、同じ Worker アプリでも、どのグラントでトークンを取ったかで権限の出どころが変わることを表しています。

**2. トークンにスコープは入らない**

公式ドキュメントでは、外部の API クライアント向けのアクセストークンは**リソースへのアクセス制御にスコープを使わない**と説明されています。トークンにはリクエストした OIDC スコープ以外のスコープは入らず、そのトークンでプラットフォーム API にアクセスしたときに、アクターの権限（entitlements）が取得されます。なお、ロールを 1 つも持たないアクターの Worker トークン要求は拒否されます。`client_credentials` のレスポンス例も `access_token`・`token_type`（Bearer）・`expires_in`（3600）だけで、スコープは含まれていません。

**3. 「自分が持っていない権限は渡せない」**

- ロールを割り当てる人（またはクライアント）は、割り当てようとしている権限を自分も持っていなければなりません。例えば Identity Data Admin しか持たない管理者は、Environment Admin 権限を持つ Worker アプリを作れません。
- Worker アプリのクライアントシークレットを見るには、そのアプリのロール割り当てを **包含する（スーパーセットの）** ロールが必要です。権限の低い人がシークレットを盗み見て「なりすまし昇格」することを防ぐ仕組みです。

**4. デフォルトのロールは作り方で違う**

- 管理コンソールで作った Worker アプリは、**ロールなし**で作られます。
- **API で作った場合は、作成したアクターと同じロールを既定で引き継ぎます。** 公式は、作成時に `assignActorRoles` パラメーターでこれを無効にすることを推奨しています。Terraform などで自動作成するときは特に要注意です。

**5. クライアント認証の方式（トークンエンドポイント認証方式）**

PingOne のアプリでは次の方式を選べます。

- `CLIENT_SECRET_BASIC`：HTTP Basic 認証でシークレットを送る
- `CLIENT_SECRET_POST`：リクエスト本文にシークレットを入れる
- `CLIENT_SECRET_JWT`：シークレットで署名した JWT（HS256/384/512）を送る
- `PRIVATE_KEY_JWT`：アプリが持つ**秘密鍵**で署名した JWT（RS256/384/512）を送る
- `NONE`：クライアント認証なし

`PRIVATE_KEY_JWT` では、PingOne 側にはアプリの**公開鍵**だけを登録します（アプリの `jwks` プロパティ、または公開鍵を配る URL を指す `jwksUrl`）。シークレットという「共有の合言葉」がネットワークや設定ファイルに出てこないのが利点です。

## 手順や設定のイメージ

**① Worker アプリを作ってロールを付ける（コンソール）**

1. Applications > Applications で「+」を押し、種類に **Worker** を選んで作成します。
2. **Roles** タブ（環境にアプリケーションロールがある場合はその中の **Administrator Roles**）で **Grant Roles** を押し、必要最小限の管理者ロールと、適用する環境を選んで保存します（例：ユーザーの読み書きだけなら Identity Data Admin）。
3. Configuration タブでクライアントシークレットなどの資格情報を確認します（シークレットを見るには、アプリのロールを包含するロールが必要です）。

**② トークンを取って API を呼ぶ（シークレット方式）**

公式の例を基にした `client_credentials` のリクエストです。ドメインはリージョンごとに異なり（`auth.pingone.com`／`.eu`／`.ca`／`.asia` など）、この例は `.com` の環境です。また、シークレットを本文に入れるこの書き方は、アプリの認証方式が `CLIENT_SECRET_POST` の場合です（`CLIENT_SECRET_BASIC` なら Basic 認証ヘッダーで送ります）。

```bash
curl --request POST \
  --url 'https://auth.pingone.com/{envID}/as/token' \
  --header 'Content-Type: application/x-www-form-urlencoded' \
  --data 'grant_type=client_credentials&client_id={appID}&client_secret={secret}'
```

返ってきた `access_token` を `Authorization: Bearer ...` ヘッダーに付けて管理 API を呼びます。公式のレスポンス例では `expires_in` が 3600（1 時間）です。

**③ PRIVATE_KEY_JWT にする場合**

アプリの認証方式を `PRIVATE_KEY_JWT` にし、`jwks` か `jwksUrl` に公開鍵を登録します。トークン要求では、シークレットの代わりに次の 2 つを送ります。

- `client_assertion_type=urn:ietf:params:oauth:client-assertion-type:jwt-bearer`
- `client_assertion=<秘密鍵で署名した JWT>`

署名する JWT の主なクレーム（JWT の中身の項目）は次のとおりです。

- `iss` と `sub`：どちらもアプリの Client ID
- `aud`：PingOne のドメイン（またはカスタムドメイン）を含む完全な URL。トークンエンドポイント（`.../as/token`）など
- `exp`：有効期限。**1 時間より先の期限は拒否**されます
- `iat` と `jti`：PingOne では検証されません

```mermaid
sequenceDiagram
  participant P as バッチ処理（Worker アプリ）
  participant T as PingOne トークンエンドポイント
  participant A as PingOne 管理 API
  P->>P: 秘密鍵で client_assertion（JWT）に署名
  P->>T: POST /as/token grant_type=client_credentials と client_assertion
  T->>T: 登録済みの公開鍵（jwks / jwksUrl）で署名を検証
  T-->>P: access_token（Bearer、expires_in 3600）
  P->>A: API 呼び出し（Authorization Bearer トークン）
  A->>A: アプリのロール割り当て（権限）を取得して判定
  A-->>P: 結果を返す
```

この図は、人もブラウザも介在しないサーバー間（マシン間）通信の流れです。ブラウザを経由する SAML／OIDC のサインインとは違い、プログラムがトークンエンドポイントへ直接 POST します。なお、Worker アプリ＋`client_credentials`＋`PRIVATE_KEY_JWT` をまとめた公式の例は見つからなかったため、この図は各ページの記述を組み合わせたイメージです（下の注意点を参照）。

**④ シークレットのローテーション**

Configuration タブの General で **Generate New Secret** を押すと、新しいシークレットが発行され、古いシークレットを残す期間を選べます。

- 1 日／7 日／30 日／任意の期間（**最大 90 日**）残す
- 残さない（古いシークレットは**即時失効**）

移行が終わったら「Previous Client Secret」欄の **Revoke Previous Client Secret** で古いシークレットを手動で失効できます（元に戻せません）。インフラでいう「証明書の更新で新旧を一定期間併存させる」運用と同じ発想です。

## つまずきやすいところ・注意点

- **API で作った Worker アプリが強すぎる**：API 作成時は作成者のロールを引き継ぐため、Environment Admin などで自動化していると、意図せず強いアプリが量産されます。`assignActorRoles` を無効にし、必要なロールを明示的に付けましょう。
- **「スコープで絞ったつもり」が効かない**：管理 API の権限はロールで決まります。Okta の感覚でスコープを探しても見つかりません。
- **ロール変更がいつ反映されるか**：ドキュメントは「API アクセス時にアクターの権限を取得する」と説明していますが、ロールを外したとき既存トークンで即座に拒否されるかどうかの明記は見当たりませんでした（**要確認**）。検証環境で試すのがおすすめです。
- **PRIVATE_KEY_JWT と Worker アプリの組み合わせ**：認証方式としては PingOne のアプリで選べますが、Worker アプリ＋`client_credentials`＋`PRIVATE_KEY_JWT` を組み合わせた公式のリクエスト例は今回見つけられませんでした（**要確認**）。また、ドキュメント内で対応アルゴリズムの記載に揺れがあり（RS256/384/512 のみとするページと、ES256/384/512 も挙げるページがある）、ES 系の可否は**要確認**です。
- **「残さない」を選ぶと即停止**：ローテーション時に「Do not retain」を選ぶと古いシークレットが即時失効し、稼働中のバッチが止まります。

## 今日のまとめ

**重要用語のミニ辞書**

- **Worker アプリ**：PingOne の管理 API を呼ぶための管理者用アプリ。OIDC のみ。
- **ロール割り当て**：アプリや人に管理者ロールを付けること。PingOne 管理 API の権限はこれで決まる。
- **client_credentials グラント**：人が介在せず、アプリ自身の資格情報でトークンを取る方式。
- **PRIVATE_KEY_JWT**：秘密鍵で署名した JWT でクライアントを認証する方式。PingOne には公開鍵だけを登録する。
- **assignActorRoles**：API で Worker アプリを作るとき、作成者のロールを引き継ぐかどうかを決めるパラメーター。

**理解度チェック**

1. 同じ Worker アプリで、`client_credentials` と `authorization_code` でトークンを取った場合、それぞれ誰のロールで権限が判定されますか。
2. Identity Data Admin だけを持つ管理者が、Environment Admin 権限の Worker アプリを作れないのはなぜですか。
3. シークレットをローテーションするとき、稼働中のバッチを止めないために選ぶべき設定は何ですか。

## 参考リンク

- [Worker applications（PingOne Platform APIs）](https://developer.pingidentity.com/pingone-api/foundations/authentication-concepts/authorization-and-authentication-by-application-type/worker-applications.html)
- [Administrator permissions and role assignments（PingOne Platform APIs）](https://developer.pingidentity.com/pingone-api/foundations/pingone-roles-scopes-and-permissions/administrator-permissions-and-role-assignments.html)
- [Configuring roles for a worker application](https://docs.pingidentity.com/pingone/applications/p1_configurerolesforworkerapplication.html)
- [Token endpoint authentication methods](https://docs.pingidentity.com/pingone/applications/p1_token_endpoint_authentication_methods.html)
- [Create a private key JWT（PingOne Platform APIs）](https://developer.pingidentity.com/pingone-api/auth/auth-config-options/create-a-private-key-jwt.html)
- [Getting an access token](https://docs.pingidentity.com/pingone/applications/p1_getaccesstoken.html)
- [PingOne API requests（リージョン別ドメインと Authorization ヘッダー）](https://developer.pingidentity.com/pingone-api/foundations/conventions/pingone-api-requests.html)
- [Adding an application](https://docs.pingidentity.com/pingone/applications/p1_applications_add_applications.html)
- [Rotating the client secret for an application](https://docs.pingidentity.com/pingone/applications/p1_rotate_client_secret.html)
- [Generating a new client secret for an application](https://docs.pingidentity.com/pingone/applications/p1_generate_client_secret_application.html)
- [Revoking a client secret for an application](https://docs.pingidentity.com/pingone/applications/p1_revoke_client_secret_application.html)
