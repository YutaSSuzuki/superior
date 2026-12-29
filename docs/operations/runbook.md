# superior 検証環境の構築手順

## Status

Active

## Scope

`superior` 上に最初の検証VM `lab-01` を用意し、手元のPCから使える状態にする。作業の順序とKafka検証の完了条件は [ロードマップ](../roadmap/current-roadmap.md) を参照する。

最初の構築は現在のUbuntu 24.04 LTS上で進める。ホストの26.04 LTSへのアップグレードは別途判断する。Kafka検証は `lab-01` へのSSH接続とVMの復元手順を確認した後に着手する。アプリとDBの常設環境は、作るシステムが決まった時点で設計する。

## Prerequisites

- リポジトリ直下の [AGENTS.md](../../AGENTS.md) を読み、実機が `superior` であることを確認する。
- Codexはcloneしたリポジトリのルートで起動する。Docs as Codeのスキルは [リポジトリに同梱](../../.agents/skills/docs-as-code-developer/SKILL.md) されている。
- ホストのOS、仮想化フラグ、`/dev/kvm`、既存のサービスとネットワークを読み取りだけで確認する。結果を [現在の構成](../architecture/current-state.md) に反映する。
- UEFIを確認する必要がある場合は、本体コンソールを操作できることを確認する。再起動やネットワーク変更の前には、対象・影響・復旧方法を説明し、利用者の「はい」を待つ。既存の設定ファイルを変更する前には、`AGENTS.md` に従ってバックアップを取る。

## Procedure

1. `/dev/kvm` が見えない場合は、UEFIの `SVM Mode` を確認する。必要に応じて有効化し、Ubuntu起動後に `kvm-ok` でKVMが使えることを確認する。
2. KVM/libvirtを用意し、`lab-01` を作る。初期配分の目安は2 vCPU・4 GiBメモリ・40 GiBの `qcow2` ディスク。ゲストにはUbuntu Server 24.04 LTSを使い、libvirtのNATネットワークにつなぐ。
3. 手元のPCから `superior` を踏み台にしたSSH接続を設定する。VMの初期設定と疎通を確認した時点でスナップショットを取る。
4. VMの起動・停止・復元を試し、実行した手順と結果を記録する。VMが使えるようになったら、ロードマップのKafka検証に進む。

## Verification

最初の区切りは、`kvm-ok` でKVMが使え、手元のPCから `superior` にSSH接続し、さらに `superior` 経由で `lab-01` にSSH接続できること。スナップショットの復元とVMの再作成は、次の区切りとして実際に試す。

## Troubleshooting

| Symptom | Likely Cause | Check | Fix |
| --- | --- | --- | --- |
| `/dev/kvm` が見えない | ハードウェア仮想化の設定やKVMモジュールの状態 | UEFIの `SVM Mode`、CPUの `svm` フラグ、`kvm-ok` の結果 | 確認結果をもとに対応を決める |
| 手元のPCから `lab-01` に入れない | VMの起動、IPアドレス、またはSSHの設定 | まず `superior` に接続し、そこからVMのアドレスとSSHの稼働を確認する | 接続できない区間の設定を確認する |

## Related Documents

- [現在の構成](../architecture/current-state.md)
- [ADR 0001 Ubuntu上にKVM/libvirtで検証環境を作る](../adr/0001-kvm-on-ubuntu.md)
