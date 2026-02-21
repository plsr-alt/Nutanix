# 06. 主要製品・サービス

## 6-1. Nutanix 製品ポートフォリオ全体像

```
インフラ層
├── AOS（ストレージ・クラスタOS）
└── AHV（ハイパーバイザー）

管理・自動化層
├── Prism Element（単体クラスタ管理）
├── Prism Central（マルチクラスタ管理）
└── Calm（アプリケーション自動化）

セキュリティ・ネットワーク層
├── Flow（マイクロセグメンテーション）
└── Flow Network Security（NDR/脅威検知）

データサービス層
├── Nutanix Files（SMB/NFS ファイルサーバ）
├── Nutanix Objects（S3互換オブジェクトストレージ）
├── Nutanix Volumes（iSCSI ブロックストレージ）
└── Nutanix Database Service（旧 Era、DB管理自動化）

移行・DR層
├── Move（VM 移行ツール）
└── Xi Leap / Leap（DR as a Service、クラウド連携）
```

---

## 6-2. Calm（アプリケーション自動化）

| 項目 | 内容 |
|------|------|
| 旧称 | Epsilon |
| 管理 | Prism Central から操作 |
| 対象 | マルチクラウド・オンプレ両対応 |

### 主要機能

| 機能 | 説明 |
|------|------|
| Blueprint | インフラ・アプリ構成をコードで定義。IaC（Infrastructure as Code）の考え方 |
| Runbook | 手動操作を自動化。障害対応・定型作業のワークフロー化 |
| Marketplace | Blueprint をカタログ公開。セルフサービスポータルとして活用 |
| Policies | コスト・クォータ・承認フローの設定 |

---

## 6-3. Nutanix Files（ファイルサービス）

| 項目 | 内容 |
|------|------|
| 用途 | SMB / NFS 対応のスケールアウト型ファイルサーバ |
| 構成 | File Server VM（FSVM）を3台以上展開してクラスタ構成 |
| 特徴 | Nutanix のストレージ基盤（DSF）上で動作 |
| 管理 | Prism から FSVM のデプロイ・管理 |
| ユースケース | ホームディレクトリ・部門共有フォルダ・VDI プロファイル |

---

## 6-4. Nutanix Objects（オブジェクトストレージ）

| 項目 | 内容 |
|------|------|
| 用途 | S3 互換 API のオブジェクトストレージ |
| ユースケース | バックアップデータ保存・ログ保管・静的コンテンツ配信 |
| 特徴 | 既存の S3 対応ツール（Veeam 等）をそのまま利用可能 |

---

## 6-5. Nutanix Database Service（NDB、旧 Era）

| 項目 | 内容 |
|------|------|
| 用途 | DB のプロビジョニング・パッチ・バックアップを自動化 |
| 対応 DB | Oracle / SQL Server / PostgreSQL / MySQL / MongoDB |
| メリット | DBA 作業の自動化・DB クローンを数分で作成 |

---

## 6-6. Move（VM 移行ツール）

| 項目 | 内容 |
|------|------|
| 用途 | 他環境から Nutanix AHV への VM 無停止移行 |
| 移行元 | VMware vSphere / Hyper-V / AWS / Azure / Nutanix クラスタ間 |
| 方式 | エージェントレスでソース VM のディスクを連続同期 → カットオーバー |
| ツール | Move アプライアンス VM をデプロイして使用 |

---

## 6-7. Leap（DR as a Service）

| 項目 | 内容 |
|------|------|
| 用途 | クラウドまたは別 Nutanix サイトへの DR（災害復旧） |
| 種類 | Xi Leap（Nutanix クラウドへのDR）/ On-Prem Leap（拠点間DR） |
| 特徴 | Prism Central からDR計画（Protection Plan）を定義・実行 |
| RTO/RPO | RTO は数分〜、RPO は非同期なら最小1時間・同期なら0 |

---

## 確認問題

1. Calm の Blueprint とは何か？
2. Nutanix Move の移行元として対応しているハイパーバイザーを2つ挙げてください。
3. Nutanix Files で使用されるファイル共有プロトコルを2つ挙げてください。

<details>
<summary>解答</summary>

1. インフラ・アプリ構成をコードで定義したテンプレート（IaC）。Marketplace で公開・再利用できる
2. VMware vSphere / Hyper-V（他に AWS・Azure も対応）
3. SMB / NFS

</details>
