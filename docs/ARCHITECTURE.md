# Discord Bot の構成

[セットアップ](SETUP.md)で起動した1プロセス内で、FastAPIとdiscord.pyがイベントループを共有します。標準構成の4拡張と12コマンドについては[機能一覧](FEATURES.md)、処理順については[シーケンス図](SEQUENCE_DIAGRAMS.md)を参照してください。

## 起動と外部接続

```mermaid
flowchart TD
    Monitor[HTTP監視] -->|GET または HEAD| Web[FastAPI server.py]
    Web -->|起動時に非同期タスクを作成| Bot[MultiFeatureBot]
    Bot <--> Discord[Discord API と Gateway]
    Bot --> General[general]
    Bot --> QR[qr]
    Bot --> Reminder[reminder]
    Bot --> Translate[translate]
    QR --> Image[qrcode と Pillow]
    Reminder <--> File[data/reminders.json]
    Translate --> Service[TranslateService]
    Service --> Cache[メモリ内キャッシュと利用履歴]
    Service -->|キャッシュにない場合| Google[deep-translator 経由で Google 翻訳]
```

`app/bot.py` が `.env` を読み込みます。`server.py` は `DISCORD_TOKEN` がないと起動を中断します。トークンがある場合は `bot.start` をバックグラウンドで開始します。HTTP応答だけではログインやコマンド同期の成否は分かりません。

## クラスと責務

```mermaid
classDiagram
    Bot <|-- MultiFeatureBot
    Cog <|-- GeneralHelp
    Cog <|-- QRCodeGenerator
    Cog <|-- QRHelp
    Cog <|-- ReminderCog
    Cog <|-- ReminderHelp
    Cog <|-- TranslateCog
    ReminderCog --> ReminderManager
    ReminderCog --> ClearConfirmView
    View <|-- ClearConfirmView
    TranslateCog --> TranslateService
```

`Bot` と `Cog` は `discord.ext.commands`、`View` は `discord.ui` のクラスです。

| 拡張 | 処理とデータの扱い |
|---|---|
| `general` | ヘルプとGatewayのレイテンシを本人だけに表示します。 |
| `qr` | 入力全体からPNGをメモリ上で生成し、Embedと一緒に添付します。 |
| `reminder` | `ReminderManager` がJSONを読み書きします。Botの準備完了後、1分ごとに通知対象を確認します。全削除の確認には `ClearConfirmView` を使います。 |
| `translate` | 入力と利用上限を確認してキャッシュを検索します。外部翻訳はスレッドで実行し、`asyncio.wait_for` に8秒を指定します。 |

## 設定と運用

- DockerfileはPython 3.11、タイムゾーン `Asia/Tokyo`、Uvicornのポート8080を使用します。依存関係は [requirements.txt](../requirements.txt) で管理します。
- リマインダーの日時は実行環境のローカル時刻に依存します。複数プロセスでJSONを共有すると、更新の競合や重複通知が起こり得ます。
- `app/services/translate_service.py` の固定値は原文300文字、キャッシュ1,000件、ユーザーごとに1分3回・1時間20回・1日50回です。`.env.example` の `TRANSLATE_CACHE_SIZE` と `TRANSLATE_MAX_TEXT_LENGTH` は読み込まれません。
- 翻訳キャッシュと利用履歴はプロセスごとに保持され、再起動で消えます。リマインダーを引き継ぐには `data/` を永続化してください。

## 実装済み・無効化中の拡張

`setup_hook` で次の2拡張の読み込みがコメントアウトされています。環境変数だけでは有効になりません。

| 拡張 | Cog | ローカル保存先 | 外部サービス |
|---|---|---|---|
| `calendar` | CalendarManager、CalendarHelp | `data/events.json` | [GoogleCalendarService](GOOGLE_CALENDAR_SETUP.md) |
| `tasks` | TaskManager、TaskHelp | `data/tasks.json` | [GoogleSheetsService](GOOGLE_SHEETS_SETUP.md) |

認証情報と生成されたトークンはリポジトリに含めないでください。
