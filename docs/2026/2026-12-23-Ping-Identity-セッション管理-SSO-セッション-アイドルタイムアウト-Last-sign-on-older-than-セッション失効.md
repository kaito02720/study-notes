---
title: "【勉強】Ping Identity — セッション管理（SSO セッション・アイドルタイムアウト・Last sign-on older than・セッション失効）（2026-12-23）"
date: 2026-12-23
product: Ping Identity
notion_url: https://app.notion.com/p/43e3617f2dbe8159bce0c20a33abc4dc
---

# 【勉強】Ping Identity — セッション管理（SSO セッション・アイドルタイムアウト・Last sign-on older than・セッション失効）（2026-12-23）

## 今日のテーマ

「一度 PingOne にサインオンしたユーザーは、いつまで再認証なしで使えるのか」「止めたいときに何を切ればよいのか」を整理します。Entra ID 編（12/21）、Okta 編（12/22）と同じテーマの PingOne 版です。PingFederate や PingOne Advanced Identity Cloud のセッションは仕組みが別なので、今日は扱いません。

## 概要

ユーザーが PingOne でサインオンし、そのブラウザーに既存のセッションがなければ、**SSO セッション**が作られます。セッションの本体は PingOne のサーバー側にあり、ブラウザーは**セッショントークン Cookie**（ST Cookie）という引換券を持ちます。同じブラウザーからサインオンしたアプリは、すべてこの1つのセッションにひも付きます。

時間に関わる要素は、次の4つに分けると整理できます。

- **SSO セッションのアイドルタイムアウト**：最後の活動から何分でセッションが切れるか
- **再認証の条件**：セッションが生きていても、もう一度サインオンを求めるか
- **トークンの有効期間**：アクセストークンやリフレッシュトークンの寿命
- **アプリ自身のセッション**：アプリが独自に持つログイン状態。寿命はアプリ側が決める

次の図は、それぞれをどこで決めるかを表しています。

```mermaid
graph TD
  DV["DaVinci フロー<br>（Idle Timeout を指定できる）"] -->|"アイドル時間を決める"| S["PingOne の SSO セッション<br>（既定のアイドル時間は30日）"]
  AP["PingOne 認証ポリシー<br>（アイドル時間は30日固定）"] -->|"サインオン時に作成"| S
  AP -->|"Last sign-on older than"| R["再認証を求めるかの判定"]
  S -->|"最後のサインオン時刻を参照"| R
  R -->|"サインオン完了"| A["アプリ自身のセッション<br>（寿命はアプリが管理）"]
  C["アプリとカスタムリソースの設定"] -->|"有効期間"| T["アクセストークン<br>リフレッシュトークン"]
  S -->|"既定ではセッションの有効性も確認"| T
```

## 押さえる要点

**1. アイドルタイムアウトは既定で30日**

- 期限は「最後の活動時刻（`activeAt`）＋アイドル時間（`idleTimeoutInMinutes`）」で決まります。フローの完了やトークンの検証も「活動」に数えられます。
- **PingOne の認証ポリシーを使う場合、30日は変更できません**。短くするには **DaVinci**（画面操作で認証フローを組み立てる機能）のフローを使い、成功時に通る **Return Success Response** ノードの **Idle Timeout** を設定します。
- 今回確認したセッションのデータモデルには、Okta の「最大寿命」に当たる項目は見当たりませんでした。使い続ける限り期限は延びるため、次の「再認証の条件」が重要になります。

**2. 再認証は「Last sign-on older than」で求める**

- 認証ポリシーの Login ステップと MFA ステップに、それぞれ設定できます。前回のサインオンが指定時間より古ければ、そのステップを求めます。
- パスワードと MFA の最終成功時刻は、別々の値として条件に使えます。「パスワードは7日、MFA は12時間」のような分け方ができます。
- DaVinci では **Check Session** で、「過去8時間以内に MFA 済みなら省略」のような判定を組めます。

**3. Cookie は既定で「永続」**

- 既定では、ブラウザーを閉じても Cookie が残ります。環境単位で非永続に変えられます。
- 非永続にすると、ブラウザーを完全に閉じた時点で Cookie が消えます。共有端末に向く設定です。
- ただし、**消えるのは Cookie だけで、サーバー側のセッションやトークンはすぐには無効になりません**。

**4. セッションが切れると、トークンにも影響する**

- OIDC アプリには **Keep tokens valid after session ends** という設定があります。既定は無効です。有効にすると、セッションが期限切れ・削除・サインオフで無効になっても、アクセストークンとリフレッシュトークンは自身の期限まで使えます。
- 裏返すと、無効のままなら、PingOne はトークンを評価するときにセッションの有効性も見ます。対象は、ユーザーが関わる方式で発行されたトークンです。
- 期間の既定値は、アクセストークン（カスタムリソース）が1時間、リフレッシュトークンが30日、ローリング期間が180日です。

次の図は、ユーザーが OIDC アプリ（認可コードフロー）を開いたときの流れです。認証のやり取りはブラウザーを経由し、最後のトークン取得だけアプリと PingOne が直接通信します。

```mermaid
sequenceDiagram
  participant B as ブラウザー
  participant A as アプリ（RP）
  participant P as PingOne（OP）
  B->>A: アプリを開く
  A-->>B: PingOne の認可エンドポイントへリダイレクト
  B->>P: 認可リクエストを送る（ST Cookie があれば一緒に送る）
  Note over P: セッションの有効性と<br>Last sign-on older than を評価
  alt セッションがない、または条件に該当
    P-->>B: サインオン画面を表示
    B->>P: 認証情報を送る
  end
  P-->>B: 認可コードを付けてアプリへリダイレクト
  B->>A: 認可コードを渡す
  A->>P: 認可コードをトークンに交換（直接通信）
  P-->>A: ID トークンとアクセストークン
  A-->>B: アプリ自身のセッションを開始
```

## 手順や設定のイメージ

**例：パスワードは7日ごと、MFA は12時間ごとに求める**（数値は説明用です）

1. **Authentication ＞ Authentication** で対象のポリシーを編集する。
2. Login ステップの **Last sign-on older than** を7日にする。
3. MFA ステップの **Last sign-on older than** を12時間にする。
4. **Applications ＞ Applications** の対象アプリで、**Policies** タブにこのポリシーを割り当てる。

**ユーザーのセッションを切る（管理コンソール）**

**Directory ＞ Users** ＞ 対象ユーザー ＞ **Services ＞ Authentication** タブ ＞ **Sessions & Devices** ＞ 対象セッションの **⋮ ＞ End session**。

**API で切る**：一覧を取得し、セッションを1件ずつ削除します。必要な権限は `authn:read:sessions` と `authn:delete:sessions` です。

```bash
BASE="https://api.pingone.com/v1/environments/${ENV_ID}/users/${USER_ID}/sessions"
# 一覧（期限切れを含め最大10件）
curl -s "$BASE" -H "Authorization: Bearer ${ACCESS_TOKEN}"
# 1件削除（成功すると 204 No Content）
curl -i -X DELETE "$BASE/${SESSION_ID}" -H "Authorization: Bearer ${ACCESS_TOKEN}"
```

`api.pingone.com` の部分は、環境の地域に合わせて変えます。

## つまずきやすいところ・注意点

- **「サインオフ」と「トークン失効」は別の操作**。`/as/signoff` は SSO セッションを終わらせます。`/as/revoke` は SSO セッションを残したまま、トークンを失効させます。アクセストークンは1本単位ではなく、同じセッションとアプリの組み合わせで発行済みのものがまとめて失効します。対象はカスタムリソース用のトークンで、PingOne API 用は失効できません。
- **管理者がセッションを切っても、即座に全部止まるとは限らない**。公式は、現在のセッションを終了しても、セルフサービスアプリはトークンの期限（通常5分、設定によってはそれより長い）まで使える場合があるとしています。JWT の署名と期限だけを自分で検証する API も、セッションの終了には気づけません。
- **アプリ自身のセッションは別に切る**。SAML アプリ同士なら SAML 2.0 SLO で伝えられます。OIDC・SAML・WS-Fed をまたいで伝えるのが **Cross-protocol logout** です。通常のサインオフから連動させる設定は**既定で無効**です。相手側のログアウト用 URL の設定も必要で、OIDC と WS-Fed は24時間以内、SAML は SLO Window（既定2時間、1〜24時間）以内のサインオンだけが対象です。
- **以前の記事の補足**：8月4日の SAML 編で「PingOne の SLO は製品をまたがない」（SAML のサインオフは OIDC や Microsoft 365 のアプリに伝わらない）と書きました。これは Cross-protocol logout を使わない場合の動作です。
- **保持されるセッションは1ユーザー10件まで**（期限切れを含む）。超えると古いものから消えます。
- **管理コンソールは別ルール**。30分操作がないと再認証、MFA は12時間ごとで、Last sign-on older than は変更できません。
- **API の `secondsSince` は単位に注意（要確認）**。名前は「秒」ですが、公式ページの表には「分」とあり、サンプル値の説明も計算が合いません。管理画面で設定し、API で値を読み返して確かめるのが安全です。

## 今日のまとめ

**ミニ辞書**

- **SSO セッション**：PingOne がサーバー側に持つ、サインオン済みの状態。
- **ST Cookie**：ブラウザーが持つ、SSO セッションの引換券。
- **アイドルタイムアウト**：最後の活動からセッションが切れるまでの時間。
- **Last sign-on older than**：前回のサインオンが古ければ再認証を求める条件。
- **Cross-protocol logout**：プロトコルをまたいで、各アプリにログアウトを伝える仕組み。

**理解度チェック**

1. PingOne の認証ポリシーだけを使う環境で、アイドルタイムアウトを8時間にしたいと言われました。どう答えますか。
2. Cookie を非永続にしました。ブラウザーを閉じたあと、サーバー側のセッションはどうなりますか。
3. 退職者のセッションを API で削除しました。まだアクセスが残る可能性がある場所を2つ挙げてください。

**Entra ID・Okta との対応**：Last sign-on older than は、Entra ID の「サインイン頻度」や Okta の「再認証の頻度」に近い設定です。Okta との大きな違いは、PingOne の認証ポリシーだけではアイドル時間を短くできない点です。

## 参考リンク

- [Sessions（PingOne Platform APIs）](https://developer.pingidentity.com/pingone-api/platform/sessions/index.html)
- [Session token persistence settings](https://developer.pingidentity.com/pingone-api/platform/session-token-settings/index.html)
- [OIDC session management](https://developer.pingidentity.com/pingone-api/foundations/authentication-concepts/oidc-session-management.html)
- [Managing user sessions](https://docs.pingidentity.com/pingone/directory/p1_manage_user_sessions_intro.html)
- [Editing an authentication policy](https://docs.pingidentity.com/pingone/authentication/p1_edit_auth_policy.html)
- [Sign-on policy actions](https://developer.pingidentity.com/pingone-api/platform/sign-on-policies/sign-on-policy-actions/)
- [PingOne Authentication connector](https://docs.pingidentity.com/connectors/p1_authentication_connector.html)
- [Editing an application - OIDC](https://docs.pingidentity.com/pingone/applications/p1_edit_application_oidc.html)
- [Customizing access token lifetime](https://docs.pingidentity.com/pingone/applications/p1_customizing_access_token_lifetime.html)
- [Read all sessions（API）](https://developer.pingidentity.com/pingone-api/platform/users/user-sessions/read-all-sessions.html)
- [Delete session（API）](https://developer.pingidentity.com/pingone-api/platform/users/user-sessions/delete-session.html)
- [Token revocation（API）](https://developer.pingidentity.com/pingone-api/auth/openid-connect-oauth-2/token/token-revocation.html)
- [Application operations（API）](https://developer.pingidentity.com/pingone-api/platform/applications/applications-1/index.html)
- [Cross-protocol logout](https://docs.pingidentity.com/pingone/applications/p1_cross_protocol_logout.html)
- [Logout settings（API）](https://developer.pingidentity.com/pingone-api/platform/applications/logout-settings/index.html)
- [SAML 2.0 single logout](https://docs.pingidentity.com/pingone/applications/p1_saml_2_0_slo.html)
