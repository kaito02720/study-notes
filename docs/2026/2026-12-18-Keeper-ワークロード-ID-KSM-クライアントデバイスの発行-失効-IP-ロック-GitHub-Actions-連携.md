---
title: "【勉強】Keeper — ワークロード ID（KSM クライアントデバイスの発行・失効・IP ロック・GitHub Actions 連携）（2026-12-18）"
date: 2026-12-18
product: Keeper
notion_url: https://app.notion.com/p/4393617f2dbe8145973fc34562b74f7c
---

# 【勉強】Keeper — ワークロード ID（KSM クライアントデバイスの発行・失効・IP ロック・GitHub Actions 連携）（2026-12-18）

## 今日のテーマ

Keeper における「ワークロード ID」、つまり**人ではなくプログラム（CI ジョブやサーバー）が Keeper からシークレットを取り出すときの身元と、その運用**を学びます。12/11 の Entra ID 編、12/14 の Okta 編、12/15 の Ping 編、12/16 の Auth0 編、12/17 の IGA 編と同じテーマの Keeper 版です。

10/6 の「Secrets Manager（KSM）の基本」で、Application・クライアントデバイス・ワンタイムアクセストークンという部品は学びました。今日はその続きとして、**クライアントデバイス（＝ワークロードの身元）を Commander で発行・期限付け・失効させる方法**と、**GitHub Actions から使うときの受け渡し方**に絞ります。

## 概要

Keeper Secrets Manager では、ワークロードの「身元」は **クライアントデバイス** です。1 つのクライアントデバイスに 1 つの **コンフィグ**（鍵などを含む JSON）が対応し、ワークロードはこのコンフィグを持つことで Keeper に対して自分を証明します。Entra ID のサービスプリンシパルや Auth0 の M2M アプリが「IdP に登録されたアプリの ID」だったのに対し、Keeper では「Application の下にぶら下がるデバイスごとの鍵」が身元になる、と捉えると整理しやすいです。

インフラの感覚で言えば、Application は「アクセスできる共有フォルダを決めたロール」、クライアントデバイスは「そのロールに紐づく端末ごとの鍵ペア」です。鍵ペアを端末ごとに分けておけば、1 台分だけを無効化できます。

## 押さえる要点

- **コンフィグの形式**：生のコンフィグは JSON ですが、公式は「多くの連携は base64 文字列を使う」としています。Vault の画面でも Base64 か JSON を選んで生成できます。
- **CLI での初期化**：`ksm init default <トークン>` はコンフィグを **base64 エンコードした JSON** で出力します。`--plain` を付けると素の JSON になります。`ksm init k8s <トークン>` は Kubernetes の Secret（既定名 `ksm-config`）の YAML を出力します。
- **Commander でのクライアント追加**：`secrets-manager client add` には次のオプションがあります。
  - `--first-access-expires-in-min`：ワンタイムトークンの初回利用期限（分）。既定 60、最大 1440。
  - `--access-expire-in-min`：クライアントのアクセス期限（分）。既定は無期限。
  - `--unlock-ip`：最初にアクセスした端末の IP アドレスにロックしない。
  - `--count`：発行するトークンの数（既定 1）。
  - `--config-init`：トークンの代わりに、初期化済みコンフィグを `json`／`b64`／`k8s` 形式で出力する。
- **失効**：`secrets-manager client remove --app <アプリ> --client <クライアントID>` でアプリからクライアントを外します。`secrets-manager client revoke --client <クライアントID>` は全アプリを対象にクライアント ID を探して失効させます。
- **棚卸し**：`secrets-manager app get <アプリ名|UID>` で、そのアプリの情報とアクセスできるユーザーを確認できます（クライアントデバイスの一覧がどこまで出るかは、公式の説明に明記がないため実機で **要確認**）。

下の図は、1 つのクライアントデバイス（ワークロードの身元）の一生を表したものです。

```mermaid
graph LR
    A["client add<br>（トークン発行）"] -->|"初回利用期限内に<br>ワンタイムトークンで初期化"| B["コンフィグ生成<br>（JSON／base64）"]
    B -->|"Secret ストアに保管"| C["ワークロードが利用<br>（CI／サーバー）"]
    C -->|"担当変更・漏えい疑い"| D["client remove／revoke<br>（失効）"]
    A -->|"期限切れで未使用"| E["トークン失効"]
    C -->|"--access-expire-in-min<br>を設定していた場合"| F["アクセス期限切れ"]
```

## 手順や設定のイメージ

**1. Commander でコンフィグを直接発行する**

```bash
# 初期化済みの base64 コンフィグを出力。CI ランナーの IP は変わるのでロックしない
secrets-manager client add --app "ci-app" --name "github-actions" \
  --config-init b64 --unlock-ip
```

公式の Secrets Manager Configuration ページは、Commander でコンフィグを作るときは通常 `--unlock-ip` を付けるよう勧めています。付けないと、クライアントデバイスが **Commander を実行した端末の IP アドレス** にロックされてしまうためです。

**2. GitHub のリポジトリシークレットに保存する**

出力された base64 文字列を、GitHub のリポジトリシークレット（例：`KSM_CONFIG`。名前は任意）に登録します。

**3. ワークフローで ksm-action を使う**

```yaml
- name: Retrieve secrets from Keeper
  id: ksecrets
  uses: Keeper-Security/ksm-action@v1
  with:
    keeper-secret-config: ${{ secrets.KSM_CONFIG }}
    secrets: |-
      <レコードUID>/field/password > env:DB_PASSWORD
      <レコードUID>/field/login > LOGIN
```

`secrets:` には Keeper Notation（表記法）で 1 行 1 操作を書きます。`>` の右側に何も付けなければステップの出力（`steps.ksecrets.outputs.LOGIN`）、`env:` なら環境変数、`file:` ならファイルに書き出されます。`<` を使うと逆に Keeper のレコードへ値を書き込めます（取得はレコードのタイトルでも指定できますが、書き込みはレコード UID 指定が必要）。

次の図は、ワークフロー実行時のやり取りです。ブラウザのリダイレクトは介さず、ランナーと Keeper クラウドの間の API 通信だけで完結します。

```mermaid
sequenceDiagram
    participant GH as GitHub（リポジトリシークレット）
    participant Runner as Actions ランナー（ksm-action）
    participant Keeper as Keeper クラウド
    GH->>Runner: KSM_CONFIG を入力として渡す
    Runner->>Keeper: コンフィグの秘密鍵で署名したリクエストでレコードを要求
    Keeper-->>Runner: 暗号化されたレコードを返す
    Runner->>Runner: 手元で復号し env や output に設定
    Note over Runner,Keeper: 復号はランナー側で行われ、Keeper 側に復号鍵はない（ゼロ知識）
```

## つまずきやすいところ・注意点

- **IP ロックで初回に失敗する**：既定では最初にアクセスした IP アドレスにロックされます。CI ランナーや NAT 環境では IP が変わるため、`--unlock-ip` の要否を最初に判断します。
- **トークンの初回利用期限は短い**：既定 60 分（最大 1440 分）です。発行してから時間を置くと使えなくなります。
- **トークンはシェル履歴に残る**：`ksm init` はトークンをコマンド引数で受け取り、環境変数で渡す方法はありません。公式は、シェル履歴やプロセス一覧に残りうると注意しています。
- **バインド前に保存しない**：「Persist after binding, not before」（10/6 の記事の復習）。未バインドのコンフィグを複製すると、複数のクライアントが同じトークンを奪い合います。
- **1 ワークロード 1 クライアント**：コンフィグを使い回すと、失効時に関係ないワークロードまで止まります。用途ごとに `--name` を付けて分けておくと、棚卸しや失効の対象を特定しやすくなります。
- **`remove` と `revoke` の使い分け**：`remove` はアプリを指定して外し、`revoke` は全アプリからクライアント ID を探します。両者の内部的な違い（記録の残り方など）は公式に詳しい説明がなく **要確認** です。
- **アクセス期限は既定で無期限**：放置されたクライアントが残りやすいので、期限を付けるか、定期的に棚卸しします（12/17 の IGA 編の「オーナー管理」と同じ発想です）。

## 今日のまとめ

**ミニ辞書**

- **ワークロード ID**：プログラムやジョブが持つ身元。Keeper ではクライアントデバイスがこれにあたる。
- **クライアントデバイス**：Application に紐づく、ワークロードごとの登録。1 デバイス＝1 コンフィグ。
- **base64 コンフィグ**：JSON コンフィグを base64 エンコードした文字列。CI のシークレットに入れやすい。
- **`--unlock-ip`**：最初にアクセスした端末の IP へのロックを無効にする Commander のオプション。
- **ksm-action**：GitHub Actions から KSM のシークレットを取得・保存する公式アクション。

**理解度チェック**

1. Commander で `--config-init b64` を使うのに `--unlock-ip` を付け忘れると、GitHub Actions からの最初のアクセスはなぜ失敗しうるのでしょうか。
2. 2 つの CI パイプラインで 1 つのコンフィグを共有していた場合、片方のリポジトリから漏えいしたときに何が困るでしょうか。
3. `--access-expire-in-min` を設定しない運用では、使われなくなったクライアントが残りやすくなります。`remove` と `revoke` は、それぞれどんな場面で使い分けるとよいでしょうか。

## 参考リンク

- [GitHub Actions（Keeper Secrets Manager）](https://docs.keeper.io/keeperpam/secrets-manager/integrations/github-actions)
- [Init Command（KSM CLI）](https://docs.keeper.io/keeperpam/secrets-manager/secrets-manager-command-line-interface/init-command)
- [Secrets Manager Commands（Commander CLI）](https://docs.keeper.io/keeperpam/commander-cli/command-reference/secrets-manager-commands)
- [Secrets Manager Configuration](https://docs.keeper.io/keeperpam/secrets-manager/about/secrets-manager-configuration)
- [Security & Encryption Model](https://docs.keeper.io/keeperpam/secrets-manager/about/security-encryption-model)
