# OSS選定

方針の一覧。現行リリース、ライセンス、脆弱性、Fargateでの動作を今回実地確認したものではない。採用候補を承認済み製品として扱わない。

| 技術 | 用途 | 方針 | 公式リポジトリ |
| --- | --- | --- | --- |
| Next.js | おとりWeb | 基本採用 | https://github.com/vercel/next.js |
| PHP | おとりWeb | 基本採用 | https://github.com/php/php-src |
| Laravel | PHPフレームワーク | 自社採用実績に応じて評価 | https://github.com/laravel/framework |
| Faker.js | 共通の完全合成データ生成 | 優先評価 | https://github.com/faker-js/faker |
| FakerPHP | PHP側の生成が必要な場合の代替 | 候補 | https://github.com/FakerPHP/Faker |
| Canarytokens | おとり情報の検知方式 | 参考実装のみ（外部通知なし） | https://github.com/thinkst/canarytokens |
| PostgreSQL | ダミーDB | 候補 | https://github.com/postgres/postgres |
| SNARE | Webハニーポット | 候補 | https://github.com/mushorg/snare |
| TANNER | 攻撃分類・疑似応答 | 条件付き候補 | https://github.com/mushorg/tanner |
| OpenTelemetry | 分散トレーシング | 基本採用 | https://github.com/open-telemetry/opentelemetry-collector |
| Grafana | 可視化 | 基本採用 | https://github.com/grafana/grafana |
| Tempo | トレース管理 | 候補 | https://github.com/grafana/tempo |
| Coraza | 補助検知 | 候補 | https://github.com/corazawaf/coraza |
| OWASP CRS | 攻撃検知ルール | 候補 | https://github.com/coreruleset/coreruleset |
| CyberChef | オフライン解析 | 候補 | https://github.com/gchq/CyberChef |
| CTFd | 問題管理・採点 | 候補 | https://github.com/CTFd/CTFd |
| ctfcli | 問題のGit管理 | 候補 | https://github.com/CTFd/ctfcli |
| OWASP Juice Shop | 非公開の演習 | 候補 | https://github.com/juice-shop/juice-shop |
| React Flow | 独自経路描画 | 将来検討 | https://github.com/xyflow/xyflow |
| HoneyBee | 非公開研究環境生成 | 将来検討（LLM不使用方針との整合要確認） | https://github.com/yaaras/honeybee |
| T-Pot | 統合ハニーポット | 参考実装のみ | https://github.com/telekom-security/tpotce |
| Zeek / Suricata | ネットワーク解析 | 将来検討 | https://github.com/zeek/zeek ・ https://github.com/OISF/suricata |

Terraformは既定のIaCツールとする。現行版のライセンスを確認する。

## 優先評価

SNARE / TANNERはメンテナンス状況、Docker依存、Redis、Sandbox、必要権限、外部通信、任意コード実行機構を調べる。標準構成が安全要件と両立しない場合は機能の削減又は不採用とする。T-Potの外部テレメトリーは参考に留める。CTFdは参加者管理と採点の要件、問題環境の分離・払い出し方式を確認する。

## 評価記録の項目

製品・バージョン、確認日、ライセンス、最終リリース、脆弱性、依存関係、必要権限、外部通信、ログ形式、Fargate互換性、費用・運用負荷、採否、根拠URL、実機試験結果。

採用時はイメージの出所とダイジェストを固定し、社内の承認済み取得・配布経路を使用する。

## 合成データ生成の評価

Faker.jsを共通生成処理の第一候補とする。日本語ロケール、Seedとバージョン固定による再現性、関連テーブルの整合性、生成値の安全性を検証する。Fakerの標準プロバイダーから実在し得る連絡先・詳細住所をそのまま出力しない。Canarytokensは設計参考に留め、おとりレコードの検知は内部監査ログで実装する。
