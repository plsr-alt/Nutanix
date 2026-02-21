# 08. 試験対策チートシート（NCP / 全般）

## コンポーネント早見表

| コンポーネント | 役割 | 一言メモ |
|-------------|------|---------|
| AOS | クラスタ OS | CVM 上で動作。ストレージ・管理の基盤 |
| AHV | ハイパーバイザー | KVM ベース。無償（AOS に含む） |
| CVM | コントローラ VM | 各ノードに1台。ストレージI/Oを担当 |
| Stargate | ストレージI/O | CVM 内プロセス。読み書きのフロントエンド |
| Curator | データ最適化 | 重複排除・圧縮・ECをバックグラウンドで実行 |
| Cassandra | メタデータ管理 | 分散KVS。ブロック位置情報を管理 |
| Zookeeper | クラスタ協調 | 設定・リーダー選出を管理 |
| Genesis | サービス管理 | CVM のプロセス起動・監視 |
| Acropolis | VM オーケストレーター | AHV の VM・ネットワーク管理 |
| Prism Element | 単体クラスタ管理 | ブラウザUIでクラスタを操作 |
| Prism Central | マルチクラスタ管理 | 複数クラスタを一元管理。追加機能あり |

---

## RF・耐障害性

| RF | 複製数 | 同時耐障害ノード数 | 必要最小ノード数 |
|----|--------|-----------------|--------------|
| RF1 | 1 | 0 | 1 |
| RF2 | 2 | 1 | 3 |
| RF3 | 3 | 2 | 5 |

---

## ストレージ機能まとめ

| 機能 | ポイント |
|------|---------|
| 圧縮（Compression） | インライン or ポスト。コンテナ単位で設定 |
| 重複排除（Dedup） | 同一ブロックを1つに。VDI・クローンに効果大 |
| イレイジャーコーディング（EC-X） | コールドデータ向け。容量効率◎、再構築コストあり |
| スナップショット | 変更差分のみ。Protection Domain でスケジュール管理 |
| Metro Availability | 同期レプリケーション。RPO=0。レイテンシ5ms以内 |

---

## Prism Central 機能対応表

| 機能 | Starter | Pro | Ultimate |
|------|---------|-----|---------|
| マルチクラスタ管理 | ◎ | ◎ | ◎ |
| X-FIT（ML容量予測） | ✗ | ◎ | ◎ |
| X-Play（自動化） | ✗ | ◎ | ◎ |
| Calm（IaC・自動化） | ✗ | ✗ | ◎ |
| Flow（マイクロセグメンテーション） | ✗ | ◎ | ◎ |

---

## よく問われる用語・略語

| 略語 | 正式名称 | 意味 |
|------|---------|------|
| HCI | Hyper-Converged Infrastructure | コンピュート・ストレージ統合基盤 |
| DSF | Distributed Storage Fabric | Nutanix の分散ストレージ基盤 |
| CVM | Controller Virtual Machine | ストレージ管理を担当する常駐 VM |
| RF | Replication Factor | データ複製数（2 or 3） |
| EC-X | Erasure Coding | パリティによる冗長化（容量節約） |
| NCC | Nutanix Cluster Check | 健全性診断ツール |
| LCM | Life Cycle Manager | ソフト・ファームウェア更新管理 |
| PD | Protection Domain | スナップショット・レプリケーション管理単位 |
| OVS | Open vSwitch | AHV が使用する仮想スイッチ |
| RBAC | Role-Based Access Control | ロールベースのアクセス制御 |
| RPO | Recovery Point Objective | 目標復旧時点（どこまで戻るか） |
| RTO | Recovery Time Objective | 目標復旧時間（どれだけで戻るか） |

---

## よく出るポート番号

| ポート | 用途 |
|-------|------|
| 9440 | Prism（HTTPS） |
| 2049 | NFS（ストレージ通信） |
| 2100 | Stargate（CVMクラスタ内通信） |
| 2200 | CVM 間通信 |
| 9200 | Elasticsearch（メタデータ） |
| 8080 | Acropolis |

---

## トラブルシュート早見表

| 症状 | 最初に確認するもの |
|------|----------------|
| ストレージが遅い | キャッシュ使用率・Stargate ログ・ディスクエラー |
| VM が起動しない | CVM 状態・ストレージアクセス・AHV ホスト状態 |
| アラートが大量発生 | NCC 実行・ノード・ディスク状態確認 |
| Prism にアクセスできない | CVM の Prism サービス状態・ネットワーク疎通確認 |
| クラスタが縮退（Degraded） | ノード・CVM 障害確認→メンテナンスモード検討 |

---

## 重要なファイル・パス

| パス | 内容 |
|-----|------|
| `/home/nutanix/data/logs/` | CVM の全サービスログ |
| `/home/nutanix/data/logs/stargate.out` | ストレージI/Oログ |
| `/home/nutanix/data/logs/acropolis.out` | VM 管理ログ |
| `/etc/nutanix/cluster_config.json` | クラスタ設定ファイル |

---

## 学習リソース

| リソース | URL | 概要 |
|---------|-----|------|
| Nutanix Bible | https://www.nutanixbible.com/ | アーキテクチャの公式解説書 |
| Nutanix University | https://university.nutanix.com/ | 無料オンラインコース（要登録） |
| Nutanix Portal | https://portal.nutanix.com/ | ドキュメント・ダウンロード |
| Nutanix Community | https://community.nutanix.com/ | Q&A フォーラム |
| Test Drive | https://www.nutanix.com/test-drive | ハンズオン体験環境（無料） |
