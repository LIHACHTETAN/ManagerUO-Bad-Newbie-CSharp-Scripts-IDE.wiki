# AutoLoad と通常の C# スクリプトの起動

Manager と Full Client は対象キャラクターのセッションで C# スクリプトを実行します。以下は AutoLoad の選択、ファイルの準備、コマンド実行を担当する内部メソッドです。要求の受付後に処理が始まり、結果は完了時に返されます。

| 内部メソッド | 役割 | 入力 | 出力 | 呼び出すメソッド |
| --- | --- | --- | --- | --- |
| `CaptureAutoloadControls` | AutoLoad の操作状態をまとめます。 | キャラクターのプロファイルと現在の AutoLoad 操作。 | ファイル一覧、選択パス、状態、メッセージ、操作番号。 | `GetAutoloadFileNames`, `SelectKnownAutoloadFileName` |
| `TrySetSelectedAutoloadFile` | 既存の AutoLoad ファイルを選択し、プロファイルの変更を保存します。 | ファイル名と既定のファイルを選択できるかどうか。 | 選択を受け付けた場合は true。同じファイルの再選択も含みます。 | `OnSelectedAutoloadSelectionChanged`, `ProfileManager.SaveCurrentProfile` |
| `RequestSelectedAutoloadAction` | 読み込み、再読み込み、またはアンロードを要求します。 | 操作、起動フラグ、省略可能な完了コールバック。 | 要求の受付結果。コールバックには処理結果とメッセージが渡ります。 | `RequestIdeFileRemoval`, `ReadSelectedAutoloadForAction` |
| `ReadSavedLaunchSourceAsync` | 保存済みコードを読み込むか、確認済みファイルのテキストを再利用します。 | 完全パスとキャンセルトークン。 | ソーステキストと、ファイルシステムが対応する場合のバージョン情報。 | `FileContentHash.CaptureStamp` |
| `GetLaunchProcedures` | プロシージャを検索し、依存関係を検証して起動を準備します。 | コード、パス、セッション情報、省略可能なプロシージャ名。 | 検出したプロシージャと、作成できた場合は再利用可能な起動スナップショット。 | `CSharpLaunchCatalogue.DependenciesAreCurrent`, `CSharpScriptEngine.PrepareSubmissionLaunchAsync`, `DiscoverProcedures` |
| `ReloadFileCore` | 読み込みや編集の後に通常のスクリプトのプロシージャを更新します。 | パス、省略可能なエディターのテキスト、要求番号。 | 更新したプロシージャまたは読み込みエラー。 | `ReadSavedLaunchSourceAsync`, `GetLaunchProcedures`, `QueueLaunchPreparation` |
| `RunChatCommandCore` | チャットコマンドを解析します。`UO.Method(...)` では選択中の AutoLoad ファイルの検索を省きます。 | コマンド文字列と省略可能な起動要求。 | コマンドが受理または処理されたかどうか。 | `ParseChatCommand`, `ExecuteInlineScriptCommand`, `QueueSelectedAutoloadCommand` |
| `BeginSelectedAutoloadPreparation` | 準備処理を現在の AutoLoad 選択に関連付けます。 | 操作番号、セッショントークン、省略可能な親トークン。 | 渡されたトークンと連動するキャンセルソース。 | `CancellationTokenSource.CreateLinkedTokenSource` |

ファイルの識別情報または変更時刻が変わった場合は保存済みの内容を読み直します。依存関係は別に確認します。AutoLoad を切り替えると不要になった準備が取り消されます。実行中のスクリプトは開始時のコードを保持します。明示的なアンロードや再読み込みでは、選択したファイルのプロシージャが停止します。

[AutoLoad の起動ルール](JA-AutoLoad-and-Macros#autoload-launch-rules) · [エンジンコマンドの実行フロー](JA-Runtime-Call-Flow)
