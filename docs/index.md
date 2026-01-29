# Amazon Bedrock 入門ハンズオン

このハンズオンでは、Amazon Bedrock を使って生成AIの基本的な使い方を学びます。

---

## このハンズオンで学べること

- Amazon Bedrock の概要と特徴
- 基盤モデル（Foundation Model）へのアクセス設定
- Bedrock Playground を使ったテキスト生成
- Python（boto3）を使った API 呼び出し
- 効果的なプロンプトの作り方

---

## 前提条件

このハンズオンを始める前に、以下の準備が必要です。

| 項目 | 要件 |
|------|------|
| AWS アカウント | 有効なアカウントが必要 |
| IAM 権限 | Bedrock へのアクセス権限 |
| リージョン | バージニア北部（us-east-1）を使用 |
| 所要時間 | 約 90 分 |

!!! note "リージョンについて"
    このハンズオンでは、利用可能なモデルが最も多い **バージニア北部（us-east-1）** リージョンを使用します。

---

## ハンズオンの流れ

```mermaid
graph LR
    A[概要] --> B[モデルアクセス設定]
    B --> C[Playground体験]
    C --> D[API呼び出し]
    D --> E[プロンプトエンジニアリング]
    E --> F[クリーンアップ]
```

1. **概要** - Amazon Bedrock の全体像を理解
2. **モデルアクセス設定** - 使用するモデルへのアクセスを有効化
3. **Playground 体験** - コンソールで生成AIを体験
4. **API 呼び出し** - Python から Bedrock を呼び出す
5. **プロンプトエンジニアリング** - 効果的なプロンプトの作り方
6. **クリーンアップ** - リソースの確認

---

## 始める

準備ができたら、[概要](01_overview.md) に進んでください。

[:octicons-arrow-right-24: 概要へ進む](01_overview.md){ .md-button .md-button--primary }
