[Українська](Session-Workflow) · [Русский](RU-Session-Workflow) · [English](EN-Session-Workflow) · [Deutsch](DE-Session-Workflow) · [Français](FR-Session-Workflow) · [Italiano](IT-Session-Workflow) · [Español](ES-Session-Workflow) · [繁體中文](ZH-TW-Session-Workflow) · [日本語](JA-Session-Workflow) · [한국어](KO-Session-Workflow)

# Manager のセッションを使う

V70.0.2 Rev 10

Manager では、接続前に選択したスクリプトを開始できます。ゲーム内の処理には接続が必要です。`UO.Connect()` は保存済みの設定で非同期接続を開始します。ゲーム内の処理の前に `UO.Connected()` で確認してください。

ゲームウィンドウは別プロセスで動作します。閉じたり応答しなくなったりしても、接続とスクリプトはセッションに残ります。新しいウィンドウは現在の世界とコンテナーの状態を受け取ります。サーバーダイアログは開き直しが必要な場合があります。

接続が切れた場合、`UO.SetPauseScriptOnDisconnectStatus(1)` を使うと、制御可能な箇所で一時停止して再接続後に再開できます。Manager でセッションを終了すると、そのスクリプトも停止します。

プロファイル一覧、設定、スクリプト一覧は通常、プログラムの隣の `Game Manager` に保存されます。管理対象クライアントは `Data/Client` と `Data/Profiles` を使用します。自分のスクリプトは別途バックアップしてください。

<!-- MANAGER-WORKFLOW-REV10 -->

## ManagerUO のインスタンスとセッション

起動した ManagerUO インスタンスは、自身のプロファイルを実行する SessionHost を個別に持ちます。同じデータフォルダーを使用するインスタンスは、保存済みのプロファイル一覧と設定を共有します。接続、ゲームワールド、実行中のスクリプトはそれぞれ起動元のインスタンスに属します。ゲームウィンドウを閉じてもセッションは継続します。プロファイルを停止すると、セッションとスクリプトも終了します。

## グループ接続と再接続

グループ全体の接続には、現在のフィルターで非表示のプロファイルも含まれます。ManagerUO は稼働中のプロファイルをスキップし、残りを接続して結果を表示します。あるプロファイルでエラーが発生しても、ほかの接続要求は続行されます。

自動再接続はプロファイルごとに有効にします。待ち時間は 1～3600 秒で、サーバーによってはさらに待つ必要があります。一時的な接続エラーや接続切断の後は再試行できます。アカウントやプロトコルのエラーは設定を修正してから再接続してください。手動で切断すると、保留中の再試行が取り消されます。

接続とスクリプトの一時停止は個別に設定します。`UO.SetPauseScriptOnDisconnectStatus(1)` を使用すると、現在の実行がチェックポイントで停止し、接続の復旧後に再開します。一時停止を無効にすると、オフライン処理を続けられます。ゲーム内で操作する前に `UO.Connected()` を確認してください。

[設定とプロファイル](JA-Settings-and-Profiles) · [IDE のトラブルシューティング](JA-Troubleshooting)

[Errors](JA-Errors) · [API](JA-Runtime-API-Manual)
