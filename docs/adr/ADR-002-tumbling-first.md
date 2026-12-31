# ADR-002: ウィンドウは Tumbling から実装する

- **日付**: 2026-06-20
- **状態**: Accepted

## 背景

時間窓の種類として Tumbling（固定）・Sliding（スライド）・Session（セッション）がある。

## 決定

Phase 1〜5 は Tumbling Window のみ実装し、Phase 6 以降で Sliding / Session を追加する。

## 理由

- Tumbling は境界が明確（`ts.Truncate(size)`）で実装が最もシンプル
- ウィンドウ管理・状態保存・Watermark のコア概念を Tumbling で習得してから複雑な窓に進む
- ほとんどのアラートユースケースは Tumbling で十分

## トレードオフ

- イベントが窓境界をまたいだ場合の分割処理が Sliding より難しくなる（Tumbling では不要）

## 実装照合（2026-10-11）

tumbling を先行する当初の判断・フェーズ計画を上記に残す。現在は [config.go](../../internal/rule/config.go) が sliding を受け付け、[engine.go](../../internal/engine/engine.go) が SlidingManager に接続する。Session Window は確認できない。sliding の処理には tumbling 用の BadgerDB 状態復元・遅延補正が接続されていない。
