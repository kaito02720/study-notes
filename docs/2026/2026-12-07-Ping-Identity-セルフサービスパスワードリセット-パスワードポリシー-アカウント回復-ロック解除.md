---
title: "【勉強】Ping Identity — セルフサービスパスワードリセット（パスワードポリシー・アカウント回復・ロック解除）（2026-12-07）"
date: 2026-12-07
product: Ping Identity
notion_url: https://app.notion.com/p/42e3617f2dbe8141975ff0291ecc2810
---

# 【勉強】Ping Identity — セルフサービスパスワードリセット（パスワードポリシー・アカウント回復・ロック解除）（2026-12-07）

> 前提：15 周目のテーマ「**パスワードリセットとアカウント回復**」の 3 本目です。12/2 の Entra ID 編（SSPR）、12/3 の Okta Workforce Identity Cloud 編に続き、今日は Ping Identity（PingOne）を扱います。10/9 の AD／LDAP 連携編、8/28 の認証ポリシーと MFA 編と関係の深い回です。

## 今日のテーマ

PingOne で「パスワードを忘れた」「ロックされた」ユーザーを自力で復旧させる仕組みを学びます。中心は 3 つです。**パスワードポリシー**（ロックアウトの条件）、**認証ポリシーのアカウント回復**（セルフサービスの入口）、そして管理者による**リセットとロック解除**です。

## 概要

PingOne のセルフサービス復旧は、ひと言でいうと「**メールで届く使い捨ての回復コード**で本人確認し、新しいパスワードを設定する」仕組みです。Entra ID の SSPR のように複数の認証方法から選ばせる作りとは違い、標準の回復コードの送り先は**メールだけ**です。

設定は 2 か所に分かれています。

- **パスワードポリシー**：長さや複雑さ、有効期限、何回失敗したらロックするか、を決める。ポピュレーション（PingOne のユーザーの入れ物）単位で割り当てる。
- **認証ポリシー**：サインイン画面の動きを決める。ここで「アカウント回復」を有効にすると、サインイン画面からパスワード回復に進めるようになる。

## 押さえる要点

- **組み込みのパスワードポリシーは 3 つ**：Standard・Passphrase・Basic。環境を作ると Standard が既定（default）になり、ポリシーを指定していないポピュレーションに適用されます。
  - Standard：8〜255 文字、数字・大文字・小文字・記号を各 1 文字以上、パスワード履歴 6 世代（1 年保持）、182 日で期限切れ、変更後 1 日は再変更不可。
  - Passphrase：文字種の条件の代わりに「総当たりで解くのに 7 日以上かかる複雑さ」を求める。
  - Basic：Standard より緩い。履歴なし。管理ドキュメントの表では最低使用期間が「Never」、つまりユーザーが自分で変更できない設定です。
  - 有効期限は情報源で食い違いがあります。管理ドキュメントの表では Passphrase は期限切れなし、Basic は 182 日ですが、API リファレンスの説明は逆（Basic が期限なし、Passphrase が 182 日）です。**実環境で要確認**。
- **ロックアウト**：3 つの組み込みポリシーはいずれも「5 回失敗でロック、15 分で自動解除」です。カスタムポリシーでは API の `lockout.failureCount`（失敗回数）と `lockout.durationSeconds`（自動解除までの秒数）で調整できます。
- **パスワードの状態（status）**：ユーザーのパスワードには状態があり、API では `OK`、`NO_PASSWORD`、`PASSWORD_EXPIRED`、`PASSWORD_LOCKED_OUT`、`MUST_CHANGE_PASSWORD`、`EXTERNAL` のいずれかになります。ロック中は `PASSWORD_LOCKED_OUT` です（`LOCKED_OUT` ではない点に注意）。
- **自動解除されないロックもある**：パスワード状態の `secondsUntilUnlock` が無い場合、そのパスワードは管理者がリセットするまで使えません。「待てば戻る」とは限らないということです。
- **回復コードの仕様**：ランダムな 8 文字の英数字（大文字小文字を区別しない）で、**有効期間は 5 分**。1 つのコードで 5 回間違えると失敗扱いになり、回復プロセスをやり直すと失敗回数はリセットされます。
- **回復に成功するとロックも解ける**：コードで新しいパスワードを設定すると `USER.UNLOCKED` イベントが出て、MFA のロックアウトカウンターもリセットされます。ロックされたユーザーが自分で抜け出す手段になる、ということです。
- **パスワードのロックと MFA のロックは別物**：MFA の方法やデバイスは、誤操作で別途ロックされることがあります。解除する画面も違います。
- **アカウントの無効化とも別物**：管理者は「Directory > Users」のトグルでアカウントを有効化・無効化・ロック解除できます。ただし手動で「ロックする」ことはできず、止めたいときは無効化します。

ユーザーから見た回復の流れを図にしました。アプリと PingOne の間のリダイレクトは、ユーザーのブラウザを経由します。

```mermaid
sequenceDiagram
  participant B as ユーザーのブラウザ
  participant App as アプリ
  participant P as PingOne（サインイン画面）
  participant M as ユーザーのメールボックス
  B->>App: アプリにアクセス
  App->>B: PingOne へリダイレクト（認可要求）
  B->>P: サインイン画面を表示
  B->>P: パスワード回復を選びユーザー名を入力
  P->>P: user.lookup でユーザーを特定し RECOVERY_CODE_REQUIRED へ
  P->>M: 回復コード（8 文字・5 分有効）をメールで送信
  M-->>B: ユーザーがメールを開いてコードを確認
  B->>P: 回復コードと新しいパスワードを入力
  P->>P: コードを照合しパスワードポリシーで新パスワードを検証
  Note over B,P: ここから先は想定（公式に明記なし・要検証）
  P->>B: フロー完了後にアプリへリダイレクト
  B->>App: 認可レスポンスを届ける
```

図の後半（回復後にそのままアプリへ戻るか）は公式ドキュメントに明記がなく、想定で描いています。Flows API の説明では、フローが完了（COMPLETED）するとブラウザを resumeUrl へリダイレクトする、とあります。

## 手順や設定のイメージ

### 1. パスワードポリシーを確認する

コンソールのパスワードポリシー画面で組み込みポリシーの中身を確認し、必要ならカスタムポリシーを作ります。画面の場所は公式ドキュメント内でも表記が揺れていて、「Experiences > Password Policies」と「Authentication > Password」の両方が出てきます（版による違いと思われます）。ポピュレーションへの割り当ては、作成後に「Directory > Populations」で対象を開き、「Password Policy」タブで変更します（API ではポピュレーションの `passwordPolicy.id`）。API では次のような属性で表します（値は例）。

```json
{
  "name": "Corp-Standard",
  "length": { "min": 12, "max": 255 },
  "excludesCommonlyUsed": true,
  "history": { "count": 6, "retentionDays": 365 },
  "maxAgeDays": 182,
  "minAgeDays": 1,
  "lockout": { "failureCount": 5, "durationSeconds": 900 }
}
```

`length.min` は 8〜32、`maxAgeDays` は「`minAgeDays` ＋ 21」より大きくする必要があります。既定ポリシーやポピュレーションから参照されているポリシーは削除できません。

### 2. セルフサービス回復を有効にする

1. 「Experiences > Authentication Policies」で対象のポリシー（例：`Single_Factor`）を展開し、鉛筆アイコンで編集。
2. 「Recovery & Registration」の「**Enable account recovery**」をオンにして保存。
3. 「Connections > Applications」で対象アプリを開き、「Policies」タブでそのポリシーを適用（Applied Policies に移す）して保存。

回復コードのメール本文は、通知テンプレート「Password Recovery」（API 上の ID は `recovery_code_template`、配信方法は Email のみ）で変更できます。試用ライセンスの環境では、組み込みのメールサービス（`@pingone.com` ドメイン）でカスタム内容を送れないので、独自のメールドメインか自前の SMTP サーバーが必要です（有償ライセンスなら組み込みのままカスタマイズできます）。

### 3. 管理者によるリセットとロック解除

- **リセット**：「Directory > Users」でユーザーを検索し、︙（More Options）＞「Reset Password」。「Force password reset on next sign on」（次回サインイン時に変更させる）か「Create or generate a password」（一時パスワードを入力または生成）を選んで保存します。
- **ロック解除**：同じ画面のトグルで解除できます。API ならボディなしで次を送ります。

```http
POST {{apiPath}}/v1/environments/{{envID}}/users/{{userID}}/password
Content-Type: application/vnd.pingidentity.password.unlock
Authorization: Bearer {{accessToken}}
```

成功すると `PASSWORD.UNLOCKED` イベントが記録され、MFA のロックアウトカウンターもリセットされます。パスワードのロックだけがアカウントロックの原因だった場合は `USER.UNLOCKED` も出ます。

パスワードの状態がどう移り変わるかを整理すると、次のようになります（主な遷移のみ）。

```mermaid
stateDiagram-v2
  [*] --> OK
  OK --> PASSWORD_LOCKED_OUT: 失敗回数が failureCount に達する
  PASSWORD_LOCKED_OUT --> OK: durationSeconds 経過で自動解除
  PASSWORD_LOCKED_OUT --> OK: 管理者がロック解除
  OK --> MUST_CHANGE_PASSWORD: 管理者が次回変更を強制してリセット
  MUST_CHANGE_PASSWORD --> OK: ユーザーが新しいパスワードを設定
  OK --> PASSWORD_EXPIRED: maxAgeDays を超える
  PASSWORD_EXPIRED --> OK: ユーザーがパスワードを変更
```

## つまずきやすいところ・注意点

- **メールアドレスがないと回復できない**：回復コードの送り先はメールのみです。メール属性が空のユーザーは、セルフサービス回復の手前で止まると考えておきましょう。メールが「確認済み」である必要があるかどうかは、公式ドキュメントで明記を確認できませんでした（要確認）。
- **SMS で回復コードを送る標準機能はない**：Entra ID の SSPR の感覚で「SMS でも」と考えると食い違います。MFA などを絡めた回復が必要なら、PingOne DaVinci のフローで組む方法があります（DaVinci 向けの通知テンプレート「Password Recovery - DaVinci」や、MFA の状態を確認する回復サブフローの例が公式ソリューションパックにあります）。
- **LDAP ゲートウェイ経由のユーザー（`EXTERNAL`）**：パスワードの正本がオンプレのディレクトリにあるユーザーです。`allowPasswordChanges` が `false` のときは、API レスポンスに `password.forgot`／`password.reset` のリンク（アクション）が含まれません。つまりセルフサービスで変更・回復できません（10/9 の回の「初回認証で移行」も合わせて思い出してください）。
- **外部 IdP でサインインするユーザー**：パスワードは PingOne にないので、セルフサービスのパスワード操作は使えず `REQUEST_FAILED` になります。
- **「ロックされた」の切り分け**：パスワードのロック、MFA のロック、アカウントの無効化の 3 つは解除方法が違います。問い合わせを受けたら、まずどれなのかを確かめます。
- **PingFederate と混同しない**：PingFederate の HTML Form Adapter には「Text Message」「PingID」などのリセット方式があります。これは別製品の話で、PingOne の標準回復とは仕組みが違います。

## 今日のまとめ

**ミニ辞書**

- **パスワードポリシー**：パスワードの長さ・複雑さ・期限・ロックアウト条件の組。ポピュレーションに割り当てる。
- **ポピュレーション**：PingOne でユーザーをまとめる入れ物。ポリシー割り当ての単位。
- **アカウント回復（Enable account recovery）**：認証ポリシーの設定。オンにするとサインイン画面からパスワード回復に進める。
- **回復コード**：メールで届く 8 文字の使い捨てコード。有効期間 5 分。
- **`PASSWORD_LOCKED_OUT`**：失敗回数超過でパスワードがロックされた状態。
- **`MUST_CHANGE_PASSWORD`**：管理者がリセットし、次回サインイン時の変更が必要な状態。

**理解度チェック**

1. 組み込みの Standard ポリシーでは、何回失敗するとロックされ、何分で自動解除されますか。また、パスワード状態に `secondsUntilUnlock` が無いとき、ロックはどうすれば解けますか。
2. メール属性が空のユーザーから「パスワードを忘れた」と連絡がありました。セルフサービス回復は使えるでしょうか。管理者としてはどう対応しますか。
3. Entra ID の SSPR と比べて、PingOne の標準のパスワード回復の「本人確認手段」はどう違いますか。

## 参考リンク

- [Password policies（PingOne）](https://docs.pingidentity.com/pingone/authentication/p1_passwordpolicies.html)
- [Password Policies API（PingOne Platform APIs）](https://developer.pingidentity.com/pingone-api/platform/password-policies.html)
- [User Passwords API](https://developer.pingidentity.com/pingone-api/platform/users/user-passwords.html)
- [Recover Password（API）](https://developer.pingidentity.com/pingone-api/platform/users/user-passwords/password-recover.html)
- [Send Recovery Code（API）](https://developer.pingidentity.com/pingone-api/platform/users/user-passwords/password-resend-recovery-code.html)
- [Unlock Password（API）](https://developer.pingidentity.com/pingone-api/platform/users/user-passwords/password-unlock.html)
- [Forgot password flow（Flows API）](https://developer.pingidentity.com/pingone-api/auth/flows/forgot-password.html)
- [Setting up password recovery in PingOne（Solution Guides）](https://docs.pingidentity.com/solution-guides/customer_use_cases/htg_password_recovery_setup_p1.html)
- [Resetting a user's password（PingOne）](https://docs.pingidentity.com/pingone/directory/p1_resetuserpassword.html)
- [Enabling or unlocking a user account or device（PingOne）](https://docs.pingidentity.com/pingone/directory/p1_enable_a_user.html)
- [Notification templates（PingOne）](https://docs.pingidentity.com/pingone/user_experience/p1_notifications.html)
- [Notification Templates API](https://developer.pingidentity.com/pingone-api/platform/notifications/notifications-templates.html)
- [Managing password policies（PingOne）](https://docs.pingidentity.com/pingone/authentication/p1_selectpasswordpolicy.html)
- [Managing populations（PingOne）](https://docs.pingidentity.com/pingone/directory/p1_manage_populations.html)
- [Editing a notification（PingOne）](https://docs.pingidentity.com/pingone/user_experience/p1_edit_notification.html)
- [Flows API（PingOne）](https://developer.pingidentity.com/pingone-api/auth/flows.html)
- [CIAM Passwordless：Account Recovery サブフロー（PingOne Solution Packs）](https://docs.pingidentity.com/pingone-solutions/pingone-customers-passwordless/flow_reference/ciam_passwordless_ciam_account_recovery.html)
