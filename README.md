# retrospective-improvement

Evidence-driven retrospective skill for separating recurrence-prevention rules into user-wide and project policy file scopes (`AGENTS.md` or `CLAUDE.md`).

## English

### Overview
`retrospective-improvement` converts recurring operational mistakes into concrete rules, then applies them in the correct scope:
- User-wide policy file (`AGENTS.md` for Codex / `CLAUDE.md` for Claude Code): rules valid across all projects
- Project policy file (`AGENTS.md` or `CLAUDE.md`): rules tied to a specific tech stack or environment

### Key Features
- Converts mistakes into executable rules (`order`, `checkpoints`, `completion criteria`)
- Prevents scope mixing between user-level and project-level guidance
- Reduces duplication and contradiction in AGENTS documents
- Enforces evidence-first updates (logs, status codes, failed commands, reproduction conditions)

### Installation
Installation differs by platform. This repository includes Codex-oriented installation instructions.

#### Codex
Tell Codex:

```text
Fetch and follow instructions from https://raw.githubusercontent.com/nodchip/retrospective-improvement/refs/heads/main/.codex/INSTALL.md
```

Replace `nodchip` with your GitHub account or organization.

#### Manual installation
Copy `skills/retrospective-improvement` to `~/.codex/skills/retrospective-improvement`.

### Usage
1. Identify recurring failures from real work history.
2. Convert each failure into explicit operational rules.
3. Separate rules by scope before editing any AGENTS file.
4. Integrate into existing categories, not dated retrospective appendices.
5. Verify encoding, consistency, and duplication before completion.

### Repository Structure
```text
retrospective-improvement/
  .codex/
    INSTALL.md
  README.md
  skills/
    retrospective-improvement/
      SKILL.md
```

### References
- `skills/retrospective-improvement/SKILL.md`: core skill definition and operating procedure (English)

### License
Add `LICENSE` as needed for your publication target.

---

## 日本語

### 概要
`retrospective-improvement` は、繰り返し発生する作業ミスを実行可能な再発防止ルールへ変換し、以下のスコープに正しく分離して反映するためのスキルです。
- ユーザー共通ポリシーファイル（Codex は `AGENTS.md`、Claude Code は `CLAUDE.md`）: 全プロジェクト共通で有効な運用ルール
- プロジェクト固有ポリシーファイル（`AGENTS.md` または `CLAUDE.md`）: 技術構成や環境に依存するルール

### 主な特徴
- ミスを「実行順・確認点・完了条件」に落とし込む
- ユーザー共通ルールとプロジェクト固有ルールの混在を防ぐ
- AGENTS 文書内の重複・矛盾・曖昧表現を減らす
- ログや失敗コマンドなどの証拠に基づいて更新する

### インストール
インストール方法はプラットフォームごとに異なります。このリポジトリでは Codex 向け手順を用意しています。

#### Codex
Codex に次の指示を出してください。

```text
Fetch and follow instructions from https://raw.githubusercontent.com/nodchip/retrospective-improvement/refs/heads/main/.codex/INSTALL.md
```

`nodchip` は公開先の GitHub ユーザー名または組織名に置き換えてください。

#### 手動インストール
`skills/retrospective-improvement` を `~/.codex/skills/retrospective-improvement` にコピーします。

### 使い方
1. 実作業で再発している失敗を洗い出します。
2. 各失敗を具体的な運用ルールへ変換します。
3. AGENTS 更新前にスコープを分離します。
4. 追記は時系列セクションではなく既存カテゴリへ統合します。
5. 完了前に文字コード・整合性・重複有無を検証します。

### リポジトリ構成
```text
retrospective-improvement/
  .codex/
    INSTALL.md
  README.md
  skills/
    retrospective-improvement/
      SKILL.md
```

### 収録ファイル
- `skills/retrospective-improvement/SKILL.md`: スキル本体（英語）

### ライセンス
公開先に合わせて `LICENSE` を追加してください。

