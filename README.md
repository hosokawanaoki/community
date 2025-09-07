# Mattermost Community Server

Docker Composeを使用したMattermostコミュニティサーバーのセットアップ

## 必要要件

- Docker
- Docker Compose
- Git

## セットアップ手順

### 1. リポジトリのクローン

```bash
git clone git@github.com:hosokawanaoki/community.git
cd community
```

### 2. 環境変数の設定

```bash
cp .env.example .env
```

`.env`ファイルを編集して、以下の設定を行います：

- `POSTGRES_PASSWORD`: PostgreSQLの安全なパスワード
- `SITE_URL`: あなたのドメインまたはIPアドレス

### 3. 必要なディレクトリの作成

```bash
mkdir -p config data/postgres data/mattermost logs plugins client-plugins bleve-indexes
```

### 4. 設定ファイルの作成

`config/config.json`を作成（初回起動時に自動生成されます）

### 5. 起動

```bash
docker compose up -d
```

### 6. アクセス

ブラウザで `http://your-domain-or-ip` にアクセス

## メール設定（本番環境用）

本番環境では、以下のメールサービスが利用可能です：

### Brevo (推奨 - 無料プラン有)
- 月300通まで無料
- `.env`ファイルのSMTP設定例を参照

### その他のオプション
- Gmail (1日500通まで)
- Amazon SES
- SendGrid

## ディレクトリ構成

```
.
├── docker-compose.yml    # Docker Compose設定
├── nginx.conf           # Nginx設定
├── .env                 # 環境変数（gitignore対象）
├── .env.example         # 環境変数サンプル
├── config/              # Mattermost設定（gitignore対象）
├── data/                # データ永続化（gitignore対象）
├── logs/                # ログファイル（gitignore対象）
└── plugins/             # プラグイン（gitignore対象）
```

## 管理

### サービスの停止

```bash
docker compose down
```

### ログの確認

```bash
docker compose logs -f mattermost
```

### バックアップ

データベースとファイルのバックアップを定期的に実行してください：

```bash
# PostgreSQLバックアップ
docker exec mattermost-postgres-1 pg_dump -U mmuser mattermost > backup.sql

# ファイルバックアップ
tar -czf mattermost-data.tar.gz data/
```

## トラブルシューティング

### メールが送信されない
1. システムコンソール → 環境 → SMTP で設定を確認
2. 「接続をテスト」で接続確認

### パーミッションエラー
```bash
sudo chown -R 2000:2000 config/ data/ logs/ plugins/
```

## ライセンス

Mattermost Team Edition - MIT License

## サポート

問題が発生した場合は、Issueを作成してください。