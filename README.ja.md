# AI Audit Control Matrix 1.0 (v0.1)

English: [README.md](README.md)

可観測性が十分でない環境を前提とした、AIの監査可能性に関する限定付きアーキテクチャです。

本リポジトリは、より大きな `AI Auditability Architect` プロジェクトのうち、Representative Work 1 を独立した公開版として切り出したものです。AIの運用に関して、十分なテレメトリ、統制としての計装、または成熟したAIガバナンス基盤が最初から整っていない組織を前提に、「どのように監査可能性を設計し、点検可能な形に落とし込むか」を真面目に検討したい読者を対象としています。

本リポジトリの中核は、監査可能性に関する基本命題、統制アーキテクチャ、実装プロファイル、そしてワークド・エグザンプルをつなぐ、適用範囲を明確化したアーキテクチャです。ここで問うているのは、組織がAIシステムを一般論として説明できるかどうかではありません。統治上重要な主張が、識別可能な統制、レビュー可能な監査証拠、テスト手続、承認ロジック、モニタリング、再テストの考え方、そして明示された保証限界を通じて検証可能かどうかです。

この文脈でいう `low-observability` とは、たとえばログ取得が部分的であること、利用者依拠の実態を直接示す証拠が限られること、ベンダー管理下のモデル変更を十分に把握できないこと、または運用全件の把握ではなくサンプルレビューに依拠せざるを得ないことを指します。本公開版は、こうした条件を前提に設計されています。理想的な状態として扱うのではなく、現実に多く見られ、なお統制可能な状態として扱っています。

本リポジトリでは、次の4層を相互に接続したコンパクトなアーキテクチャを提示しています。

1. 監査可能性の基本命題
2. 参照用の統制アーキテクチャ
3. 可観測性の違いに応じた限定付き実装プロファイル
4. 社内向け生成AIアシスタントを題材にした `Profile B` のワークド・エグザンプル

本公開版における `Profile B` は、可観測性が低い環境向けの実装モードです。これは有効で、適用範囲が明確であり、実務上も有用な位置づけです。より観測可能性の高いパッケージの劣化版として示しているのではありません。監査証拠が混在し、モニタリングがサンプルベースとなり、保証の上限を明示せざるを得ない状況でも、規律あるレビューの枠組みを構築できることを示すためのものです。

この v0.1 公開版は、完全なAI監査基準、法令・規制要件との網羅的な対応表、より高い可観測性を前提とした完成版パッケージ、または監査証拠が裏づける範囲を超える強い保証主張を提供するものではありません。現実の制約下でAIの監査可能性を検討するための、実務的で方法論を意識した出発点として整えた公開版です。

## 読み始める順番

1. [`docs/representative_work_1_overview.md`](docs/representative_work_1_overview.md)
2. [`architecture/auditability_thesis.md`](architecture/auditability_thesis.md)
3. [`profiles/implementation_profiles.md`](profiles/implementation_profiles.md)
4. [`artifacts/control_matrix_architecture.md`](artifacts/control_matrix_architecture.md)
5. [`releases/v0.1.0.md`](releases/v0.1.0.md)
6. [`worked-example/internal-genai-assistant/README.md`](worked-example/internal-genai-assistant/README.md)

## 想定読者

- 制約の大きい運用環境でAIガバナンスを整備しようとしている実務担当者
- 十分な計装がない重要なAIシステムを評価する内部監査、リスク管理、統制、ガバナンスの担当者
- 監査可能性を「監査証拠」と「保証設計」の問題として捉えたい研究者
- プロファイルベースの設計が将来拡張の基礎として妥当かを見極めたい共同研究者・協力者

## リポジトリ構成

- [`architecture/`](architecture/): 基本命題と概念アーキテクチャ
- [`profiles/`](profiles/): 実装プロファイルの考え方とワークド・エグザンプルの位置づけ
- [`artifacts/`](artifacts/): Representative Work 1 の統制マトリクス設計成果物と構造化された統制ファイル
- [`worked-example/`](worked-example/): 整理済みの `Profile B` 事例と主要なエビデンス・パック資料
- [`docs/`](docs/): 概要、編集方針、来歴に関する補足資料
- [`schemas/`](schemas/): 一部の構造化成果物に対する軽量スキーマ
- [`releases/`](releases/): 公開版リリースの概要

## 上位プロジェクトとの関係

上位の `AI Auditability Architect` リポジトリは、複数成果物をまたぐ研究、エビデンス・パック設計、方法論ペーパーの作業環境として引き続き位置づけられています。本リポジトリは、その中から Representative Work 1 のみを対象に、公開用に整理して抜き出したものです。

両リポジトリの関係については [`docs/curation_note.md`](docs/curation_note.md) と [`docs/provenance.md`](docs/provenance.md) を参照してください。

## 引用・リリース情報

本リポジトリには以下を含みます。

- [`CITATION.cff`](CITATION.cff)
- [`.zenodo.json`](.zenodo.json)
- [`CHANGELOG.md`](CHANGELOG.md)
- [`releases/v0.1.0.md`](releases/v0.1.0.md)
- [`releases/zenodo_description_v0_1_0.md`](releases/zenodo_description_v0_1_0.md)

## スコープ管理

これは v0.1 の公開面であり、完全なAI監査基準ではありません。外部の読者が、より広い開発用の足場に立ち入らずとも、本リポジトリの貢献、監査証拠モデル、実装プロファイルの考え方、ワークド・エグザンプルを把握できるよう、意図的にコンパクトにまとめています。
