# 05. ネットワーク

## 5-1. Nutanix のネットワーク構成概要

```
物理スイッチ（ToR: Top of Rack）
    │ 10/25GbE Uplink
    │
┌───┴─────────────────────┐
│        各ノード           │
│  ┌─────────────────────┐ │
│  │   AHV ホスト         │ │
│  │  ┌───────────────┐  │ │
│  │  │  仮想スイッチ   │  │ │
│  │  │（Open vSwitch）│  │ │
│  │  └──┬────┬────┬──┘  │ │
│  │   CVM  VM1  VM2     │ │
│  └─────────────────────┘ │
└─────────────────────────┘
```

---

## 5-2. 仮想スイッチ（Open vSwitch）

| 項目 | 内容 |
|------|------|
| 実装 | AHV は Open vSwitch（OVS）を採用 |
| 管理 | Prism Element の Network メニューから設定 |
| ボンディング | 複数の物理 NIC を束ねて冗長化・帯域拡張 |

### ボンディングモード

| モード | 説明 |
|-------|------|
| Active-Backup | 1本のみ使用、障害時に切り替え（シンプル・推奨デフォルト） |
| Balance-SLB | 送信側のロードバランシング（スイッチ設定不要） |
| LACP（802.3ad） | スイッチ側で LACP 設定必要。最大帯域幅を活用 |

---

## 5-3. VLAN 設定

- Prism から**仮想ネットワーク（vNIC に割り当てる VLAN）**を作成
- VM 作成時に該当の仮想ネットワークを NIC に指定するだけで VLAN を割り当て
- **VLAN 0** = 管理ネットワーク（デフォルト）

```
Prism Network 設定例
├── Management   VLAN 0     (CVM / Hypervisor 管理)
├── Production   VLAN 100   (本番 VM)
├── DMZ          VLAN 200   (外部公開 VM)
└── Backup       VLAN 300   (バックアップトラフィック)
```

---

## 5-4. IP アドレス管理（IPAM）

| 機能 | 説明 |
|------|------|
| Managed Network | Prism が DHCP サーバとして動作し、IP を自動割り当て |
| Unmanaged Network | 外部 DHCP や手動での IP 管理 |
| IP Pool | Managed Network で割り当て可能な IP アドレス範囲を定義 |

---

## 5-5. Flow（マイクロセグメンテーション）

> **前提**: Prism Central が必要（AHV 専用機能）

### Flow とは

- VM 間の通信をポリシーで制御する**ソフトウェア定義のファイアウォール**
- 物理ファイアウォールを追加せずに VM 単位・カテゴリ単位でトラフィックを制御

### 主要コンセプト

| 用語 | 説明 |
|------|------|
| Security Policy | 通信を許可/拒否するルールセット |
| Category | VM にタグ付けするラベル（例: `AppType: Web`, `Env: Prod`） |
| Application Security Policy | アプリ層（Web / App / DB）でポリシーを定義 |
| Quarantine | 感染 VM を即座に隔離（他 VM への影響を遮断） |

### Flow の動作モード

| モード | 説明 |
|-------|------|
| Monitor（監視）モード | ポリシー違反を検出するがブロックしない（学習期間用） |
| Apply（適用）モード | ポリシーに違反するトラフィックをブロック |

---

## 5-6. よくある構成パターン

### 2-NIC 構成（最小冗長）

```
NIC1（管理/ストレージ） → 管理スイッチ
NIC2（VM 用トラフィック） → アクセス/トランクスイッチ
```

### 4-NIC 構成（推奨本番）

```
NIC1 + NIC2（LACP/Bond） → 管理・CVM・ストレージ用
NIC3 + NIC4（LACP/Bond） → VM 用トラフィック
```

---

## 確認問題

1. AHV で使用する仮想スイッチの名称は？
2. Flow のカテゴリ（Category）とは何か？
3. Flow の Quarantine 機能の目的を説明してください。

<details>
<summary>解答</summary>

1. Open vSwitch（OVS）
2. VM にタグ付けするラベル。ポリシーをカテゴリ単位で適用できる（例: AppType: Web）
3. 感染・侵害された VM を即座に隔離し、他の VM へのウイルスや攻撃の拡散を防ぐ

</details>
