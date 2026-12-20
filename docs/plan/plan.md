# Phase Plan — muse-inv

## 目的

Muse 自体の仕組み・技術・環境に関する知識を蓄積・管理する CLI。正本は SQLite DB とし、scan / audit で欠落を機械検出し、export / import-check で環境間の移送を行う。

## Phase ごとの状態

以下は現状の記録から再構成した Phase である（再構成）。この文書は全 Phase（過去・現在・今後）を管理する。各 Phase に状態・完了条件・根拠または残件を置く。

### Phase 1 — 初期構築（JSONL 台帳）（再構成）

- 状態：完了
- 完了条件：知識項目を台帳として蓄積・検索できる初期構築ができていること
- 完了の根拠：README の来歴記録（2026-11-15 に JSONL 正本の台帳として構築され、built 層・platform 層の項目が登録された）。その後 Phase 2 で正本が SQLite へ移行した

### Phase 2 — SQLite 移行（再構成）

- 状態：完了
- 完了条件：正本が JSONL から SQLite DB へ移行し、検証が完了していること
- 完了の根拠：README の来歴記録（2026-11-15、所有者の訂正により SQLite へ移行し全件検証を実施）。現在の正本は SQLite DB（data/muse-inv.db）である

### Phase 3 — 差分・import 機械の正しさ修正（再構成）

- 状態：完了
- 完了条件：scan の差分検出と import-check の入力検証が正しく動くこと
- 完了の根拠：
  - README に 2026-11-25 の修正2件（scan 差分、import-check 入力検証）が回帰テスト（tests/test_scan_diff.py、tests/test_import_check.py、11件 pass）とともに記録されている
  - 枝 fix/import-check-validation は main に全て含まれていることを確認し、remote 枝を削除済みである。この枝は残件ではない

### Phase 4 — 可搬性・依存・最終確認日の分類（再構成）

- 状態：進行中（現在の Phase。Phase 3 完了後、この Phase の入口にある）
- 完了条件：
  - built 層の全件について、可搬性（portability）の分類が付いていること
  - built 層の全件について、依存（dependencies）が記録されていること
  - built 層の全件について、最終確認日（last_verified）が記録されていること
  - 上記により、export が対象の可搬性を自動判定できること
- 残件：
  - built 層164件全件が現状では可搬性 unclassified・依存空・last_verified 空であり、export が自動判定できない（README に明記）。この164件の分類作業そのものが Phase 4 の本体である

## 根拠（参照したプロジェクト文書）

- README（来歴、built 層の分類状態と export の自動判定不可についての記述）
- DB スキーマと scan / audit / export / import-check の各コマンド定義
- 枝 fix/import-check-validation の main 含有確認と remote 枝削除の実施結果
