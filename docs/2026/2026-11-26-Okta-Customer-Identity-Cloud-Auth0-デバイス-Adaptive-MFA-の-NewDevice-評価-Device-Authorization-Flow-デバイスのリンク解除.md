---
title: "【勉強】Okta Customer Identity Cloud (Auth0) — デバイス（Adaptive MFA の NewDevice 評価・Device Authorization Flow・デバイスのリンク解除）（2026-11-26）"
date: 2026-11-26
product: Okta Customer Identity Cloud (Auth0)
notion_url: https://app.notion.com/p/4233617f2dbe819e980bcfc0c66247e7
---

# 【勉強】Okta Customer Identity Cloud (Auth0) — デバイス（Adaptive MFA の NewDevice 評価・Device Authorization Flow・デバイスのリンク解除）（2026-11-26）

> 前提：11/23 の Entra ID 編、11/24 の Okta 編、11/25 の Ping Identity 編に続く、14 周目のテーマ「デバイス ID とデバイスベースのアクセス制御」の Auth0 編です。Auth0 は顧客向け（CIAM）の製品なので、社員 PC を管理する他の 3 製品とは「デバイス」の意味合いがかなり違います。その違いを意識して読んでください。

## 今日のテーマ
Auth0 で「デバイス」が登場する 3 つの場面を学びます。① **Adaptive MFA の NewDevice 評価**（いつもと違う端末からのログインを検知する）、② **Device Authorization Flow**（テレビや CLI など入力しづらい機器にログインさせる）、③ **デバイスのリンク解除**（端末に渡したリフレッシュトークンを失効させる）です。

## 概要
Entra ID・Okta・Ping の回では、会社が配った PC を「管理対象デバイス」として登録し、OS の状態や MDM（モバイルデバイス管理）への登録を条件にアクセスを制御しました。社員の端末は会社のものなので、エージェントを入れたり MDM で管理したりできます。

Auth0 の利用者は、多くの場合サービスの一般顧客です。顧客のスマホや PC に会社がエージェントを入れることはできません。今回調べた範囲の Auth0 公式ドキュメントには、Okta のデバイスアシュアランスのように OS バージョンや MDM の管理状態を評価する機能は見当たりませんでした。Auth0 はそのかわりに、次の 3 つの形でデバイスを扱います。

- **ログイン時のリスク判定の材料としてのデバイス**：Adaptive MFA が「このアカウントで最近使われた端末か」を判定します（NewDevice 評価）。
- **ログインする主体としてのデバイス**：キーボードのないテレビや、ブラウザを開けない CLI を、別の端末のブラウザでログインさせて認可します（Device Authorization Flow）。
- **トークンを持つ主体としてのデバイス**：端末ごとに発行したリフレッシュトークンを、管理画面から失効させます（デバイスのリンク解除）。

インフラ的に言えば、「端末を管理する」発想ではなく、「端末を手がかりに怪しいログインを見つける」「端末にトークンを渡す・取り上げる」という発想です。

## 押さえる要点

### ① Adaptive MFA と NewDevice 評価
- **Adaptive MFA** は、ログインのたびにリスクを評価し、リスクが高いときだけ MFA（多要素認証）を求める機能です。**Enterprise プランと Adaptive MFA アドオンが必要**です。
- リスク評価は 3 種類の評価（assessment）から成ります。
  - **NewDevice**：過去 30 日間にそのアカウントへのアクセスに使われていない端末からのログインを検知します。端末は **ユーザーエージェント（ブラウザの種類などを表す文字列）とブラウザの Cookie** で識別し、アカウントの端末一覧と照合します。
  - **ImpossibleTravel**：前回の正常なログイン地点と今回の地点の距離と時間から移動速度を計算し、ありえない速さかどうかを見ます。
  - **UntrustedIP**：攻撃に使われた実績のある IP アドレスかどうかを見ます。
- Auth0 は 3 つの評価をもとに **総合の信頼度（confidence）** を `low` / `medium` / `high` で付けます（`neutral` は将来用の予約値）。組み合わせの計算式は公開されていません。
- 総合の信頼度が **`low` のときだけ MFA を要求** します。`medium` と `high` では要求しません。
- MFA を登録していないユーザーは、登録の前にメールでの追加確認を求められます。そのため **メールアドレスのないユーザーは、low 判定のときにログインがブロックされます**。
- 「このブラウザを記憶する」などの **既存の MFA セッションは無視** されます。

Adaptive MFA の判定の流れを図にすると次のとおりです。

```mermaid
graph TD
  A["ログイン要求"] --> B["NewDevice<br>（過去30日に使われた端末か）"]
  A --> C["ImpossibleTravel<br>（ありえない移動か）"]
  A --> D["UntrustedIP<br>（攻撃に使われたIPか）"]
  B --> E["総合の信頼度<br>low / medium / high"]
  C --> E
  D --> E
  E -->|"medium・high"| F["MFAなしでログイン"]
  E -->|"low"| G{"MFA登録済み？"}
  G -->|"はい"| H["MFAを要求"]
  G -->|"いいえ"| I["メールで追加確認<br>（メールがなければブロック）"]
```

### Actions で NewDevice を直接使う
- 判定結果は、ログイン後に動く **Actions**（Auth0 上で動く Node.js のフック）の `event.authentication.riskAssessment` で読めます。中身は `confidence`（総合）と `assessments`（個別の評価）などです。なお Actions の `assessments` には、Adaptive MFA の総合判定に使う 3 つのほかに `AgentDetection` なども含まれます。
- `assessments.NewDevice` は `confidence`・`code`・`details` を持ちます。
  - `code` の値：`initial_login`、`match`、`partial_match`、`no_match`、`unknown_device`、`no_device_history`、`assessment_not_available`。各値の厳密な定義は公式ドキュメントに説明が見当たらず **要確認** です。
  - `details.device` と `details.useragent`：それぞれ `known` / `unknown`。
- 評価に失敗すると `code` が `assessment_not_available` になり、総合の信頼度は `low` になります。
- Actions で MFA を要求した場合は、既定の動作より Actions が優先されます。Actions でアクセスを拒否した場合は、MFA の判定よりも拒否が優先されます。
- 公式は、カスタマイズを検討するのは「ユーザーが MFA に登録済みで、メールアドレスを識別子にしている場合」に限るよう勧めています。

### ② Device Authorization Flow
- **RFC 8628** で標準化された OAuth 2.0 のフローです。スマートテレビ、ゲーム機、CLI ツールなど、パスワード入力やブラウザ表示が難しい機器で使います。
- 機器は画面に **短いコード（user_code）と URL** を表示し、ユーザーはスマホや PC のブラウザでその URL を開いてコードを入力し、ログインと同意をします。その間、機器はトークンエンドポイントへ **ポーリング**（一定間隔の問い合わせ）を続けます。
- 前提設定：アプリケーションの種類は **Native**、Advanced Settings > OAuth の **OIDC Conformant を有効**、Grant Types で **Device Code を有効**。リフレッシュトークンが必要なら Refresh Token グラントと、API 側の **Allow Offline Access** も有効にします。
- user_code の文字種と形式は、テナント設定の Advanced タブにある **Device Flow User Code Format**（User Code Character Set／User Code Mask）で変えられます。
- Adaptive MFA は Device Authorization Flow に **対応していません**。①の NewDevice 評価はこのフローでは働かない、と覚えておきましょう。

Device Authorization Flow の流れです。機器と Auth0 の直接のやり取りと、ユーザーのブラウザ経由のやり取りが並行して進む点がポイントです。

```mermaid
sequenceDiagram
  participant D as 機器（テレビやCLI）
  participant A as Auth0
  participant U as ユーザー
  participant B as スマホやPCのブラウザ
  D->>A: POST /oauth/device/code（client_id, scope, audience）
  A-->>D: device_code, user_code, verification_uri, expires_in, interval
  D->>U: 画面に user_code と URL（またはQRコード）を表示
  par ユーザー側
    U->>B: URL を開き user_code を入力
    B->>A: コード確認、ログイン、同意
  and 機器側（interval 秒ごとにポーリング）
    D->>A: POST /oauth/token（device_code）
    A-->>D: authorization_pending（まだ承認されていない）
  end
  D->>A: POST /oauth/token（device_code）
  A-->>D: access_token（必要に応じて id_token と refresh_token）
```

### ③ デバイスのリンク解除
- Dashboard の User Management > Users でユーザーを開き、**Devices** の一覧からゴミ箱アイコンで端末を削除できます。これで **その端末のリフレッシュトークンが失効** します。
- Dashboard 以外にも、Management API や `/oauth/revoke` でリフレッシュトークンを失効させる方法があります（詳細は参考リンクの「Revoke Refresh Tokens」を参照）。
- ただし、すでに発行済みのアクセストークンは期限まで使えます。機器が再認可を強いられるのは、アクセストークンが切れて、失効済みのリフレッシュトークンを使おうとしたときです。

## 手順や設定のイメージ

### Actions で「新しい端末なら MFA」を実装する
公式のテンプレートを簡略化した例です。

```javascript
exports.onExecutePostLogin = async (event, api) => {
  const newDevice = event.authentication?.riskAssessment?.assessments?.NewDevice;
  // NewDevice の信頼度が low / medium なら MFA を求める
  if (newDevice && ['low', 'medium'].includes(newDevice.confidence)) {
    // MFA 登録済みのユーザーだけに要求する
    if (event.user.multifactor && event.user.multifactor.length > 0) {
      api.multifactor.enable('any', { allowRememberBrowser: true });
    }
  }
};
```

### Device Authorization Flow を curl で試す
1. Native アプリを作り、OIDC Conformant と Device Code グラントを有効にします。
2. デバイスコードを要求します。

```bash
curl --request POST \
  --url 'https://{yourDomain}/oauth/device/code' \
  --header 'content-type: application/x-www-form-urlencoded' \
  --data 'client_id={yourClientId}' \
  --data 'scope=openid offline_access' \
  --data 'audience={yourApiIdentifier}'
```

レスポンス例（公式ドキュメントより）：`"user_code": "QTZL-MCBW"`、`"expires_in": 900`、`"interval": 5`。コードの有効期限は 15 分です。

3. 表示された URL をブラウザで開き、user_code を入力してログインします。
4. 機器側で `interval` 秒ごとにトークンを要求します。

```bash
curl --request POST \
  --url 'https://{yourDomain}/oauth/token' \
  --header 'content-type: application/x-www-form-urlencoded' \
  --data grant_type=urn:ietf:params:oauth:grant-type:device_code \
  --data 'device_code={yourDeviceCode}' \
  --data 'client_id={yourClientId}'
```

ポーリング中に返るエラーは次のとおりです。

- `authorization_pending`（HTTP 403）：まだ承認されていません。間隔を守って続けます。
- `slow_down`（HTTP 429）：問い合わせが速すぎます。RFC 8628 では、以降の間隔を 5 秒延ばすことが求められています。
- `expired_token`（HTTP 403）：コードの期限切れです。**一度だけ** 返り、以降は `invalid_grant` になります。ポーリングを止めます。
- `access_denied`（HTTP 403）：ユーザーが拒否したか、ルールなどで拒否されました。

## つまずきやすいところ・注意点
- **「デバイス管理」の機能を探しても見つからない**：Auth0 は CIAM なので、Okta のデバイスアシュアランスのような端末の状態評価は、今回調べた公式ドキュメントの範囲では提供されていません。顧客の端末を管理できない前提で設計されています。
- **NewDevice は Cookie に依存する**：端末はユーザーエージェントと Cookie で識別されます。Cookie を消したりシークレットウィンドウを使ったりすると、新しい端末と判定されやすくなると考えられます（挙動の詳細は **要確認**）。また、Cookie を扱えない **ROPG（リソースオーナーパスワードグラント）では NewDevice は働きません**。
- **Adaptive MFA が効かないフローがある**：Client Credentials、Device Authorization、ROPG、Custom Token Exchange、SAML の IdP-initiated は非対応です。
- **メールアドレスのないユーザー**：MFA 未登録で low 判定になると、メールでの確認ができずブロックされます。SMS のパスワードレスを Classic Login で使う構成は非対応です。
- **リンク解除してもすぐには締め出せない**：失効するのはリフレッシュトークンです。発行済みのアクセストークンは有効期限まで使えるので、アクセストークンの寿命を短めにする設計とセットで考えます。
- **expired_token 後も問い合わせ続けない**：期限切れのあとは `invalid_grant` が返り続けます。機器のアプリはそこでポーリングを止め、最初からやり直す実装にします。

## 今日のまとめ

### ミニ辞書
- **CIAM**：顧客向けのアイデンティティ管理。社員向けの Workforce IAM と対になる言葉です。
- **Adaptive MFA**：リスクが高いログインのときだけ MFA を求める Auth0 の機能（Enterprise プラン＋アドオン）。
- **NewDevice**：過去 30 日に使われていない端末からのログインを検知する評価。ユーザーエージェントと Cookie で端末を識別します。
- **riskAssessment**：Actions で読めるリスク評価の結果。総合の `confidence` と個別の `assessments` を持ちます。
- **Device Authorization Flow**：RFC 8628。入力しづらい機器を、別の端末のブラウザで認可させるフロー。
- **user_code / device_code**：ユーザーが入力する短いコードと、機器がポーリングに使う長いコード。
- **ポーリング**：結果が出るまで一定間隔で問い合わせること。
- **デバイスのリンク解除**：端末のリフレッシュトークンを失効させる Dashboard の操作。

### 理解度チェック
1. Adaptive MFA が MFA を要求するのは、総合の信頼度がどの値のときですか。MFA 未登録でメールアドレスもないユーザーはどうなりますか。
2. Device Authorization Flow で、機器が `authorization_pending` を受け取ったら何をすべきですか。`expired_token` のときはどうですか。
3. 社員向けの Okta のデバイスアシュアランスと比べて、Auth0 が端末の OS や MDM 状態を評価しない理由を、利用者の違いから説明してください。

## 参考リンク
- Adaptive MFA（Auth0 Docs）：https://auth0.com/docs/secure/multi-factor-authentication/adaptive-mfa
- Customize Adaptive MFA（Auth0 Docs）：https://auth0.com/docs/secure/multi-factor-authentication/adaptive-mfa/customize-adaptive-mfa
- Actions Triggers: post-login - Event object（Auth0 Docs）：https://auth0.com/docs/customize/actions/explore-triggers/signup-and-login-triggers/login-trigger/post-login-event-object
- Device Authorization Flow（Auth0 Docs）：https://auth0.com/docs/get-started/authentication-and-authorization-flow/device-authorization-flow
- Call Your API Using the Device Authorization Flow（Auth0 Docs）：https://auth0.com/docs/get-started/authentication-and-authorization-flow/device-authorization-flow/call-your-api-using-the-device-authorization-flow
- Configure Device User Code Settings（Auth0 Docs）：https://auth0.com/docs/get-started/tenant-settings/configure-device-user-code-settings
- Unlink Devices from Users（Auth0 Docs）：https://auth0.com/docs/manage-users/user-accounts/unlink-devices-from-users
- Revoke Refresh Tokens（Auth0 Docs）：https://auth0.com/docs/secure/tokens/refresh-tokens/revoke-refresh-tokens
- RFC 8628 OAuth 2.0 Device Authorization Grant：https://www.rfc-editor.org/rfc/rfc8628
