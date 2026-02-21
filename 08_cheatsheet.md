# 08. 試験対策チートシート（NCP / 全般）

> このシートは覚えるべきキーワード・数値・コマンドを1ページにまとめたものです。
> 試験直前の最終確認や、実務での素早い参照用にご活用ください。

---

## コンポーネント早見表

| コンポーネント | 役割 | 重要度 | ひとこと補足 |
|-------------|------|:------:|------------|
| **AOS** | クラスタの基盤OS | ★★★ | CVM上で動作。ストレージ・管理・保護機能の中核 |
| **AHV** | ハイパーバイザー | ★★★ | KVMベース。AOS付属で無償 |
| **CVM** | コントローラVM | ★★★ | 各ノードに1台必須。ストレージI/O担当 |
| **Stargate** | ストレージI/Oフロントエンド | ★★★ | VMからの読み書きの入り口。CVM内プロセス |
| **Curator** | バックグラウンド最適化 | ★★★ | 重複排除・圧縮・EC・再複製を担当 |
| **Cassandra** | メタデータ管理 | ★★★ | ブロック位置情報を分散KVSで管理 |
| **Zookeeper** | クラスタ協調・設定管理 | ★★★ | リーダー選出・クラスタ設定の司令塔 |
| **Genesis** | サービス起動・監視 | ★★ | CVM上のプロセスを管理 |
| **Acropolis** | VMオーケストレーター | ★★ | AHVのVM・ネットワーク管理 |
| **Prism Element** | 単体クラスタ管理UI | ★★★ | ブラウザ経由。ポート9440 |
| **Prism Central** | マルチクラスタ管理UI | ★★★ | 複数クラスタ一元管理。追加機能の起点 |
| **LCM** | ライフサイクルマネージャー | ★★ | ソフト・ファームウェア更新管理 |
| **NCC** | クラスタ健全性チェックツール | ★★ | PASS/WARN/FAIL で結果出力 |

---

## RF（レプリケーションファクター）完全まとめ

| RF | データコピー数 | 耐障害ノード数 | 必要最小ノード | 用途 |
|----|:----------:|:----------:|:----------:|------|
| RF1 | 1（複製なし） | 0 | 1 | 開発・検証のみ |
| **RF2** | **2** | **1** | **3** | **本番環境標準** |
| RF3 | 3 | 2 | 5 | ミッションクリティカル |

**覚え方**: 最小ノード = RF × 1.5（RF2 → 3, RF3 → 5）

---

## ストレージ機能まとめ

| 機能 | タイミング | 向いているもの | 設定単位 |
|------|----------|--------------|---------|
| **インライン圧縮** | 書き込み時 | テキスト・ログ・DB | コンテナ |
| **ポスト圧縮** | バックグラウンド | 同上（CPU負荷分散優先） | コンテナ |
| **重複排除** | バックグラウンド | VDI・クローンVM多数 | コンテナ |
| **EC-X** | バックグラウンド | コールドデータ（容量節約） | コンテナ |
| **スナップショット** | 随時・スケジュール | 全般 | VM / vDisk |
| **Metro Avail.** | リアルタイム同期 | RPO=0が必要なシステム | Protection Domain |

**EC-Xの注意点**: ホットデータには使わない（再構成コストあり）

---

## Prism Central エディション比較

| 機能 | Starter | Pro | Ultimate |
|------|:------:|:---:|:-------:|
| マルチクラスタ管理 | ◎ | ◎ | ◎ |
| X-FIT（ML予測・異常検知） | ✗ | ◎ | ◎ |
| X-Play（自動アクション） | ✗ | ◎ | ◎ |
| Flow（マイクロセグメンテーション） | ✗ | ◎ | ◎ |
| Calm（IaC・アプリ自動化） | ✗ | ✗ | ◎ |

---

## 重要な略語・用語集

| 略語/用語 | 正式名称 | 意味と補足 |
|---------|---------|-----------|
| **HCI** | Hyper-Converged Infrastructure | サーバ・ストレージ・ネットワークを統合したインフラ |
| **DSF** | Distributed Storage Fabric | Nutanix の分散ストレージ基盤 |
| **CVM** | Controller Virtual Machine | ストレージI/O管理の常駐VM（各ノードに1台） |
| **RF** | Replication Factor | データ複製数（2 or 3） |
| **EC-X** | Erasure Coding | パリティ方式の冗長化（RF より容量効率が良い） |
| **NCC** | Nutanix Cluster Check | 健全性診断ツール。定期実行を推奨 |
| **LCM** | Life Cycle Manager | ソフト・FWの一元管理・更新ツール |
| **PD** | Protection Domain | スナップショット・レプリケーション管理グループ |
| **OVS** | Open vSwitch | AHV が採用するオープンソース仮想スイッチ |
| **RBAC** | Role-Based Access Control | ロール（役割）ベースのアクセス制御 |
| **RPO** | Recovery Point Objective | 目標復旧時点（どこまでデータが戻るか） |
| **RTO** | Recovery Time Objective | 目標復旧時間（どれだけで復旧するか） |
| **IPAM** | IP Address Management | Prism の Managed Network による IP 自動割り当て |
| **FSVM** | File Server VM | Nutanix Files を構成するファイルサーバーVM |
| **NDR** | Network Detection & Response | ネットワーク通信の脅威検知・対応 |
| **IaC** | Infrastructure as Code | インフラ構成をコードで定義・管理（Calm が対応） |
| **VDI** | Virtual Desktop Infrastructure | 仮想デスクトップ環境。重複排除の効果大 |

---

## 重要なポート番号

| ポート | 用途 | プロトコル |
|-------|------|---------|
| **9440** | Prism Element / Prism Central（管理UI） | HTTPS |
| **22** | SSH（CVM / AHVホストへのアクセス） | TCP |
| **2049** | NFS（内部ストレージ通信） | TCP/UDP |
| **2100** | Stargate間通信（クラスタ内） | TCP |
| **2200** | CVM間通信（クラスタ管理） | TCP |
| **8080** | Acropolis サービス | TCP |
| **9200** | Elasticsearch（メタデータ検索） | TCP |
| **445** | SMB（Nutanix Files） | TCP |

---

## よく使う CLI コマンド早見表

### クラスタ管理

```bash
cluster status              # クラスタ状態確認
cluster start               # クラスタ起動
cluster stop                # クラスタ停止（計画停電前）
genesis stop ; cluster start  # CVM サービス全体の再起動
```

### NCC ヘルスチェック

```bash
ncc health_checks run_all                          # 全チェック実行
ncc health_checks hardware_checks run              # ハードウェアのみ
ncc health_checks hardware_checks disk_checks run  # ディスクのみ
ncc health_checks network_checks run               # ネットワークのみ
```

### NCLI（よく使うもの）

```bash
ncli sp ls              # ストレージプール一覧
ncli ctr ls             # ストレージコンテナ一覧
ncli vm ls              # VM 一覧
ncli host ls            # ノード一覧
ncli alerts ls          # 未解消アラート一覧
ncli snapshot ls        # スナップショット一覧
ncli cluster get-redundancy-state  # 冗長性状態確認
```

### ログ確認

```bash
# ログディレクトリ
ls /home/nutanix/data/logs/

# 主要ログのリアルタイム確認
tail -f /home/nutanix/data/logs/stargate.out
tail -f /home/nutanix/data/logs/acropolis.out

# エラーを絞り込む
grep -i error /home/nutanix/data/logs/stargate.out | tail -50
```

---

## トラブルシュート早見表

| 症状 | 最初に確認するもの | 参照コマンド/場所 |
|------|----------------|---------------|
| ストレージI/Oが遅い | Stargatelog・キャッシュ使用率・ディスクエラー | `tail -f stargate.out` |
| VMが起動しない | CVMの状態・ストレージアクセス・AHVホスト状態 | `virsh list --all` |
| アラートが多発 | NCC実行・ノード/ディスク状態 | `ncc health_checks run_all` |
| Prismにアクセス不可 | Prismサービス状態・ネットワーク疎通 | `genesis stop prism` / `cluster start` |
| クラスタが縮退状態 | ノード/CVM障害確認・冗長性状態 | `ncli cluster get-redundancy-state` |
| ストレージ残量不足 | スナップショット削除・VM整理・拡張計画 | Prism Storage ダッシュボード |

---

## 覚えておくべき数値・しきい値

| 項目 | 値 |
|------|-----|
| Prism のポート番号 | **9440** |
| SSH のデフォルトポート | **22** |
| Metro Availability のサイト間最大遅延 | **5ms 以内** |
| RF2 の最小ノード数 | **3** |
| RF3 の最小ノード数 | **5** |
| ストレージ使用率の警告ライン | **75%** |
| ストレージ使用率の緊急ライン | **90%** |
| Nutanix Files の最小 FSVM 数 | **3** |

---

## 学習リソース

| リソース | URL | 特徴 |
|---------|-----|------|
| **Nutanix Bible** | https://www.nutanixbible.com/ | アーキテクチャの公式解説書。無料・詳細 |
| **Nutanix University** | https://university.nutanix.com/ | 無料オンラインコース。登録必要 |
| **Nutanix Portal** | https://portal.nutanix.com/ | 公式ドキュメント・製品ダウンロード |
| **Nutanix Community** | https://community.nutanix.com/ | Q&Aフォーラム。実務的な質問に強い |
| **Test Drive** | https://www.nutanix.com/test-drive | Nutanix 環境を無料でハンズオン体験 |
| **NCP 試験情報** | https://www.nutanix.com/support-services/training-certification | 試験概要・学習ガイド |
