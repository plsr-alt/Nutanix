# 02. AOS / AHV

## 2-1. AOS（Acropolis Operating System）

| 項目 | 内容 |
|------|------|
| 役割 | Nutanix クラスタの基盤 OS（各ノードの CVM 上で動作） |
| ベース | CentOS / Linux |
| 管理 | Prism または CLI（NCLI / SSH） |
| アップグレード | LCM（Life Cycle Manager）でオンラインアップグレード可能 |

### AOS の主要機能

| 機能 | 説明 |
|------|------|
| 分散ストレージ（DSF） | ノード間でストレージを統合・分散管理 |
| スナップショット | VM/vDisk 単位でのスナップショット（変更差分のみ保存） |
| レプリケーション | サイト間の非同期/同期レプリケーション |
| 自己修復 | ノード障害時にデータを自動で再複製 |
| QoS | Storage I/O の優先度制御 |

---

## 2-2. AHV（Acropolis Hypervisor）

| 項目 | 内容 |
|------|------|
| 役割 | Nutanix 純正の仮想化ハイパーバイザー |
| ベース | KVM（Kernel-based Virtual Machine）+ QEMU |
| ライセンス | AOS ライセンスに含まれる（追加費用なし） |
| 管理 | Prism Element / Prism Central |

### AHV vs 他ハイパーバイザー

| 比較項目 | AHV | VMware vSphere | Hyper-V |
|---------|-----|---------------|---------|
| ライセンス費 | 無償（AOS含む） | 有償 | Windows 含む |
| Nutanix との親和性 | 最高（ネイティブ） | サポート済み | サポート済み |
| Live Migration | ◎ | ◎（vMotion） | ◎ |
| クラスタHA | ◎（内蔵） | ◎（vHA） | ◎ |
| マイクロセグメンテーション | Flow（AHV専用機能） | NSX | SDN |

### AHV の主要機能

| 機能 | 説明 |
|------|------|
| Live Migration | VM を無停止でノード間移動 |
| HA（High Availability） | ノード障害時に VM を他ノードで自動再起動 |
| DRS（動的リソース分散） | ※AHV は Prism Central の「Acropolis DRS」で実現 |
| スナップショット連携 | AOS の分散スナップショットと統合 |

---

## 2-3. VM 管理基礎

### VM 作成の流れ（Prism Element）

```
Prism Element
 └── VM メニュー
      └── 「+ Create VM」
           ├── 名前 / vCPU / メモリ指定
           ├── ディスク追加（Image or Empty disk）
           ├── NIC 追加（ネットワーク選択）
           └── 保存 → Power On
```

### vDisk とイメージ

| 用語 | 説明 |
|------|------|
| vDisk | VM に接続する仮想ディスク。DSF 上に分散保存される |
| Image | OS インストール用 ISO や qcow2 イメージ。Image Service で管理 |
| Clone | vDisk を完全複製（フルクローン）または差分複製（リンククローン） |

---

## 2-4. アップグレード（LCM）

```
LCM（Life Cycle Manager）
├── AOS アップグレード
├── AHV アップグレード
├── Firmware（BIOS / NIC / SSD）
└── Prism Central アップグレード
```

- **ローリングアップグレード**: ノードを1台ずつ順番に更新 → VM 無停止
- 手順: LCM → 「Perform Inventory」→ 対象選択 → 「Update」

---

## 確認問題

1. AHV のベースとなっているオープンソース仮想化技術は？
2. AHV のライセンスコストはどうなっているか？
3. ノード障害時に VM を他ノードで自動再起動する機能は？

<details>
<summary>解答</summary>

1. KVM（Kernel-based Virtual Machine）
2. AOS ライセンスに含まれており追加費用なし
3. HA（High Availability）

</details>
