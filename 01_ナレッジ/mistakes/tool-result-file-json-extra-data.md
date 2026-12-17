---
title: 保存された道具の結果のファイルを json.loads すると「Extra data」で落ちる
type: knowledge
origin: internal
tags: [mistake]
created: 2026-12-01
updated: 2026-12-01
---

# 保存された道具の結果のファイルを json.loads すると「Extra data」で落ちる

- 発生回数: 2（Windows 機の 2026-11-26 の分）
- 最終発生日: 2026-11-26
- 収集源: claude-bash
- デプロイ系: いいえ

## 症状・実行コマンド

- 長い結果が保存された `~/.claude/projects/<プロジェクト>/<会話>/tool-results/mcp-claude_ai_Claude_Docs-read-*.txt` を、`python -c` や `python -X utf8 - <<'E'` の中で `json.loads(open(…).read())` した。
- エラー: `json.decoder.JSONDecodeError: Extra data: line 3 column 1 (char 60090)`（1 件目）、`… (char 68311)`（2 件目）。2 回とも 3 行目の先頭で止まった。
- 1 件目は `try` で受けた後、結果を `print` したところで `UnicodeEncodeError: 'cp932' codec can't encode character '\xb7'` でも落ちた（`-X utf8` を付けていなかった。[[windows-cp932-encoding]]）。

## 原因

ログから: ファイルの 1〜2 行目が 1 つの JSON で、3 行目から別の内容が続いている（`Extra data: line 3 column 1`）。ファイル全体を 1 つの JSON として読んだのが外れた。3 行目に何が続くか（説明の文か、もう 1 つの JSON か）は要確認。1 回目で落ちた後、同じ会話で同じ読み方をもう一度した。

## 直し方 / 再発防止

- 保存された結果は、読む前に先頭と行数を見る（Read ツールで先頭の数行を見る）。
- 1 つ目の JSON だけを取り出すときは `json.JSONDecoder().raw_decode(t)` を使う（続きの内容を無視できる）。
- 同じエラーで落ちたら、読み方を変えてから打ち直す（[[python-adhoc-script-errors]] と同じ）。
- Windows では `python -X utf8` を付ける（[[windows-cp932-encoding]]）。
