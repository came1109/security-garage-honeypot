# アーキテクチャ設計（初期案）

```mermaid
flowchart TD
  Internet[Internet] --> DNS[自社サブドメイン / 比較用独立ドメイン]
  DNS --> HWAF[WAF / Public ALB]
  Users[許可されたCTF参加者] --> CWAF[参加者限定の入口 / WAF・ALB]
  subgraph Garage[セキュリティ研究専用AWSアカウント]
    subgraph H[Honeypot VPC]
      HWAF --> N[Next.js / Fargate]
      HWAF --> P[PHP / Fargate]
      HWAF --> S[SNARE / TANNER 評価後]
      N --> NDB[Dummy DB]
      P --> PDB[Dummy DB]
    end
    subgraph C[CTF VPC]
      CWAF --> CT[CTFd 評価後]
      CWAF --> CH[演習用コンテナ]
    end
    subgraph A[分析基盤]
      ST[S3 / Athena] --> G[Grafana]
      O[OpenTelemetry / Tempo候補] --> G
    end
  end
  H -. 制限付きログ転送 .-> ST
  C -. 演習ログ転送 .-> ST
  H -. 制限付きトレース転送 .-> O
  C -. 演習トレース転送 .-> O
  ST -. 保全経路を検討 .-> Archive[別アカウント監査ログ保管候補]
```

図のログ・トレース矢印は論理的なデータ転送を示す。VPC間の直接ルーティングは許可しない。AWSマネージドサービスや制限付きの取り込み経路を用い、分析側への汎用ネットワーク接続を設けない。実際の経路は設計レビューで確定する。

## AWS構成

| 領域 | サービス・設計 |
| --- | --- |
| DNS / TLS | Route 53の子ゾーン委任、ACM。親ゾーンの変更権限を渡さない |
| 入口 | HTTPS ALB、AWS WAF、レート制限。CTF入口は参加者限定 |
| 実行 | ECS Fargate、用途別Cluster / Service / IAM / ECR |
| ネットワーク | 別VPC、ワークロードはIsolated Subnet、NATなし、Public IPなし |
| AWS接続 | ECR API/DKR、S3、CloudWatch Logs等の必要なEndpointを個別評価 |
| DNS制御 | Resolver DNS Firewall、Query Logs |
| 監査 | CloudTrail、VPC Flow Logs、GuardDuty、CloudWatch |
| 分析 | S3、Athena、OpenTelemetry、Grafana、Tempo候補 |
| 停止 | EventBridge / Lambda候補、独立した実行権限 |
| 費用 | Budgets、メトリクス、タスク数・ログ量の制限 |

## 観測・相関

| レイヤー | データ | 判定 |
| --- | --- | --- |
| WAF | requestId、action、rule、時刻 | 検知・遮断・通過 |
| ALB | Trace ID、ターゲット、HTTPステータス | 転送の有無 |
| App | サーバー生成の相関ID、OTel Trace ID、処理結果 | 受信・処理 |
| DB | DB Span、必要な監査ログ | クエリ処理、拒否、結果、取得件数（計測可能な範囲） |
| Data Access | App監査イベント、DB監査ログ | 対象テーブル、大量取得・エクスポート試行、おとりレコードの参照、処理結果 |
| Network / DNS | Flow Logs、Resolver Query Logs | 通信の試行・拒否 |
| Runtime / AWS API | Wiz等の検知、CloudTrail | 不審活動・操作 |

WAFとALBのID対応、ALBとAppの `X-Amzn-Trace-Id`、OTel Trace IDの関連付けを実機で検証する。外部入力のトレースヘッダーを信頼しない。攻撃分類、到達、遮断、判定不能、侵害成功は別フィールドにする。WAF単独の判定を正解データとみなさない。

## Terraform

再利用するモジュールはネットワーク、WAF/ALB、Fargate、観測、停止機構を基本とする。環境別Stateと権限を使用する。監査保全の信頼境界、分析基盤への接続、DB実行方式、リージョン、AZ数は未確定。

## 合成データとアクセス監査

生成処理はデプロイ前の管理された環境で実行する。Next.js・PHPで共通のスキーマと生成方式を用い、環境別にDB、Seed、識別子を分離する。比較対照群は件数・分布・機能を揃える。生成処理に外部通信や本番データを必要としない構成とする。

Appのアクセス監査とDBの実行結果を相関させ、取得件数と送信完了の観測結果を分ける。おとりレコードの判定はサーバー側で行い、外部通知用トークンを使用しない。分析基盤へは制限付き経路でイベントを送信し、レコード本文は原則転送しない。詳細は [dummy-data-design.md](dummy-data-design.md) を参照する。
