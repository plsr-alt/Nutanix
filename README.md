# Nutanix 学習教材

Nutanix の基礎から実践・試験対策まで、初心者でも理解できるように体系的にまとめた学習リポジトリです。

---

## 目次

| # | ファイル | 内容 | 対象レベル |
|---|---------|------|-----------|
| 01 | [アーキテクチャ概要](01_architecture.md) | HCI の概念・クラスタ構成・CVM・RF・データローカリティ | 入門 |
| 02 | [AOS / AHV](02_aos_ahv.md) | Nutanix の基盤OS・ハイパーバイザー・VM管理・アップグレード | 入門〜基礎 |
| 03 | [Prism 管理UI](03_prism.md) | Prism Element / Central の機能・Calm・X-Play・認証管理 | 基礎 |
| 04 | [ストレージ（DSF）](04_storage.md) | 分散ストレージ・圧縮・重複排除・スナップショット・DR | 基礎〜応用 |
| 05 | [ネットワーク](05_network.md) | 仮想スイッチ・VLAN・IPAM・Flowマイクロセグメンテーション | 基礎〜応用 |
| 06 | [主要製品・サービス](06_products.md) | Calm・Files・Objects・NDB・Move・Leap の役割と使い方 | 応用 |
| 07 | [運用・トラブルシューティング](07_operations.md) | 日常監視・NCC・障害対応・CLIコマンド集 | 実務 |
| 08 | [試験対策チートシート](08_cheatsheet.md) | NCP 等の試験向けキーワード・数値・コマンド一覧 | 全般 |

---

## 推奨学習順

### ステップ1：Nutanix って何？（01〜02章）

まずはNutanixの全体像と基本構成を理解します。

```
01_architecture.md → 02_aos_ahv.md
```

- 「なぜ Nutanix を使うのか」の理由がわかる
- HCI・クラスタ・CVM の概念が理解できる
- AOS と AHV の役割がわかる

### ステップ2：どう管理するの？（03章）

```
03_prism.md
```

- Prism の操作方法・各メニューの役割がわかる
- Prism Element と Prism Central の違いが理解できる

### ステップ3：インフラを深く理解する（04〜05章）

```
04_storage.md → 05_network.md
```

- ストレージの仕組み・データ保護機能が理解できる
- ネットワーク設計・セキュリティ機能が理解できる

### ステップ4：製品・実務（06〜07章）

```
06_products.md → 07_operations.md
```

- 周辺製品（Calm・Files等）の使いどころがわかる
- 実際の運用・障害対応ができるようになる

### ステップ5：試験対策（08章）

```
08_cheatsheet.md
```

- 試験直前の最終確認
- 実務での素早いリファレンス

---

## 各章の学習内容と確認問題

各章の末尾に「**確認問題**」（解答付き）を用意しています。
読んだだけで終わらず、問題を解いて理解度を確認してください。

---

## 参考リソース

| リソース | URL | 特徴 |
|---------|-----|------|
| **Nutanix Bible** | https://www.nutanixbible.com/ | Nutanix アーキテクチャの公式解説書。無料 |
| **Nutanix University** | https://university.nutanix.com/ | 無料オンラインコース（要登録） |
| **Nutanix Test Drive** | https://www.nutanix.com/test-drive | 実機環境でハンズオン体験（無料） |
| **Nutanix Community** | https://community.nutanix.com/ | Q&Aフォーラム。実務的な質問に強い |
| **NCP 試験情報** | https://www.nutanix.com/support-services/training-certification | 認定試験の詳細 |
