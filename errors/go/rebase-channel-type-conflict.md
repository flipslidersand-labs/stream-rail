---
title: "rebase: 異なるブランチが同一フィールドの型と変数名を変更→コンフリクト"
tags: [go, git, rebase]
severity: medium
date: "2026-08-19"
---

## 症状

`engine.go` でリベース時に以下のコンフリクト:
- #17 ブランチ: ループ変数を `sk` → `gk` に改名、fan-out キーを `byGroup` に変更
- #19 ブランチ: `windowStream.in` / `Engine.in` を `chan model.Event` → `chan model.Envelope` に変更

同一ファイルの同一行付近を両ブランチが変更したため auto-merge 不可。

## 原因

2ブランチが独立して進行し、片方が変数名、もう片方が型を変更した。

## 解決策

手動マージ: `byGroup` ループ変数名(#17側)を採用 + `model.Envelope` 型(#19側)を採用。
`engine_test.go` も同様に `make(chan model.Envelope, 16)` + `model.Envelope{Event: ev}` でラップし直す。

```go
// engine_test.go
in := make(chan model.Envelope, 16)
// ...
in <- model.Envelope{Event: ev("h1")}
```

## 予防

複数ブランチが同一ファイルの型/変数名を変更する場合は merge order を事前確認し、
後からマージするブランチは前のブランチをベースにしてから作業を始める。
