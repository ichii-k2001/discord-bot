# セットアップガイド

## クイックスタート

### 1. 環境準備

Dockerfileと同じ Python 3.11 を推奨します。

```bash
# リポジトリをクローン
git clone <your-repository-url>
cd discord-bot

# 仮想環境を作成・有効化
python -m venv .venv
.venv\Scripts\activate  # Windows
# source .venv/bin/activate  # macOS/Linux

# 依存関係をインストール
pip install -r requirements.txt
```

### 2. 環境変数設定

`.env.example` をコピーして `.env` を作成し、必要な環境変数を設定：

```bash
copy .env.example .env  # Windows
# cp .env.example .env  # macOS/Linux
```

`.env` ファイルを編集：
```env
DISCORD_TOKEN=your_actual_discord_token_here
```

**必須設定:**
- `DISCORD_TOKEN`: Discord Bot のトークン

Google CalendarとSheetsのCogは無効化中です。環境変数を追加してもコマンドは登録されません。
開発時は[Calendar](GOOGLE_CALENDAR_SETUP.md)と[Sheets](GOOGLE_SHEETS_SETUP.md)の前提条件を確認してください。

### 3. ローカル実行

```bash
uvicorn server:app --host 0.0.0.0 --port 8080
```

1. `curl -fsS http://localhost:8080/` でHTTP応答を確認します。Botの接続状態にかかわらず固定のJSONを返します。
2. ログで4つのCogの読み込み、`Synced 12 commands` と `[START] Bot is ready!` を確認します。
3. 招待先で `/ping` を実行し、応答時間が返ることを確認します。


## Discord Bot設定

### 1. Discord Developer Portal

1. https://discord.com/developers/applications にアクセス
2. 「New Application」をクリック
3. アプリケーション名を入力
4. 「Bot」タブに移動
5. 「Add Bot」をクリック
6. トークンをコピーして `.env` に設定

### 2. Bot権限設定

「OAuth2」→「URL Generator」で以下を選択：
- **Scopes**: `bot`, `applications.commands`
- **Bot Permissions**: 
  - Send Messages
  - Use Slash Commands
  - Read Message History
  - Embed Links
  - View Channel
  - Attach Files（QR画像の添付）
  - Send Messages in Threads（スレッドで通知する場合）

生成されたURLでBotをサーバーに招待。

## データファイル設定

リマインダーは作業ディレクトリの `data/reminders.json` に保存されます。
再デプロイ後も通知を保持するには `data/` に書き込み可能な永続ストレージを用意してください。

## Koyebデプロイ

### 1. GitHub準備

```bash
git add .
git commit -m "Initial commit"
git push origin main
```

### 2. Koyeb設定

1. https://app.koyeb.com にアクセス
2. 「Create App」をクリック
3. GitHub連携を選択
4. リポジトリを選択
5. 環境変数 `DISCORD_TOKEN` を設定
6. デプロイ実行

### 3. 常時稼働設定

UptimeRobot等でKoyebのURLを定期監視設定。

## トラブルシューティング

### よくある問題

**Q: コマンドが表示されない**
A: Cogの読み込みエラー、同期ログ、招待時のスコープを確認してください。CalendarとSheetsは標準構成では利用できません。

**Q: データファイルが見つからない**
A: `data/` ディレクトリが存在することを確認してください。初回実行時に自動生成されます。

**Q: Botがオフラインになる**
A: HTTP監視だけではDiscordの切断を検出できません。トークンの設定、Discord APIとGatewayへの接続、起動ログを確認してください。


### ログ確認

```bash
# ローカル実行時のログ確認
uvicorn server:app --host 0.0.0.0 --port 8080 --log-level debug
```

## サポート

問題が解決しない場合は、GitHubのIssuesで報告してください。
