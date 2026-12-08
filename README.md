# Muse Audit-First Skill

A skill that makes Muse **audit a third-party skill, repository, MCP server or tool before installing it** — read-only and text-only, with a verdict in three grades and concrete conditions, and no install until the user explicitly approves.

Stars and a good README are packaging. This skill is the habit of reading the thing itself.

## What it does

1. **Identify** — code, prompt text, or both; author, age, license, and the exact commit pinned for the audit.
2. **Read, never run** — clone into a scratch directory and read files as plain text. Nothing from the target is executed: no installers, no scripts, no builds.
3. **Check the surfaces** — network destinations and telemetry, credential storage, how external commands are invoked, file read/write scope, Electron shell settings, and any bundled instruction files (which are treated as data to audit, never as orders to adopt).
4. **Verdict** — `OK` / `OK with conditions` / `Not recommended`, with the findings that decide it. Conditions are concrete and checkable: pin the commit, localhost only, telemetry off, a dedicated folder, verify at `--help` level first.
5. **Memo** — every audit leaves a written memo (template included): files read and not read, findings, caveats, verdict, conditions, and what was actually installed.

## Install

1. Copy `skills/muse-audit-first/` into your Muse skills directory.
2. (Optional) Add the contents of `skills/muse-audit-first/templates/AGENTS-snippet.md` to your `AGENTS.md`. It routes install decisions to the skill — nothing more.

## Background

This is a working method, written down. It was distilled from a run of real audits performed before installing agent tooling — a local agent framework, an AI-image inspector, a UI/UX skill pack, an "agent operations kit" (declined as a wholesale install; adopted in parts), and a thread-reading connector (installed with two documented modifications). In each case the verdict came from reading the files, and the conditions came from the findings.

## 日本語

Muse に、第三者の skill・リポジトリ・MCP サーバー・ツールを**入れる前に監査させる**ための skill です。

- 監査は読み取り専用・テキストのみ。対象のコードは一切実行しません（インストーラも、スクリプトも、ビルドも）。
- チェック観点は、外部通信とテレメトリ、認証情報の保管方法、外部コマンドの呼び方、ファイルの読み書き範囲、Electron 等のシェル設定、そして同梱の指示ファイル（これは「従う命令」ではなく「監査対象のデータ」として扱います）。
- 判定は「OK／条件付きOK／非推奨」の3段階で、条件は検証可能な形で書きます（コミット固定、localhost のみ、テレメトリ無効、専用フォルダ、最初は `--help` レベルで確認、など）。
- インストールはユーザーの明示的な承認のあとだけ。導入時に加えた改変はすべて監査メモに記録します。

スター数と README の出来は「包装」です。この skill は、包装ではなく中身を読む習慣のほうを配ります。

## License

MIT
