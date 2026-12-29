# superior の現在の構成

## Status

Active

## Scope

ホストOSと仮想化の状態。確認日 2026-12-29。

## Overview

`superior` は Ubuntu 24.04.5 LTS で稼働しており、SSHで接続できる。

## Details

- CPUはAMD Ryzen 7 5700X（8コア・16スレッド）。認識されているメモリは31 GiB。
- ホストのストレージはNVMe 1台。確認時点でルートファイルシステムに約410 GiBの空きがある。
- `/dev/kvm` は確認できていない。UEFIの `SVM Mode` の設定値は実機コンソールで確認する。

## Related Documents

- [検証環境の構築手順](../operations/runbook.md)
- [現在のロードマップ](../roadmap/current-roadmap.md)
