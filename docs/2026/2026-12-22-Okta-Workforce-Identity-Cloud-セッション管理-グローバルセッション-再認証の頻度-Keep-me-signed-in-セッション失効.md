---
title: "【勉強】Okta Workforce Identity Cloud — セッション管理（グローバルセッション・再認証の頻度・Keep me signed in・セッション失効）（2026-12-22）"
date: 2026-12-22
product: Okta Workforce Identity Cloud
notion_url: https://app.notion.com/p/43e3617f2dbe81c7b8edc7ed646bfdaf
---

# 【勉強】Okta Workforce Identity Cloud — セッション管理（グローバルセッション・再認証の頻度・Keep me signed in・セッション失効）（2026-12-22）

## 今日のテーマ

「一度 Okta にサインインしたユーザーは、いつまで再認証なしで使えるのか」を、**Okta グローバルセッション**、**再認証の頻度**、**Keep me signed in（KMSI）**、**アプリ側のセッション**の4つに分けて整理します。昨日の Entra ID 編（サインイン頻度・CAE）の Okta 版です。対象は Okta Identity Engine です。

## 概要

インフラで言えば、Okta セッションは「踏み台サーバーへのログイン」、アプリのセッションは「踏み台から入った先のサーバーのログイン」に似ています。踏み台からログアウトしても、先のサーバーのログインが自動で切れるとは限りません。

Okta では、時間に関する設定が次のように分かれています。

- **Okta グローバルセッション**：ブラウザーが Okta に対して持つ「サインイン済み」の状態。寿命は**グローバルセッションポリシー**で決める
- **再認証の頻度**：アプリを開くときに、もう一度認証を求めるかどうか。**アプリサインインポリシー**で決める
- **KMSI**：記憶したデバイスで、MFA の再要求を一定期間省く仕組み
- **アプリ自身のセッション**：アプリが独自に発行する Cookie など。寿命はアプリが決める
- **OAuth/OIDC トークン**：API を呼ぶための証明書のようなデータ。寿命は**認可サーバー**（トークンの発行元）側で決まる

次の図は、それぞれの寿命をどこで決めるかを表しています。

```mermaid
graph TD
  G["グローバルセッションポリシー"] -->|"最大寿命・アイドル時間"| S["Okta グローバルセッション"]
  P["アプリサインインポリシー"] -->|"再認証の頻度"| D["アプリを開くときの認証判定"]
  S -->|"有効かどうかを参照"| D
  D -->|"許可（SAML / OIDC）"| A["アプリ自身のセッション<br>（寿命はアプリが管理）"]
  Z["認可サーバー"] -->|"有効期間"| T["アクセストークン<br>リフレッシュトークン"]
```

## 押さえる要点

**1. グローバルセッションの寿命（Security ＞ Global Session Policy）**

- **Maximum Okta global session lifetime**（最大寿命）：`No time limit`（上限なし）か `Set time limit`（分・時間・日で指定）。
- **Maximum Okta global session idle time**（アイドル時間）：操作がないまま経過すると失効する時間。最大寿命の設定に関係なく効きます。上限は、開発者ガイドでは90日、別のサポート記事（Classic Engine 向け）では30日とされています。長く設定したい場合はテナントで確認してください（要確認）。
- 最大寿命を「上限なし」にしても、アイドル時間による失効は残ります。

**2. 再認証の頻度（アプリサインインポリシーの Prompt for authentication）**

- `Every time user signs in to resource`：毎回。最も安全とされる選択肢です。認証直後の10秒間は猶予があります。
- `When it's been over a specified length of time ...`：有効なグローバルセッションで保護されたリソースに最後にサインインしてから、指定時間が過ぎたら求めます。
- `When an Okta global session doesn't exist`：グローバルセッションがないときだけ求めます。
- 「パスワード＋別の要素」を要求するルールでは、**パスワードとそれ以外の要素で別々の頻度**を設定できます。

**3. KMSI は「セッションの延長」ではない**

- KMSI を選んだユーザーは、MFA ライフタイムが切れるかブラウザーの Cookie が消えるまで、以後の MFA を求められません。省かれるのは MFA であり、グローバルセッションの最大寿命やアイドル時間は延びません。
- 表示のタイミングは2種類あります。**認証前**（Security ＞ General で有効化）と、**認証後**（アプリサインインポリシーで設定）です。どちらも、グローバルセッションポリシー側の設定と合わせる必要があります。
- 公式は、攻撃対象領域が広がる可能性があるとして、共有デバイスや機密データを扱うアプリなどには適さない場合があると注意しています。

**4. トークンの有効期間は別枠**

- **Org 認可サーバー**（Okta 標準）：アクセストークンと ID トークンは60分、リフレッシュトークンは90日で固定。
- **Custom 認可サーバー**：アクセストークンは5分〜24時間の範囲で、アクセスポリシーから変更できます。ID トークンは60分固定です。

次の図は、Okta セッションを持つユーザーが、まだアプリのセッションがない SAML アプリを開いたときの流れです。アプリと Okta は直接通信せず、すべてブラウザーを経由します。

```mermaid
sequenceDiagram
  participant B as ブラウザー
  participant SP as アプリ（SP）
  participant O as Okta（IdP）
  B->>SP: アプリの URL を開く
  SP-->>B: SAML AuthnRequest を付けて Okta へリダイレクト
  B->>O: AuthnRequest と Okta のセッション Cookie を送る
  Note over O: グローバルセッションの有効性と<br>アプリサインインポリシーを評価
  alt 再認証が必要
    O-->>B: 認証画面を表示
    B->>O: 認証情報を送る
  end
  O-->>B: SAML Response を返す
  B->>SP: SAML Response を POST
  SP-->>B: アプリ自身のセッションを発行
  Note over B,SP: 以後、アプリのセッションが有効な間は<br>Okta を経由しないアクセスになり得る
```

## 手順や設定のイメージ

**例：アイドル2時間・最大12時間とし、重要アプリだけ毎回再認証する**（数値は説明用の例です）

1. **Security ＞ Global Session Policy** で対象ポリシーを選び、**Add rule** を押す。
2. **Maximum Okta global session lifetime** を `Set time limit`・12時間、**idle time** を2時間にして保存する。
3. 重要アプリに割り当てたアプリサインインポリシーのルールで、**Prompt for authentication** を `Every time user signs in to resource` にする。
4. テストユーザーのセッションをいったん終了し、入り直して動作を確認する。

**管理コンソールは個別に短くする**：Applications（画面によっては Applications and Resources の配下）＞ **Okta Admin Console** ＞ **Sign On** タブの **Okta Admin Console session** で設定します。Okta の推奨は最大寿命12時間・アイドル15分です（設定できる上限は24時間・2時間）。

**ユーザーのセッションを今すぐ切る**（退職や侵害の疑いがあるとき）

- 管理コンソール：**Directory ＞ People** ＞ 対象ユーザー ＞ **More Actions ＞ Clear User Sessions**。公式手順では、追加の選択をしなくても Okta のセッションと OIDC／OAuth トークンが失効します。Universal Logout を使える組織では、ダイアログの選択で対応アプリのログアウトも実行できます。
- API（`okta.users.manage` スコープが必要）：

```bash
curl -i -X DELETE \
  "https://${OKTA_DOMAIN}/api/v1/users/${USER_ID}/sessions?oauthTokens=true&forgetDevices=true" \
  -H "Authorization: Bearer ${ACCESS_TOKEN}"
```

`oauthTokens` は発行済みの OIDC／OAuth トークンも失効させる指定で、**既定は false** です。管理コンソールの操作とは失効する範囲が違うので注意してください。`forgetDevices` は記憶済みの要素を全デバイスで消す指定で、Identity Engine の既定は true です（Classic Engine では false）。

## つまずきやすいところ・注意点

- **Okta のセッションを切っても、アプリのセッションは残る**。上の API の公式説明にも、Web アプリやネイティブアプリ用に作られたセッションは消さないと明記されています。アプリまで切るには、対応アプリでの **Universal Logout**（11月5日の記事）や、アプリ側での失効が必要です。
- **グローバルセッションポリシーの変更は、既存のセッションにすぐ効くと考えない**。開発者ガイドは、作成したポリシーを有効にするには、アクティブなセッションをすべて閉じる必要があるとしています。一方、アプリサインインポリシーはアプリを開くたびに評価されます（発行済みのアプリ自身のセッションには及びません）。
- **「ブラウザーを閉じればサインアウト」とは限らない**。Chrome や Edge の「前回のセッションを復元する」設定が有効だと、Okta のセッションも復元されることがあります。公式の推奨は、グループポリシーなどでこの復元設定を無効にすることです。
- **永続 Cookie は API で有効にする**。`usePersistentCookie` を API で設定すると、ブラウザーを再起動しても Okta セッションが保たれます（ユーザーがサインイン時に「Stay signed in」を選ぶ必要があります）。保たれるのは、グローバルセッションポリシーの期限までです。Okta 管理者には適用されません。サポート記事によると、管理画面でポリシーを更新すると false に戻るため、変更後は再確認しましょう。
- **セッション中に IP アドレスが変わっても、それだけでは再評価されない**。次にアプリを開いたときの扱いは、アプリサインインポリシーの設定によります。厳しくしたいなら、毎回再認証にするか、Identity Threat Protection のセッション保護を使います。
- **シングルログアウト（SLO）は全アプリの一斉ログアウトとは限らない**。標準の SLO は、アプリ側から始めて、そのアプリと Okta からサインアウトするものです。他の参加アプリにも伝える Front-channel Single Logout は、確認時点で Early Access（早期提供）です。

## 今日のまとめ

**ミニ辞書**

- **グローバルセッション**：ブラウザーが Okta に対して持つサインイン済みの状態。
- **アイドル時間**：操作がないまま経過すると失効する時間。
- **最大寿命**：操作を続けていても失効する上限の時間。
- **KMSI**：記憶したデバイスで MFA の再要求を省く仕組み。
- **SLO（シングルログアウト）**：アプリからのサインアウトを Okta にも伝える仕組み。
- **Universal Logout**：Okta 側から、対応アプリのセッションやトークンを失効させる仕組み。

**理解度チェック**

1. 最大寿命を `No time limit` にしたとき、セッションが失効するのはどのような場合でしょうか。
2. 再認証の頻度を「毎回」にしたのに、ユーザーがアプリを使い続けても認証を求められません。どのセッションを疑いますか。
3. 退職者に対して Clear User Sessions の API を既定値のまま実行しました。残る可能性があるものを2つ挙げてください。

**Entra ID との対応**：サインイン頻度は、Okta では「アプリサインインポリシーの再認証の頻度」に近い設定です。CAE に近い役割は、Identity Threat Protection と Universal Logout が担います（仕組みは同じではありません）。

## 参考リンク

- [Add a global session policy rule](https://help.okta.com/oie/en-us/content/topics/identity-engine/policies/add-okta-sign-on-policy-rule.htm)
- [Global session policy evaluation](https://help.okta.com/oie/en-us/content/topics/identity-engine/policies/osop-evaluation.htm)
- [Add an app sign-in policy rule](https://help.okta.com/oie/en-us/content/topics/identity-engine/policies/add-app-sign-on-policy-rule.htm)
- [Configure a global session policy and app sign-in policies](https://developer.okta.com/docs/guides/configure-signon-policy/main/)
- [Keep me signed in](https://help.okta.com/oie/en-us/content/topics/security/stay-signed-in.htm)
- [Configure Admin Console session lifetime](https://help.okta.com/en-us/content/topics/security/policies/configure-admin-session.htm)
- [Revoke all user sessions（API）](https://developer.okta.com/docs/api/openapi/okta-management/management/tags/usersessions/other/revokeusersessions)
- [Clear a User Session from the Okta Admin Console](https://support.okta.com/help/s/article/how-to-clear-user-session?language=en_US)
- [OpenID Connect & OAuth 2.0 API（Token lifetime）](https://developer.okta.com/docs/api/openapi/okta-oauth/guides/overview/)
- [Configure Single Logout in app integrations](https://help.okta.com/oie/en-us/content/topics/apps/apps_single_logout.htm)
- [Configure Universal Logout](https://help.okta.com/oie/en-us/content/topics/apps/universal-logout-amfa.htm)
- [Okta Session Remains Active When Browser Restores Previous Session](https://support.okta.com/help/s/article/okta-session-remains-active-when-browser-restores-previous-session?language=en_US)
- [How to Configure Persistent Cookie Sessions for End Users Using Postman](https://support.okta.com/help/s/article/how-to-configure-persistent-cookie-sessions-for-end-users-using-postman?language=en_US)
- [How to Manage the Okta Session for End Users](https://support.okta.com/help/s/article/How-to-manage-the-Okta-session-for-end-users?language=en_US)
- [Enforcing Geographic Access Restrictions for Roaming Sessions in Okta](https://support.okta.com/help/s/article/enforcing-geographic-access-restrictions-for-roaming-sessions-in-okta?language=en_US)
- [IP Behavior in Okta Sessions](https://support.okta.com/help/s/article/ip-behavior-in-okta-sessions-and-how-to-handle-mid-session-ip-changes?language=en_US)
