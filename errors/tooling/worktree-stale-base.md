---
title: "worktree が古いベースから作られて前の PR の変更が含まれない"
tags: [git, worktree]
severity: high
date: "2026-08-20"
---

## 症状

`git worktree add ... -b feat/issue-27 origin/master` で作成した worktree が、
直前にマージされた PR の変更を含んでいない。

## 原因

ローカルの `origin/master` が fetch されておらず、古いコミット（merge 前）を参照していた。
`-b new-branch origin/master` は fetch 時点の origin/master を使うため、
リモートに push 済みの最新コミットが含まれない。

## 解決策

```bash
# worktree 作成前に必ず fetch
git fetch origin

# または worktree 削除後にローカルブランチも削除して再作成
git worktree remove .worktrees/issue-27
git branch -d feat/issue-27
git fetch origin
git worktree add .worktrees/issue-27 -b feat/issue-27 origin/master
```

## 予防

worktree 作成前に必ず `git fetch origin` を実行する。
直前に PR をマージした場合は特に注意。
