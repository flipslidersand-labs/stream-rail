---
title: "prometheus/testutil の GatherAndFormat は存在しない"
tags: [go, prometheus, testing]
severity: medium
date: "2026-08-20"
---

## 症状

`testutil.GatherAndFormat(reg)` でコンパイルエラー。関数が存在しない。

## 原因

`prometheus/client_golang` の testutil パッケージには `GatherAndFormat` は無い。
正しい関数名は `CollectAndCompare`（Collector と期待文字列を比較する）。

## 解決策

```go
// NG
out, err := testutil.GatherAndFormat(reg)

// OK: strings.NewReader で期待するメトリクステキストを渡す
if err := testutil.CollectAndCompare(counter, strings.NewReader(`
# HELP ...
# TYPE ...
my_counter_total 1
`)); err != nil {
    t.Fatal(err)
}
```

## 予防

testutil の公式 godoc を確認する。利用可能な関数:
- `CollectAndCompare(c Collector, expected io.Reader, metricNames ...string) error`
- `GatherAndCompare(g Gatherer, expected io.Reader, metricNames ...string) error`
- `ToFloat64(c Collector) float64`  ← 単一値確認はこちらが簡単
