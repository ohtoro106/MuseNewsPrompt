# UPSTREAM_PIN — 上流の固定記録

このフォークが元にした上流リポジトリと、その版の記録。

- 上流：https://github.com/old-pgmrs-will/MuseNewsPrompt
- 固定コミット：4d2bc4371dbaf2be8e1dcfa86602b5cca228bf40（Initial commit）
- 固定した日：2026-12-06
- 審査：2026-12-06 に静的審査（フェーズ1）を実施済み。
  結論は「意図された悪意ある記述はなし。防御の書き漏らしあり」。
  防御は HARDENING.md で補う。

## 対象ファイル（固定コミット時点）

- README.md
- INSTALL_FOR_MUSE.md
- specs/01-basic-spec.md
- specs/02-detailed-design.md
- specs/03-design-spec.md
- specs/04-uiux-spec.md
- specs/05-acceptance.md
- .gitignore

## 運用ルール

- 上流の更新は自動で取り込まない。
- 取り込む場合は差分を審査し、利用者の承認を得てから行い、
  このファイルの固定コミットを更新する。
- 構築時に参照する仕様ファイルがこの記録と一致しない場合は、
  構築を止めて報告する。
