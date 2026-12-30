# Discord Bot

Discordのスラッシュコマンドで、テキストの翻訳、QRコードの生成、リマインダーの設定ができます。Pythonとdiscord.pyで動作し、FastAPIでHTTP監視用のエンドポイントを提供します。

## 利用できるコマンド

標準構成では次の12コマンドが有効です。

| 機能 | コマンド |
|---|---|
| 使い方・応答確認 | `/help`、`/ping` |
| 翻訳 | `/translate`、`/translate_help` |
| QRコード | `/qr`、`/qr_help` |
| リマインダーの設定 | `/remind`、`/remind_at` |
| リマインダーの管理 | `/remind_list`、`/remind_delete`、`/remind_clear`、`/remind_help` |

たとえば、5分後に通知を受け取るには、Discordで `/remind` を選び、`time` に `5m`、`message` に `会議の準備` と入力します。スレッドの過去の投稿者にも通知する場合は `mention_thread_users` を有効にします。

引数、使用例、翻訳の利用制限は[機能ガイド](docs/FEATURES.md)で確認できます。

## ローカルで起動する

Python 3.11を推奨します。初めて使う場合は[セットアップガイド](docs/SETUP.md)に沿ってDiscordでBotを作成し、開発用サーバーに招待してください。

### 1. 仮想環境を作成する

リポジトリのルートで、使用するOSに合わせて実行します。

**macOS / Linux**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

**Windows（PowerShell）**

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\Activate.ps1
```

### 2. 依存関係とトークンを設定する

```sh
python -m pip install -r requirements.txt
```

[.env.example](.env.example) をコピーして `.env` を作成し、`DISCORD_TOKEN` にBotのトークンを設定します。既存の `.env` がある場合はそのファイルを編集してください。トークンや `.env` はGitに登録しないでください。

### 3. 起動してDiscordで確認する

```sh
python -m uvicorn server:app --host 127.0.0.1 --port 8080
```

ログに `Synced 12 commands` と `[START] Bot is ready!` が表示されたら、招待先で `/ping` を実行し、応答時間が返ることを確認します。

## デプロイとデータの保存

Koyebでは [Dockerfile](Dockerfile) を使ってビルドし、環境変数 `DISCORD_TOKEN` とHTTPポート `8080` を設定します。

- **監視** — `GET /` は固定のJSONを返します。HTTP監視だけではDiscordの切断やコマンド同期の失敗を検出できません。
- **リマインダー** — `data/reminders.json` に保存します。再デプロイ後も通知を引き継ぐには、`data/` に書き込み可能な永続ストレージを用意してください。
- **翻訳** — キャッシュと利用履歴はメモリに保持され、プロセスの再起動で消えます。

## 無効化中の機能

カレンダーとタスク管理は実装済みですが、[app/bot.py](app/bot.py) で読み込みを停止しています。ローカル保存を使う場合も該当する拡張の有効化が必要です。Googleとの新規連携には、廃止されたOAuth認証方式の改修も必要です。

- [Google Calendar連携の前提条件と設定](docs/GOOGLE_CALENDAR_SETUP.md)
- [Google Sheets連携の前提条件と設定](docs/GOOGLE_SHEETS_SETUP.md)

## 開発とドキュメント

[server.py](server.py) がWebサーバーとBotを起動します。コマンドは [app/cogs/](app/cogs/)、翻訳やGoogle連携の処理は [app/services/](app/services/) にあります。

| 目的 | 参照先 |
|---|---|
| 構成とデータの保存先を調べる | [アーキテクチャ](docs/ARCHITECTURE.md) |
| 起動から応答までの処理を追う | [シーケンス図](docs/SEQUENCE_DIAGRAMS.md) |
| 機能を追加・変更・削除する | [開発ガイド](docs/DEVELOPMENT_GUIDE.md) |
| 過去の変更を確認する | [変更履歴](docs/CHANGELOG.md) |

## 今後の拡張候補

データベースへの移行、期限の自動通知、翻訳言語の追加、管理用Web画面、タイムゾーンの個別設定などを検討しています。
