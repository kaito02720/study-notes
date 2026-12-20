---
title: "【勉強】Microsoft Entra ID — セッション管理とトークンの有効期間（サインイン頻度・永続的ブラウザーセッション・継続的アクセス評価（CAE））（2026-12-21）"
date: 2026-12-21
product: Microsoft Entra ID
notion_url: https://app.notion.com/p/43c3617f2dbe8144aeb8f6f8fe8ee601
---

# 【勉強】Microsoft Entra ID — セッション管理とトークンの有効期間（サインイン頻度・永続的ブラウザーセッション・継続的アクセス評価（CAE））（2026-12-21）

## 今日のテーマ

「一度サインインしたユーザーは、いつまで再サインインなしで使えるのか」を、Entra ID のトークンの種類と、条件付きアクセスの**セッション制御**（サインイン頻度・永続的ブラウザーセッション）、そして**継続的アクセス評価（CAE）**の3つから整理します。今日から新しい周回に入り、各製品の「セッション管理」を順に見ていく予定です。

## 概要

インフラで言えば「VPN のセッションタイムアウトをどう決めるか」に近い話です。ただし ID の世界では、セッションは1本ではなく、**何種類ものトークン（認証済みであることを示す証明書のようなデータ）が層になって**います。

- **SSO セッショントークン（Cookie）**：ブラウザーが Entra ID に対して持つ「サインイン済み」の印
- **リフレッシュトークン**：アクセストークンを再発行してもらうための長期の引換券
- **アクセストークン**：API（Exchange Online や Graph など）を呼ぶときに見せる短期の入館証
- **アプリ自身のセッション**：アプリが独自に発行する Cookie。Entra ID からは直接失効できない

Microsoft の既定の考え方は「**セキュリティ状態が変わっていないなら、資格情報を何度も聞かない**」です。頻繁にパスワードを聞くと、ユーザーが無意識に入力する癖がつき、偽のプロンプトにも入力してしまう危険があるためです。その代わり、パスワード変更やアカウント無効化などが起きたら、セッションを失効させる仕組みで守ります。

次の図は、トークンの層と、それぞれを誰が管理しているかを表しています。

```mermaid
graph TD
  U["ユーザー"] -->|"サインイン"| E["Entra ID"]
  E -->|"発行"| S["SSO セッショントークン（Cookie）<br>ブラウザー ⇔ Entra ID"]
  E -->|"発行"| R["リフレッシュトークン<br>既定で非アクティブ90日"]
  E -->|"発行"| A["アクセストークン<br>多くの場合 60〜90分"]
  R -->|"アクセストークン期限切れ時に再発行を依頼"| E
  A -->|"API 呼び出し"| RP["リソース<br>（Exchange・SharePoint・Graph など）"]
  E -->|"SAML/OIDC でサインイン"| APP["アプリ独自のセッション<br>（アプリが管理）"]
```

## 押さえる要点

**1. トークンの既定の有効期間**
- アクセストークン：発行時に 60〜90 分（平均75分）のランダムな値が既定。ただしクライアントやリソース、条件付きアクセスの有無によっても変わります（多くの解説では「約1時間」と表現されます）。
- リフレッシュトークン：通常のメンバーユーザーで **90日**（使われずに90日経つと失効。使い続ければ失効するまで有効）。SPA（ブラウザー内で動くシングルページアプリ）向けは **24時間**で延長されません。
- SSO セッショントークン：非永続なら非アクティブ24時間、永続なら非アクティブ90日。使うたびに延長されます。
- リフレッシュトークンとセッショントークンの有効期間は、2021年1月30日以降「構成可能なトークン有効期間（CTL）」では変更できません。代わりに条件付きアクセスのサインイン頻度を使います。

**2. サインイン頻度（Sign-in frequency）**
- 条件付きアクセスの「セッション」制御の一つ。再サインインまでの期間を**時間または日**で指定するか、**毎回**を選びます。
- 既定は「ローリング90日」。
- 現在は第1要素（パスワード）だけでなく **MFA にも適用**されます。
- 特定アプリ向けに、10秒の鮮度窓で再認証を求める「Every time strict」（プレビュー）も追加されています。
- Entra 参加／ハイブリッド参加デバイスでは、ロック解除や対話型サインインで PRT（プライマリ更新トークン：デバイスとユーザーに紐づく長期トークン）が4時間ごとに更新され、その更新時刻がサインイン頻度の判定に使われます（Entra 登録デバイスでは、ロック解除やサインインではサインイン頻度を満たしません）。
- 非 Microsoft アプリでも、SAML や OIDC で定期的に Entra ID へリダイレクトしてくるアプリなら効きます。アプリが独自 Cookie だけでセッションを維持していると効きません。

**3. 永続的ブラウザーセッション（Persistent browser session）**
- ブラウザーを閉じてもサインイン状態を保つかどうか。「常に永続」「永続しない」を選べます。
- 既定では、個人デバイスでは「サインインの状態を維持しますか?（Stay signed in?）」をユーザーが選びます。
- このポリシーは**対象リソースに「すべてのリソース」を選ぶ必要があります**（1つのブラウザー内の全タブが同じセッショントークンを共有するため）。
- 条件付きアクセスで設定すると、会社のブランドの「Stay signed in?」設定より優先されます。

**4. 継続的アクセス評価（CAE）**
- OpenID の CAEP（Continuous Access Evaluation Profile）という業界標準に基づく仕組み。リソース側（Exchange Online・SharePoint Online・Teams など）が Entra ID の重要イベントを購読し、**トークンの期限前でも拒否できる**ようにします。
- 評価される重要イベント：アカウントの削除・無効化／パスワードの変更・リセット／ユーザーへの MFA 有効化／管理者によるリフレッシュトークンの全失効／ID Protection による高ユーザーリスク検出。
- 目標はほぼリアルタイムですが、イベント伝播で**最大15分程度**の遅延があり得ます。IP ベースの場所ポリシーの適用は即時です。
- CAE 対応のクライアントと CAE 対応のリソースの間のセッションでは、アクセストークンが**最大28時間**の長寿命になります。時間切れだけに頼らず、重要イベントとポリシー評価で失効させる、という発想の転換です（場所ポリシーの IP 範囲が5,000を超える場合などは1時間トークンになります）。
- 重要イベントの評価は条件付きアクセスに依存しないため、どのテナントでも使えます。

次の図は、管理者がユーザーのセッションを失効させたときの CAE の流れです（Microsoft Learn の「User revocation event flow」に対応）。クライアントが API を直接呼ぶ流れなので、ブラウザーのリダイレクトは登場しません。

```mermaid
sequenceDiagram
  participant C as CAE 対応クライアント（Outlook など）
  participant E as Entra ID
  participant RP as リソース（Exchange Online など）
  participant Admin as 管理者
  C->>E: 資格情報またはリフレッシュトークンでアクセストークンを要求
  E-->>C: アクセストークンを発行
  Admin->>E: ユーザーのリフレッシュトークンを全失効
  E->>RP: 失効イベントを通知
  C->>RP: アクセストークンを提示して API を呼ぶ
  RP->>RP: トークンの有効性と失効イベントを確認
  RP-->>C: 401 とクレームチャレンジを返して拒否
  C->>E: キャッシュを使わず、リフレッシュトークンとクレームチャレンジを送る
  E-->>C: 条件を再評価し、再認証を要求
```

## 手順や設定のイメージ

**サインイン頻度と永続的ブラウザーセッションを設定する**（Microsoft Learn の例：非管理デバイスで1時間ごとに再認証、ブラウザーセッションを永続化しない）

1. Entra 管理センターに**条件付きアクセス管理者**以上でサインインする。
2. **Entra ID ＞ 条件付きアクセス ＞ ポリシー ＞ 新しいポリシー**。
3. ユーザー：すべてのユーザー（緊急用アカウントは除外）。
4. 対象リソース：すべてのリソース。
5. 条件 ＞ デバイスのフィルター：`device.trustType -ne "ServerAD" -or device.isCompliant -ne True`（「ハイブリッド参加かつ準拠」のデバイス以外をすべて対象にする）。
6. アクセス制御 ＞ セッション：**サインイン頻度**＝定期的な再認証・1時間、**永続的ブラウザーセッション**＝永続しない。
7. まず**レポート専用**で作成し、影響を確認してからオンにする。

**ユーザーのセッションを今すぐ失効させる**（退職や侵害の疑いがあるとき）

```powershell
Connect-MgGraph -Scopes "User.RevokeSessions.All"
Revoke-MgUserSignInSession -UserId "user@contoso.com"
```

管理センターのユーザーの「概要」ページにある **[セッションの取り消し]** でも同じことができます。

## つまずきやすいところ・注意点

- **「毎回」を MFA なしで使うとサインインがループする**ことがあります。また「毎回」は「セッションが評価されるとき」に再認証を求めるもので、ブラウザーを開き直しても聞かれない場合があります。対象アプリは絞りましょう。
- **「信頼済みデバイスで MFA を記憶する」と併用しない**。予期しないタイミングで再認証を求められる原因になります。サインイン頻度を使う前に無効化するのが推奨です。
- **アプリ独自のセッションは Entra ID では切れない**。SAML で連携した SaaS が独自 Cookie を長く持つ場合、Entra 側でセッションを失効させてもアプリには入れたままになり得ます。退職処理ではアプリ側の失効も必要です。
- **CAE の場所ポリシーは IP ベースの名前付きの場所だけが対象**。国／地域ベースの場所や MFA の信頼済み IP は CAE がリアルタイムに評価できません。また、IP 範囲の合計が5,000を超えると場所変更のリアルタイム適用ができなくなります。
- **ゲストユーザーは CAE の対象外**です。B2B ゲストのリフレッシュトークンはリソーステナント側では失効されず、ホームテナントで失効させる必要があります。
- **条件付きアクセスやグループメンバーシップの変更が反映されるまで最大1日**かかることがあります（Exchange や SharePoint への複製のため）。すぐ効かせたいときはセッション失効を使います。

## 今日のまとめ

**ミニ辞書**
- **アクセストークン**：API を呼ぶための短期の入館証。多くの場合 60〜90 分（約1時間）。
- **リフレッシュトークン**：アクセストークンを再発行してもらう引換券。メンバーユーザーは非アクティブ90日、SPA は24時間。
- **PRT（プライマリ更新トークン）**：デバイスとユーザーに紐づく長期トークン。Entra 参加／ハイブリッド参加デバイスでは Windows へのサインイン時、Entra 登録デバイスでは職場アカウントの追加時に発行され、デバイス全体の SSO を支える。
- **サインイン頻度**：条件付きアクセスで「何時間／何日ごとに再認証させるか」を決める設定。
- **永続的ブラウザーセッション**：ブラウザーを閉じてもサインイン状態を保つかどうか。
- **CAE（継続的アクセス評価）**：重要イベントや IP 変化をリソース側に伝え、トークンの期限前でも拒否できるようにする仕組み。
- **クレームチャレンジ**：リソースが「このトークンは使えないので取り直して」とクライアントに返す応答（401 ＋追加情報）。

**理解度チェック**
1. 退職者のアカウントを無効化したとき、Outlook（CAE 対応）と、独自 Cookie でセッションを持つ SAML 連携の SaaS では、アクセスが止まるまでの時間がどう違うでしょうか。
2. CAE 対応のセッションでアクセストークンが最大28時間と長くなっても、セキュリティ上問題にならないとされるのはなぜでしょうか。
3. 「永続的ブラウザーセッション」の対象リソースに「すべてのリソース」が必要なのはなぜでしょうか。

## 参考リンク

- [Conditional Access adaptive session lifetime policies（概念）](https://learn.microsoft.com/entra/identity/conditional-access/concept-session-lifetime)
- [Configure adaptive session lifetime policies（設定手順）](https://learn.microsoft.com/entra/identity/conditional-access/howto-conditional-access-session-lifetime)
- [Require reauthentication and disable browser persistence](https://learn.microsoft.com/entra/identity/conditional-access/policy-all-users-persistent-browser)
- [Continuous access evaluation](https://learn.microsoft.com/entra/identity/conditional-access/concept-continuous-access-evaluation)
- [Refresh tokens in the Microsoft identity platform](https://learn.microsoft.com/entra/identity-platform/refresh-tokens)
- [Configurable token lifetimes in the Microsoft identity platform](https://learn.microsoft.com/entra/identity-platform/configurable-token-lifetimes)
- [Reauthentication prompts and session lifetime for Microsoft Entra multifactor authentication](https://learn.microsoft.com/entra/identity/authentication/concepts-azure-multi-factor-authentication-prompts-session-lifetime)
- [Revoke user access in Microsoft Entra ID](https://learn.microsoft.com/entra/identity/users/users-revoke-access)
- [Revoke-MgUserSignInSession](https://learn.microsoft.com/powershell/module/microsoft.graph.users.actions/revoke-mgusersigninsession)
