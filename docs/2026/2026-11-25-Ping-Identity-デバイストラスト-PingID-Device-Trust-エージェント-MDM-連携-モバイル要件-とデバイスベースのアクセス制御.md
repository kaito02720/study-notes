---
title: "【勉強】Ping Identity — デバイストラスト（PingID Device Trust エージェント・MDM 連携・モバイル要件）とデバイスベースのアクセス制御（2026-11-25）"
date: 2026-11-25
product: Ping Identity
notion_url: https://app.notion.com/p/4223617f2dbe81dc8469f8499e69f602
---

# 【勉強】Ping Identity — デバイストラスト（PingID Device Trust エージェント・MDM 連携・モバイル要件）とデバイスベースのアクセス制御（2026-11-25）

> 前提：11/23 の Entra ID 編「デバイス ID とデバイスベースの条件付きアクセス」、11/24 の Okta 編「デバイス（登録・管理対象・デバイスアシュアランス）」に続く、14 周目のテーマ「デバイス ID とデバイスベースのアクセス制御」の Ping Identity 編です。11/8 の PingOne Protect 編で一覧だけ紹介した「PingID Device Trust 予測子」を、今日は主役として掘り下げます。

## 今日のテーマ
PingOne（ワークフォース）で「社員がどの端末からサインインしているか」を確かめ、端末の状態に応じてアクセスを制御する仕組みを学びます。PC 側は **PingID Device Trust エージェント** と **PingID Device Trust 予測子**、スマートフォン側は **PingID モバイルアプリのモバイル要件（MDM 必須・root 化禁止など）** が主役です。

## 概要
Entra ID は「デバイス ID（登録・参加）」をディレクトリのオブジェクトとして持ち、条件付きアクセスで評価しました。Okta は Okta Verify を通じて端末をデバイスオブジェクトとして登録し、デバイスアシュアランスで評価しました。

PingOne の考え方は少し違います。PC の信頼性は、11/8 に学んだ **PingOne Protect のリスク評価** の 1 つの材料（予測子）として扱います。PC に **PingID Device Trust エージェント** を入れておくと、サインインの途中でエージェントが端末の情報を提供します。リスクポリシーの **PingID Device Trust 予測子** が「インストール時に作られた信頼」を検証し、その結果をリスク評価のレスポンスに含めます。フロー（PingFederate または PingOne DaVinci）は、その結果を見て「許可・MFA 要求・拒否」を分岐させます。

インフラ的に言えば、「監視エージェントを入れた社内 PC かどうか」をサインインのたびに問い合わせ、エージェントの応答がない端末や検証に失敗した端末を高リスク扱いにするイメージです。

一方、スマートフォンは **PingID モバイルアプリ** の設定で縛ります。MDM（モバイルデバイス管理）が配った **トークン** を持つアプリだけがペアリング・認証を続けられるようにしたり、root 化・脱獄された端末を拒否したりできます。

## 押さえる要点

- **PingID Device Trust エージェント（PC 側）**
  - ワークフォース用途の軽量なアプリケーションで、社員がサインインする PC に入れます。
  - フローに追加できる情報は、OS の種類・バージョン・パッチレベル・更新状況、端末の識別情報（サードパーティのデバイス衛生管理製品を使っている場合は外部デバイス ID を含む）、端末上のユーザーの認可・認証情報です。
  - 対応 OS は **Windows 10（64 ビット）または Windows 11（いずれも TPM 2.0 対応が必要）** と **macOS 14 以降** です。インストールには管理者権限が必要です。
  - エージェントは既定で **ポート 9400** で待ち受けます（変更可）。
  - **Safari ブラウザーでは使えません**（公式の注意書き）。
- **PingID Device Trust 予測子（PingOne Protect）**
  - エージェントのインストール時に作られた信頼を検証し、端末が信頼できるかを判定します。
  - レスポンスのステータスは、検証成功 `TRUST_VERIFIED`（レベル LOW）、署名不正などで失敗 `TRUST_VERIFICATION_FAILED`（HIGH）、エージェントが動いていない・JWT を取得できない `NOT_AVAILABLE`（HIGH）の 3 例が、公式のレスポンス例として載っています。
  - 情報が足りずリスクを計算できない場合に使う **フォールバック値** を設定できます。
  - 予測子のレベルが HIGH のときは、レスポンスに `details.device.agent` オブジェクト（エージェントが提供した詳細）が含まれません。
  - **PingID ライセンスが必要** です。さらに PingOne Protect ライセンス側の予測子でもあります（11/8 の記事で整理済み）。
- **前提条件**
  - PingOne の **Workforce 環境** であること。
  - **PingOne Signals (Protect) SDK** を使い、オプトインフラグ `agentIdentification` を `true` にすること。（補足：SDK は端末側でシグナルを集めるライブラリです。11/8 の記事を参照）
  - エージェント用に **Worker アプリ**（9/18 の Terraform 編で登場した、API を呼ぶための機械用アプリ）を作ります。公式は、権限を「Accessing Device」だけに絞ったカスタムロールを割り当てることを推奨しています。
  - フロー側は **PingFederate 11.3 以降**（PingOne Protect Integration Kit 1.0.5 以降）または **PingOne DaVinci** が必要です。
- **カスタムスクリプト**
  - インストール時にローカルのスクリプト（Windows はバッチファイル、Mac はシェルスクリプト）を指定すると、その出力文字列が `device.agent.customScript.output` としてリスク評価のレスポンスに入ります。例えば、別製品のエージェントが持つ端末 ID を渡せます。
  - 実行タイミング（ScriptMode）は `startup`／`jit`（既定。評価のたびに実行）／`periodic`（既定 60 分間隔）／`daily`（既定 10:00）から選びます。
- **PingID モバイルアプリのモバイル要件（スマートフォン側）**
  - **Applications > Applications > PingID Mobile** の Configuration タブ、Mobile requirements セクションで設定します（Workforce 限定）。
  - 選べる主な要件は、MDM 必須（Require Mobile Device Management）、最小 OS バージョン、最小 PingID アプリバージョン、端末ロック必須、root 化・脱獄の禁止、生体認証センサー必須、許可・不許可の端末ブランドと機種です。
  - 公式にサポートされる MDM は **MobileIron**、**Workspace ONE UEM**（旧 AirWatch）、**Microsoft Intune** です。1 台の端末を 2 つの MDM で管理することはできません。

PC 側の仕組みを図にします。どの部品がどの役割を持つかの構造図です。エージェントと SDK の間の細かい通信手順は公式に図示されていないため、ここでは役割の関係だけを描いています。

```mermaid
graph TD
  subgraph PC["社員の PC（Windows / macOS）"]
    AG["PingID Device Trust エージェント<br>（既定ポート 9400）"]
    BR["ブラウザー上のサインイン画面<br>PingOne Signals (Protect) SDK<br>agentIdentification = true"]
    AG -->|"端末情報・信頼の情報"| BR
  end
  BR -->|"SDK が集めたシグナル"| FL["フロー<br>PingFederate 11.3 以降 または DaVinci"]
  FL -->|"リスク評価を依頼"| PR["PingOne Protect<br>リスクポリシー<br>（PingID Device Trust 予測子を含む）"]
  PR -->|"trustedDevice のステータス<br>TRUST_VERIFIED など"| FL
  FL --> D{"分岐の一例<br>（設計はフロー側で決める）"}
  D -->|"LOW"| OK["サインイン続行"]
  D -->|"HIGH"| NG["MFA 要求 または 拒否"]
  W["Worker アプリ<br>（Accessing Device 権限のみのロール推奨）"] -.->|"インストール時に<br>Client ID / Secret を指定"| AG
```

## 手順や設定のイメージ

**PC 側（Device Trust）**
1. PingOne の Workforce 環境で Worker アプリを作り、「Accessing Device」権限だけのカスタムロールを割り当てる。
2. PingOne Protect のリスクポリシーに **PingID Device Trust** 予測子を追加する。
3. フローを用意する。PingFederate なら HTML Form Adapter の「Manage CAPTCHA and Risk Providers」で PingOne Protect プロバイダーを開き、Show Advanced Fields から **Collect PingID Device Trust attributes** を選ぶ。DaVinci なら skrisk コンポーネントで **Enable PingID Agent** を True にする（エージェントのタイムアウトは既定 1000 ミリ秒）。
4. 社員の PC にエージェントを入れる。GUI インストールは **テスト用** で、本番の配布は CLI で行うよう公式が指示しています。

Windows の CLI インストール例（公式の形式。値は自環境のものに置き換えます）:

```bat
PingIdDeviceTrust_<version>.exe /LOG=installation.log /VERYSILENT /SUPPRESSMSGBOXES ^
  /PingOneBaseDomain="pingone.com" /EnvironmentID="<環境 ID>" ^
  /ClientID="<Worker アプリの Client ID>" /ClientSecret="<Client Secret>" /NORESTART
```

macOS は `sudo ./InstallPingIdDeviceTrust "-PingOneBaseDomain=..." "-EnvironmentID=..." "-ClientID=..." "-ClientSecret=..."` の形式です。実運用では、この CLI を MDM やソフトウェア配布ツールから流すことになります。

**スマートフォン側（PingID MDM 連携）**
1. PingID Mobile アプリ設定で **Require Mobile Device Management** を選ぶ。UUID 形式のトークンが自動生成される。
2. **Effective Date**（適用開始日）を決める。この日以降、トークンを持たない端末のユーザーは認証できなくなるため、MDM が配り終える余裕を持たせる。
3. MDM 側で PingID を管理対象アプリとして追加し、トークンを構成する（iOS は APNs 証明書、Android は Android for Work の設定も必要）。

MDM 連携でトークンがどう流れるかを図にします。

```mermaid
graph LR
  A["管理者が PingOne で<br>Require Mobile Device Management を有効化"] --> B["トークン（UUID）が生成される"]
  B --> C["管理者が MDM に<br>トークンを構成"]
  C --> D["MDM が管理対象端末の<br>PingID アプリへトークンを配布"]
  D --> E{"ペアリング・認証時に<br>PingID サーバーが<br>有効なトークンと照合"}
  E -->|"一致"| F["フロー続行"]
  E -->|"不一致"| G["続行できない"]
```

## つまずきやすいところ・注意点
- **エージェントを入れただけでは効かない**：リスクポリシーへの予測子追加、Signals SDK の `agentIdentification` 有効化、フロー側（PingFederate／DaVinci）の設定がそろって初めて評価に反映されます。
- **Safari は非対応**：Mac 利用者が Safari でサインインすると、エージェントの情報を使えません。社内の推奨ブラウザーを決めておく必要があります。
- **エージェント停止時の扱い**：公式のレスポンス例では、エージェントが止まっている PC は `NOT_AVAILABLE`（HIGH）となり、検証失敗と同じ高リスク扱いです（情報不足時のレベルはフォールバック値の設定で変わり得ます）。エージェントの稼働監視が運用の要です。
- **DEBUG ログの放置に注意**：ログファイルのサイズを制限する仕組みはありません（公式では Windows のログの説明内の注意書き）。DEBUG レベルを長期間続けないよう公式が注意しています。
- **MDM トークンの適用開始日**：Effective Date を早くしすぎると、配布が終わっていない端末のユーザーが認証できなくなります。トークンは複数を同時に有効にできるので、ローテーション時は新旧を並行させます。
- **Entra／Okta との違い**：PingOne の Device Trust は「ディレクトリにデバイスを登録して準拠状態を持たせる」というより、「サインインのたびにリスク評価の材料として端末を確かめる」設計です。比べるときは、どこで判定しているか（条件付きアクセス／認証ポリシー／リスクポリシー＋フロー）に注目すると整理しやすくなります。

## 今日のまとめ

**ミニ辞書**
- **PingID Device Trust エージェント**：社員の PC に入れる軽量アプリ。OS やパッチ状況、端末 ID などをサインインのフローに提供する。
- **PingID Device Trust 予測子**：エージェントのインストール時に作られた信頼を検証する PingOne Protect の予測子。PingID ライセンスが必要。
- **TRUST_VERIFIED／TRUST_VERIFICATION_FAILED／NOT_AVAILABLE**：予測子の判定ステータス。公式のレスポンス例では成功が LOW、失敗と情報不足が HIGH（情報不足時はフォールバック値の設定にも依存）。
- **agentIdentification**：Signals SDK でエージェント連携を有効にするオプトインフラグ。
- **Require Mobile Device Management**：MDM が配ったトークンを持つ PingID アプリだけにペアリング・認証を許す設定。

**理解度チェック**
1. PingID Device Trust 予測子を使うために、PC へのエージェント導入以外にそろえるべきものを 3 つ挙げてください。
2. エージェントが停止している PC からサインインしたとき、予測子はどのステータスを返しますか。公式のレスポンス例ではレベルはどうなっていますか。
3. PingID の MDM 連携で、Effective Date を短く設定しすぎると何が起きますか。

## 参考リンク
- [Using the PingID Device Trust agent（PingOne）](https://docs.pingidentity.com/pingone/strong_authentication_mfa/p1_using_the_workforce_trust_agent.html)
- [Predictors（PingOne Protect）](https://docs.pingidentity.com/pingone/threat_protection_using_pingone_protect/p1_protect_risk_predictors.html)
- [PingID Mobile Device Management (MDM)](https://docs.pingidentity.com/pingone/strong_authentication_mfa/p1_pid_mobile_app_mobile_device_requirements.html)
- [(Workforce Only) Configuring the PingID mobile application settings](https://docs.pingidentity.com/pingone/strong_authentication_mfa/p1_configuring_pid_mobile_application.html)
- [Managing MDM tokens](https://docs.pingidentity.com/pingone/strong_authentication_mfa/p1_pid_managing_mdm_tokens.html)
