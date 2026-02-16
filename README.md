# retrospective-improvement

## 日本語

### 概要
`retrospective-improvement` は、再発する作業ミスを事実ベースで再発防止ルールへ変換し、ユーザー共通 `AGENTS.md` とプロジェクト固有 `AGENTS.md` に正しく分離して反映するためのスキルです。

### 収録内容
- `SKILL.md`: スキル本体（英語）

### 想定ユースケース
- 同種の作業ミスが繰り返し発生している
- `AGENTS.md` に重複・スコープ混在・曖昧なルールが増えている
- 完了報告に検証コマンドや結果が残らない

### 使い方
1. スキルディレクトリを `~/.codex/skills/retrospective-improvement` に配置する。
2. エージェントがこのスキルを読み込める状態にする。
3. 振り返り時に、ミス列挙 -> 改善案作成 -> スコープ分離の順で適用する。

### ライセンス
必要に応じてこのリポジトリにライセンスを追加してください。

---

## English

### Overview
`retrospective-improvement` is a skill for converting recurring operational mistakes into evidence-based prevention rules, then separating and applying them correctly to user-wide `AGENTS.md` and project-specific `AGENTS.md`.

### Contents
- `SKILL.md`: main skill document (English)

### Typical Use Cases
- The same work mistakes happen repeatedly
- `AGENTS.md` has duplication, mixed scope, or vague rules
- Completion reports miss verification commands and results

### Usage
1. Place this directory at `~/.codex/skills/retrospective-improvement`.
2. Ensure your agent can load local skills.
3. Apply the flow in retrospectives: mistake listing -> improvement design -> scope separation.

### License
Add a license file in this repository as needed.
