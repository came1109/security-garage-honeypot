# 脅威観測・セキュリティ実践基盤 構築計画書

2026年12月6日　改訂案（合成データ・アクセス監査追加）

## 1. 目的

自社ドメイン配下におとりのWebシステムを設置し、自社への偵察活動や標的型攻撃の兆候を把握する。観測結果を防御・検知ルールの改善、脆弱性対応の優先順位付け、開発者及びCSIRTのセキュリティ演習に活用する。

## 2. 基本方針

- 本番・開発・オンプレミスから独立した研究用AWSアカウントを使用する。
- ハニーポットとCTFは同一アカウント内でVPCを分離し、相互接続しない。
- 自社ドメインとの連携はDNS委任に限定する。第三者及びAWSへの加害防止を優先する。
- 自社で採用実績の多いNext.js、PHPを観測対象とする。
- 公開ハニーポットには意図的な脆弱性を組み込まない。CTFは参加者限定のWeb/API演習とする。
- AWSマネージドサービスとOSSを活用し、Terraformで構築・変更を管理する。LLMは使用しない。

## 3. システム構成

公開ハニーポットは自社サブドメイン → AWS WAF付きPublic ALB → Isolated Subnet内のECS Fargate → ダミーDBの構成とする。Next.jsとPHPのサービスを分け、SNARE / TANNERは安全性評価後に追加する。

CTFは別VPCに構築し、参加者限定で演習期間のみ稼働する。ログ分析・可視化の仕組みは共通化するが、データとアクセス権限は分離する。監査ログは別アカウントでの保管を推奨し、構成を設計時に決定する。

詳細は [architecture.md](architecture.md) を参照する。CloudFront、EC2、EKSは初期構成の対象外とする。

## 4. AWSサービス選定

Route 53、ACM、AWS WAF、ALB、ECS Fargate、ECR、VPC Endpoint、Route 53 Resolver DNS Firewall、VPC Flow Logs、CloudWatch、CloudTrail、GuardDuty、S3、Athena、EventBridge、Lambda、AWS Budgetsを基本候補とする。採否は必要性と費用に基づいて確定する。

## 5. OSS選定

Next.js、PHP、OpenTelemetry、Grafanaを基本構成とする。PHPフレームワーク、DB、SNARE / TANNER、Grafana Tempo、Coraza / OWASP CRS、CyberChef、CTFdは評価後に確定する。HoneyBeeは非公開検証候補、T-Potは参考実装とする。

詳細は [oss-selection.md](oss-selection.md) を参照する。

## 6. おとりシステム

Next.js・PHPの架空の業務ポータルに、管理画面、REST API、データ検索、ファイル管理などの機能を設ける。認証攻撃、URL探索、フレームワーク固有の攻撃、SQL Injection等の試行を観測する。

本番認証基盤とは連携せず、実在する顧客・従業員情報や認証情報を使用しない。入力されたパスワードは保存しない。修正済みのフレームワーク及び依存ライブラリを使用する。

顧客5,000件を目安とする完全合成データを配置し、注文・商品・問い合わせ等の関連データを生成する。おとりレコード（Honey Records）へのアクセス、大量取得、エクスポート試行を内部ログで監視する。公開環境の認可制御は維持し、CTF用データは分離する。詳細は [dummy-data-design.md](dummy-data-design.md) を参照する。

## 7. 脅威モニタリング

WAF、ALB、アプリケーション、DBのログ及びトレースを相関させ、攻撃リクエストの到達状況を可視化する。ネットワーク、DNS、AWS API、ランタイムの異常も観測する。ログ欠損は判定不能として扱い、処理到達と侵害成功を区別する。

自社ドメインと独立ドメインで可能な限り同じアプリ、WAF設定、公開条件を用いて比較する。ドメインの認知度等の差を考慮し、単一IPや件数だけで標的型攻撃とは判定しない。自社固有の名称、技術構成、複数資産への関連した探索等を重点調査する。

| ダッシュボード | 内容 |
| --- | --- |
| Attack Flow | WAF・ALB・App・DBへの到達、遮断、判定不能 |
| Attack Timeline | 時系列、対象技術、URL、攻撃分類 |
| Targeting Analysis | 対照群との比較、標的の可能性と判断根拠 |
| Detection Gap | 防御・検知ルールの改善候補 |
| Vulnerability Correlation | CVE及び自社資産との関連 |
| Data Access Monitoring | テーブル別アクセス、取得件数、大量取得・エクスポート試行、おとりレコードへのアクセス |
| Containment Status | 異常通信、隔離設定、停止状態 |

## 8. セキュリティ対策

ネットワーク、DNS、IAM、コンテナ、ログ、管理経路を制限する。公開ハニーポットとCTFの間でイメージやデプロイ権限を混在させない。詳細な必須要件は [security-requirements.md](security-requirements.md) に定める。

## 9. 緊急停止

想定外の外部通信、隔離設定の変更、不審な実行活動、不正コンテンツ、異常な負荷・費用、AWS Abuse通知等に対応する。WAF全面遮断、ALB固定応答、ECSサービス停止を組み合わせ、再起動を抑止する。停止機構はワークロードから独立させる。

## 10. 実施計画

| Phase | 実施内容 | 成果物 |
| --- | --- | --- |
| 1 | 基本設計、AWSへの事前相談 | 設計・費用・安全性検証計画 |
| 2 | OSS評価 | 採否・検証結果 |
| 3 | 隔離基盤・監査ログ構築 | Terraformコード |
| 4 | おとりアプリ・合成データ構築 | コンテナイメージ、生成スクリプト、データスキーマ |
| 5 | 観測・相関・可視化・緊急停止 | ダッシュボード、停止機構 |
| 6 | 非公開試験 | 封じ込め・追跡・停止試験結果 |
| 7 | 承認後の公開PoC | 脅威観測レポート |
| 8 | 評価、既存対策への反映 | 継続運用計画 |
| 9 | CTF構築・演習 | 問題、採点、演習レビュー |

## 11. 公開判定基準

外部加害防止、通信・権限の隔離、ログ保全、到達追跡、緊急停止、脆弱性・ライセンス検査、利用規約・社内規程の確認を完了し、人間の承認を得ること。詳細は [security-requirements.md](security-requirements.md) に定める。

## 12. 評価指標

| 指標 | 評価内容 |
| --- | --- |
| Attack Reach Rate | 攻撃と判定したリクエストのレイヤー別到達率 |
| WAF Block Rate | 攻撃リクエストのWAF遮断率 |
| Detection Coverage | 定義済みの攻撃シナリオに対する検知率 |
| Targeting Activity | 自社標的の兆候として調査した事象 |
| Detection Improvement | 検証済みの新規・改善検知ルール数 |
| Correlation Rate | 対象リクエストの相関成功率 |
| Containment Failure | 隔離失敗件数（目標0件） |
| Data Access Visibility | データ取得試行・成功・拒否・判定不能及びおとりレコード検知の確認 |
| Operational Cost | 月間費用 |
| Exercise Outcome | CTF・防御演習で確認した学習成果 |

攻撃の判定にはWAF以外の情報及び人手による分析を用いる。欠損・判定不能を別集計し、攻撃件数自体を成果としない。

## 13. 運用・費用管理

セキュリティ担当が運用し、重要な攻撃情報をCSIRT及び開発チームへ共有する。Terraform、イメージ、依存関係をCI/CDで管理し、変更時に脆弱性検査と隔離試験を実施する。

主な費用はALB、WAF、Fargate、VPC Endpoint、DNS Firewall、ログ保管・分析、可視化基盤とする。PoC前に月間予算、ログ保存期間、タスク上限及び停止条件を決める。AWS Budgetsは即時の支出上限ではないため、通信量や負荷も監視する。

## 14. CTF・将来拡張

CTFdを候補とし、Web/API、コード修正、WAFログ分析、Threat Hunting、インシデント初動等の演習を行う。独立した合成データを用いた認可・情報漏洩・データアクセス監査の演習も対象とする。公開ハニーポットの観測情報は匿名化・無害化して問題に反映する。IAM権限昇格、AWS API悪用、コンテナエスケープ等の演習は同一アカウントでは扱わない。

将来的にWiz Cloud / Defend / ASMとの相関分析、CVEと自社資産の突き合わせ、HoneyBeeによる非公開研究、EC2でのPCAP取得、Kubernetes研究を検討する。高リスクの研究は別アカウントを前提に再設計する。
