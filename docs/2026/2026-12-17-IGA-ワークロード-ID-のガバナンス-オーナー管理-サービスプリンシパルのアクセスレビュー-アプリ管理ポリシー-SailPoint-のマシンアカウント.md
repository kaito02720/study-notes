---
title: "【勉強】IGA（アイデンティティガバナンス＆管理）— ワークロード ID のガバナンス（オーナー管理・サービスプリンシパルのアクセスレビュー・アプリ管理ポリシー・SailPoint のマシンアカウント）（2026-12-17）"
date: 2026-12-17
product: IGA（アイデンティティガバナンス＆管理）
notion_url: https://app.notion.com/p/4383617f2dbe813b9620c4bae6dbe394
---

# 【勉強】IGA（アイデンティティガバナンス＆管理）— ワークロード ID のガバナンス（オーナー管理・サービスプリンシパルのアクセスレビュー・アプリ管理ポリシー・SailPoint のマシンアカウント）（2026-12-17）

## 今日のテーマ

人ではない ID、つまり**ワークロード ID（サービスプリンシパル・マネージド ID・マシンアカウント）を「ガバナンス」の目線で管理する方法**を学びます。12/11〜12/16 は Entra ID・Okta・Ping・Auth0 の各製品で「ワークロード ID をどう作り、どう認証させるか」を見てきました。今日はその IGA 版で、「作った後、誰が責任を持ち、いつ見直し、どう片付けるか」に焦点を当てます。

## 概要

人のアカウントは、人事システムの入社・異動・退職（JML、8/14 の記事を参照）をきっかけに作成・変更・削除できます。ところがワークロード ID には人事レコードがありません。そのため、何もしないと次のようなことが起こります。

- 作った担当者が異動・退職して、**誰のものか分からない**アプリが残る
- 有効期限の長いクライアントシークレット（アプリ用のパスワード）が放置される
- 検証のために付けた強い権限（特権ロール）がそのまま残る

IGA でワークロード ID を扱うときは、人の JML の代わりに**「オーナー（責任者）」「定期レビュー」「資格情報のルール」「使われていないものの検出」**の 4 つを仕組みにします。今日は Microsoft Entra の機能を中心に見て、Entra の外にあるサービスアカウントの例として SailPoint Identity Security Cloud（ISC）の Machine Identity Security にも触れます。

## 押さえる要点

**1. オーナーを決める**
- Entra では、アプリ登録やエンタープライズアプリ（サービスプリンシパル）に「所有者（Owners）」を設定できます。Microsoft は所有者を 2 人以上にすることを推奨しています。ワークロード ID には人の上司がいないため、運用ではこのオーナーをレビューや更新の窓口にするのが自然です（ただし PIM のレビューでオーナーが自動的にレビュー担当者になるわけではありません）。
- SailPoint ISC の Machine Identity Security では、マシンアカウントに責任者となる人間の ID を**プライマリオーナー**として設定します。追加のオーナーも最大 10 人まで登録でき、プライマリオーナーの ID が非アクティブになったときは追加オーナーが引き継ぎます。

**2. 特権を持つワークロード ID を定期的にレビューする**
- Entra の PIM（Privileged Identity Management、10/18 の記事を参照）のアクセスレビューでは、レビュー範囲に **Service Principals** を選べます。Entra ロールや Azure リソースのロールを直接割り当てられたサービスプリンシパルを、定期的に「まだ必要か」確認できます。対象にはマネージド ID も含まれます。
- ライセンス: Microsoft Entra ID P2 または Microsoft Entra ID Governance に加えて、**Microsoft Entra Workload ID Premium** が必要です。

**3. 資格情報（シークレット・証明書）にルールを課す**
- **アプリ管理ポリシー（app management policies）**を使うと、テナント全体のルールとして「新しいパスワードシークレットの追加を禁止する」「シークレットや証明書の最大有効期間を制限する」などを強制できます。
- Workload ID の FAQ では、アプリ管理ポリシーは**無料（Premium 不要）**の機能に分類されています。
- `restrictForAppsCreatedAfterDateTime` で「この日付より後に作られたアプリだけに適用」と指定できます。まず新しいアプリから適用し、既存アプリは移行の準備ができてから対象にする進め方ができます。

**4. 使われていないもの・期限切れ間近のものを見つける**
- Microsoft Entra の推奨事項（Recommendations）には、ワークロード ID 向けに「Remove unused applications」「Remove unused credentials from applications」「Renew expiring application credentials」「Renew expiring service principal credentials」があります（この 4 つはいずれもプレビュー）。
- FAQ ではこのアプリ正常性の推奨事項は **Workload ID Premium の機能**に分類されています。

**5. Entra の外のサービスアカウント（SailPoint の例）**
- SailPoint ISC では、マシンアカウントを「プログラムやサービスに関係する人ではないアカウント」と定義しています。サービスアカウント、ボット、複数人が使う共有アカウントも含まれます。
- 管理者が分類条件を設定し、接続したソースのアカウントを**マシンアカウントとして分類**します。分類条件から漏れたアカウントは、Machine Account Discovery が有効なら候補として確認できます。
- マシンアカウントは「マシン ID（アプリケーションやサービス単位のまとまり）」に関連付けられ、**マシンアカウント用の認定キャンペーン**（アクセスレビュー）の対象にできます。

ワークロード ID のライフサイクルを、Entra の機能に対応づけると次の流れになります。

```mermaid
graph LR
  A["作成<br>アプリ登録・SP"] --> B["オーナー設定<br>責任者を決める"]
  B --> C["資格情報の発行<br>アプリ管理ポリシーで制約"]
  C --> D["運用・監視<br>推奨事項で未使用や期限切れを検出"]
  D --> E{"定期レビュー<br>PIM アクセスレビュー"}
  E -->|"承認"| D
  E -->|"拒否"| F["ロール割り当ての削除"]
  F --> G["廃止<br>資格情報の削除・アプリの削除"]
```

図の左から右へ「作る → 責任者を決める → 鍵を渡す → 見張る → 見直す → 片付ける」の順に進みます。人の JML の「入社・異動・退職」に当たるのが、ここでは「作成・レビュー・廃止」です。

## 手順や設定のイメージ

**A. サービスプリンシパルのアクセスレビューを作る（Entra 管理センター）**
1. 「ID Governance」>「Privileged Identity Management」を開く
2. 「Microsoft Entra roles」（または「Azure resources」でサブスクリプションを選択）>「Access reviews」>「New」
3. 頻度（Weekly／Monthly／Quarterly／Semi-annually／Annually）を選ぶ
4. スコープで **Service Principals** を選び、レビューするロールを選ぶ（ロールを複数選ぶとロールごとに別のレビューが作られる）
5. レビュー担当者は **Selected users**（オーナーやアプリ管理者など）を指定する
6. 「Upon completion settings」で **Auto apply results to resource** と、レビュー担当者が応答しなかった場合の扱いを決める

**B. シークレットの最大有効期間を制限する（Microsoft Graph の例）**

```http
GET https://graph.microsoft.com/beta/policies/defaultAppManagementPolicy
```

```http
PATCH https://graph.microsoft.com/beta/policies/defaultAppManagementPolicy
Content-Type: application/json

{
  "isEnabled": true,
  "applicationRestrictions": {
    "passwordCredentials": [
      {
        "restrictionType": "passwordLifetime",
        "state": "enabled",
        "maxLifetime": "P90D",
        "restrictForAppsCreatedAfterDateTime": "2027-01-01T00:00:00Z"
      }
    ]
  }
}
```

これは仕組みを掴むための**最小限の例**で、アプリ登録（`applicationRestrictions`）のシークレットだけを制限しています。実際には同じ制限を `servicePrincipalRestrictions` 側にも入れ、`symmetricKeyLifetime` もそろえないと、サービスプリンシパル側に長期のシークレットを追加できてしまいます（次の「注意点」も参照）。また、同じエンドポイントは v1.0 にもあり、公式チュートリアルは v1.0 を使っています。beta は本番環境でのサポート対象外なので、本番では v1.0 を使いましょう。

期間は ISO 8601 形式で書きます（`P90D` は 90 日）。管理センターでは「Entra ID」>「Enterprise apps」>「Application policies」から同じ種類の制限を設定できます。

## つまずきやすいところ・注意点

- **PATCH は既存の制限を上書きしうる**: 公式手順では、コレクションに既にある制限も要求に含めるよう注意しています。先に GET で現在のポリシーを保存してから変更しましょう。
- **管理センターでは制限がセットで扱われる**: たとえば「Restrict max password lifetime」は、アプリと サービスプリンシパルの両方の `passwordLifetime` と `symmetricKeyLifetime` の 4 つが同じ状態であることを前提にしています。Graph で一部だけ変えると、管理センターでの表示や編集に影響する場合があります。
- **レビュー担当者の選択肢**: 「Members (self)」と「Manager」はスコープが Users（Users and Groups）のときだけ使えます。サービスプリンシパルには上司がいないので、**Selected users で担当者を明示する**必要があります。
- **ライセンスの境目**: アプリ管理ポリシーは無料ですが、サービスプリンシパルのアクセスレビューとアプリ正常性の推奨事項は Workload ID Premium が必要です。「どこまで無料でできるか」を先に整理しておくと設計がぶれません。
- **SAML アプリの証明書**: SAML SSO のアプリは署名用の証明書をサービスプリンシパル側に持ちます。サービスプリンシパルへの資格情報追加をブロックする制限を入れるときは、こうしたアプリを除外対象として洗い出す必要があります。
- **SailPoint のライセンス**: Machine Identity Security はドキュメント上「組織で有効な場合」に使える機能として書かれています。どのライセンスに含まれるかは要確認です。

## 今日のまとめ

**ミニ辞書**
- **ワークロード ID**: アプリやスクリプトなど、人以外が使う ID。Entra ではサービスプリンシパルやマネージド ID
- **アプリ管理ポリシー**: シークレットや証明書の追加・有効期間などをテナント全体で制限する Entra のポリシー
- **Workload ID Premium**: ワークロード ID 向けの有償機能（条件付きアクセス、ID Protection、SP のアクセスレビュー、アプリ正常性の推奨事項など）を使うためのライセンス
- **マシン ID／アプリケーション ID（SailPoint）**: 関連するマシンアカウントをアプリケーションやサービス単位でまとめたもの。最新ドキュメントでは「application identity」という呼び方に移りつつあるようです（名称は要確認）
- **マシンアカウント（SailPoint）**: プログラムやサービスに関係する人ではないアカウント。サービスアカウント、ボット、共有アカウントを含む
- **認定キャンペーン**: SailPoint におけるアクセスレビュー（アクセス認定）の実行単位

**理解度チェック**
1. ワークロード ID に人の JML がそのまま使えないのはなぜか。代わりに何を責任の起点にするか。
2. サービスプリンシパルを PIM のアクセスレビュー対象にするとき、レビュー担当者に「Manager」を選べないのはなぜか。
3. アプリ管理ポリシーで `restrictForAppsCreatedAfterDateTime` を使うと、既存アプリへの影響をどう抑えられるか。

## 参考リンク

- [Create an access review of Azure resource and Microsoft Entra roles in PIM](https://learn.microsoft.com/entra/id-governance/privileged-identity-management/pim-create-roles-and-resource-roles-review)
- [Frequently asked questions about Microsoft Entra Workload ID](https://learn.microsoft.com/entra/workload-id/workload-identities-faqs)
- [Configure restrictions on how applications can be configured（アプリ管理ポリシー）](https://learn.microsoft.com/entra/identity/enterprise-apps/configure-app-management-policies)
- [Microsoft Entra application management policies API overview](https://learn.microsoft.com/graph/api/resources/applicationauthenticationmethodpolicy?view=graph-rest-1.0)
- [Tutorial: Enforce secret and certificate standards using application management policies](https://learn.microsoft.com/entra/identity/enterprise-apps/tutorial-enforce-secret-standards)
- [What are Microsoft Entra recommendations?](https://learn.microsoft.com/entra/identity/monitoring-health/overview-recommendations)
- [Overview of enterprise application ownership](https://learn.microsoft.com/entra/identity/enterprise-apps/overview-assign-app-owners)
- [Restrictions on service principal credentials in Microsoft Entra ID](https://learn.microsoft.com/entra/identity-platform/service-principal-credential-restrictions)
- [SailPoint: Machine Identity Security](https://documentation.sailpoint.com/saas/help/machine/index.html)
- [SailPoint: Machine Accounts](https://documentation.sailpoint.com/saas/help/machine/accounts.html)
- [SailPoint: Machine Identities](https://documentation.sailpoint.com/saas/help/machine/machine_identities.html)
