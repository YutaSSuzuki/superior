# ADR 0001 Ubuntu上にKVM/libvirtで検証環境を作る

## Status

Accepted

## Context

`superior` を自宅サーバーとして使いながら、IT技術の自己学習でソフトの導入やOSの設定変更を試せる環境が必要になった。

## Decision

`superior` の既存のUbuntu 24.04 LTSを活かし、KVM/libvirtで検証VMを作る。学習で試すソフトのインストールやOS設定の変更はVM内で行い、ホストへの影響を抑える。既存のUbuntuをそのまま使えるため、この構成を採用する。

最初の検証VMは `lab-01` とする。必要なときに起動し、手元のPCから `superior` を経由してSSH接続する。VMはlibvirtのNATネットワークを使い、初期設定後のスナップショットから復元できることを確認する。

## Consequences

将来、アプリとDBを常時稼働させる必要が出たら、常設VMを用意する。載せるシステムとその構成は、作るものが決まった時点で設計する。

## Related Documents

- [現在のロードマップ](../roadmap/current-roadmap.md)
- [ADR 0002 ホストの運用と各アプリを別リポジトリで管理する](0002-repository-boundaries.md)
