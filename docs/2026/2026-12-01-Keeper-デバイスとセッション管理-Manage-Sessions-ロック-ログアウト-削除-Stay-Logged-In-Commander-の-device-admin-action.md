---
title: "【勉強】Keeper — デバイスとセッション管理（Manage Sessions・ロック／ログアウト／削除・Stay Logged In・Commander の device-admin-action）（2026-12-01）"
date: 2026-12-01
product: Keeper
notion_url: https://app.notion.com/p/4283617f2dbe81bc8552f709c596a2c3
---

# 【勉強】Keeper — デバイスとセッション管理（Manage Sessions・ロック／ログアウト／削除・Stay Logged In・Commander の device-admin-action）（2026-12-01）

> 前提：11/23 の Entra ID 編、11/24 の Okta 編、11/25 の Ping Identity 編、11/26 の Auth0 編、11/30 の IGA 編に続く、14 周目のテーマ「デバイス ID とデバイスベースのアクセス制御」の Keeper 版です。新しい端末を通すための「デバイス承認」は 8/7 の SSO 編と 9/4 の認証ポリシー編で扱いました。今日はその先、**すでにログインに使われている端末をどう見て、どう止めるか**を学びます。

## 今日のテーマ

Keeper で「この端末からのアクセスを止めたい」ときに使う道具を整理します。ユーザー自身が使う **Manage Sessions（セッション管理）画面**、端末ごとの操作である **ロック・ログアウト・削除** の違い、ログイン状態を保つ **Stay Logged In** とそれを縛るポリシー、管理者が使う **Commander の device-admin-action** の 4 つです。

## 概要

Entra ID や Okta では、IdP が端末を「デバイスオブジェクト」として持ち、管理者が管理画面から一覧・無効化できました。Keeper はパスワード管理製品で、ゼロ知識（Keeper 社もボールトの中身を復号できない設計）を守っています。端末はボールトを復号するための鍵を受け取った「クライアント」として扱われます。

このため、端末に対する操作は次の 2 系統に分かれます。

- **ユーザー自身が自分の端末を操作する**：Web Vault の Manage Sessions 画面、または Commander（Keeper の CLI）の `device-list` / `device-action`。
- **管理者が他のユーザーの端末を操作する**：Commander の `device-admin-list` / `device-admin-action`。

今回調べた範囲では、Admin Console（管理コンソール）のユーザー詳細画面に「端末の一覧」や「端末単位のログアウト」の操作は見当たりませんでした。Admin Console で使えるのはアカウント全体を止める **Lock Account** です。端末単位で止めるなら、ユーザー本人の操作か Commander を使う、と覚えておくと整理しやすいです（Admin Console の画面は更新が速いので、実機で要確認）。

誰がどこから何を操作できるかを図にすると次のとおりです。

```mermaid
graph TD
  U["ユーザー本人"] --> MS["Web Vault<br>Account > Manage Sessions"]
  U --> CU["Commander<br>device-list / device-action"]
  A["管理者"] --> CA["Commander<br>device-admin-list / device-admin-action"]
  A --> AC["Admin Console<br>Lock Account（アカウント全体）"]
  MS --> D["自分の端末・セッション"]
  CU --> D
  CA --> E["権限を持つ範囲のユーザーの端末"]
  AC --> F["ユーザーのアカウント全体"]
```

## 押さえる要点

### ① Manage Sessions 画面（ユーザー向け）
- 場所は **Web Vault で右上のアカウントのメールアドレス → Account → Manage Sessions** です。
- Web Vault、デスクトップアプリ、モバイル、ブラウザ拡張の **全プラットフォームのセッション** が一覧になります。
- 各セッションのタイルには、セッション名、クライアントの種類、バージョン、最終利用日、ログイン状態が表示されます。ロック中は鍵アイコン、リンク中は鎖アイコンが付きます。
- タイルのメニューから **Lock／Log Out／Remove** を選べます。**いま操作している自分のセッションは削除できません。**

### ② ロック・ログアウト・削除の違い（いちばん大事）
公式ドキュメントも「Remove は Log Out と同じではない」と注意書きしています。

- **Log Out（ログアウト）**：セッションを終わらせます。端末上のデータは残り、ユーザーが再認証すればまた使えます。
- **Lock（ロック）**：その端末からのログインやボールトへのアクセスを、**アカウント所有者がロック解除するまで** できなくします。ロックした時点でその端末はログアウトされます。
- **Remove（削除）**：端末にキャッシュされたアカウントのデータを消します。この端末を再び使うには、**デバイス承認からやり直し** になります。

セッションの状態の移り変わりを図にすると次のとおりです（Manage Sessions の説明をもとにした整理です）。

```mermaid
stateDiagram-v2
  [*] --> ログイン中: デバイス承認を経て初回ログイン
  ログイン中 --> ログアウト済み: Log Out
  ログアウト済み --> ログイン中: 再認証
  ログイン中 --> ロック中: Lock（同時にログアウト）
  ロック中 --> ログアウト済み: 所有者がロック解除（推定）
  ログイン中 --> 削除済み: Remove（操作中の自分のセッション以外）
  ログアウト済み --> 削除済み: Remove
  削除済み --> [*]: キャッシュを消去
```

図の注記：ロック解除後にどの状態に戻るかは公式ドキュメントに明記がないため、「再びログインできるようになる」という意味で「ログアウト済み」に戻すのは筆者の推定です。

インフラの言葉で言えば、Log Out は「セッションを切る」、Lock は「その端末からのログインを禁止する」、Remove は「端末に残った鍵とキャッシュを消して、信頼関係ごと解く」です。紛失した端末には Lock か Remove が向きます。

### ③ Commander の端末操作コマンド
Commander には端末管理用のコマンドがあります。

- **ユーザー向け**：`device-list` で自分の有効な端末を一覧し、`device-action <ACTION> <端末 ID または端末名>` で操作します。アクションは logout、remove、link、unlink、account-lock、account-unlock、lock、unlock です（unlink は概要に名前があるだけで、詳しい説明はありません）。`device-rename` で端末名も変えられます。
- **lock と account-lock の違い**：`lock` はその端末を **その端末を使う全ユーザー** に対してロックし、全員をログアウトさせます。`account-lock` は **実行したユーザー本人だけ** をその端末でロックします。
- **管理者向け**：`device-admin-list <ユーザー ID>` で指定したユーザーの端末を一覧し、`device-admin-action <ACTION> <ユーザー ID> <端末 ID または端末名>` で操作します。ユーザー ID は `ei --users`（enterprise-info）で調べます。管理者向けのアクションは logout、remove、lock、unlock、account-lock、account-unlock で、link／unlink はありません。
- 管理者コマンドには管理者権限が必要で、操作できるのは **自分が権限を持つ範囲のユーザーの端末** です。必要な具体的な管理者権限の名前はドキュメントに書かれていません（要確認）。

### ④ Stay Logged In とリンク
- 既定では、ブラウザを閉じたり PC を再起動したりすると Keeper からログアウトされます。**Stay Logged In** を有効にすると、ログイン状態が保たれます。マスターパスワードは端末に保存されません。
- Web Vault とデスクトップアプリでは、Stay Logged In を有効にしたうえで **Impossible Travel** の距離（最大 1,000 km）を設定できます。前回利用した場所から設定値より遠い場所で使うと、再ログインを求められます。
- **リンク** は複数のセッション（Web Vault、デスクトップアプリ、ブラウザ拡張）を結び付ける機能です。片方にログインするともう片方のセッションも有効になり、片方でログアウトすると両方ログアウトされます。Commander のドキュメントでは、リンクには Stay Logged In（永続ログイン）の有効化が必要とされています。
- Commander では `this-device persistent-login ON` で Stay Logged In を、`this-device timeout 10` で無操作時の自動ログアウトまでの時間を設定します。

### ⑤ 管理者が縛れるポリシー（ロールのエンフォースメントポリシー）
9/4 の回で見たエンフォースメントポリシーのうち、端末に関わるものを抜き出します。

- **Platform Restriction**：Web Vault、ブラウザ拡張、モバイルアプリ、デスクトップアプリ、Commander SDK、KeeperChat のうち、使えるプラットフォームを制限します。
- **Restrict Offline Access**（Account Settings）：インターネットにつながっていない状態でボールトを開けないようにします。端末を持ち出されたときの露出を減らせます。
- **Default User Setting for Stay Logged In**（Account Settings）：ロールに属する新規ユーザーの Stay Logged In の既定値を決めます。**新規ユーザーにだけ効き、既存ユーザーにはさかのぼって適用されません。**
- **無操作時のログアウトタイマー**（Account Settings）：Web、モバイル、デスクトップごとに分単位で設定します。設定値は上限も兼ねており、ユーザーがこれより長いタイマーを設定していると、設定値まで短縮されます。Admin Console 17.8.3 では、Web Vault／ブラウザ拡張用と Admin Console 用のログアウトポリシーが別々の設定に分かれました。
- **Allow IP List**：指定した IP 範囲（グローバル IP）からのみボールトにアクセスさせます。

## 手順や設定のイメージ

**例：社員がノート PC を紛失した（退職ではなく、アカウントは生かしたい）**

1. 本人に連絡がつけば、別の端末の Web Vault で Account → Manage Sessions を開き、紛失した PC のセッションを **Remove**（または少なくとも **Lock**）してもらいます。
2. 本人が操作できない場合は、管理者が Commander で操作します。

```bash
# ユーザー ID を調べる（以下の ID は例）
My Vault> ei --users

# 対象ユーザーの端末一覧を確認する
My Vault> device-admin-list 1234567890

# 紛失した端末を削除する（端末名または端末 ID を指定）
My Vault> device-admin-action remove 1234567890 "<端末名または端末 ID>"
```

3. 必要に応じて、そのユーザーのマスターパスワード変更や、ボールト内の重要なパスワードのローテーションを検討します。
4. **退職のようにアカウントごと止めたいとき** は、端末単位ではなく Admin Console の **Lock Account** を使います（退職時の端末・トークンの扱いは 11/30 の IGA 編もあわせて読むと整理しやすいです）。

## つまずきやすいところ・注意点

- **Log Out だけでは紛失対策として弱い。** ログアウトしても端末上のデータは残り、再認証すればまた使えます。紛失・盗難には Lock か Remove を選びます。
- **Remove した端末は、デバイス承認からやり直し。** 再接続のときにデバイス承認が必要になります。SSO ユーザーの場合、承認方法（ユーザー自身の別端末からの Keeper Push、管理者承認、Keeper Automator など）は環境の設定によります。Automator を使っていなければ、人手の承認が発生する点を想定しておきます。
- **Admin Console だけでは端末単位の操作が完結しない（今回の調査範囲では）。** 管理者が他人の端末を止める手段は Commander が中心です。いざというときに慌てないよう、Commander のログインと `device-admin-list` の実行を平時に試しておくと安心です。
- **lock と account-lock を取り違えない。** 共有端末で `lock` を使うと、その端末を使う他のユーザーもまとめて締め出されます。
- **Default User Setting for Stay Logged In は既存ユーザーに効かない。** ポリシーを変えたのに既存ユーザーの設定が変わらない、という勘違いが起きやすい点です。

## 今日のまとめ

### ミニ辞書
| 用語 | 意味 |
|---|---|
| Manage Sessions | Web Vault でユーザーが自分の全セッションを確認・操作する画面 |
| Log Out | セッションを終了する。端末のデータは残る |
| Lock | 所有者が解除するまで、その端末からのログインを禁止する |
| Remove | 端末のキャッシュを消す。再利用にはデバイス承認が必要 |
| Stay Logged In | ブラウザを閉じてもログイン状態を保つ設定（永続ログイン） |
| リンク | 複数セッションのログイン・ログアウトを連動させる機能 |
| device-admin-action | 管理者が Commander から他ユーザーの端末を操作するコマンド |
| Restrict Offline Access | オフラインでのボールト利用を禁止するポリシー |

### 理解度チェック
1. ノート PC を紛失したユーザーのセッションを「Log Out」しただけでは不十分なのはなぜか。
2. Commander の `lock` と `account-lock` は、共有端末で実行したときに何が違うか。
3. 退職者への対応で、端末単位の操作ではなく Admin Console の Lock Account を使うのが適切なのはなぜか。

## 参考リンク
- [Session Management | Keeper Documentation](https://docs.keeper.io/user-guides/readme-1)
- [Device Management Commands | Keeper Commander](https://docs.keeper.io/en/keeperpam/commander-cli/command-reference/device-management-commands)
- [Miscellaneous Commands（this-device）| Keeper Commander](https://docs.keeper.io/keeperpam/commander-cli/command-reference/misc-commands)
- [Stay Logged In | Keeper Documentation](https://docs.keeper.io/user-guides/tips-and-tricks/stay-logged-in)
- [Role Enforcement Policies | Keeper Enterprise Guide](https://docs.keeper.io/enterprise-guide/roles/enforcement-policies)
- [User Management and Lifecycle | Keeper Enterprise Guide](https://docs.keeper.io/enterprise-guide/user-management-and-lifecycle)
- [Admin Console 17.8.3 リリースノート](https://docs.keeper.io/release-notes/enterprise/admin-console/admin-console-17.8.3)
