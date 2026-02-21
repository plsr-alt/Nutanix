# 07. 運用・トラブルシューティング

---

## はじめに

Nutanix の日常運用の基本は「**Prism のダッシュボードでアラートがないことを確認する**」ことです。
多くの処理（データ修復・最適化・アップグレード等）は自動で行われますが、
人が対処すべきアラートや障害も発生します。この章では日常監視から障害対応までを体系的にまとめます。

---

## 7-1. 日常監視のポイント

### 確認すべき指標と目安

| 確認項目 | 確認場所 | 正常の目安 | 要注意の目安 |
|---------|---------|-----------|------------|
| **アラート数** | Prism Home ダッシュボード | 0件 | CRITICAL が1件でもある |
| **CPU 使用率** | Analysis > CPU | 平均 80% 以下 | 継続して 90% 超 |
| **メモリ使用率** | Analysis > Memory | 平均 85% 以下 | 継続して 90% 超 |
| **ストレージ使用率** | Storage ダッシュボード | 70% 以下 | 75% 以上（拡張を検討） |
| **ノード状態** | Hardware メニュー | すべて Normal | Degraded / Offline |
| **ディスク状態** | Hardware > Disk 一覧 | すべて Normal | Warning / Error がある |
| **クラスタ冗長性** | Home ダッシュボード | 冗長性あり（Redundancy Factor 維持） | 冗長性が低下している |

### 監視のルーティン（例）

```
【朝の日次確認（5分）】
  1. Prism にログイン
  2. ホームダッシュボードでアラートを確認
  3. Hardware でノード・ディスクの状態を確認
  4. ストレージ使用率を確認
  5. 問題なければ OK

【週次確認（15分）】
  1. 上記 + パフォーマンストレンドを確認（Analysis）
  2. スナップショットが正常に取得されているか確認
  3. レプリケーションが遅延なく完了しているか確認
  4. LCM で更新が必要なコンポーネントがないか確認
```

---

## 7-2. NCC（Nutanix Cluster Check）

### NCC とは何か？

NCC は Nutanix クラスタの**健全性を自動チェックするツール**です。
ハードウェア・ソフトウェア・設定の問題を自動検出し、PASS / WARN / FAIL で結果を返します。

> **例え話**：クルマの車検に相当します。
> 多くのチェック項目を一括で確認し、問題箇所をレポートしてくれます。

### NCC の実行方法

**方法1: Prism Element から実行（GUI）**

```
Prism Element
  └── Home > Health（または Alerts メニュー）
       └── 「Run NCC」ボタンをクリック
            → 数分後に結果が表示される
```

**方法2: CVM 上で SSH 実行（CLI）**

```bash
# 1. CVM に SSH でログイン
ssh nutanix@<CVM の IP アドレス>
# パスワードはクラスタのデフォルトパスワード（初期: nutanix/4u）

# 2. NCC 全チェックを実行
ncc health_checks run_all

# 3. 特定のカテゴリのみ実行する場合（例：ハードウェアのみ）
ncc health_checks hardware_checks run

# 4. 特定のチェックのみ実行（例：ディスクチェック）
ncc health_checks hardware_checks disk_checks run

# 5. 結果を HTML ファイルで保存（見やすい）
ncc health_checks run_all --output-format html > /tmp/ncc_result.html
```

### NCC の結果の見方

| 判定 | 意味 | 対応 |
|------|------|------|
| **PASS** | 問題なし | 対応不要 |
| **WARN** | 注意が必要 | 早めに確認・対処 |
| **FAIL** | 問題あり | 即対応が必要 |
| **INFO** | 情報通知 | 確認のみ |

```
NCC 実行結果の例:
Executing Health Check: disk_smart_check ... PASS
Executing Health Check: cvm_memory_check ... WARN（メモリが閾値に近い）
Executing Health Check: metadata_ring_check ... PASS
Executing Health Check: disk_online_check ... FAIL（ディスク1台がオフライン）
                                               ↑ 即対応が必要
```

---

## 7-3. ログの場所と見方

### 主要ログファイル（CVM 上）

すべてのログは CVM にSSHログインした後に確認します。

| サービス | ログファイルパス | 何がわかるか |
|---------|----------------|------------|
| **Stargate** | `/home/nutanix/data/logs/stargate.out` | ストレージI/Oエラー・パフォーマンス問題 |
| **Curator** | `/home/nutanix/data/logs/curator.out` | 重複排除・圧縮・データ再配置の状況 |
| **Prism** | `/home/nutanix/data/logs/prism_gateway.out` | GUI/APIアクセスログ・操作履歴 |
| **Acropolis** | `/home/nutanix/data/logs/acropolis.out` | VM操作（起動・停止・移行）のログ |
| **Genesis** | `/home/nutanix/data/logs/genesis.out` | CVM起動・サービス管理ログ |
| **Zookeeper** | `/home/nutanix/data/logs/zookeeper.out` | クラスタ設定・協調ログ |

### ログの確認コマンド

```bash
# ログのリアルタイム監視（tail -f に相当）
tail -f /home/nutanix/data/logs/stargate.out

# エラーキーワードで絞り込む
grep -i error /home/nutanix/data/logs/stargate.out | tail -50

# 最新100行を表示
tail -100 /home/nutanix/data/logs/acropolis.out
```

---

## 7-4. よくある障害と対処手順

### 障害1: ディスク障害

**症状**: Prism の Hardware メニューでディスクが Error または Warning になっている

```
【対処手順】

ステップ1: 詳細確認
  Prism > Hardware > Disk 一覧で障害ディスクを確認
  └── NCC を実行: ncc health_checks hardware_checks disk_checks run

ステップ2: ノードをメンテナンスモードへ
  Prism > Hardware > ノード選択 > 「Enter Maintenance Mode」
  └── Live Migration で VM が他ノードへ自動移動するのを確認

ステップ3: サポートへ連絡・交換
  Nutanix サポート（純正NX）またはハードウェアベンダーへ連絡
  └── 必要に応じて RMA（交換）申請

ステップ4: ディスク交換後の確認
  交換後、Prism で自動的にディスクが認識されるのを確認
  └── Curator がバックグラウンドでデータの再複製を開始する
  └── 再複製完了まで時間がかかるので進捗を確認（数時間〜）

ステップ5: メンテナンスモード解除
  Prism > Hardware > ノード選択 > 「Exit Maintenance Mode」
```

### 障害2: CVM が起動しない

**症状**: 特定ノードの CVM にSSH接続できない、または Prism でノードが Degraded になっている

```
【対処手順】

ステップ1: ハイパーバイザーに直接SSH接続
  ssh root@<ノードのAHV IPアドレス>
  # AHVのデフォルトSSHポートは22

ステップ2: CVM の状態確認
  # CVM のVM一覧を確認
  virsh list --all
  # 出力例:
  #  Id  Name               State
  #  1   NTNX-CVM           running  ← これが CVM
  #  -   NTNX-CVM           shut off ← 停止している場合

ステップ3: CVM を起動
  # CVM が shutdown の場合
  virsh start NTNX-CVM

ステップ4: CVM の起動確認
  # しばらく待ってから CVM に SSH でアクセス
  ssh nutanix@<CVM IP>
  # 接続できたらクラスタの状態を確認
  cluster status

ステップ5: CVM が起動しない場合
  Nutanix サポートに連絡
```

### 障害3: ノード全体が障害（ハードウェア故障）

**症状**: ノードへのアクセスが完全に失われている

```
【RF2 環境での影響確認】
  RF2 = 1ノード故障まで許容
  → データは失われていない（他のノードに複製がある）
  → ただし冗長性が低下した状態（さらに1台壊れるとデータロスの可能性）

【対処手順】

ステップ1: アラート確認と影響範囲の把握
  Prism でアラートを確認
  └── 失われた VM の一覧を確認（HA で他ノードへ再起動されているはず）

ステップ2: HA 動作の確認
  Prism > VM 一覧で、該当ノードにいた VM が他ノードで起動しているか確認

ステップ3: 物理的な確認
  ノードのLED・電源・NIC の状態を物理的に確認
  └── 電源を再投入して復旧を試みる

ステップ4: 復旧しない場合
  Nutanix サポートへ連絡し、ノード修理または交換
  └── 修理完了後、クラスタに再参加させてデータを再複製

⚠ 注意: RF2 環境でノード障害中にさらに別ノードが壊れると
         データロスが発生する可能性があります。
         早急な修理と冗長性の回復を優先してください。
```

### 障害4: ストレージ残量不足

**症状**: Prism でストレージ使用率が 75% を超えている、または「Storage Critical」アラートが出ている

```
【緊急度別の対処】

使用率 75-85%: 計画的に対処
  1. 不要なスナップショットを削除
     Prism > Data Protection > スナップショット一覧で古いものを削除
  2. 不要な VM・vDisk を削除
  3. 圧縮・重複排除の有効化を検討
  4. ノード追加の計画を立てる

使用率 85-95%: 早急に対処
  上記 + ノード追加の手配を即開始

使用率 95%以上: 緊急対応
  1. 上記をすべて実施
  2. 追加ノードが来るまでの暫定措置として
     不要な VM・データを別環境に移動または削除
  ⚠ このレベルになると VM の書き込みが失敗し始める可能性あり
```

### 障害5: Prism にアクセスできない

**症状**: `https://クラスタIP:9440` にブラウザでアクセスできない

```
【原因の切り分け】

確認1: ネットワーク疎通確認
  ping <クラスタIP>  ← 応答があればネットワークは正常

確認2: 直接 CVM にアクセス
  ssh nutanix@<CVM IP>
  # 接続できたら Prism サービスの問題

確認3: Prism サービスの状態確認
  ssh nutanix@<CVM IP>
  # Prism サービスを確認・再起動
  genesis stop prism
  genesis start prism
  # または全サービスの再起動
  genesis stop ; cluster start

確認4: 特定 CVM の問題かクラスタ全体の問題か確認
  別の CVM IP にアクセスを試みる
  （クラスタ仮想IP が使えない場合、各CVM個別IPでアクセス）
```

---

## 7-5. メンテナンスモードの操作

### メンテナンスモードとは？

ノードのハードウェアメンテナンス（ディスク交換・サーバー移動等）を行う前に、
そのノードの**VM を安全に他ノードへ退避させる**機能です。

```
【メンテナンスモードの流れ】

「Enter Maintenance Mode」を実行
   ↓
VM を Live Migration で他ノードへ退避（自動）
   ↓
ノードが「Maintenance Mode」に変わる
   ↓
安全にハードウェア作業が可能
   ↓
作業完了 → 「Exit Maintenance Mode」
   ↓
VM が自動的に戻る（または手動で Live Migration）
```

### Prism での操作手順

```
Prism Element
  └── Hardware メニュー
       └── 対象ノードをクリック
            └── 「Enter Maintenance Mode」ボタン
                 ├── Live Migration（無停止）or 電源OFF のどちらかを選択
                 └── 「Submit」
```

---

## 7-6. よく使う CLI コマンド集

### クラスタ管理

```bash
# クラスタ全体のサービス状態確認（各ノードの状態が表示される）
cluster status

# クラスタの起動（全CVM停止後に再起動する場合）
cluster start

# クラスタの停止（計画停電などの前に実施）
cluster stop

# CVM の全サービスを再起動（問題発生時のリセット）
genesis stop ; cluster start
```

### NCLI（Nutanix CLI）— リソース確認

```bash
# NCLI に入る
ncli

# または直接コマンドを実行
ncli <サブコマンド>

# --- ストレージ関連 ---
# ストレージプール一覧
ncli sp ls

# ストレージコンテナ一覧
ncli ctr ls

# --- VM 関連 ---
# VM 一覧（名前・状態・割り当てノードが表示）
ncli vm ls

# 特定の VM 情報
ncli vm ls name=<VM名>

# --- ノード関連 ---
# ノード一覧（ノードIP・ハイパーバイザー情報）
ncli host ls

# --- アラート関連 ---
# 未解消アラート一覧
ncli alerts ls

# アラートを解消（Alert ID を指定）
ncli alerts resolve id=<AlertID>

# --- スナップショット関連 ---
# スナップショット一覧
ncli snapshot ls

# スナップショットを削除
ncli snapshot delete snapshot-id=<SnapshotID>
```

### よく使うトラブルシュートコマンド

```bash
# クラスタの冗長性状態確認（RF が維持されているか）
ncli cluster get-redundancy-state

# ノードの詳細情報（CPU・メモリ・ディスク使用量）
ncli host info id=<HostID>

# Curator のジョブ状態確認（データ再配置・修復の進捗）
ncli cluster get-tasks type=CuratorJob

# NCC を特定チェックだけ実行
ncc health_checks hardware_checks disk_checks run
ncc health_checks network_checks run
ncc health_checks cvm_checks run
```

---

## 確認問題

1. ストレージ使用率が何%を超えたら拡張を検討し始めるべきですか？
2. NCC を CVM の SSH コマンドで全チェック実行するコマンドを答えてください。
3. ノードをメンテナンスモードに入れると VM はどうなりますか？
4. RF2 環境でノード1台が故障した場合、データは失われますか？また、この状態でさらに1台故障したらどうなりますか？
5. CVM の全サービスを再起動するコマンドを答えてください。

<details>
<summary>解答</summary>

1. 75%を超えたら拡張を検討し始める（85%以上は早急に対処、95%以上は緊急対応が必要）
2. `ncc health_checks run_all`
3. Live Migration によって他の正常なノードへ自動的に移動する（VMは無停止で継続稼働）
4. データは失われない（もう1台のコピーが残っている）。しかし冗長性が低下した状態（RF2の冗長性ゼロ）なので、さらに1台故障するとデータロスが発生する可能性がある。
5. `genesis stop ; cluster start`

</details>
