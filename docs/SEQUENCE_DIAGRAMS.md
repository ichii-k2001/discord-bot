# シーケンス図

## 概要

Discord Botの各機能における処理フローを詳細に示すシーケンス図集です。ユーザーの操作から最終的な応答まで、システム内部の動作を時系列で表現しています。

## 基本機能

### 起動とヘルスチェック

```mermaid
sequenceDiagram
    participant F as FastAPI
    participant B as MultiFeatureBot
    participant D as Discord
    participant M as HTTP監視
    alt DISCORD_TOKEN が空
        F->>F: RuntimeError で起動中断
    else 設定済み
        F->>B: create_task で bot.start を開始
        par HTTP
            M->>F: GET または HEAD /
            F-->>M: 200（GET は固定の JSON）
        and Botの正常起動
            B->>D: ログイン認証
            D-->>B: 認証成功
            B->>B: setup_hook で qr、reminder、general、translate を読み込み
            B->>D: tree.sync
            D-->>B: 同期結果
            B->>D: Gateway 接続
            D-->>B: READY
            B->>B: on_ready で起動完了を記録
        end
    end
```

各拡張の読み込み失敗は個別に記録されます。同期失敗時も処理は続くため、起動完了ログと同期件数の両方を確認します。

### 基本コマンド

```mermaid
sequenceDiagram
    participant D as Discord
    participant G as GeneralHelp
    alt /help
        D->>G: コマンド一覧を要求
        G-->>D: 機能別の案内を本人に表示
    else /ping
        D->>G: 応答を要求
        G-->>D: bot.latency をミリ秒に丸めて本人に表示
    end
```

## 翻訳

コマンド定義時に `get_language_choices()` から翻訳先の選択肢を作ります。

```mermaid
sequenceDiagram
    participant D as Discord
    participant T as TranslateCog
    participant S as TranslateService
    participant G as GoogleTranslator
    D->>T: /translate
    T->>D: defer
    T->>S: translate_text
    S->>S: 言語コードを正規化し、文字数・言語・利用上限を検証
    alt 検証失敗
        S-->>T: エラー種別と理由
    else キャッシュに存在
        S->>S: 利用回数を記録
        S-->>T: 保存済みの結果
    else キャッシュに存在しない
        S->>G: スレッドで翻訳（待機設定8秒）
        alt 成功
            G-->>S: 訳文
            S->>S: 利用回数・キャッシュ・統計を更新
            S-->>T: 翻訳結果
        else タイムアウトまたは例外
            S-->>T: エラー情報
        end
    end
    alt エラー
        T-->>D: エラーを表示
    else show_details が有効
        T-->>D: 詳細のEmbed
        T-->>D: コピー用の訳文
    else 通常表示
        T-->>D: 訳文（当日40回以上で使用状況を追記）
    end
```

## QRコード機能

### QRコード生成処理

```mermaid
sequenceDiagram
    participant U as User
    participant D as Discord
    participant QC as QRCodeGenerator
    participant QR as QRCode Library
    participant IO as BytesIO
    
    U->>D: /qr https://example.com
    D->>QC: interaction受信
    
    QC->>QR: QRCode インスタンス作成
    QC->>QR: add_data(text)
    QC->>QR: make(fit=True)
    
    QC->>QR: make_image()
    QR-->>QC: PIL Image
    
    QC->>IO: BytesIO作成
    QC->>IO: image.save(buffer, 'PNG')
    QC->>IO: seek(0)
    
    QC->>QC: Discord File作成
    QC->>QC: Embed作成
    
    alt 100文字を超える場合
        QC->>QC: 説明欄のみ省略
    end
    
    QC->>QC: 生成者情報追加
    QC->>D: embed + file送信
    D-->>U: QRコード画像表示
```

## リマインダー機能

### 設定と管理

```mermaid
sequenceDiagram
    participant D as Discord
    participant R as ReminderCog
    participant M as ReminderManager
    alt /remind または /remind_at
        D->>R: 相対時間または日時を指定
        R->>R: 時間形式と範囲を検証
        opt スレッドメンション有効
            R->>D: 直近50件の投稿者を取得
        end
        R->>D: 設定内容を表示
        R->>M: 通知先と日時を保存
        M-->>R: ID
        R->>D: IDを追記
    else /remind_list
        R->>M: 保存済みデータを取得
        R-->>D: 本人の一覧を最大10件表示
    else /remind_delete
        R->>M: 本人のID前方一致の先頭1件を削除
        R-->>D: 削除結果を表示
    else /remind_clear
        R->>D: 本人に確認ボタンを表示
        alt 本人が削除を確定
            R->>M: 他のユーザーのデータだけを保存
        else キャンセルまたは30秒経過
            Note over R: データを保持
        end
    end
```

### リマインダー実行（バックグラウンド）

```mermaid
sequenceDiagram
    participant BT as Background Task
    participant RM as ReminderManager
    participant JSON as JSON Files
    participant RC as ReminderCog
    participant D as Discord
    participant U as Users
    
    Note over BT: 1分間隔で実行
    BT->>RM: get_due_reminders()
    RM->>JSON: リマインダー読み込み
    JSON-->>RM: 全リマインダー
    RM->>RM: 期限チェック
    RM-->>BT: 期限到達リマインダー
    
    loop 各期限到達リマインダー
        BT->>RC: execute_reminder()
        RC->>RC: Botのキャッシュでチャンネルを検索
        
        alt チャンネル存在
            RC->>RC: メンション文字列構築
            
            alt スレッドメンション有効
                RC->>RC: 他ユーザーメンション追加
            end
            
            RC->>D: メンション付きの通知を送信
            D-->>U: [REMIND] 通知
        else チャンネル不存在
            Note over RC: ログを記録
        end
        BT->>RM: remove_reminder()
        RM->>JSON: リマインダー削除
    end
```

送信失敗を `execute_reminder` 内で処理した場合も、呼び出し元は該当データを削除します。自動再送はありません。

### スレッドメンション処理

```mermaid
sequenceDiagram
    participant RC as ReminderCog
    participant D as Discord
    participant T as Thread Channel
    
    RC->>D: channel確認
    D-->>RC: Thread Channel
    
    RC->>T: history(limit=50)
    
    loop 過去50件のメッセージ
        T-->>RC: message
        RC->>RC: author.bot確認
        
        alt 人間のユーザー
            RC->>RC: user_id をセットに追加
        else Bot
            Note over RC: スキップ
        end
    end
    
    RC->>RC: 設定者を除外
    RC-->>RC: メンション対象ユーザーセット
```

## 無効化中の機能（参考）

以下は各Cogを有効化した場合の概略です。Google連携には初回認証処理の改修が必要です。
[Calendarの前提条件](GOOGLE_CALENDAR_SETUP.md)と[Sheetsの前提条件](GOOGLE_SHEETS_SETUP.md)を参照してください。

## 無効化中のカレンダー機能

### 予定追加（Google連携）

```mermaid
sequenceDiagram
    participant U as User
    participant D as Discord
    participant CC as CalendarManager
    participant GCS as GoogleCalendarService
    participant GCA as Google Calendar API
    participant JSON as JSON Files
    
    U->>D: /calendar_add 会議 2025-01-15 14:30
    D->>CC: interaction受信
    
    CC->>CC: 日付形式検証
    
    alt Google連携有効
        CC->>GCS: create_event()
        GCS->>GCA: イベント作成API
        GCA-->>GCS: Google Event
        GCS-->>CC: event_data + link
        
        CC->>JSON: ローカル保存
        JSON-->>CC: 保存完了
        
        CC->>CC: 応答作成（Google連携済み）
        CC->>D: 成功メッセージ + Googleリンク
        D-->>U: 予定追加完了 + リンク
    else Google連携無効
        CC->>JSON: ローカルのみ保存
        JSON-->>CC: 保存完了
        
        CC->>D: 成功メッセージ
        D-->>U: 予定追加完了
    end
```

### 予定追加（ローカルのみ）

```mermaid
sequenceDiagram
    participant U as User
    participant D as Discord
    participant CC as CalendarManager
    participant JSON as JSON Files
    
    U->>D: /calendar_add 会議 2025-01-15
    D->>CC: interaction受信
    
    CC->>CC: 日付形式検証
    CC->>CC: イベントオブジェクト作成
    
    CC->>JSON: load_events()
    JSON-->>CC: 既存イベント
    
    CC->>CC: 新しいID生成
    CC->>CC: イベント追加
    
    CC->>JSON: save_events()
    JSON-->>CC: 保存完了
    
    CC->>CC: 応答フォーマット
    CC->>D: 成功メッセージ送信
    D-->>U: 予定追加完了
```

## 無効化中のタスク管理機能

### タスク追加（Google連携）

```mermaid
sequenceDiagram
    participant U as User
    participant D as Discord
    participant TC as TaskManager
    participant GSS as GoogleSheetsService
    participant GSA as Google Sheets API
    participant JSON as JSON Files
    
    U->>D: /task_add レポート作成 2025-01-20 high
    D->>TC: interaction受信
    
    TC->>TC: 期限日付検証
    
    alt Google連携有効
        TC->>GSS: add_task()
        GSS->>GSA: スプレッドシート追加API
        GSA-->>GSS: 追加結果
        GSS-->>TC: task_id
        
        TC->>TC: 応答作成（Google連携済み）
        TC->>D: 成功メッセージ + シートリンク
        D-->>U: タスク追加完了 + リンク
    else Google連携無効
        TC->>JSON: ローカルのみ保存
        JSON-->>TC: 保存完了
        
        TC->>D: 成功メッセージ
        D-->>U: タスク追加完了
    end
```

### タスク完了処理

```mermaid
sequenceDiagram
    participant U as User
    participant D as Discord
    participant TC as TaskManager
    participant GSS as GoogleSheetsService
    participant GSA as Google Sheets API
    participant JSON as JSON Files
    
    U->>D: /task_complete 123
    D->>TC: interaction受信
    
    alt Google連携有効
        TC->>GSS: get_tasks()
        GSS->>GSA: スプレッドシート取得API
        GSA-->>GSS: タスクリスト
        GSS-->>TC: タスクデータ
        
        TC->>TC: task_id検索
        
        alt タスク存在
            alt 未完了タスク
                TC->>GSS: update_task_status(id, "completed")
                GSS->>GSA: ステータス更新API
                GSA-->>GSS: 更新結果
                GSS-->>TC: 成功
                
                TC->>D: 完了メッセージ送信
                D-->>U: "タスクを完了しました"
            else 既に完了済み
                TC->>D: 警告メッセージ送信
                D-->>U: "既に完了済みです"
            end
        else タスク不存在
            TC->>D: エラーメッセージ送信
            D-->>U: "タスクが見つかりません"
        end
    else ローカルのみ
        TC->>JSON: タスク検索・更新
        JSON-->>TC: 更新結果
        TC->>D: 結果メッセージ送信
        D-->>U: 処理結果
    end
```
