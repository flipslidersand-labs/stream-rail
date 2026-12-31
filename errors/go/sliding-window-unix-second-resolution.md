---
title: "Sliding Window — Unix 秒精度の watermark で sub-second 窓がスキップされる"
tags: [go, window, sliding, watermark]
severity: medium
date: "2026-08-22"
---

## 症状

`SlidingManager` に ms オーダーの窓サイズ（例 `size=40ms, slide=20ms`）を設定すると、
`add()` 内の watermark チェックで全窓がスキップされ、バッチが一切送出されない。

## 原因

`maxTS` を `int64`（Unix 秒）で保持しているため、ms 単位の窓 end を `.Unix()` で変換すると
イベント timestamp と同じ秒になる。`end.Unix() <= maxTS` の `<=` がゼロ秒差でも真となり、
該当窓が「すでに過去」と判定されて全スキップ。

```go
// NG: end.Unix() == maxTS の場合も skip してしまう
if end.Unix() <= m.watermarkUnix() {
    continue
}
```

## 解決策

`<`（strictly before）に変更する。これで end が watermark と同秒の窓は skip されない。

```go
// OK: 窓の end が watermark を厳密に下回る時のみスキップ
if end.Unix() < m.watermarkUnix() {
    continue
}
```

## 予防

- Tumbling Window の production 用途はイベント ts が秒単位なので問題なし
- ms 単位窓のテストを書く際は watermark 比較の精度に注意
- 将来的に nanosecond 精度の watermark に移行する場合は `time.Time` で保持する
