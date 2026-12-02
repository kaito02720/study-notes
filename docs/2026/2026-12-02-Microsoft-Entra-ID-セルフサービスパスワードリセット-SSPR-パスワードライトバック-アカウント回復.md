---
title: "【勉強】Microsoft Entra ID — セルフサービスパスワードリセット（SSPR・パスワードライトバック・アカウント回復）（2026-12-02）"
date: 2026-12-02
product: Microsoft Entra ID
notion_url: https://app.notion.com/p/42a3617f2dbe8170aeadc2b8a6c8c8a0
---

# 【勉強】Microsoft Entra ID — セルフサービスパスワードリセット（SSPR・パスワードライトバック・アカウント回復）（2026-12-02）

> 前提：11/23〜12/1 の「デバイス ID とデバイスベースのアクセス制御」（14 周目）が Keeper 編で一巡しました。今日から 15 周目のテーマ「**パスワードリセットとアカウント回復**」に入ります。トップバッターは Entra ID です。8/26 の条件付きアクセス編・11/13 のパスワードレス編（一時アクセスパス）・10/7 のハイブリッド ID 編と関係が深い回です。

## 今日のテーマ

「パスワードを忘れた」「ロックされた」ユーザーが、ヘルプデスクに電話せず自分で復旧する仕組み、**セルフサービスパスワードリセット（SSPR）**を学びます。オンプレ AD へ新しいパスワードを書き戻す**パスワードライトバック**と、すべての認証方法を失った人向けの新しい**アカウント回復**にも触れます。

## 概要

SSPR は、ユーザーが管理者を介さずにパスワードの変更・リセット、アカウントのロック解除を行える Entra ID の機能です。ユーザーはサインイン画面の「アカウントにアクセスできない場合」リンク、または `https://aka.ms/sspr` から始めます。

インフラ的に言えば「本人確認の手段を事前に登録しておき、いざというときはそれで本人性を証明してパスワードを再発行する」仕組みです。だから **事前登録が肝** で、登録していない人はいざというときに使えません。

## 押さえる要点

- **リセットと変更の違い**
  - 変更（change）＝今のパスワードを知っていて新しくする。
  - リセット（reset）＝忘れたので、別の手段で本人確認して作り直す。
  - ライセンスも違います。クラウドのみのユーザーの「変更」は Entra ID Free でも可能ですが、「リセット」には Microsoft 365 Business Standard 以上、または Entra ID P1／P2 が要ります。オンプレへのライトバック付きは Entra ID P1／P2 か Microsoft 365 Business Premium が必要です。
- **有効化の範囲**：「なし／選択（Selected）／すべて」から選びます。管理センターで「選択」に指定できるグループは **1 つだけ**（入れ子グループは可）。まずテストグループで試すのが定石です。
- **リセットに使える認証方法**：Microsoft Authenticator のプッシュ通知、ソフトウェア／ハードウェア OATH トークン（ハードウェアはプレビュー）、SMS、音声通話、メール OTP。管理者が有効にした方法のうち、ユーザーが登録済みのものだけが使えます。
- **必要な方法の数**：1 つか 2 つを選べます。注意点として、**Authenticator・ソフトウェア OATH・ハードウェア OATH は SSPR では合わせて「1 つ」と数えられます**。アプリのコードと通知で 2 つ、とはなりません。
- **登録の強制と再確認**：「サインイン時に登録を求める」を有効にすると、未登録者はサインインのたびに登録画面に誘導されます。「認証情報を再確認するまでの日数」は 0〜730 日（0 は再確認なし）で設定できます。
- **管理者は別ルール（2 ゲートポリシー）**：グローバル管理者など管理者ロールを持つアカウントには、ユーザー向け設定とは別の固定ポリシーが適用されます。認証データが **2 つ必要** で、秘密の質問は使えません（例外として、試用開始から 30 日以内のテナントや、カスタムドメインも Entra Connect の同期もないテナントでは 1 つで済む「1 ゲート」になります）。この設定は変更できず、`AllowedToUseSspr` を `false` にして管理者の SSPR 自体を無効化することだけができます。
- **通知**：「パスワードがリセットされたらユーザーに通知」「他の管理者がリセットしたら全グローバル管理者に通知」をオンにできます。乗っ取りの早期発見に役立ちます。
- **認証方法の管理場所が一本化**：従来の「MFA の設定」「SSPR の設定」画面で認証方法を個別に管理する方式は廃止され、**2025 年 9 月 30 日以降は「認証方法ポリシー」で一元管理**します。昔の手順書を読むときは要注意です。

SSPR ポータルに来たユーザーを、Entra ID が順に確認していく流れを図にしました。どこか 1 つでも条件を満たさないと「管理者に連絡してください」で止まります。

```mermaid
graph TD
  A["ユーザーが aka.ms/sspr にアクセス<br>ユーザー ID と CAPTCHA を入力"] --> B{"SSPR の対象ユーザーか"}
  B -->|"いいえ"| X["管理者に連絡するよう案内"]
  B -->|"はい"| C{"管理者ロールを持つか"}
  C -->|"はい"| D["2 ゲートポリシーを適用<br>（原則として認証方法 2 つ）"]
  C -->|"いいえ"| E["テナントの設定に従う<br>（認証方法 1 つまたは 2 つ）"]
  D --> F{"必要な数の認証方法を登録済みか"}
  E --> F
  F -->|"いいえ"| X
  F -->|"はい"| G{"パスワードはオンプレで管理されているか<br>（フェデレーション・PTA・PHS）"}
  G -->|"いいえ（クラウドのみ）"| H["本人確認してリセット"]
  G -->|"はい"| I{"パスワードライトバックが有効か"}
  I -->|"いいえ"| X
  I -->|"はい"| H
```

## 手順や設定のイメージ

管理センターでの基本設定は次のとおりです（必要ロールは認証ポリシー管理者以上）。

1. **Entra ID ＞ パスワードのリセット ＞ プロパティ**で「選択」を選び、テストグループ（例：`SSPR-Test-Group`）を指定して保存。
2. **認証方法**で「リセットに必要な方法の数」を 2 にする。使わせる方法そのものの有効／無効は、2025/9/30 以降は**認証方法ポリシー**（Entra ID ＞ 認証方法 ＞ ポリシー）側で管理します。
3. **登録**で「サインイン時に登録を求める」を「はい」、再確認日数を 180 などに設定。
4. **通知**で 2 つの通知をオン。**カスタマイズ**でヘルプデスクの URL／メールを設定。
5. **管理者ロールのない**テストユーザーで `https://aka.ms/ssprsetup` から登録し、シークレットウィンドウで `https://aka.ms/sspr` からリセットを試す。

管理者の SSPR を止めたい場合は Microsoft Graph PowerShell で次のように設定します（反映に最大 60 分）。

```powershell
Connect-MgGraph -Scopes Policy.ReadWrite.Authorization
Update-MgPolicyAuthorizationPolicy -AllowedToUseSspr:$false
```

### ハイブリッド環境：パスワードライトバック

オンプレ AD と同期しているユーザーの場合、パスワードの正本は AD 側です。クラウドでリセットしても AD に反映されなければ意味がないので、**パスワードライトバック**を有効にします（Entra Connect Sync または Cloud Sync の機能）。

インフラ担当として一番うれしいのは、**受信方向のファイアウォール穴あけが不要**な点です。オンプレのエージェントが Azure Service Bus のリレーへ 443 番で外向きにつなぎ、そこに届いた要求を拾いに行きます。

```mermaid
sequenceDiagram
  participant U as ユーザーのブラウザ
  participant E as Entra ID（SSPR サービス）
  participant R as テナント専用の Service Bus リレー
  participant A as オンプレのエージェント（Connect Sync / Cloud Sync）
  participant AD as Active Directory
  Note over A,R: エージェントからリレーへの通信は外向き HTTPS 443 のみ
  U->>E: 本人確認を通過し新しいパスワードを送信
  E->>E: 公開鍵で新パスワードを暗号化
  E->>R: 暗号化した要求を HTTPS で送る
  R->>A: エージェントが要求を受け取る
  A->>A: 秘密鍵で復号
  A->>AD: SetPassword でパスワードを設定（AD のパスワードポリシーが適用される）
  A->>R: 結果を返す
  R->>E: 結果を受け渡す
  E->>U: 成功または失敗を表示
```

AD の SetPassword API を使うので、**AD 側の複雑さ・履歴・パスワードフィルターなどのポリシーがそのまま効きます**。オンプレのサービスが止まっていると要求はリレー上で数分後に破棄されます。

### 新しい選択肢：アカウント回復

SSPR は「認証方法のどれかは手元にある」ことが前提です。スマホも FIDO2 キーも失くした場合は使えません。そのための仕組みが**アカウント回復（Account recovery）**です。外部の本人確認プロバイダー（Microsoft Security Store から選ぶ）が政府発行の身分証を確認し、Microsoft の Verified ID と Face Check（顔照合）で検証して本人性を確かめ直し、既定では一時アクセスパス（TAP）を発行して新しいパスキーを登録させます。テナント単位の既定は無効で、Entra ID P1 と Face Check のライセンスが必要です。B2B・ゲスト・フェデレーションユーザーは対象外です。関連するいくつかの設定（TAP なしでの登録、古い認証情報の自動削除など）はプレビューと明記されています。2025 年 11 月の What's New ではパブリックプレビューとして掲載されています。一般提供になったかどうかは確認できなかったため、導入前に公式ドキュメントで要確認です。

なお、パスキーなどでサインインしたユーザーが**現在のパスワードを入力せずにパスワードを変更できる**設定（Allow password change after secure sign-in）も追加されています。これは SSPR とは別機能です。

## つまずきやすいところ・注意点

- **管理者アカウントでテストしない**：管理者には 2 ゲートポリシーが強制されるため、ユーザー向け設定の動作確認になりません。必ず管理者ロールのないユーザーで試します。
- **管理者 SSPR の既定値は記述が揺れている**：ポリシーの解説記事とチュートリアルは「既定で有効」と書いていますが、「How it works」記事の冒頭には「既定では有効ではない」という一文があります。自テナントの `AllowedToUseSspr` を実際に確認するのが確実です（要確認）。
- **方法の数を 1→2 に上げると、登録が 1 つの人はリセット不能になる**：設定変更の前に登録状況を確認します。
- **Authenticator だけでは要件を満たせない**：管理者が SSPR で使える方法を構成するとき、必要数 1 なら Authenticator を唯一の方法にはできず、ほかに 1 つ以上必要です。必要数 2 なら Authenticator 以外に 2 つ以上選ぶ必要があります。
- **保護されたグループ（Domain Admins など）はライトバックでリセットできない**：オンプレのサービスアカウントが保護されたグループのメンバーのパスワードを変更できないためです。
- **クラウドのみのユーザーは、リセット時に直前のパスワードを再利用できてしまう**：変更時は直前のパスワードを拒否しますが、リセット時はクラウドが古いパスワードを持っていないため防げません。
- **SSPR 画面にはオンプレのパスワードポリシーは表示されない**：ライトバック利用時は強度インジケーターも出ません。AD 側で拒否されて初めてエラーになります。

## 今日のまとめ

### ミニ辞書

| 用語 | 意味 |
|---|---|
| SSPR | セルフサービスパスワードリセット。事前登録した認証方法で本人確認し、自分でパスワードをリセット・ロック解除する機能 |
| 2 ゲートポリシー | 管理者ロール保持者に固定で適用される SSPR ルール。認証方法 2 つが必要で、秘密の質問は不可（試用 30 日以内など一部例外あり） |
| パスワードライトバック | クラウドで変更・リセットしたパスワードをオンプレ AD に書き戻す機能。Service Bus リレー経由の外向き 443 通信 |
| 認証方法ポリシー | 使える認証方法を一元管理する設定。従来の MFA／SSPR 画面での個別管理は 2025/9/30 で終了 |
| アカウント回復 | すべての認証方法を失ったユーザーの本人性を身分証と顔照合で確かめ直し、新しい認証方法を登録させる仕組み |

### 理解度チェック

1. 「必要な方法の数＝2」で、ユーザーが Authenticator のプッシュ通知とソフトウェア OATH トークンだけを登録しています。この人はリセットできますか？ 理由も考えてみてください。
2. オンプレ AD から同期しているユーザーが SSPR でリセットしようとしたら「管理者に連絡してください」と出ました。まず疑うべき設定は何でしょう？
3. パスワードライトバックのために、オンプレのファイアウォールで受信ポートを開ける必要はありますか？

（答えの目安：1＝できない。Authenticator と OATH トークンは合わせて 1 つと数えるため。2＝パスワードライトバックが無効、または未構成。3＝不要。エージェントからの外向き HTTPS 443 のみ）

## 参考リンク

- [How it works: Microsoft Entra self-service password reset](https://learn.microsoft.com/en-us/entra/identity/authentication/concept-sspr-howitworks)
- [Tutorial: Enable users to unlock their account or reset passwords using Microsoft Entra SSPR](https://learn.microsoft.com/en-us/entra/identity/authentication/tutorial-enable-sspr)
- [Password policies and account restrictions in Microsoft Entra ID（管理者の 2 ゲートポリシー）](https://learn.microsoft.com/en-us/entra/identity/authentication/concept-sspr-policy)
- [Licensing requirements for Microsoft Entra self-service password reset](https://learn.microsoft.com/en-us/entra/identity/authentication/concept-sspr-licensing)
- [How does self-service password reset writeback work in Microsoft Entra ID?](https://learn.microsoft.com/en-us/entra/identity/authentication/concept-sspr-writeback)
- [Account recovery overview in Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/identity/authentication/concept-account-recovery-overview)
- [What's new archive（2025 年 11 月：アカウント回復のパブリックプレビュー）](https://learn.microsoft.com/en-us/entra/fundamentals/whats-new-archive#november-2025)
- [Frequently asked questions about account recovery in Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/identity/authentication/self-service-account-recovery)
