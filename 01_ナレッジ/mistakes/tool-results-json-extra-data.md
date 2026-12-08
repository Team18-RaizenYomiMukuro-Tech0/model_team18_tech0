---
title: 保存された道具の結果（tool-results の .txt）を json.loads して「Extra data」で落ちる
type: knowledge
origin: internal
tags: [mistake]
created: 2026-12-08
updated: 2026-12-08
---

# 保存された道具の結果（tool-results の .txt）を json.loads して「Extra data」で落ちる

- 発生回数: 2（Windows 機の収集分 2026-11-26。新規）
- 最終発生日: 2026-11-26
- 収集源: claude-bash（Windows の Git Bash）
- デプロイ系: いいえ

## 症状・実行コマンド

- 大きな結果が `~/.claude/projects/<プロジェクト>/<会話>/tool-results/mcp-claude_ai_Claude_Docs-read-<番号>.txt` に保存され、それを Python で開いて `json.loads(open(…).read())` した。
- 2 件とも `json.decoder.JSONDecodeError: Extra data: line 3 column 1 (char 60090)`（もう 1 件は `char 68311`）。
- 1 件目は `except` の中で中身を表示しようとして、`UnicodeEncodeError: 'cp932' codec can't encode character '\xb7'` でも落ちた（`-X utf8` を付けていなかった。→ [[windows-cp932-encoding]]）。2 件目は `-X utf8` を付けていたので文字コードでは落ちていない。
- 同じ会話の中で、同じ形のファイルに同じ読み方を 2 回して、同じエラーになった。

## 原因

ログから: 保存ファイルは、1 つの JSON だけでできていない。1〜2 行目に JSON があり、3 行目の頭から別の中身が続いている（エラーの位置が `line 3 column 1`）。3 行目に何が書かれているか（2 つ目の JSON か、説明の文か）はログからは分からない（要確認）。

## 直し方 / 再発防止

- 保存された結果のファイルは、まず Read ツールで頭を読むか、`head -c 300` と `wc -l` で形を見てから、読み方を決める。
- JSON として読むときは、先頭の 1 つだけを取る: `obj, end = json.JSONDecoder().raw_decode(t)`。残り（`t[end:]`）は別に見る。
- 同じ形のファイルで 1 回落ちたら、次は読み方を変える（同じ `json.loads` を打ち直さない。[[python-adhoc-script-errors]]）。
- Windows では `python -X utf8` で動かす（[[windows-cp932-encoding]]）。
