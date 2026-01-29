# Amazon Bedrock 入門ハンズオン

Amazon Bedrock で生成AIを体験するハンズオンです。

## 概要

このハンズオンでは、Amazon Bedrock を使って以下を学びます：

- Amazon Bedrock の概要と特徴
- 基盤モデル（Foundation Model）へのアクセス設定
- Bedrock Playground を使ったテキスト生成
- Python（boto3）を使った API 呼び出し
- 効果的なプロンプトの作り方

## 前提条件

- 有効な AWS アカウント
- Bedrock へのアクセス権限を持つ IAM ユーザー/ロール
- Python 3.9 以上（API 呼び出しのセクション）

## 所要時間

約 90 分

## コンテンツ

1. **概要** - Amazon Bedrock の全体像
2. **モデルアクセス設定** - 使用するモデルへのアクセスを有効化
3. **Playground 体験** - コンソールで生成AIを体験
4. **API 呼び出し** - Python から Bedrock を呼び出す
5. **プロンプトエンジニアリング** - 効果的なプロンプトの作り方
6. **クリーンアップ** - リソースの確認

## ローカルでのプレビュー

```bash
# MkDocs Material をインストール
pip install mkdocs-material

# プレビュー起動
mkdocs serve
# http://127.0.0.1:8000 でプレビュー
```

## デプロイ

`main` ブランチにプッシュすると、自動的に S3 + CloudFront にデプロイされます。

デプロイ後のURL: https://d2g4vxtyjwu8ha.cloudfront.net/kiro-repo1/

## ディレクトリ構成

```
kiro-repo1/
├── mkdocs.yml              # MkDocs設定
├── handson-meta.json       # ポータル登録用メタデータ
├── docs/
│   ├── index.md            # トップページ
│   ├── 01_overview.md      # 概要
│   ├── 02_setup.md         # モデルアクセス設定
│   ├── 03_playground.md    # Playground 体験
│   ├── 04_api.md           # API 呼び出し
│   ├── 05_prompt_engineering.md  # プロンプトエンジニアリング
│   └── 99_cleanup.md       # クリーンアップ
├── .github/
│   └── workflows/
│       └── deploy.yml      # 自動デプロイ設定
└── README.md               # このファイル
```

## ライセンス

MIT License
