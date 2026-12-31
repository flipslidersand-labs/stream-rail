---
title: "TestManager_RestoreClosedBucketNotReemitted: restored open windows = 1, want 0"
tags: [go, testing, tumbling-window]
severity: medium
date: "2026-08-19"
---

## 症状

`TestManager_RestoreClosedBucketNotReemitted` が失敗:
```
restored open windows = 1, want 0
```

## 原因

テストで「2つ目のイベント(別タイムスタンプ)」を投入したため、
closeExpired でウィンドウ A が閉じられると同時に、イベント B が新しい open ウィンドウ B を作成していた。
Restore 後に open windows = 1(B) が残るため want 0 に反した。

## 解決策

イベントは1つだけ投入し、closeExpired の `closedByProcessing` パスを使ってウィンドウを閉じる。
具体的には `now` を `base.Add(16*time.Second)` (windowSize=10s より大) にして
processing-time fallback でウィンドウを閉じることで新しい open ウィンドウを作らない。

```go
// 正: 1イベントのみ、processing-time で close
m.add(model.Event{Timestamp: base.Unix()})
m.closeExpired(ctx, base.Add(16*time.Second))
// Restore → open=0, closed=1
```

## 予防

`closeExpired` テストで複数イベントを使うとき、タイムスタンプが異なれば別ウィンドウが開く点に注意。
「何も新しいウィンドウを作らずに既存ウィンドウを閉じる」には processing-time fallback を使うか、
同一ウィンドウ内のタイムスタンプのみ使う。
