---
title: "【勉強】Microsoft Entra ID — デバイス ID（登録・参加・ハイブリッド参加）とデバイスベースの条件付きアクセス（2026-11-23）"
date: 2026-11-23
product: Microsoft Entra ID
notion_url: https://app.notion.com/p/4213617f2dbe814f8d3defa977772184
---

# 【勉強】Microsoft Entra ID — デバイス ID（登録・参加・ハイブリッド参加）とデバイスベースの条件付きアクセス（2026-11-23）

> 前提：8/26 の「条件付きアクセスと MFA」編では、許可制御の選択肢として「準拠デバイスを要求」「ハイブリッド参加済みデバイスを要求」を一行ずつ紹介しただけでした。今日はその裏側にある「デバイス ID」を掘り下げます。10/7 のハイブリッド ID 編（Connect Sync・Cloud Sync）とも関係します。ここから 14 周目のテーマ「デバイス ID とデバイスベースのアクセス制御」が始まり、Okta 編などが続く予定です。

## 今日のテーマ

「誰が」だけでなく「どの端末から」を条件にアクセスを制御する仕組み、つまり Entra ID のデバイス ID（登録・参加・ハイブリッド参加）と、それを使う条件付きアクセスを学びます。

## 概要

Entra ID では、ユーザーやグループ、アプリと同じように **デバイスもディレクトリのオブジェクト** として登録されます。これを **デバイス ID** と呼びます。デバイス ID があると、管理者は「会社が管理している端末か」「セキュリティ設定を満たしているか」をアクセス判断の材料にできます。

インフラ出身の方には、オンプレ AD の「コンピューターアカウント」をイメージすると分かりやすいでしょう。ドメイン参加した PC には AD 上にコンピューターオブジェクトができ、GPO の適用対象になります。Entra ID のデバイスオブジェクトはそのクラウド版です。ただし、使い道は GPO ではなく、主に **条件付きアクセスの判断材料** と **シングルサインオン（SSO）** です。

デバイス ID を得る方法は次の 3 つです。

- **Microsoft Entra 登録（registered）**：別名 Workplace Join（ワークプレース参加）。私物端末（BYOD）やスマートフォン向けです。端末にはローカルアカウントや個人の Microsoft アカウントでサインインし、仕事用アカウントは「追加」する形です。
- **Microsoft Entra 参加（joined）**：会社所有の端末を Entra ID に直接参加させます。端末へのサインイン自体を組織アカウントで行います。対象は Windows 10/11（Home エディションを除く）が中心で、macOS 13 以降や一部の Linux にも対応しています。
- **Microsoft Entra ハイブリッド参加（hybrid joined）**：オンプレ AD にドメイン参加したうえで、Entra ID にも登録された状態です。既存の AD 資産や GPO を使い続けたい組織向けで、Microsoft は「Entra 参加へ向かう途中の段階」と位置づけています。

次の図は、3 つの状態と、それぞれがどこに属しているかを表したものです。

```mermaid
graph TD
  E["Microsoft Entra ID<br>（デバイスオブジェクトを保持）"]
  AD["オンプレ Active Directory"]
  R["Entra 登録<br>私物 PC・スマホ（BYOD）<br>trustType = Workplace"]
  J["Entra 参加<br>会社所有 Windows / macOS / Linux<br>trustType = AzureAD"]
  H["ハイブリッド参加<br>ドメイン参加済み Windows<br>trustType = ServerAD"]
  I["Intune（MDM）<br>準拠ポリシーを評価"]
  R -->|"登録"| E
  J -->|"参加"| E
  H -->|"ドメイン参加"| AD
  AD -->|"Connect / Cloud Sync で<br>コンピューターを同期"| E
  H -->|"登録"| E
  R -.->|"任意で登録（enroll）"| I
  J -.->|"登録（enroll）"| I
  H -.->|"任意で登録（共同管理）"| I
  I -->|"準拠状態を報告"| E
```

## 押さえる要点

- **デバイスの状態（参加の種類）と、準拠（compliant）は別の話**：参加の種類は「Entra ID とどういう関係か」を表します。一方の「準拠」は「Intune の準拠ポリシー（暗号化有効、OS バージョン、ルート化されていないなど）を満たしているか」を表し、Intune が評価して Entra ID に報告します。
- **条件付きアクセスでデバイスを使う許可制御は主に 2 つ**：
  - 「デバイスは準拠としてマーク済みである必要があります（Require device to be marked as compliant）」：Entra ID に登録され、かつ Intune に登録（enroll）された Windows 10 以降、iOS、Android、macOS、Linux Ubuntu が対象です。Windows 端末は Intune 以外の対応 MDM パートナーで準拠判定することもできます。
  - 「Microsoft Entra ハイブリッド参加済みデバイスが必要（Require Microsoft Entra hybrid joined device）」：ドメイン参加した Windows のみが対象です。
- **複数の許可制御は「選んだコントロールすべてが必要」か「選んだコントロールのいずれかが必要」で組み合わせる**：既定はすべて必須です。Microsoft のテンプレートには「準拠デバイス **または** ハイブリッド参加 **または** MFA」を全ユーザーに求めるポリシーがあり、段階導入の定番です。
- **デバイスのフィルター（Filter for devices）**：条件側で、デバイスの属性を使って対象を絞り込めます。たとえば `trustType` は `AzureAD`（Entra 参加）、`ServerAD`（ハイブリッド参加）、`Workplace`（Entra 登録）の値を取ります。`extensionAttribute1〜15` に独自の値を入れて「特権作業用端末（SAW）だけ許可」のような使い方もできます。ただし extensionAttribute の値がポリシー評価時に使えるのは、Intune 管理・準拠・ハイブリッド参加のいずれかの端末に限られます。
- **プライマリ更新トークン（PRT）**：Microsoft のトークンブローカー（Windows では WAM や CloudAP プラグイン）に発行される特別なリフレッシュトークンです。デバイスベースの条件付きアクセスを満たすのは、Entra 参加・ハイブリッド参加・Entra 登録の端末に発行された PRT です（未登録端末の Edge などで使われる「未登録デバイスの PRT」もありますが、デバイスの条件は満たしません）。端末上の複数アプリ・ブラウザーへの SSO を支えます。Windows では TPM があれば、デバイス登録時に作られた鍵が TPM に保護されて PRT と端末が結び付けられます。有効期間は 90 日で、端末を使い続けている限り更新されます。なお、**PRT の発行時には条件付きアクセスは評価されません**。評価されるのは、その後アプリ用のトークンを要求するときです。

次の図は、準拠デバイスを要求するポリシーで、ブラウザーから SaaS にアクセスするときの大まかな流れです。リダイレクトはユーザーのブラウザーを経由します。

```mermaid
sequenceDiagram
  autonumber
  participant U as ユーザーのブラウザー
  participant App as SaaS アプリ
  participant Entra as Microsoft Entra ID
  participant Intune as Intune
  Note over Intune,Entra: 事前に Intune が端末の準拠状態を評価し Entra ID に報告済み
  U->>App: アプリにアクセス
  App-->>U: Entra ID へリダイレクト（認証要求）
  U->>Entra: 認証要求を送信 + デバイスの証跡（PRT Cookie やデバイス登録時のクライアント証明書）
  Entra->>Entra: ユーザー認証と条件付きアクセス評価（このデバイスは準拠か）
  Entra-->>U: 準拠なら トークン付きでアプリへ戻す / 非準拠ならブロック画面
  U->>App: トークンを提示（ブラウザー経由）
  App-->>U: アクセス許可
```

## 手順や設定のイメージ

**① 端末の状態を確認する（Windows）**

インフラ担当なら最初に覚えたいのが `dsregcmd /status` です。ドメインユーザーで実行し、Device State と SSO State を確認します。

```console
C:\> dsregcmd /status

+----------------------------------------------------------------------+
| Device State                                                         |
+----------------------------------------------------------------------+
             AzureAdJoined : YES
          EnterpriseJoined : NO
              DomainJoined : YES
...
| SSO State                                                            |
               AzureAdPrt : YES
```

読み方は次のとおりです。

| AzureAdJoined | DomainJoined | 状態 |
| --- | --- | --- |
| YES | NO | Entra 参加 |
| NO | YES | ドメイン参加のみ（端末側ではハイブリッド参加が完了していない） |
| YES | YES | ハイブリッド参加 |

Entra 登録（Workplace Join）の状態は Device State ではなく User State セクションに表示されます。`AzureAdPrt : YES` なら PRT を取得できており、SSO が働く状態です。

**② 準拠デバイスを要求するポリシーを作る（Microsoft の推奨手順の要約）**

1. Intune で準拠ポリシーを先に作り、準拠している端末が最低 1 台あることを確認する（公式は「ないと意図どおり機能しない」と警告しています。すべてのユーザーが対象なので、除外アカウント以外がアクセスできなくなるおそれがあります）。
2. Entra 管理センター →「Entra ID」→「条件付きアクセス」→「ポリシー」→「新しいポリシー」。
3. ユーザー：すべてのユーザーを含め、緊急アクセス用アカウント（break-glass）と、ハイブリッド ID を使っている場合は「ディレクトリ同期アカウント」ロールを除外する。
4. ターゲットリソース：すべてのリソース。
5. 許可：「デバイスは準拠としてマーク済みである必要があります」。
6. まず **レポート専用** で作成し、影響を確認してからオンにする。

## つまずきやすいところ・注意点

- **「登録（registration）」と「Intune 登録（enrollment）」は別物**：Entra 登録しただけでは準拠判定はされません。準拠判定には Intune への登録が必要です。日本語ではどちらも「登録」と訳されがちなので要注意です。
- **Entra 参加の端末は「ハイブリッド参加を要求」を満たさない**：この許可制御が対象とするのはドメイン参加した Windows だけです。クラウド参加の端末も通したいなら、「準拠デバイス」と組み合わせ、「いずれかが必要」にします。
- **ハイブリッド参加は DC への定期的な到達性が必要**：在宅勤務で長期間 VPN に接続しないと問題が起きやすくなります。公式ドキュメントも、これが懸念なら Entra 参加を検討するよう案内しています。
- **デバイスコードフローでは使えない**：別の端末でコードを入力する方式では、認証する端末の状態を渡せないため、デバイス系の許可制御や条件はサポートされません。代わりに MFA を要求します。
- **InPrivate／シークレットモード**：Windows の Edge InPrivate は準拠デバイスとも、ハイブリッド参加デバイスとも見なされません。ブラウザーの PRT による SSO もプライベートモードでは働きません。
- **iOS / macOS / Android などのブラウザーではデバイス証明書の選択を求められる**ことがあります。初回にユーザーが証明書を選ぶ必要がある、と公式に記載されています。

## 今日のまとめ

**ミニ辞書**

- **デバイス ID**：Entra ID 上のデバイスオブジェクト。オンプレ AD のコンピューターアカウントのクラウド版のようなもの。
- **Entra 登録 / 参加 / ハイブリッド参加**：BYOD 向け / 会社所有でクラウドに直接参加 / AD ドメイン参加＋Entra 登録。
- **準拠（compliant）**：Intune などの MDM が「準拠ポリシーを満たしている」と判定し、Entra ID に報告した状態。
- **PRT（Primary Refresh Token）**：端末のトークンブローカーが持つ SSO 用の特別なリフレッシュトークン。有効期間 90 日、使用中は更新される。
- **trustType**：デバイスのフィルターで使う属性。AzureAD / ServerAD / Workplace。

**理解度チェック**

1. Entra 参加した Windows 11 だけを使う会社が、条件付きアクセスで「ハイブリッド参加済みデバイスが必要」だけを設定すると、何が起きるでしょうか。
2. 私物の iPhone を Entra 登録しただけで、Intune には登録していません。「準拠デバイスを要求」するポリシーを通過できるでしょうか。理由も考えてみましょう。
3. `dsregcmd /status` で `AzureAdJoined : YES`、`DomainJoined : YES`、`AzureAdPrt : NO` でした。デバイスはどの状態で、何がうまくいっていない可能性がありますか。

※ 画面上のラベル名は日本語版 Microsoft Learn の表記に合わせていますが、ポータルの実際の表記とは異なる場合があります（要確認）。

## 参考リンク

- [What is a device identity? - Microsoft Learn](https://learn.microsoft.com/en-us/entra/identity/devices/overview)
- [Microsoft Entra registered devices](https://learn.microsoft.com/en-us/entra/identity/devices/concept-device-registration)
- [Microsoft Entra joined devices](https://learn.microsoft.com/en-us/entra/identity/devices/concept-directory-join)
- [Microsoft Entra hybrid joined devices](https://learn.microsoft.com/en-us/entra/identity/devices/concept-hybrid-join)
- [Conditional Access: Grant](https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-conditional-access-grant)
- [Require device compliance with Conditional Access](https://learn.microsoft.com/en-us/entra/identity/conditional-access/policy-all-users-device-compliance)
- [Require a compliant device, Microsoft Entra hybrid joined device, or MFA for all users](https://learn.microsoft.com/en-us/entra/identity/conditional-access/policy-alt-all-users-compliant-hybrid-or-mfa)
- [Conditional Access: Filter for devices](https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-condition-filters-for-devices)
- [Understanding Primary Refresh Token (PRT)](https://learn.microsoft.com/en-us/entra/identity/devices/concept-primary-refresh-token)
- [Troubleshoot devices by using the dsregcmd command](https://learn.microsoft.com/en-us/entra/identity/devices/troubleshoot-device-dsregcmd)
