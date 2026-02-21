# 07. 運用・トラブルシューティング

## 7-1. 日常監視ポイント

| 確認項目 | 場所 | 目安 |
|---------|------|------|
| クラスタ全体の健全性 | Prism Home ダッシュボード | アラートが 0 件 |
| CPU 使用率 | Analysis > CPU | 常時 80%以下 |
| メモリ使用率 | Analysis > Memory | 常時 85%以下 |
| ストレージ使用率 | Storage ダッシュボード | 70〜75% 以下（超えたら拡張検討） |
| ノード状態 | Hardware メニュー | 全ノード Normal |
| ディスク状態 | Hardware > Disk | Error / Warning がないこと |

---

## 7-2. NCC（Nutanix Cluster Check）

| 項目 | 内容 |
|------|------|
| 役割 | クラスタの健全性を自動チェックするツール |
| 実行方法 | Prism GUI / SSH（CVM）から実行 |
| 出力 | PASS / WARN / FAIL / INFO の形式でチェック結果を表示 |

### NCC の実行（SSH）

```bash
# CVM に SSH ログイン
ssh nutanix@<CVM_IP>

# NCC 全チェック実行
ncc health_checks run_all

# 特定チェックのみ実行
ncc health_checks hardware_checks disk_checks run

# 結果を HTML で出力
ncc health_checks run_all --output-format html > /tmp/ncc_result.html
```

---

## 7-3. ログの場所

| ログ | パス（CVM 上） | 内容 |
|------|--------------|------|
| Stargate ログ | `/home/nutanix/data/logs/stargate.out` | ストレージI/Oエラー |
| Curator ログ | `/home/nutanix/data/logs/curator.out` | バックグラウンド処理 |
| Prism ログ | `/home/nutanix/data/logs/prism_gateway.out` | UI/APIアクセスログ |
| Acropolis ログ | `/home/nutanix/data/logs/acropolis.out` | VM管理ログ |
| Genesis ログ | `/home/nutanix/data/logs/genesis.out` | クラスタ起動・CVM管理 |
| Zookeeper ログ | `/home/nutanix/data/logs/zookeeper.out` | クラスタ設定・協調 |

---

## 7-4. よくある障害と対処

### ディスク障害

```
1. Prism Hardware メニューでエラーディスクを確認
2. NCC で disk_checks を実行して詳細確認
3. 該当ノードをメンテナンスモードへ（VM を他ノードへ退避）
4. Nutanix サポートへ RMA 申請（純正ハードの場合）
5. ディスク交換後、自動リビルドを確認（Curator が再複製）
```

### CVM ダウン

```
1. 対象ノードの CVM IP に SSH でアクセス不可を確認
2. ハイパーバイザーに SSH でログインし CVM VM の状態確認
3. CVM を再起動:
   # AHV の場合
   virsh list --all  # CVM の VM ID 確認
   virsh start <CVMID>
4. CVM 起動後、クラスタへの参加を確認
   ssh nutanix@<CVM_IP>
   cluster status
```

### ノード障害

```
1. Prism でアラートを確認（ノードが Degraded / Offline）
2. 物理的な電源・ネットワーク接続を確認
3. 故障が確定したらノードを削除して縮退運転
   ※ RF2 の場合は1ノード障害まで許容（データ損失なし）
4. 修理 or 交換後、クラスタに再追加
```

### ストレージ残量不足

```
1. Prism Storage でコンテナ使用率を確認
2. 不要スナップショットの削除
3. 重複排除・圧縮の有効化検討
4. ノード追加（スケールアウト）または既存ノードへのディスク追加
```

---

## 7-5. メンテナンスモード

| 目的 | 操作 |
|------|------|
| ノードをメンテナンスモードへ | Prism > Hardware > ノード選択 > 「Enter Maintenance Mode」 |
| VM の退避方法 | Live Migration（AHV）または vMotion（vSphere）で自動退避 |
| メンテナンス解除 | 「Exit Maintenance Mode」→ VM が自動で戻る |

---

## 7-6. よく使う CLI コマンド（CVM）

```bash
# クラスタ全体のサービス状態確認
cluster status

# クラスタの起動・停止
cluster start
cluster stop

# CVM の Nutanix サービス再起動
genesis stop ; cluster start

# ストレージプールの確認（NCLI）
ncli sp ls

# VM 一覧（NCLI）
ncli vm ls

# ノード一覧
ncli host ls

# アラート一覧
ncli alerts ls
```

---

## 確認問題

1. NCC を CVM 上で全チェック実行するコマンドは？
2. Stargate ログのパスを答えてください。
3. ノードをメンテナンスモードにする際に VM はどうなるか？

<details>
<summary>解答</summary>

1. `ncc health_checks run_all`
2. `/home/nutanix/data/logs/stargate.out`
3. Live Migration（または vMotion）により他の正常ノードへ自動的に移動（VM は無停止）

</details>
