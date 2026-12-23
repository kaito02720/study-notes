---
title: "【勉強】Okta Customer Identity Cloud (Auth0) — セッション管理（アイドル／絶対タイムアウト・非永続セッション・max_age・セッション失効）（2026-12-24）"
date: 2026-12-24
product: Okta Customer Identity Cloud (Auth0)
notion_url: https://app.notion.com/p/43f3617f2dbe81ecb716f7c775d2ae25
---

# 【勉強】Okta Customer Identity Cloud (Auth0) — セッション管理（アイドル／絶対タイムアウト・非永続セッション・max_age・セッション失効）（2026-12-24）

## 今日のテーマ

「Auth0 に一度ログインしたユーザーは、いつまで再ログインなしで使えるのか」「止めたいときに何を切ればよいのか」を整理します。Entra ID 編（12/21）、Okta 編（12/22）、Ping 編（12/23）と同じテーマの Auth0 版です。

## 概要

Auth0 のログイン状態は、公式ドキュメントで3つの層に分けて説明されています。

- **アプリケーションセッション**：アプリが自分で持つログイン状態。多くは Cookie に保存し、寿命はアプリが決める
- **Auth0 セッション**：Auth0（認可サーバー）が持つログイン状態。SSO を成り立たせている本体
- **IdP セッション**：Google や Entra ID など、外部の IdP でログインした場合に IdP 側に残る状態

Auth0 セッションは、**ブラウザーの Cookie** と**サーバー側のセッション記録**の組み合わせです。今日の設定の多くは、この真ん中の層を対象にしています。

これとは別に、アプリが API を呼ぶための**トークン**（アクセストークン、リフレッシュトークン）にも寿命があります。次の図は、どの設定がどこに効くかを表しています。

```mermaid
graph TD
  TS["テナント設定<br>（アイドル・絶対の期限）"] -->|"既定の期限と上限"| S["Auth0 セッション<br>（Cookie＋サーバー側の記録）"]
  AC["Post-Login Action<br>（Enterprise）"] -->|"セッション単位で期限を調整"| S
  I["IdP セッション<br>（外部 IdP が管理）"] -->|"外部 IdP でログイン"| S
  S -->|"ログイン完了"| A["アプリケーションセッション<br>（寿命はアプリが管理）"]
  S -->|"ログイン時に offline_access を<br>要求すると発行（寿命は別）"| R["リフレッシュトークン<br>（寿命はアプリごとの設定）"]
```

## 押さえる要点

**1. 期限は「アイドル」と「絶対」の2本立て**

- **アイドルタイムアウト**（Inactivity timeout）：操作がないまま過ぎてよい時間。SSO、サイレント認証、`/authorize` の呼び出しで Auth0 とやり取りすると、タイマーが戻ります。
- **絶対タイムアウト**（Require log in after）：操作の有無に関係なく、セッションが有効でいられる最長時間。

Management API のリファレンスに載っている既定値と、公式ドキュメントの上限は次のとおりです。

| 項目 | 既定値（永続） | 既定値（非永続） | 上限（Enterprise 以外） | 上限（Enterprise） |
|---|---|---|---|---|
| アイドル | 72時間（3日） | 24時間 | 3日 | 100日 |
| 絶対 | 168時間（7日） | 72時間（3日） | 30日 | 365日 |

Enterprise 以外の永続セッションでは、アイドルの既定値がそのまま上限です。「3日より長く放置しても切れないようにしたい」という要望には、テナント設定では応えられません。

**2. 「永続」と「非永続」は Cookie の違い**

- **永続（persistent）**：ブラウザーを閉じても Cookie が残ります。こちらが既定です。
- **非永続（non-persistent／ephemeral）**：ブラウザーを閉じると Cookie が消えます。

非永続でも、消えるのはブラウザー側の Cookie です。セッション自体は、期限が来るか失効させるまで有効です。また、タブだけを閉じた場合や、ブラウザーが前回の状態を復元する場合は、Cookie が消えません。公式は「すべてのブラウザーが期待どおりに消すとは保証できない」としています。

**3. リフレッシュトークンはセッションと別に生きる**

**リフレッシュトークン**は、新しいアクセストークンをもらうための引換券です。公式は「セッションが期限切れになっても、削除されても、ユーザーがログアウトしても、有効なまま残ることがある」と説明しています。寿命はアプリごとに設定します。アイドル期限を有効にした場合の既定値は30日です。最大寿命は、設定を無効にすると無期限になります。

**4. 再ログインの要求はアプリ側から出す**

Entra ID の「サインイン頻度」に近いことは、アプリが認可リクエストに付けるパラメーターで行います。

- `max_age=3600`：前回のログインから3600秒を超えていたら、再ログインを求めます。
- `prompt=login`：Auth0 セッションがあっても再認証を求めます。
- `prompt=none`：画面を一切出さずに確認します（**サイレント認証**）。セッションがなければ `login_required` エラーが返ります。

`max_age` や `prompt` は、途中で利用者に外される可能性があります。そのためアプリは、返ってきた ID トークンの **`auth_time`**（Auth0 が最後に認証を処理した時刻）を**サーバー側で**検証します。

次の図は、`max_age` を付けた場合の流れです（認可コードフロー、データベース接続の場合）。

```mermaid
sequenceDiagram
  participant B as ブラウザー
  participant A as アプリ（サーバー側）
  participant Z as Auth0
  B->>A: 重要な操作の画面を開く
  A-->>B: max_age を付けて /authorize へリダイレクト
  B->>Z: 認可リクエスト（セッション Cookie があれば一緒に送る）
  Note over Z: セッションの有効性と<br>前回ログインからの経過時間を確認
  alt セッションがない、または max_age を超えた
    Z-->>B: ログイン画面を表示
    B->>Z: 認証情報を送る
  end
  Z-->>B: 認可コードを付けてアプリへリダイレクト
  B->>A: 認可コードを渡す
  A->>Z: 認可コードをトークンに交換（直接通信）
  Z-->>A: ID トークン（auth_time 入り）など
  Note over A: auth_time が新しいことを検証
  A-->>B: 操作の画面を表示
```

## 手順や設定のイメージ

**テナント全体の期限を変える**：Dashboard の **Tenant Settings ＞ Advanced** で設定します。単位は**分**です。セクション名は、公式ページによって「Session Expiration」と「Login Session Management」に分かれています。

API では、同じ項目を**時間**で指定します。次は、アイドル8時間・絶対24時間にする例です（数値は説明用です）。

```bash
curl -X PATCH "https://${AUTH0_DOMAIN}/api/v2/tenants/settings" \
  -H "Authorization: Bearer ${MGMT_TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{"idle_session_lifetime": 8, "session_lifetime": 24}'
```

必要なスコープは `update:tenant_settings` です。分で指定したい場合は `idle_session_lifetime_in_minutes` と `session_lifetime_in_minutes` を使います。時間の項目との併用はできません。

**特定の組織だけ短くする（Enterprise）**：ログイン時に動く Post-Login Action で上書きします。

```javascript
exports.onExecutePostLogin = async (event, api) => {
  if (!event.session?.id || !event.session.created_at) return;
  if (event.organization?.name !== "finance") return;
  const created = Date.parse(event.session.created_at);
  api.session.setExpiresAt(created + 8 * 60 * 60 * 1000);      // 作成から8時間
  api.session.setIdleExpiresAt(Date.now() + 30 * 60 * 1000);   // 今から30分
};
```

引数は「長さ」ではなく**時刻**（エポックミリ秒）です。テナントに設定した期限より長くはできず、超えた値はその期限に切り詰められます。初回ログイン時に `created_at` が入るかは公式に明記が見つからなかったため（**要確認**）、ない場合は何もしないようにしています。導入前に検証テナントで動作を確かめてください。

**ユーザーのセッションを切る（Enterprise）**

| API | 効果 |
|---|---|
| `DELETE /api/v2/sessions/{id}` | セッションを1件削除 |
| `DELETE /api/v2/users/{user_id}/sessions` | そのユーザーの全セッションを削除 |
| `POST /api/v2/sessions/{id}/revoke` | セッション1件と、ひも付くリフレッシュトークンを失効 |

`{id}` は、ID トークンに入っている `sid` と同じ値です。

## つまずきやすいところ・注意点

- **ログアウトは層ごとに別**。`/oidc/logout` が終わらせるのは Auth0 セッションです。アプリのセッションはアプリが自分で消します。IdP セッションは既定では残ります。`federated` を付けると、対応する IdP ではログアウトも試みます。公式は、IdP セッションのログアウトは必須ではないと説明しています。
- **`id_token_hint` を付ける**。`id_token_hint` も `logout_hint` もないと、既定ではログアウトの確認画面が出ます。戻り先の URL は Allowed Logout URLs への登録が必要です。
- **セッションの削除だけでは止めきれない**。リフレッシュトークンが残る可能性があるため、`revoke` を使うか、リフレッシュトークンも別に失効させます。削除の受付は `202` で、処理は非同期です。直後に確認すると、まだ残って見えることがあります。
- **ほかのアプリにも知らせるには Back-Channel Logout（Enterprise）**。Auth0 がアプリのサーバーへ直接ログアウトトークンを送り、アプリが `sid` をもとに自分のセッションを消す仕組みです。既定で通知のきっかけになるのは `rp-logout`（アプリ起点のログアウト）と `idp-logout`（IdP 起点）だけです。パスワード変更（`password-changed`）、セッション失効（`session-revoked`）、期限切れ（`session-expired`）は、自分で有効にします。
- **外部 IdP の再認証は保証できない**。`max_age` や `prompt=login` の説明は、Auth0 がパスワードを持つデータベース接続が前提です。外部 IdP に再認証を促すことはできますが、実行されるかは IdP 次第です。IdP 側のセッションが使われて再入力がなかった場合も、**`auth_time` は更新されます**。外部 IdP では、`auth_time` が新しいことは再入力の証明になりません。
- **SPA のサイレント認証は不安定になりやすい**。ブラウザーがサードパーティ Cookie を制限すると失敗します。公式はリフレッシュトークンのローテーションを勧めています。
- **非永続と生体認証は併用できない**。公式は「Biometrics as a First Factor は非永続セッションでは動作しない」としています。

## 今日のまとめ

**ミニ辞書**

- **Auth0 セッション**：Auth0 が持つログイン状態。Cookie とサーバー側の記録からなる。
- **アイドル／絶対タイムアウト**：操作がないときの期限／操作に関係ない最長の期限。
- **サイレント認証**：`prompt=none` で、画面を出さずにログイン状態を確かめる方法。
- **`auth_time`**：ID トークンに入る、Auth0 が最後に認証を処理した時刻。
- **Back-Channel Logout**：Auth0 からアプリのサーバーへ、ログアウトを直接知らせる仕組み。

**理解度チェック**

1. Enterprise ではないテナントで「1週間放置してもログインしたままにしたい」と言われました。どう答えますか。
2. 送金画面の前に再ログインを求めたいとき、リクエストに何を付け、返ってきた何を検証しますか。
3. 退職者のセッションを `DELETE` で全部消しました。まだ残る可能性があるものを2つ挙げてください。

**ほかの製品との対応**：アイドルと絶対の2本立ては、Okta のグローバルセッション（12/22 の記事）に近い考え方です。これまでの3製品では、再認証の条件を管理者のポリシーで決める方法を見ました。Auth0 で今日見たのは、アプリが `max_age` などで求める方法です。セッションの期限そのものは、Auth0 でも管理者がテナント設定や Action で決めます。

## 参考リンク

- [Session Lifecycle](https://auth0.com/docs/manage-users/sessions/session-lifecycle)
- [Session Layers](https://auth0.com/docs/manage-users/sessions/session-layers)
- [Configure Session Lifetime](https://auth0.com/docs/manage-users/sessions/configure-session-lifetime)
- [Non-Persistent Sessions](https://auth0.com/docs/manage-users/sessions/non-persistent-sessions)
- [Tenant Settings](https://auth0.com/docs/get-started/tenant-settings)
- [Update tenant settings（API）](https://auth0.com/docs/api/management/v2/tenants/patch-settings)
- [Manage Sessions with Actions](https://auth0.com/docs/manage-users/sessions/manage-sessions-actions)
- [Post-Login API Object](https://auth0.com/docs/actions/reference/post-login/post-login-api-object)
- [Manage User Sessions with the Management API](https://auth0.com/docs/manage-users/sessions/manage-user-sessions-with-auth0-management-api)
- [Revokes a session（API）](https://auth0.com/docs/api/management/v2/sessions/revoke-session)
- [Delete sessions for user（API）](https://auth0.com/docs/api/management/v2/users/delete-sessions-for-user)
- [Configure Refresh Token Expiration](https://auth0.com/docs/secure/tokens/refresh-tokens/configure-refresh-token-expiration)
- [Force Reauthentication in OIDC](https://auth0.com/docs/authenticate/login/max-age-reauthentication)
- [Configure Silent Authentication](https://auth0.com/docs/authenticate/login/configure-silent-authentication)
- [Log Users Out of Auth0 with OIDC Endpoint](https://auth0.com/docs/authenticate/login/logout/log-users-out-of-auth0)
- [Log Users Out of Identity Providers](https://auth0.com/docs/authenticate/login/logout/log-users-out-of-idps)
- [OIDC Back-Channel Logout](https://auth0.com/docs/authenticate/login/logout/back-channel-logout)
- [OIDC Back-Channel Logout Initiators](https://auth0.com/docs/authenticate/login/logout/back-channel-logout/oidc-back-channel-logout-initiators)
