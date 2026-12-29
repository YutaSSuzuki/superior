# Roadmap

## Status

Active

## Current Focus

まずKVMの利用条件を確認し、`lab-01` にSSHで入れるところまで進める。

## In Progress

| Item | Purpose | Completion Check |
| --- | --- | --- |
| 実機の仮想化設定を確認し、必要に応じてUEFIの `SVM Mode` を有効化する | ハードウェア仮想化を使える状態にする | `kvm-ok` でKVMが使えることを確認し、再起動した場合は `superior` にSSHで再接続できる |

## Not Started

| Priority | Item | Purpose | Completion Check |
| --- | --- | --- | --- |
| 2 | KVM/libvirtを導入し、`lab-01` を作る | 学習用のVMを使えるようにする | 手元のPCから `superior` 経由でSSH接続できる |
| 3 | VMの作成・起動・停止・復元の手順を残す | 検証環境を再利用できるようにする | スナップショットから復元でき、記録した手順でVMを作り直せる |
| 4 | KafkaをDocker Composeで動かす | Kafkaの基本操作を学び、配布できる再現手順を作る | トピックを作り、メッセージを送受信できる。別環境でもREADMEの手順で再現できる |

Kafkaの検証記録には、何を確かめたかったか、どう試したか、何が起きたか、何が分かったかを書く。

## Blocked / On Hold

| Item | Reason | Resume Condition |
| --- | --- | --- |
| アプリとDBの常設環境 | 運用するシステムを検討中 | 作るシステムが決まったら、常設VMの構成を検討する |

## Done

| Date | Item | Related Change |
| --- | --- | --- |
| 2026-12-29 | 開発方針とリポジトリの管理範囲を決定 | [ADR 0001](../adr/0001-kvm-on-ubuntu.md)・[ADR 0002](../adr/0002-repository-boundaries.md) |
