---
title: "【勉強】Okta Workforce Identity Cloud — ワークロード ID（API トークンとサービスアプリ・private_key_jwt・DPoP）（2026-12-14）"
date: 2026-12-14
product: Okta Workforce Identity Cloud
notion_url: https://app.notion.com/p/4353617f2dbe81eba897d79ec159c216
---

# 【勉強】Okta Workforce Identity Cloud — ワークロード ID（API トークンとサービスアプリ・private_key_jwt・DPoP）（2026-12-14）

## 今日のテーマ

人ではなく「プログラム」が Okta の管理 API を呼ぶときの ID、つまり **Okta におけるワークロード ID** を学びます。前回の Entra ID 編（サービスプリンシパル・マネージド ID）と同じテーマの Okta 版です。中心は「API トークン（SSWS）」と「OAuth 2.0 サービスアプリ」の違い、そしてサービスアプリの認証で使う **private_key_jwt** と **DPoP** です。

（9/16 の Terraform 編でも API サービスアプリを使いましたが、今日はその「中身」、つまりトークンがどう発行され、何で守られているかに踏み込みます。）

## 概要

バッチ処理や連携ツールが Okta のユーザーやグループを読み書きするには、Okta 管理 API（`/api/v1/...`）を呼ぶための資格情報が必要です。Okta には大きく 3 つの方法があります。

1. **API トークン（SSWS トークン）**：管理コンソールで発行する長期の固定トークン。昔からある方式です。
2. **OAuth 2.0 サービスアプリ**：自社で作る機械専用アプリ。Client Credentials フローで、スコープを絞った短命のアクセストークンを取得します。
3. **API サービス統合（API Service Integrations）**：OIN（Okta Integration Network、Okta の連携アプリカタログ）に掲載された他社製品が、OAuth 2.0 で Okta 管理 API にアクセスするための仕組み。ヘルプには、統合による API 呼び出しは「ユーザーではなくアプリに帰属する」と明記されています。

インフラの感覚で言えば、1 は「root 相当の人のパスワードを共有する」方式、2 と 3 は「用途ごとに権限を絞った短命の鍵を都度発行する」方式です。

```mermaid
graph TD
  A["Okta 管理 API を呼ぶプログラム"] --> T["API トークン（SSWS）<br>作成した管理者の権限を継承<br>30 日間未使用で失効"]
  A --> S["OAuth 2.0 サービスアプリ（自社製）<br>Client Credentials フロー<br>private_key_jwt で認証"]
  A --> I["API サービス統合（OIN の他社製品）<br>Install & Authorize で権限を許可"]
  S --> SC["Okta API スコープ<br>例 okta.users.read"]
  S --> R["サービスアプリに割り当てる管理者ロール"]
  SC --> AT["アクセストークン（有効期間 1 時間固定）"]
  R --> AT
```

Okta 管理 API にアクセスする 3 つの方式と、サービスアプリの場合に「スコープ」と「管理者ロール」の両方で権限が決まる構造を表した図です。

## 押さえる要点

### 1. API トークン（SSWS）の性質

- **作成した管理者の権限をそのまま継承**します。管理者の権限が変われば、トークンの権限も変わります。
- 作成した管理者が**無効化されると、そのトークンも無効**になります。このため Okta は、無効化されず権限も変わらないサービスアカウントで作成するよう案内しています。
- 有効期間は **30 日間で、API リクエストに使うたびに延長**されます。30 日間使われないと失効し、この期間は変更できません。
- 値を見られるのは**作成時の 1 回だけ**です（Okta 側にはハッシュで保存されます）。
- トークンごとに**ネットワーク制限**（IP ベースのネットワークゾーンのみ）と、**レート制限の割合**（デフォルトは各 API 上限の 50%）を設定できます。
- リクエストでは `Authorization: SSWS <トークン>` の形式で送ります。

### 2. OAuth 2.0 サービスアプリ（推奨の方向）

Okta の開発者ガイドは、API トークンに対するスコープ付き OAuth トークンの利点として「より細かいアクセス制御」「短いトークン寿命」「API で発行・取得できること」を挙げています。

- 作成：管理コンソールの **Applications > Applications → Create App Integration → Sign-in method に「API Services」** を選びます（org によっては先に「Classic experience」を選ぶ手順が入ります）。グラントタイプは Client Credentials に固定されます。
- **スコープ**：「Okta API Scopes」タブで `okta.users.read` などを Grant します。**スコープを付与できるのはスーパー管理者だけ**です。
- **管理者ロール**：ガイドは「作成したすべてのサービスアプリに管理者ロールを割り当てる」よう求めています。サービスアプリは、割り当てられたロールの権限とリソースの範囲に制限されます。
- **クライアント認証**：Okta スコープ付きのトークンを取るサービスアプリは、**`private_key_jwt`（または `spiffe_jwt`）** で認証します。クライアントシークレットは使いません。
- **トークン**：Okta の **Org 認可サーバー**の `/oauth2/v1/token` に要求します。アクセストークンの有効期間は **1 時間固定**です。

### 3. private_key_jwt とは

「クライアントシークレット（共有パスワード）を送る」代わりに、「自分だけが持つ**秘密鍵で署名した JWT**（クライアントアサーション）を送る」認証方式です。Okta には公開鍵だけを登録すればよく、共有シークレットを送ったり保管したりせずに済みます。

クライアントアサーションの主なクレーム（JWT に入れる項目）は次のとおりです。

- `iss` と `sub`：どちらも**クライアント ID**
- `aud`：トークンエンドポイントの完全な URL（`https://{yourOktaDomain}/oauth2/v1/token`）
- `exp`：有効期限。**最大で 1 時間先**まで
- `iat`、`jti`：発行時刻と一意な ID（任意。`jti` は再送攻撃（リプレイ）対策）
- 署名アルゴリズム（ヘッダーの `alg`）：RS256／RS384／RS512／ES256／ES384／ES512 のいずれか

### 4. DPoP（Demonstrating Proof of Possession）

アクセストークンは通常「持っている人なら誰でも使える」**Bearer トークン**です。DPoP は、トークンをクライアントの鍵ペアの公開鍵に**紐づけ**、漏えいしたトークンを第三者が使えないようにする仕組みです。

- アプリの設定で **「Require Demonstrating Proof of Possession (DPoP) header in token requests」** を有効にします。
- トークン要求時に、秘密鍵で署名した **DPoP プルーフ**（`typ: dpop+jwt` の JWT）を `DPoP` ヘッダーで送ります。
- 発行されたトークンは `token_type` が `DPoP` になり、API を呼ぶときは `Authorization: DPoP <トークン>` と、その都度作った DPoP プルーフを送ります。
- DPoP 用の鍵は、private_key_jwt のクライアント認証用の鍵とは**別**です。

private_key_jwt で認証し、DPoP を有効にした場合のトークン取得から API 呼び出しまでの流れです。ブラウザやユーザーは登場しない、サーバー間のやり取りです。

```mermaid
sequenceDiagram
  participant C as サービスアプリ（バッチ等）
  participant O as Okta Org 認可サーバー
  participant API as Okta 管理 API
  C->>C: 秘密鍵でクライアントアサーションを署名
  C->>O: POST /oauth2/v1/token（client_credentials と DPoP プルーフ）
  O-->>C: 400 use_dpop_nonce と dpop-nonce ヘッダー
  C->>O: nonce を入れた DPoP プルーフとクライアントアサーションを作り直して再送
  O->>O: 登録済み公開鍵でアサーションを検証しスコープを確認
  O-->>C: アクセストークン（token_type は DPoP・有効期間 1 時間）
  C->>API: Authorization DPoP トークン と DPoP プルーフ（ath 付き）
  API-->>C: レスポンス
```

（再送時にクライアントアサーションも作り直すのは、`jti` によるリプレイ対策を考えた安全側の実装です。公式ガイドに明記された要件ではありません。）

DPoP を使わない場合は、上の図の「400 use_dpop_nonce」と「nonce を入れて再送」の往復がなくなり、`Authorization: Bearer <トークン>` で API を呼びます。

## 手順や設定のイメージ

1. 管理コンソールで **Create App Integration → API Services** を選び、サービスアプリを作成する。
2. General タブの Client Credentials で、クライアント認証を **Public key / Private key** にする。
   - 「Generate new key」で鍵を生成すると、**秘密鍵を保存できるのはこの 1 回だけ**です。
   - 秘密鍵を Okta に一切渡したくない場合は、自分で鍵を作り公開鍵だけを登録する（JWKS の URL で動的に取得させることも可能）。
3. 必要なら DPoP の要求を有効にする。
4. **Okta API Scopes** タブで、必要なスコープだけを Grant する（スーパー管理者が実施）。
5. **Admin Roles** タブで、必要最小限の管理者ロールを割り当てる。
6. プログラムからトークンを取得する（DPoP なしの例）。

```bash
curl --request POST 'https://{yourOktaDomain}/oauth2/v1/token' \
  -H 'Accept: application/json' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  -d 'grant_type=client_credentials' \
  -d 'scope=okta.users.read' \
  -d 'client_assertion_type=urn:ietf:params:oauth:client-assertion-type:jwt-bearer' \
  -d 'client_assertion=<秘密鍵で署名したJWT>'

# 取得したトークンで API を呼ぶ
curl -H 'Authorization: Bearer <access_token>' \
  'https://{yourOktaDomain}/api/v1/users?limit=5'
```

スコープを複数指定するときは `okta.users.read okta.groups.read` のように空白で区切ります。

## つまずきやすいところ・注意点

- **スコープだけでは足りない**：スコープは「API の入口」の許可、管理者ロールは「Okta 内で実際にできること」の範囲です。どちらかが欠けると呼び出しは拒否されます。
- **「Public client app admins」設定に注意**：組織設定でこれが有効だと、サービスアプリにスコープを付与した時点で**スーパー管理者ロールが自動で割り当てられます**。ガイドは、ロール割り当てを済ませたら無効にするよう案内しています。最小権限の観点では必ず確認したい設定です。
- **カスタム認可サーバーではない**：Okta 管理 API 用のトークンは Org 認可サーバー（`/oauth2/v1/token`）に要求します。自社 API 用のカスタム認可サーバー（`/oauth2/{authServerId}/v1/token`）とは用途が違います。
- **リフレッシュトークンはない前提で作る**：Client Credentials のトークンは 1 時間で切れるので、期限が来たら同じ手順で取り直します（ガイドのレスポンス例にもリフレッシュトークンはありません）。
- **鍵のローテーション**：Okta スコープが付与された後は、鍵のローテーションもスーパー管理者権限が必要です。
- **API トークンの「突然の失効」**：月次バッチなどで 30 日以上使わないと失効します。また作成者の退職・無効化と同時に止まります。既存の SSWS 運用がある場合は、サービスアプリへの移行を検討する価値があります。
- **DPoP の nonce エラーは正常動作**：最初のトークン要求で `use_dpop_nonce` エラーが返るのは仕様です。ライブラリ側で再送を実装しておきます。

## 今日のまとめ

### ミニ辞書

- **ワークロード ID**：プログラムやバッチなど、人以外が使う ID
- **API トークン（SSWS）**：作成した管理者の権限を継承する長期トークン。30 日間未使用で失効
- **サービスアプリ**：Client Credentials フロー専用の OAuth 2.0 アプリ（Sign-in method「API Services」）
- **Okta API スコープ**：`okta.users.read` のような、管理 API に対する操作範囲の許可
- **private_key_jwt**：秘密鍵で署名した JWT でクライアント自身を証明する認証方式
- **DPoP**：アクセストークンをクライアントの鍵に紐づけ、盗まれたトークンの悪用を防ぐ仕組み
- **API サービス統合**：OIN の他社製品が OAuth 2.0 で Okta 管理 API を使うための仕組み

### 理解度チェック

1. 退職予定の管理者が作った API トークンで動いている連携があります。退職処理（アカウント無効化）をすると何が起きるでしょうか。
2. サービスアプリに `okta.groups.manage` を Grant したのに、いつの間にかスーパー管理者ロールが付いていました。どの設定を疑うべきでしょうか。
3. private_key_jwt のクライアントアサーションで、`aud` に入れる値は何でしょうか。また `exp` は最大どこまで先にできるでしょうか。

## 参考リンク

- [Implement OAuth for Okta with a service app（Okta Developer）](https://developer.okta.com/docs/guides/implement-oauth-for-okta-serviceapp/main/)
- [Manage Okta API tokens（Okta Help）](https://help.okta.com/en-us/Content/Topics/Security/API.htm)
- [Token expiration and deactivation（Okta Developer）](https://developer.okta.com/docs/guides/create-an-api-token/token-expiration-deactivation/)
- [Configure OAuth 2.0 DPoP — Okta resource server（Okta Developer）](https://developer.okta.com/docs/guides/dpop/oktaresourceserver/main/)
- [How to Build Secure Okta Node.js Integrations with DPoP（Okta Developer Blog・サービスアプリで DPoP を使う例）](https://developer.okta.com/blog/2024/10/23/dpop-oauth-node)
- [API Service Integrations（Okta Help）](https://help.okta.com/OIE/en-us/content/topics/apiservice/api-service-integrations.htm)
- [Add an API Service Integration（Okta Help）](https://help.okta.com/OIE/en-us/content/topics/apiservice/add-api-service-integration.htm)
- [OIN API service integration overview（Okta Developer）](https://developer.okta.com/docs/guides/oin-api-service-overview)
