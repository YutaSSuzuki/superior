# Project Documentation

## Purpose

`superior` は、自宅サーバーとIT技術の自己学習環境を兼ねる。このリポジトリでは、ホストの構成、VMの作り方、運用手順、設計を決めた理由、検証結果を管理する。構想はCodexと検討し、合意した判断とその理由を文書に残す。作業後は、実行した手順と実際に確認できた結果を追記する。

アプリの開発はアプリごとのリポジトリで行う。ホストとの責任分担は [ADR 0002](adr/0002-repository-boundaries.md) に記録する。

## Current Goal

手元のPCから検証VM `lab-01` にSSHで入り、Kafkaでメッセージを送受信する。別の環境でも手順どおりに再現できた時点を最初の区切りとする。

## Current Status

実機の確認結果は [現在の構成](architecture/current-state.md)、着手時は [検証環境の構築手順](operations/runbook.md) を参照する。仮想化基盤の方針は [ADR 0001](adr/0001-kvm-on-ubuntu.md)、作業の順序は [現在のロードマップ](roadmap/current-roadmap.md) に記録する。

## How To Read This Documentation

初めて読む場合は、以下の順番で確認する。

1. [Documentation Policy](documentation-policy.md)
2. [Roadmap](roadmap/index.md)
3. [Architecture](architecture/index.md)
4. [API](api/index.md)
5. [Database](database/index.md)
6. [Operations](operations/index.md)
7. [Performance](performance/index.md)
8. [ADR](adr/index.md)
9. [Proposals](proposals/index.md)
10. [Changelog](changelog/index.md)

API や DB を持たないプロジェクトでは、該当カテゴリの `index.md` に「このプロジェクトでは使用しない」と書く。

## Documentation Map

この図は、ドキュメント間の読み進め方を表す。プロジェクトに合わせて更新する。

```mermaid
flowchart TD
    A[docs/index.md] --> B[documentation-policy.md]
    A --> C[roadmap/index.md]
    A --> D[architecture/index.md]
    D --> E[api/index.md]
    D --> F[database/index.md]
    D --> G[operations/index.md]
    D --> H[performance/index.md]
    C --> I[proposals/index.md]
    D --> J[adr/index.md]
    A --> K[changelog/index.md]
```

## Main Documents

| Document | Purpose |
| --- | --- |
| [Documentation Policy](documentation-policy.md) | ドキュメント運用ルール |
| [Roadmap](roadmap/index.md) | 現在の開発状況と次にやること |
| [Architecture](architecture/index.md) | 現在のシステム構成 |
| [API](api/index.md) | 現在の API 仕様 |
| [Database](database/index.md) | 現在の DB 構造 |
| [Operations](operations/index.md) | 実行、デプロイ、監視、障害対応の手順 |
| [Performance](performance/index.md) | 性能設計、性能試験、ボトルネック分析 |
| [ADR](adr/index.md) | 確定した設計判断の履歴 |
| [Proposals](proposals/index.md) | 実装前の変更案 |
| [Changelog](changelog/index.md) | 実施済み変更履歴 |

## AI Update Rule

AI が作業する場合は、`.agents/skills/docs-as-code-developer/` のルールに従う。

初回、再開時、現在状態が曖昧な場合はこのファイルから読み始める。会話が続いていて文脈が明確な場合は、必要最小限の関連資料だけを読む。

作業後は、変更内容に応じて以下を更新する。

| Change | Update |
| --- | --- |
| システム構成変更 | `architecture/` |
| API 変更 | `api/` |
| DB 変更 | `database/` |
| 実行・運用手順変更 | `operations/` |
| 性能検証・性能改善 | `performance/` |
| 設計判断 | `adr/` |
| 未実装の構想 | `proposals/` |
| 開発状況 | `roadmap/` |
| 実施済み変更 | `changelog/` |

Current State 文書には現在の状態だけを書く。過去の判断は ADR、未実装の構想は Proposal、実施済み変更は Changelog に分ける。

## Reading Scope

AI は毎回すべての資料を読む必要はない。

| Scope | When | Read |
| --- | --- | --- |
| Full Orientation | 新しい作業、再開、広範囲変更、現在状態が不明な場合 | このファイル、運用方針、Roadmap、関連カテゴリの `index.md`、必要な Current State |
| Focused Read | 会話が続いており、対象カテゴリが明確な場合 | 関連カテゴリの `index.md`、直接関係する資料、直接関係するコード |
| Minimal Read | 小さな修正、対象ファイルが明確な場合 | 対象ファイル、必要な直接リンク先のみ |
