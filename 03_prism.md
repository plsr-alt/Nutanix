# 03. Prism（管理 UI）

## 3-1. Prism Element vs Prism Central

| 比較項目 | Prism Element（PE） | Prism Central（PC） |
|---------|-------------------|-------------------|
| 管理範囲 | **1クラスタ**のみ | **複数クラスタ**を一元管理 |
| アクセス先 | クラスタの仮想IP | Prism Central 専用 VM |
| 用途 | 日常の VM・ストレージ操作 | マルチクラスタ管理・高度な自動化 |
| 追加費用 | なし（AOS 標準） | ライセンスに応じて Starter/Pro/Ultimate |
| 高度機能 | なし | Calm（自動化）・Flow（セキュリティ）等 |

---

## 3-2. Prism Element（PE）の主要画面

### ダッシュボード

```
Home ダッシュボード
├── クラスタサマリー（CPU / メモリ / ストレージ使用率）
├── アラート・警告一覧
├── VM 稼働状況
└── 最近のタスク（非同期処理の進捗）
```

### 各メニュー概要

| メニュー | 主な操作 |
|---------|---------|
| VM | VM の作成・起動・停止・クローン・スナップショット |
| Storage | ストレージコンテナ・vDisk の管理 |
| Network | 仮想スイッチ・VLAN の設定 |
| Hardware | ノード・ディスクの状態確認 |
| Analysis | パフォーマンス分析・グラフ表示 |
| Alerts | アラートの確認・ACK |
| Settings | NTP・DNS・SMTP・認証設定等 |

---

## 3-3. Prism Central（PC）の主要機能

### マルチクラスタ管理

- 複数クラスタの VM・ストレージ・アラートを**1画面で集約**
- クラスタをまたいだ VM 操作（電源操作・クローン等）

### Calm（旧 Epsilon）— アプリケーション自動化

| 機能 | 説明 |
|------|------|
| Blueprint | インフラ構成をコードで定義（Infrastructure as Code） |
| Runbook | 繰り返し操作をワークフロー化（自動化） |
| Marketplace | Blueprint をカタログとして公開・再利用 |

### Prism Pro 主要機能

| 機能 | 説明 |
|------|------|
| X-FIT | 機械学習による容量予測・異常検知 |
| X-Play | アラート連動の自動アクション設定（Playbooks） |
| カスタムレポート | 定期レポートのスケジュール配信 |

---

## 3-4. 認証・アクセス管理

| 機能 | 説明 |
|------|------|
| ローカルユーザー | PE/PC それぞれでローカルアカウント管理 |
| Active Directory 連携 | AD グループをロールにマッピング可能 |
| RBAC（役割ベースアクセス制御） | Viewer / Operator / Admin / Super Admin の 4 ロール |
| 2要素認証 | PC で TOTP ベースの 2FA を設定可能 |

---

## 3-5. アラート管理

```
アラートの流れ
  検知（NCC / 内部監視）
    └→ Prism にアラート表示
         ├→ メール通知（SMTP 設定が必要）
         ├→ Slack / PagerDuty 等への連携（Webhook）
         └→ ACK（確認済みにする）→ Resolve（解消）
```

### アラート重要度

| レベル | 意味 |
|-------|------|
| CRITICAL | 即対応が必要（サービス影響あり） |
| WARNING | 注意（早めの対応推奨） |
| INFO | 情報（通常運用の記録） |

---

## 確認問題

1. Prism Element と Prism Central の管理範囲の違いは？
2. X-Play の役割を一言で説明してください。
3. Prism の RBAC における最高権限ロールの名称は？

<details>
<summary>解答</summary>

1. Prism Element は1クラスタのみ管理、Prism Central は複数クラスタを一元管理
2. アラートに連動して自動アクションを実行するプレイブック機能
3. Super Admin

</details>
