# Phase Plan — muse-inv

## 目的

Muse 自体の仕組み・技術・環境に関する知識を蓄積・管理する CLI。正本は SQLite DB とし、scan / audit で欠落を機械検出し、export / import-check で環境間の移送を行う。

## Phase一覧

以下は現状の記録から再構成した Phase である（再構成）。

| Phase | 内容 | 種別 |
|---|---|---|
| 1 | 初期構築（JSONL 台帳） | 再構成 |
| 2 | SQLite 移行 | 再構成 |
| 3 | 差分・import 機械の正しさ修正 | 再構成 |
| 4 | 可搬性・依存・最終確認日の分類 | 再構成 |

## 現在のPhase

Phase 3 は完了し、Phase 4 の入口にある。

## 現在のPhaseの完了条件

- built 層の全件について、可搬性（portability）の分類が付いていること
- built 層の全件について、依存（dependencies）が記録されていること
- built 層の全件について、最終確認日（last_verified）が記録されていること
- 上記により、export が対象の可搬性を自動判定できること

## 次のPhaseへの残件

- built 層164件全件が現状では可搬性 unclassified・依存空・last_verified 空であり、export が自動判定できない（README に明記）。この164件の分類作業そのものが Phase 4 の本体である

## 根拠（参照したプロジェクト文書）

- README（built 層の分類状態と export の自動判定不可についての記述）
- DB スキーマと scan / audit / export / import-check の各コマンド定義
