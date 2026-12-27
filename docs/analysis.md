# 分析: stream-rail

- 更新日: 2026-12-27
- 対象: `e57feb7`
- 結論: 良い点は、部品が小さく分かれ、テストと CI があること。弱点は、条件により NATS のイベントが失われうること。

このファイルは、改修の前に読む指針と問題点の一覧です。数字の推移は [metrics.csv](metrics.csv)、リポの概要は [README](../README.md) にあります。コードは動かしていません。下の不具合は、コードを読んで分かったことで、実行での再現は未確認です。

## 指針

- `internal/window/` を直すときは、`tumbling.go` と `sliding.go` を両方確かめる。`sliding.go` には永続化と遅延イベントの補正が無い。片方の性質を、もう片方にもあると考えない。
- NATS の ACK の順序(`Manager.Run` と `internal/engine/engine.go` の `ackBarrier`)を変えるときは、「保存できてから ACK」を崩さない。考え方は `docs/implementation-guide.md` の Phase 5 にある。
- 機能の有無は README ではなく `internal/rule/config.go` と `cmd/streamrail/main.go` で確かめる。README には古い記述が残っている(R3)。

## 観点別の評価

| 観点 | 評価 | 根拠 |
|---|---|---|
| 正しさ | 悪い | sliding 窓はメモリに足しただけで ACK する。tumbling 窓は保存の失敗を無視して ACK する(R1)。`--lateness 0` でも遅延イベントが補正として出る(R2) |
| テストと CI | 良い | テストファイルは 15 個。`.github/workflows/ci.yml` はテスト(カバレッジの下限 60)、reviewdog、gitleaks を呼ぶ。master の直近の CI(2026-11-23)は成功。`cmd/streamrail/` にテストは無い |
| 文書 | 注意 | ADR が 4 本と設計の文書がある。一方、README は実装済みの sliding 窓と webhook 通知を「未対応・今後」と書いている(R3) |

## 改善点

### R1 保存できていないイベントを ACK しない

- 優先: 高
- 観点: 正しさ
- 状態: 未着手
- 根拠: `internal/window/sliding.go` の `Run`(66〜68 行)は、`add` の直後に ACK する。`SlidingManager` に保存先は無く、`engine.go` も `--data` の保存先を渡さない。このため sliding のルールがあると、再起動で未クローズの窓が失われ、NATS からも再配信されない。`tumbling.go` の `append`(229〜235 行)は `Save` のエラーを捨て、`Run` はそのまま ACK する
- 直し方: `append` と `add` がエラーを返すようにし、保存に失敗したら ACK しない。再配信で二重に数えないよう、失敗したイベントは窓から取り除く。sliding は永続化を足すまで、`--nats` と sliding のルールの併用を起動時にエラーにする(`cmd/streamrail/main.go`)
- 完了条件: `Save` が失敗する偽の保存先を使うテストで、ACK が呼ばれず、件数が増えない。`--nats` と sliding のルールの併用がエラーになることを確かめるテストがある。`go test ./...` が通る
- Issue: なし

### R2 `--lateness 0` のときは遅延イベントを補正しない

- 優先: 中
- 観点: 正しさ
- 状態: 未着手
- 根拠: README の `--lateness` の説明と `tumbling.go` の `SetLateness` のコメントは、0 なら補正しないとしている。しかし `add`(212〜218 行)は `lateness` を見ず、ウォーターマークより古いイベントから新しいバケツを作って `Corrected` の結果を出す。このバケツの件数は届いた遅延イベントだけなので、`lt`・`lte` のルールは誤って通知しうる。`watermark_test.go` の 4 件はすべて `lateness` が 5 秒
- 直し方: `add` で `lateness` が 0 なら、クローズ済みの窓に当たるイベントを捨てる。`internal/window/watermark_test.go` に 0 の場合のテストを足す
- 完了条件: `lateness` が 0 のとき、古いイベントを入れても出力が無いことを確かめるテストが通る。既存のテストも通る
- Issue: なし

### R3 README を今の実装に合わせる

- 優先: 低
- 観点: 文書
- 状態: 未着手
- 根拠: README の Notes は「窓は tumbling のみ、通知はコンソールのみ」、Future Work は sliding と webhook を今後の予定としている。実際は `internal/rule/config.go` が `sliding` と `webhook` を受け付け、`cmd/streamrail/main.go` が webhook の通知を組み立てる。使用技術の表は Go 1.22 だが、`go.mod` は 1.25.0
- 直し方: README の英語と日本語の両方で、機能の一覧、Notes、Future Work、Go の版を直す。sliding には永続化と遅延補正が無いことを書く。open の PR #52 も README を変えるので、先にその扱いを確かめる
- 完了条件: README に sliding と webhook の設定例があり、「tumbling のみ」「コンソールのみ」の記述が無い。Go の版が `go.mod` と一致する
- Issue: なし
