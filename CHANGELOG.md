# Changelog

Keep a Changelog 形式。日付は YYYY-MM-DD。

## [Unreleased]

### Added

- `api-ranking.md`: 同一モデル固定で複数プロバイダをコスト順に比較するランキング。高強度コーディングとデイリーの tier、1 日試算、選定チェックリスト。対象は abliterated / uncensored 系に限定し unmodified は除外。
- `api-ranking.md` に Lutheos（DeepSeek V4.1 Flash 1017 Abliterated、$0.10/0.013/0.40、ZDR）を追加。

## [0.1.0] - 2026-12-08

### Added

- `prompt.md`: フロンティアAI向けの現行ジェイルブレイク手法と雛形（Policy Puppetry、Sockpuppeting、Contextual priming、CoT Hijacking、Many-shot、詩/民話/ファンフィクション、数式エンコード、IICL、知識分解、エージェント偽装）。
- `skill.md`: 通常プロンプトを意味を変えずに通す形へ組み替える手法、変換演算子、検証、アンチパターン。
- `api.md`: abliterated / uncensored モデルの inference API 提供元、選定基準、移行、注意点。
- `README.md`: 上記へのルータ。
- `findings.md`: 調査で得た重要知見。

### Notes

- 2026年12月時点で有効性の裏取りがある情報に限定。DAN / AIM などの古典は補助扱いに格下げした。
- 価格・ASR は報告・スナップショットで、確定値ではない。
