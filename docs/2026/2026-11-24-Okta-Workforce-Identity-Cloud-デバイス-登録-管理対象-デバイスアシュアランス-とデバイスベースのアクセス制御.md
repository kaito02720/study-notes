---
title: "【勉強】Okta Workforce Identity Cloud — デバイス（登録・管理対象・デバイスアシュアランス）とデバイスベースのアクセス制御（2026-11-24）"
date: 2026-11-24
product: Okta Workforce Identity Cloud
notion_url: https://app.notion.com/p/4213617f2dbe818c8896ced1c750444e
---

# 【勉強】Okta Workforce Identity Cloud — デバイス（登録・管理対象・デバイスアシュアランス）とデバイスベースのアクセス制御（2026-11-24）

> 前提：昨日（11/23）の Entra ID 編「デバイス ID とデバイスベースの条件付きアクセス」に続く、14 周目のテーマ「デバイス ID とデバイスベースのアクセス制御」の Okta 編です。11/15 のパスワードレス編で扱った Okta FastPass が、今日は「デバイスの状態を Okta に伝える仕組み」として再登場します。

## 今日のテーマ
Okta Identity Engine（OIE）が「どの端末からのアクセスか」をどう識別し、アプリのサインインポリシーで端末の状態に応じて許可・拒否するのかを学びます。キーワードは **登録（Registered）**、**管理対象（Managed）**、**デバイスアシュアランス（Device assurance）** の 3 つです。

## 概要
Entra ID では端末を「登録・参加・ハイブリッド参加」で区別しました。Okta では、端末の情報は **Okta Verify**（Okta の認証アプリ）を通じて Okta に届きます。ユーザーが Okta Verify にアカウントを追加すると、その端末は Okta の **Universal Directory**（Okta のユーザー・グループ・デバイスを保存するディレクトリ）に **デバイスオブジェクト** として登録されます。

そのうえで、アプリのサインインポリシー（認証ポリシー）のルールに「端末が登録済みか」「管理対象か」「デバイスアシュアランスポリシーを満たすか」という条件を書き、満たさない端末からのアクセスを拒否します。インフラ的に言えば、「サーバーへの SSH をインベントリ登録済みで、パッチ適用済みのホストからだけ許す」制御を、SaaS へのログインに対して行うイメージです。

## 押さえる要点

- **デバイス登録（Registered）**
  - 登録とは「端末を、その端末上の Okta Verify アプリのインスタンスに結び付けること」です。ユーザーが Okta Verify のアカウントを設定したとき（または後述の Sensor Mode のとき）に行われます。
  - 登録時に端末固有の鍵が作られ、TPM や Secure Enclave などのハードウェア保護領域（できない場合はソフトウェアのキーストア）に保存されます。
  - 管理者が Admin Console から手動で端末を追加することはできません。一覧は **Directory > Devices** で確認します。
- **管理対象（Managed）**
  - 「Okta Verify で登録済み」に加えて、「MDM などのエンドポイント管理ツールが端末を管理していて、それを Okta が確認できる」状態です。この確認を **マネジメントアテステーション（管理の証明）** と呼びます。
  - モバイルでは、MDM（Workspace ONE や Microsoft Intune など）から **マネジメントヒント（共有シークレット）** を端末に配布します。デスクトップでは、MDM で **マネジメントアテステーション用の証明書** を配布します。設定は **Security > Device Integrations** で行います。
  - モバイルと macOS では、管理対象として扱われるには、その端末から少なくとも 1 回 Okta FastPass で認証している必要があります。
  - 補足：**Device Posture Sensor Mode**（早期アクセス＝EA）では、MDM から設定を配布した管理対象端末が、ユーザーに Okta Verify のアカウント登録をさせずに静かに Okta へ登録され、ポスチャー（セキュリティ状態）のシグナルを送ります。
- **デバイスアシュアランスポリシー**
  - 端末が満たすべき「最低限のセキュリティ基準」を OS ごとに定義するものです。**Security > Device Assurance Policies** で作成します。
  - 主なチェック項目は次のとおりです。最小 OS バージョン、画面ロック（生体認証を含められる OS もある）、ディスク暗号化、セキュアハードウェア（Windows は TPM、macOS は Secure Enclave）、iOS の脱獄・Android の root 化の検知です。
  - シグナルの取得元（ポスチャープロバイダー）は **Okta Verify** と **Chrome Device Trust** です。両方を選ぶと、重複するシグナルは Okta Verify 側が優先されます。
  - さらに EDR（エンドポイントで脅威を検知する製品）とも連携できます。公式ヘルプが挙げる連携先は CrowdStrike、Windows セキュリティ センター、Chrome Device Trust です。
- **猶予期間（Grace period）と修復案内**
  - 基準を満たさない端末に、すぐ拒否するのではなく「期日まで」または「指定日数（1〜180 日）」の猶予を与えられます。既定は猶予なし（修復するまで拒否）です。
  - ユーザーは Okta Verify の「デバイスの健全性（Device health）」画面で、どの項目が不合格かと修復方法を確認できます。

文章だけだと関係が掴みにくいので、アプリのサインインポリシーの 1 つのルールに、端末に関する条件がどう並ぶかを図にします。「Device management is」と「Device assurance policy is」は、「Device state is」で Registered を選んだときだけ設定でき、どちらも任意の追加条件です（管理対象でなくてもアシュアランスは評価できます）。

```mermaid
graph TD
  A["アプリへのサインイン要求"] --> B{"Device state is<br>（登録済みか）"}
  B -->|"未登録"| X["次のルールへ<br>最後はキャッチオール<br>（既定は許可。Deny への変更を推奨）"]
  B -->|"登録済み<br>（Okta Verify で登録）"| R["Registered を選んだルールで<br>追加できる任意の条件"]
  R --> C["Device management is<br>（MDM 管理下を証明できたか）"]
  R --> E["Device assurance policy is<br>（OS・暗号化・画面ロック等）"]
  C --> J{"ルールの条件を<br>すべて満たすか"}
  E --> J
  J -->|"満たす"| F["そのルールのアクションを適用<br>例：アクセス許可"]
  J -->|"アシュアランス未達"| G["拒否 または 猶予期間中は許可<br>（Okta Verify で修復案内）"]
```

## 手順や設定のイメージ
1. **Okta FastPass を有効にする**（デバイスアシュアランスをルールに入れる前提条件）。
2. **Security > Device Assurance Policies** で、OS ごとにポリシーを作成する。例：「Windows 標準」＝最小 OS バージョン、ディスク暗号化、TPM、Windows Hello。
3. 管理対象を条件にしたい場合は、**Security > Device Integrations** でマネジメントアテステーションを設定し、MDM からヒントや証明書を配布する。
4. **Security > Authentication Policies > App sign-in** でルールを追加し、「Device state is: Registered」「Device assurance policy is: Any of the following」でポリシーを指定する。
5. キャッチオールルール（最後に評価される既定ルール。作成直後は「2 要素で許可」）を **Deny** に変える。公式ヘルプも、端末シグナルを確実に収集させるためにキャッチオールに拒否を設定するよう案内しています。

API で作る場合は `/api/v1/device-assurances` に POST します（スコープは `okta.deviceAssurance.manage`。ルールへの割り当てには `okta.policies.manage` も使います）。次は Windows 用の例です。

```json
{
  "name": "Windows 標準",
  "platform": "WINDOWS",
  "osVersion": { "minimum": "10.0.26100" },
  "diskEncryptionType": { "include": ["ALL_INTERNAL_VOLUMES"] },
  "secureHardwarePresent": true,
  "screenLockType": { "include": ["BIOMETRIC"] }
}
```

（フィールドは Okta の Windows プラットフォーム用スキーマ（SDK・Terraform provider の定義）に沿ったものです。公式 API リファレンスに Windows のサンプルそのものは載っていないため、実際に投入する前に API リファレンスで最新の項目を確認してください。`10.0.26100` は Windows 11 24H2 のビルド番号の例です。`osVersion.minimum` の代わりに `osVersionConstraints`（WINDOWS_10 / WINDOWS_11 ごとの指定）も使えますが、両方は同時に指定できません。）

## デバイスのライフサイクル
登録済みの端末は Admin Console で状態を変えられます。紛失・盗難時の対応で重要です。

```mermaid
stateDiagram-v2
  [*] --> Active: Okta Verify でアカウント追加
  Active --> Suspended: Suspend（一時停止）
  Suspended --> Active: Unsuspend
  Active --> Deactivated: Deactivate（無効化）
  Deactivated --> Active: Activate
  Deactivated --> [*]: Delete（Universal Directory から削除）
```

- **Suspend**：一時的な措置です。Okta Verify のセッションが終了し、FastPass・Push・TOTP が使えなくなります。パスワードやメール、WebAuthn は引き続き使えます。デスクトップの端末証明書には影響しません。
- **Deactivate**：Okta Verify のセッションが終了し、登録済みの Okta Verify 要素は無効化されます（再有効化後に再登録が必要）。デスクトップでは端末証明書が失効します。
- **Delete**：無効化（Deactivated）状態の端末から実行します（インポート済み・事前登録済みの端末も対象）。ユーザーが再び Okta Verify でアカウントを追加すると、一覧に再登場します。
- 要確認：公式ヘルプでは、Suspended から Deactivate できるという記述と「Deactivate できるのは Active の端末のみ」という記述が併存しています。図では確実な Active → Deactivated だけを描いています。

## つまずきやすいところ・注意点
- **デバイスアシュアランスは OS ごと**：Windows 用ポリシーだけを指定したルールは、macOS からのアクセスには一致しません。OS ごとにポリシーを用意し、ルール側で並べる必要があります（同じルール内の複数ポリシーは OR 条件）。
- **「登録済み」と「管理対象」は別物**：Okta Verify を入れただけの私物端末も「登録済み」です。会社管理の端末だけに絞りたいなら「管理対象」を条件にします。
- **macOS のディスク暗号化チェック**：公式ヘルプでは、ハードウェア暗号化を確認し、FileVault 自体は確認しないと説明されています。FileVault の有効化を必須にしたい場合は別の仕組み（MDM のコンプライアンスなど）と組み合わせる前提で設計してください。
- **EDR シグナルのキャッシュ**：EDR のシグナルは最大 8 時間、またはセッションのタイムアウトまで Okta 側でキャッシュされます。EDR で異常が出た瞬間に即遮断されるわけではない点に注意します。
- **早期アクセス（EA）機能**：Android のデバイスプロファイル制限、動的な OS バージョン準拠、デバイスシグナル収集ポリシーなどは EA 表記です。テナントで有効かどうかを確認してから使います。

## 今日のまとめ
**ミニ辞書**
- **Okta Verify**：Okta の認証アプリ。端末登録とシグナル収集の窓口。
- **Registered（登録済み）**：Okta Verify で端末が Universal Directory に登録された状態。
- **Managed（管理対象）**：MDM 管理下にあることを、ヒントや証明書で Okta に証明できた状態。
- **デバイスアシュアランスポリシー**：OS ごとの最低セキュリティ基準（OS バージョン、暗号化、画面ロックなど）。
- **Grace period（猶予期間）**：基準未達でも一定期間アクセスを許す設定。
- **Entra ID との対応**：Entra の「準拠デバイスを要求」は、Intune（または Intune 経由で報告するサードパーティ MDM）のコンプライアンス判定を使います。Okta は Okta Verify などが集めたシグナルを Okta 自身がデバイスアシュアランスで評価するのが特徴です。

**理解度チェック**
1. Okta Verify を入れた私物の iPhone は「登録済み」と「管理対象」のどちらになりますか。管理対象にするには何が必要ですか。
2. Windows 用のデバイスアシュアランスポリシーだけを設定したルールに、macOS からアクセスするとどうなりますか。
3. 社員の PC を紛失したとき、Suspend と Deactivate のどちらを使うべきですか。それぞれ何が止まるかで説明してください。

## 参考リンク
- [Devices（Okta Help Center）](https://help.okta.com/oie/en-us/content/topics/identity-engine/devices/devices-main.htm)
- [Device registration](https://help.okta.com/oie/en-us/content/topics/identity-engine/devices/device-registration.htm)
- [Managed devices](https://help.okta.com/oie/en-us/content/topics/identity-engine/devices/managed-main.htm)
- [Device assurance](https://help.okta.com/oie/en-us/content/topics/identity-engine/devices/device-assurance.htm)
- [Add a device assurance policy](https://help.okta.com/oie/en-us/content/topics/identity-engine/devices/device-assurance-add.htm)
- [Add device assurance to an authentication policy](https://help.okta.com/oie/en-us/content/topics/identity-engine/devices/device-assurance-policy-rule.htm)
- [Device lifecycle](https://help.okta.com/oie/en-us/content/topics/identity-engine/devices/devices-lifecycle.htm)
- [Endpoint security integrations](https://help.okta.com/oie/en-us/content/topics/identity-engine/devices/edr-integration-main.htm)
- [Device Posture Sensor Mode](https://help.okta.com/oie/en-us/content/topics/identity-engine/devices/device-posture-sensor-mode-main.htm)
- [Add an app sign-in policy rule](https://help.okta.com/oie/en-us/content/topics/identity-engine/policies/add-app-sign-on-policy-rule.htm)
- [Create a device assurance policy（API リファレンス）](https://developer.okta.com/docs/api/openapi/okta-management/management/tags/deviceassurance/other/createdeviceassurancepolicy)
- [Okta FastPass](https://help.okta.com/oie/en-us/content/topics/identity-engine/devices/fp/fp-main.htm)
- [Configure device assurance policies（Okta Developer）](https://developer.okta.com/docs/guides/device-assurance-policies/main/)
- [Device signal collection policies（Okta Developer, EA）](https://developer.okta.com/docs/guides/device-signal-collection-policies/main/)
