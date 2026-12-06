# Security Garage

自社ドメインへの偵察・攻撃の観測、検知ルールの改善、社内CTFを目的とするセキュリティ研究基盤。

## 方針

- 本番・開発・オンプレミス環境から独立したAWSアカウントを使用する。
- 公開ハニーポットと社内CTFは同一アカウント内の別VPCで運用する。相互接続は禁止する。
- 第三者及びAWSへの加害防止を優先する。公開ハニーポットに意図的な脆弱性を組み込まない。
- 完全合成データとおとりレコードを利用し、データ取得試行・取得結果を監視する。
- Terraform、ALB、AWS WAF、ECS Fargate、Next.js、PHPを基本構成とする。

## ドキュメント

| ファイル | 内容 |
| --- | --- |
| [AGENTS.md](AGENTS.md) | AI共通の作業ルール・作業手順 |
| [計画書](docs/project-plan.md) | 目的、範囲、実施計画、評価基準 |
| [アーキテクチャ](docs/architecture.md) | AWS構成、通信経路、観測設計 |
| [セキュリティ要件](docs/security-requirements.md) | 隔離、緊急停止、公開条件 |
| [OSS選定](docs/oss-selection.md) | 採用方針、検証項目、公式リポジトリ |
| [判断記録](docs/decision-log.md) | 設計判断と未確定事項 |
| [合成データ設計](docs/dummy-data-design.md) | 顧客5,000件を目安とするデータ生成・アクセス監査 |
| [タスク一覧](docs/tasks.md) | 実装順序と完了条件 |

## ディレクトリ

```text
security-garage-honeypot/
├── README.md
├── AGENTS.md
├── CLAUDE.md
├── .github/
│   └── copilot-instructions.md
├── .gitignore
├── docs/
├── terraform/
│   ├── modules/
│   └── environments/
│       ├── honeypot/
│       ├── ctf/
│       └── analytics/
├── applications/
│   ├── nextjs/
│   ├── php/
│   └── honeypot/
├── data/
│   ├── generators/
│   ├── schemas/
│   ├── seeds/
│   └── canary/
├── observability/
├── ctf/
└── tests/
```

## AIエージェントの利用

| エージェント | 指示ファイル |
| --- | --- |
| Codex | `AGENTS.md` |
| Claude Code | `CLAUDE.md`（`AGENTS.md` をインポート） |
| GitHub Copilot | `.github/copilot-instructions.md`（`AGENTS.md` を参照） |

共通指示の正本は `AGENTS.md` とし、別途長い初回プロンプトは管理しない。利用する機能・バージョンによって指示の読み込み方法が異なるため、作業開始時に読み込み状況を確認する。指示ファイルは強制的な権限制御ではない。AWSのIAM及び各ツールの実行権限は別途設定する。

## 現在の状態

設計・計画段階。AWSリソース、アプリケーション、CI/CDは未実装。OSSの現行バージョン、費用、互換性、安全性は未検証。

AIエージェントは `AGENTS.md` と `docs/` を参照し、設計レビュー用の成果物を作成する。承認前のAWSへのデプロイは禁止する。

リポジトリはPrivateを前提とする。実ドメイン、アカウントID、認証情報、Terraform State、実際の攻撃ログは登録しない。
